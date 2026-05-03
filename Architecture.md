# Architecture

This page explains *why* the bootstrap is shaped the way it is. For *what* to run, see the [README](https://github.com/Edengb/bootstrap-demo/blob/main/README.md).

## The chicken-and-egg problem

Terraform stores state in a backend. For team use, that backend lives in S3. But the S3 bucket is itself infrastructure — and you'd like to manage it with Terraform too. So you need state to manage the bucket, but you need the bucket to store state. CI can't help yet either: CI authenticates to AWS via an OIDC provider and an IAM role, both of which also need to be created somewhere.

The bootstrap breaks the cycle with **one local apply** that creates the bucket, the OIDC provider, and the role, then immediately migrates state into the new bucket. After that, CI takes over and the project manages itself.

## Component diagram

```mermaid
flowchart LR
    GHA["GitHub Actions workflow<br/>(.github/workflows/terraform-ci.yml)"]
    OIDC["OIDC Provider<br/>token.actions.githubusercontent.com<br/><i>account-scoped</i>"]
    Role["bootstrap-demo-manager-role"]
    Grant["Inline policy<br/>bootstrap-manager-permissions<br/><b>the GRANT</b>"]
    Boundary["Permissions boundary<br/>bootstrap-manager-boundary<br/><b>the CEILING</b>"]
    S3[("S3 state bucket<br/>bootstrap-demo-tfstate-&lt;acct&gt;-&lt;region&gt;<br/>+ native lockfile")]

    GHA -->|"id-token: write<br/>requests JWT"| OIDC
    OIDC -->|"AssumeRoleWithWebIdentity<br/>sub: repo:Edengb/bootstrap-demo:*"| Role
    Role -.->|attached to| Grant
    Role -.->|capped by| Boundary
    Role -->|reads/writes state| S3
```

The role's effective permissions on any action are `Grant ∩ Boundary` — both must allow it. The trust policy further restricts who can assume the role: only OIDC tokens whose `sub` claim matches `repo:<org>/<repo>:*` are accepted, so even with the OIDC provider in place, only this repo's workflows get in.

## Two-policy IAM model

AWS lets you constrain an IAM role with two independent documents:

- **Inline permissions policy** — the *grant*. What the role is allowed to do day-to-day. Lives in `policies/bootstrap-manager-permissions.json`. Edit this when you want to **expand** what the role can do.
- **Permissions boundary** — the *ceiling*. The maximum the role could ever do, including hard `Deny` rules that override any future grant. Lives in `policies/bootstrap-manager-boundary.json`. Edit this when you want to **change the limits** themselves.

An action succeeds only if the grant **and** the boundary both allow it. This matters because:

| Grant says | Boundary says | Result |
|------------|---------------|--------|
| Allow      | Allow         | ✅ allowed |
| Allow      | (silent)      | ❌ denied (boundary is an explicit ceiling — anything not in its allow list is denied) |
| Allow      | Deny          | ❌ denied |
| (silent)   | Allow         | ❌ denied (no grant) |

**Worked example.** Suppose someone edits *only* the inline policy to add `iam:CreateUser`. The apply still fails with `AccessDenied`, because:

1. The boundary's allow list doesn't include `iam:CreateUser` — so the action is outside the ceiling, and
2. The boundary's `DenyCreateRoleWithoutBoundary` rule denies `iam:CreateUser` unconditionally unless the new principal is being created *with the same boundary attached*.

This is intentional: the boundary prevents the manager role from escalating its own privileges by spawning unconstrained principals.

## What the boundary specifically protects

The boundary doesn't just allow-list actions — it also has explicit `Deny` rules that protect bootstrap infrastructure from the role itself:

- **`DenyMutatingTheStateBucket`** — the role can read/write state objects but **cannot delete the bucket** or alter its versioning, encryption, or public-access configuration. So a runaway `terraform destroy` cannot wipe out state history.
- **`DenyMutatingTheOIDCProvider`** — the role cannot delete the OIDC provider or change its thumbprints/client IDs. Important because the provider is account-scoped: deleting it would break every repo in the account that uses it.
- **`DenyMutatingBoundaryPolicyItself`** — the role cannot create new versions of `bootstrap-manager-boundary` or change the default version. The role cannot loosen its own ceiling.
- **`DenyRemovingBoundaryFromExistingPrincipals`** — the role cannot strip the boundary off itself or any other bounded principal.
- **`AllowPassRoleOnlyForInfraseedRoles`** — `iam:PassRole` is restricted to roles named `bootstrap-*`. The role cannot pass arbitrary roles to AWS services.

These together make the role broadly capable but structurally unable to break out of the bootstrap's safety perimeter.

## State migration flow

The first apply runs against **local state** because the S3 backend doesn't exist yet. Once it does, you migrate state into it.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer laptop
    participant TF as Terraform
    participant AWS as AWS
    participant S3 as S3 bucket

    Note over Dev: backend.tf renamed to backend.tf.disabled
    Dev->>TF: terraform init
    TF-->>Dev: initialized with LOCAL state
    Dev->>TF: terraform apply
    TF->>AWS: create bucket, OIDC provider, role
    AWS-->>TF: ok
    TF-->>Dev: state stored in ./terraform.tfstate
    Note over Dev: rename backend.tf.disabled back to backend.tf
    Dev->>TF: terraform init -backend-config=... -migrate-state
    TF->>S3: copy local state into bucket
    TF-->>Dev: prompt "yes" to confirm
    Dev->>TF: yes
    TF->>S3: state + .tflock now live in S3
    TF-->>Dev: local state file no longer authoritative
```

Two details worth knowing:

- **`terraform init -backend=false` is not a substitute for hiding the file.** That flag only suppresses backend init for read-only commands like `validate` and `providers`. `plan` and `apply` still re-evaluate the backend block and error with `Backend initialization required`. Renaming the `.tf` file is the cleanest workaround — Terraform only loads files ending in `.tf`.
- **Native S3 locking requires Terraform 1.10+.** With `use_lockfile = true` in `backend-config.tfvars`, lock state is stored as a `.tflock` object next to the state file in the same bucket.

## Post-bootstrap lifecycle

Once state lives in S3, push to `main` and CI takes over. The workflow defined in `.github/workflows/terraform-ci.yml` has two trigger modes:

| Event | What runs |
|-------|-----------|
| Pull request to `main` | `terraform init` + `terraform plan` (review-only, no changes applied) |
| Push to `main` | `terraform init` + `terraform plan` + `terraform apply` |

No AWS credentials are stored in GitHub Secrets. Each workflow run mints a short-lived OIDC JWT, exchanges it for short-lived AWS credentials by assuming `bootstrap-demo-manager-role`, and uses those for the duration of the run. The role's trust policy restricts assumption to `repo:<org>/<repo>:*`, so only workflows in this exact repo can assume it.

From this point on, the bootstrap manages itself: any future change to `s3.tf`, `bootstrap-manager.tf`, the policies, or the workflow goes through PR → review → merge → automated apply.
