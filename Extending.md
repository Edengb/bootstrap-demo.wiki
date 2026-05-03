# Extending the Bootstrap

This page covers how to evolve the bootstrap from a minimal demo into the foundation of a real multi-team, multi-account platform. The bootstrap's job ends once the manager role and state backend exist — everything past that is *what you build on top*.

## Adding capabilities to the manager role

The manager role's effective permissions are `inline_policy ∩ permissions_boundary`. To grant a new capability, you almost always need to **edit both** policy files. Editing only one is the most common silent failure: the apply succeeds, but the role still gets `AccessDenied` at runtime.

- **Grant** lives in `policies/bootstrap-manager-permissions.json` — what the role *can* do day-to-day.
- **Boundary** lives in `policies/bootstrap-manager-boundary.json` — the maximum the role *could ever* do.

If an action is in the grant but not in the boundary, the boundary wins and the action is denied. (See [Architecture → Two-policy IAM model](./Architecture#two-policy-iam-model) for the full grant×boundary truth table.)

### Worked example: granting SSM Parameter Store access

Suppose your team wants the manager role to manage SSM Parameters under `/bootstrap-demo/*` (a common pattern for storing config values that other Terraform runs consume). You need to edit both files.

**Step 1 — extend the grant.** Add a new statement to `policies/bootstrap-manager-permissions.json`:

```json
{
  "Sid": "BootstrapDemoSSMParameters",
  "Effect": "Allow",
  "Action": [
    "ssm:GetParameter",
    "ssm:GetParameters",
    "ssm:GetParametersByPath",
    "ssm:PutParameter",
    "ssm:DeleteParameter",
    "ssm:AddTagsToResource",
    "ssm:RemoveTagsFromResource",
    "ssm:ListTagsForResource"
  ],
  "Resource": "arn:aws:ssm:${aws_region}:${aws_account_id}:parameter/bootstrap-demo/*"
}
```

**Step 2 — extend the boundary.** Add the same actions to the boundary's allow list in `policies/bootstrap-manager-boundary.json`. The simplest place is to extend the `AllowBaselineReadOnlyAndScopedWrites` statement's `Action` array:

```json
"ssm:GetParameter*",
"ssm:PutParameter",
"ssm:DeleteParameter",
"ssm:AddTagsToResource",
"ssm:RemoveTagsFromResource",
"ssm:ListTagsForResource"
```

**Step 3 — apply.** Through CI, as usual: PR → review → merge → automated apply. The boundary policy version updates in place; no role recreation needed.

### What if you skip the boundary edit?

The plan and apply succeed (the inline policy is just a string Terraform writes to IAM). At runtime, the next workflow run that calls `ssm:PutParameter` returns `AccessDenied`. The CloudTrail event will show `errorCode: AccessDenied` and `errorMessage` mentioning the boundary. There's no Terraform error and no warning — debugging starts at CloudTrail.

### The `bootstrap-*` naming convention

The boundary's `AllowPassRoleOnlyForInfraseedRoles` statement restricts `iam:PassRole` to ARNs matching `arn:aws:iam::<account>:role/bootstrap-*`. If you create new IAM roles via the manager role and want to pass them to AWS services (Lambda execution roles, ECS task roles, etc.), they **must** be named `bootstrap-<something>`. Pick a different prefix and `iam:PassRole` will be denied.

If you want a different prefix (e.g. `platform-*`), edit that statement to add it. Don't replace `bootstrap-*` — the manager role itself relies on it for self-management.

---

## Adapting for multiple AWS accounts

The bootstrap is single-account by design. To use it across many accounts, the cleanest pattern is:

1. **Bootstrap once per account.** Each account gets its own state bucket, its own manager role, and its own OIDC provider (since OIDC providers are account-scoped). Use a separate `terraform.tfvars` per account, or [Terraform workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces) keyed on account ID.
2. **Decide on the state-bucket layout.** Two reasonable choices:
   - **One bucket per account** *(recommended for blast-radius isolation).* If credentials for one account leak, only that account's state is exposed. The bucket already includes the account ID in its name (`bootstrap-demo-tfstate-<account>-<region>`), so the per-account default is built in.
   - **One shared bucket in a "tooling" account.** Cheaper to operate, but the manager role in every account needs cross-account access to the shared bucket, and a leak in any account potentially exposes all state. Use `bucket_key_enabled = true` and a strict bucket policy if you go this route.
3. **Use distinct state keys per workspace.** Even within one account, every Terraform project should use a different `key` in `backend-config.tfvars` (e.g. `bootstrap/terraform.tfstate`, `network/terraform.tfstate`, `app-foo/terraform.tfstate`). State files are independent locks.
4. **One OIDC provider per account.** Cannot be shared across accounts. Each account's bootstrap creates its own (or imports the existing one with `create_oidc_provider = false`).

For organizations with many accounts, look at [Terragrunt](https://terragrunt.gruntwork.io/) or [HCP Terraform workspaces](https://developer.hashicorp.com/terraform/cloud-docs/workspaces) to manage per-account `tfvars` and remote state without hand-editing files.

---

## Transitioning to workload repos

The bootstrap repo is **infrastructure for infrastructure**. Once it exists, day-to-day workload changes (your apps, your databases, your networking) should live in **workload repos** that consume the bootstrap's outputs but don't modify the bootstrap itself.

A clean handoff looks like this:

1. **Workload repos get their own IAM roles.** Each workload repo (e.g. `payments-infra`, `frontend-infra`) gets a dedicated role assumed via the same OIDC provider, with its own trust policy restricting to that repo's path. Create those roles **via the manager role** so they automatically get the boundary attached (the boundary's `DenyCreateRoleWithoutBoundary` rule enforces this).
2. **Workload repos use a different state key in the same bucket.** Reuse the bucket from this bootstrap, but pick a unique `key` in their own `backend-config.tfvars`:
   ```hcl
   bucket = "bootstrap-demo-tfstate-<account>-<region>"
   key    = "payments/terraform.tfstate"
   region = "<region>"
   encrypt = true
   use_lockfile = true
   ```
3. **Workload repos never modify bootstrap resources.** No edits to `bootstrap-demo-manager-role`, the OIDC provider, the state bucket itself, or the boundary policy. Those changes stay in the bootstrap repo. The boundary's deny rules enforce this even if a workload repo tries — the manager role can't delete the bucket or mutate the boundary.
4. **The bootstrap repo becomes maintenance-mode.** Once workload repos are running, the bootstrap repo only changes when you need to:
   - Add a new capability to the manager role (the SSM example above).
   - Rotate OIDC thumbprints if GitHub changes them.
   - Update Terraform / provider versions.
   - Bootstrap a new account.

This separation means routine app changes go through fast, low-risk workload PRs, while changes to the security perimeter (the role, the boundary, the bucket) stay in the bootstrap repo where they get extra review.

### A note on what the bootstrap is *not*

The bootstrap is intentionally tiny. It deliberately does **not** include:

- VPCs, subnets, or any networking — those belong in a `network-infra` workload repo.
- KMS keys (the state bucket uses AES256/SSE-S3 for demo simplicity; for production, evaluate SSE-KMS with a customer-managed key when you need key policy control, rotation, or auditability).
- S3 server access logging (omitted to avoid a second log bucket, log-delivery policy, lifecycle rules, and extra scanner noise; evaluate it for production audit requirements).
- CloudTrail, Config, GuardDuty, or other org-wide security baselines — those belong in an organization-management account, not in a per-workload bootstrap.
- Cross-region replication of state — single-region by design. Replicate via S3 bucket replication if you need it.

Keeping the bootstrap minimal is what makes it easy to audit and easy to recreate from scratch in a new account.
