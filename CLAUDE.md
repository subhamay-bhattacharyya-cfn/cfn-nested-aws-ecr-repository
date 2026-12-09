# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** that provides a reusable nested stack template for deploying a private Amazon ECR repository with security and lifecycle defaults. The template is designed to be referenced by a parent CloudFormation stack.

**Key characteristics:**

- Nested CloudFormation template (referenced via `TemplateURL`)
- Parameterized repository naming with project, base name, environment, region, and optional CI suffix
- ECR defaults: scan on push, encryption at rest (AES256 or KMS), lifecycle rules, optional cross-account pull policy
- CI validation and stack deployment via a reusable workflow
- AWS OIDC authentication for CI/CD deployments

## Project Structure

```text
cloudformation/
├── template.yaml                  # Nested template: ECR repository
├── parameters.json                # Sample parameter values
└── stack-config.json              # Stack name, template file, and parameter file used by CI

.github/workflows/
├── ci.yaml                        # Loads stack config, runs reusable CI build, changelog, and release jobs
├── create-branch.yaml             # Auto-create feature branches from issues
├── claude.yaml                    # Claude Code workflow
├── claude-code-review.yaml        # Claude Code review workflow
├── notify.yaml                    # Slack notification workflow
└── setup-environments.yaml        # Sets up AWS environments (manual)

.env/
└── environments.yaml              # GitHub environments and AWS regions

.devcontainer/
└── devcontainer.json              # Dev container setup (Node.js 20)

.github/                           # CODEOWNERS, dependabot, issue and PR templates
CHANGELOG.md                       # Generated changelog
README.md                          # Template documentation and usage examples
```

## Development Commands

### Validate the template

```bash
aws cloudformation validate-template --template-body file://cloudformation/template.yaml
```

### Deploy the stack manually

```bash
aws cloudformation create-stack \
  --stack-name cfn-nested-aws-ecr-repository-stack \
  --template-body file://cloudformation/template.yaml \
  --parameters file://cloudformation/parameters.json \
  --region us-east-1
```

### Commit with conventional commit format

Use `feat:`, `fix:`, or other conventional types. See [Conventional Commits & Release Flow](#conventional-commits--release-flow).

## Key Architecture Concepts

### Nested Stack Pattern

This repo provides a **nested stack template**, referenced from a parent/root CloudFormation stack via `TemplateURL`. The template is self-contained and exposes its values through `Outputs`.

- **Parent stack** calls: `AWS::CloudFormation::Stack` with `TemplateURL` pointing to S3
- **Nested template** returns values through its `Outputs` section
- Parent retrieves outputs via `!GetAtt NestedStack.Outputs.OutputKey`

### Repository Naming Convention

The repository name is built from parameters:

```bash
{ProjectName}-{RepositoryBaseName}-{Environment}-{Region}[-{CiSuffix}]
```

Example: `cfn-nested-ecr-nested-stack-devl-us-east-1`

The `Name` tag uses a different pattern that includes the account ID: `{ProjectName}-{RepositoryBaseName}-{AccountId}-{Environment}-{Region}[-{CiSuffix}]`.

This ensures:

- Environment isolation
- Consistent naming for infrastructure automation

## Key Files to Understand

### `cloudformation/template.yaml`

**Purpose:** Creates a private ECR repository with security and lifecycle defaults.

**Key inputs:**

- `ProjectName` (required, max 20 chars): Project prefix
- `RepositoryBaseName` (required): Base name component
- `CiSuffix` (optional): Suffix for CI/CD unique deployments
- `Environment`: `devl`, `test`, or `prod`
- `ImageTagMutability`: `IMMUTABLE` or `MUTABLE` (default `MUTABLE`)
- `ScanOnPush`: `true` or `false` (default `true`)
- `EncryptionType`: `AES256` or `KMS` (default `KMS`)
- `KmsKeyArn`: KMS key used when `EncryptionType` is `KMS` (default `alias/SB-KMS`)
- `PullPrincipalArns`: Optional comma-delimited role or account ARNs granted pull access
- `UntaggedImageExpiryDays` (default `14`) and `MaxTaggedImageCount` (default `30`): Lifecycle settings
- `ForceDelete`: If `true`, the repository is deleted even when it still contains images
- `Owner`: Value for the `Owner` tag

**Key outputs:**

- `RepositoryName`: Repository name
- `RepositoryArn`: Repository ARN
- `RepositoryUri`: URI for `docker push` and `docker pull`

**Features:**

- Immutable or mutable image tags
- Scan on push
- AES256 or KMS encryption at rest; a rule requires `KmsKeyArn` when `EncryptionType` is `KMS`
- Lifecycle policy: expire untagged images and keep only the most recent tagged images
- Optional repository policy for cross-account pull (`ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability`)
- Tags: `Name`, `Environment`, `Owner`, `ManagedBy`

> Note: the template's `Outputs` section does not currently use `Export`. Parents should read values with `!GetAtt`.

### `cloudformation/stack-config.json`

**Purpose:** Tells CI which stack name, template, and parameter file to use.

```json
{
  "stackName": "cfn-nested-aws-ecr-repository-stack",
  "templateFile": "cloudformation/template.yaml",
  "parameterFile": "cloudformation/parameters.json"
}
```

### `cloudformation/parameters.json`

**Purpose:** Sample parameter values for CI and manual deployments. Update it when a parameter is added or renamed in `template.yaml`.

### `.github/workflows/ci.yaml`

**Triggered on:**

- Manual `workflow_dispatch`
- Pushes to `main`, `feature/**`, and `bug/**` branches
- Pull requests targeting `main`

**Path filter:** Only runs when `cloudformation/**` or `.github/workflows/ci.yaml` changes.

**Phases:**

1. **Load configuration:** Reads `cloudformation/stack-config.json` and passes the stack name, template, and parameter file to the reusable workflow
2. **CI build:** Calls `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` in the `ci` environment
3. **Changelog (main only):** Generates `CHANGELOG.md` with git-cliff and commits it with `[skip ci]`
4. **Release (main only):** Creates a GitHub release with `subhamay-bhattacharyya-gha/create-release-action`

### `.env/environments.yaml`

**Purpose:** Lists the GitHub environments (`ci`, `devl`) and the AWS regions (`us-east-1`) used by `setup-environments.yaml`.

## Testing & Validation

Validate the template before opening a PR:

```bash
aws cloudformation validate-template --template-body file://cloudformation/template.yaml
```

Then deploy with `create-stack` using `cloudformation/parameters.json`, or let CI run the same steps on a PR.

## AWS Credentials & Environment Variables

CI authenticates to AWS with OIDC through the reusable workflow. The GitHub `ci` environment must be set up with the AWS configuration, and the OIDC provider must trust the role the workflow assumes. `setup-environments.yaml` (manual) prepares the environments.

## Conventional Commits & Release Flow

Commit messages use conventional commit types so that release and changelog tooling can read them:

- `feat: add support for X` → MINOR release
- `fix: correct behavior of Y` → PATCH release
- `BREAKING CHANGE:` in the body → MAJOR release
- `chore:`, `docs:` → no release

Releases happen only from commits merged to `main`. Feature branches use the same format, but no release is created from them.

## When Modifying the Template

1. **Edit** `cloudformation/template.yaml`
2. **Update** `cloudformation/parameters.json` if parameters were added, renamed, or removed
3. **Update** `cloudformation/stack-config.json` if the stack name or file paths change
4. **Validate** with `aws cloudformation validate-template`
5. **Update** `README.md` so parameters and outputs match the template
6. **Open a PR** with a conventional commit message (e.g., `feat: add encryption key parameter`)
7. **CI validates and deploys** the stack automatically
8. **Merge to main** → changelog and release jobs run

## Dev Container

Pre-configured with:

- Node.js 20
- GitHub Copilot extension

Use via VS Code: `code --remote-container-url <repo-url>`

## Current Branch

Main branch is the release branch. Feature work branches from here and merges back via PR. Branch naming follows: `{type}/CFN-{issue-number}-{slug}` (e.g., `feature/CFN-42-add-encryption`).
