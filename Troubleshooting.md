# Troubleshooting

Concrete fixes for errors you're most likely to hit during bootstrap. Each entry follows the same format: the error, why it happens, the fix, and how to avoid it next time.

---

## `Error: Backend initialization required, please run "terraform init"`

**When you see it:** running `terraform plan` or `terraform apply` for the very first time, before the S3 state bucket exists.

**Why it happens.** `backend.tf` declares an `s3` backend that points to a bucket that hasn't been created yet. Terraform refuses to plan or apply against an unconfigured backend. The flag `-backend=false` looks like it would help — but it only suppresses backend init for read-only commands (`validate`, `providers`, `fmt`); `plan` and `apply` re-evaluate the backend block regardless.

**Fix.** Hide the backend file before the first init so Terraform falls back to local state:

```bash
mv backend.tf backend.tf.disabled
terraform init
terraform apply
mv backend.tf.disabled backend.tf
terraform init -backend-config="backend-config.tfvars" -migrate-state
```

Terraform only loads files ending in `.tf`, so the rename hides the backend block entirely. After the bucket exists, restore the file and migrate state.

**How to avoid it next time.** Follow the README's Quick Start in order — the `mv` step is in there for exactly this reason.

---

## `EntityAlreadyExists: Provider with url ... already exists`

**When you see it:** `terraform apply` during the first bootstrap, on the `aws_iam_openid_connect_provider.github` resource.

**Why it happens.** The GitHub Actions OIDC provider is **account-scoped** — there can be exactly one per AWS account for `https://token.actions.githubusercontent.com`. If another repo or another bootstrap already created it, this Terraform run fails when it tries to create a duplicate.

**Fix.** Tell the module not to manage the provider:

```hcl
# in terraform.tfvars
create_oidc_provider = false
```

Re-run `terraform plan` and `terraform apply`. The role's trust policy still references the existing provider by ARN, which works regardless of which repo originally created it.

**How to avoid it next time.** Before bootstrapping a new account, check the IAM console under "Identity providers" or run `aws iam list-open-id-connect-providers`. If `token.actions.githubusercontent.com` is already there, set `create_oidc_provider = false` from the start.

---

## `AccessDenied` on `s3:CreateBucket` or `iam:CreateRole` during first apply

**When you see it:** the very first `terraform apply`, before the manager role exists. The IAM principal you're using for bootstrap doesn't have the right permissions yet.

**Why it happens.** The bootstrap creates an IAM role with a permissions boundary, an inline policy, an S3 bucket with versioning + encryption + public-access block, and (optionally) the OIDC provider. Most engineer roles don't grant all of those by default.

**Fix.** Use the prerequisite policy that ships with the repo:

```bash
scripts/attach-bootstrap-prereq.sh role <YourEngineerRoleName>
# or for a user:
scripts/attach-bootstrap-prereq.sh user <YourUserName>
```

The script reads `aws_account_id` and `aws_region` from `terraform.tfvars`, renders the template at `policies/bootstrap-prerequisite-permissions.json`, and attaches it as an inline policy. After bootstrap completes, the script's success output prints the matching `aws iam delete-*-policy` command to remove it — the principal isn't needed afterward because CI takes over.

**How to avoid it next time.** Run the script *before* the first `terraform apply`, not after the first failure.

---

## Imported the OIDC provider into state by mistake (and tagged it)

**When you see it:** you ran `terraform import aws_iam_openid_connect_provider.github ...` to "fix" the `EntityAlreadyExists` error. Now Terraform owns a resource that's actually shared across your whole account, and a future `terraform destroy` would delete it for *every* repo using OIDC in this account.

**Why it's dangerous.** The provider is one resource shared by the whole account. If this state owns it, this state can also delete it. The `bootstrap-demo` tags Terraform applied on import are also misleading — other teams may not realize the provider is shared.

**Fix (in order):**

1. **Remove from state** (does not delete the resource in AWS, just stops Terraform from managing it):
   ```bash
   terraform state rm aws_iam_openid_connect_provider.github
   ```
2. **Set the variable to false** so future plans don't try to recreate it:
   ```hcl
   # terraform.tfvars
   create_oidc_provider = false
   ```
3. **Strip the bootstrap-demo tags from the provider** in the IAM console (or via `aws iam untag-open-id-connect-provider`), so the next team sees it as the shared resource it actually is.
4. Re-run `terraform plan` to confirm there's no drift.

**How to avoid it next time.** Never `terraform import` a resource that's account-wide unless you've confirmed no other repo or team depends on it. For OIDC specifically, prefer `create_oidc_provider = false` over importing.

---

## CI fails: `Not authorized to perform sts:AssumeRoleWithWebIdentity`

**When you see it:** the GitHub Actions workflow runs but `aws-actions/configure-aws-credentials` fails to assume the manager role. The OIDC handshake itself succeeds; the assume-role step is what's denied.

**Why it happens.** The role's trust policy (defined in `policies/github-assume-role-policy.json`) restricts assumption to JWTs whose `sub` claim matches `repo:<github_org>/<github_repo>:*`. If the `TF_VAR_github_org` and `TF_VAR_github_repo` values you bootstrapped with don't exactly match the actual org and repo names, the JWT subject won't match the trust condition and STS denies the assume-role call.

**Fix.**

1. Open the IAM console, find `bootstrap-demo-manager-role`, click the "Trust relationships" tab. Look at the `Condition.StringLike["token.actions.githubusercontent.com:sub"]` value.
2. Compare it to the actual repo path (e.g. `repo:Edengb/bootstrap-demo:*`). Case matters.
3. If they differ, update `terraform.tfvars` with the correct `github_org` and `github_repo`, re-apply locally (or via CI if the role still lets the old subject in), then re-run the failing workflow.

**How to avoid it next time.** Set `TF_VAR_github_org` and `TF_VAR_github_repo` in the workflow `env:` block to the same values used during bootstrap, and don't rename the repo or transfer it between orgs without updating the trust policy.

---

## `NoSuchBucket` on `terraform init -backend-config=... -migrate-state`

**When you see it:** the migration step, after the local bootstrap apply.

**Why it happens.** Either the bucket name in `backend-config.tfvars` doesn't match the one Terraform actually created (typo, wrong account ID, wrong region), or you're running migrate before the local apply created the bucket at all.

**Fix.**

1. Confirm the bucket exists and note its exact name:
   ```bash
   aws s3 ls | grep bootstrap-demo-tfstate
   ```
2. Open `backend-config.tfvars` and confirm the `bucket` value matches exactly. The bucket name is computed in `s3.tf` as `bootstrap-demo-tfstate-<account>-<region>`.
3. Confirm `region` in `backend-config.tfvars` matches the region the bucket was created in (S3 buckets are global names but region-locked for API calls).
4. Re-run the migrate command.

**How to avoid it next time.** Copy `backend-config.tfvars.example` to `backend-config.tfvars` and fill in values from your `terraform.tfvars` — don't hand-type the bucket name.
