# CloudFormation Nested Stack Template : ECR Repository

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository/actions/workflows/release.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository/actions/workflows/release.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-Python%20%7C%20YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ecr-repository/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/7dcb25da448d31b4669f65668fb1fcab/raw/cfn-nested-aws-ecr-repository.json)](https://gist.github.com/subhamay-bhattacharyya/7dcb25da448d31b4669f65668fb1fcab)

## ECR Repository Template

[`cloudformation/template.yaml`](cloudformation/template.yaml) is a nested CloudFormation template that provisions a private Amazon ECR repository with:

- ✅ Immutable or mutable image tags (`ImageTagMutability`)
- ✅ Scan on push (`ScanOnPush`)
- ✅ AES256 or KMS encryption at rest (`EncryptionType`, `KmsKeyArn`)
- ✅ Lifecycle rules to expire untagged images and cap the number of tagged images
- ✅ Optional cross-account pull access (`PullPrincipalArns`)
- ✅ Naming and tagging driven by `ProjectName`, `RepositoryBaseName`, `CiSuffix`, `Environment`, and `Owner`

---

This repository contains a nested CloudFormation template for creating an Amazon ECR private repository with security and lifecycle defaults.

## Overview

The template is designed to be invoked from a parent/root CloudFormation stack. Upload it to an S3 bucket and reference it by URL from the parent stack.

## Template Files

- **`cloudformation/template.yaml`** — Nested template for the ECR repository

### Configuration Files

- **`cloudformation/parameters.json`** — Sample parameter values
- **`cloudformation/stack-config.json`** — Stack name and the template and parameter file paths

## Template Features

- ✅ Private ECR repository with a deterministic name (project, base name, environment, region, optional CI suffix)
- ✅ Immutable image tags (recommended) or mutable tags
- ✅ Scan on every image push
- ✅ AES256 or KMS encryption at rest
- ✅ Lifecycle policy: expire untagged images after N days, keep only the most recent N tagged images
- ✅ Optional cross-account pull policy (`ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability`)
- ✅ Tags: `Name`, `Environment`, `Owner`, `ManagedBy`
- ✅ Input validation via parameter patterns and a rule that requires `KmsKeyArn` when `EncryptionType` is `KMS`

## Parameters

| Parameter | Type | Default | Description |
| --------- | ---- | ------- | ----------- |
| `ProjectName` | String | — | Project name used as the repository name prefix (required, max 20 characters) |
| `RepositoryBaseName` | String | — | Base name of the repository (required, 2–100 characters) |
| `CiSuffix` | String | `""` | Optional suffix appended to the repository name (for example, `my-app-pr42`) |
| `ImageTagMutability` | String | `MUTABLE` | `IMMUTABLE` or `MUTABLE`. `IMMUTABLE` is recommended |
| `ForceDelete` | String | `false` | If `true`, the repository is deleted even when it still contains images |
| `ScanOnPush` | String | `true` | Run a basic vulnerability scan on every image push |
| `EncryptionType` | String | `KMS` | `AES256` or `KMS` |
| `KmsKeyArn` | String | `alias/SB-KMS` | KMS key used when `EncryptionType` is `KMS`. Accepts a key ARN, alias ARN, alias name, or key ID |
| `PullPrincipalArns` | CommaDelimitedList | `""` | Comma-separated IAM role or account ARNs granted pull access. Leave empty to skip the repository policy |
| `UntaggedImageExpiryDays` | Number | `14` | Days after which untagged images expire (1–365) |
| `MaxTaggedImageCount` | Number | `30` | Maximum number of tagged images to retain (1–1000) |
| `Environment` | String | `devl` | Deployment environment (`devl`, `test`, `prod`) |
| `Owner` | String | `platform-team` | Value for the `Owner` tag |

## Outputs

| Output | Description |
| ------ | ----------- |
| `RepositoryName` | Name of the ECR repository |
| `RepositoryArn` | ARN of the ECR repository |
| `RepositoryUri` | URI used for `docker push` and `docker pull` |

## Usage

### 1. Upload the Template to S3

```bash
aws s3 cp cloudformation/template.yaml s3://your-cfn-bucket/templates/ecr-repository.yaml
```

### 2. Reference from a Parent Stack

```yaml
EcrRepositoryNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/templates/ecr-repository.yaml
    Parameters:
      ProjectName: !Ref ProjectName
      RepositoryBaseName: ecr-nested-stack
      CiSuffix: !Ref CiSuffix
      Environment: !Ref Environment
      Owner: platform-team
      EncryptionType: KMS
      KmsKeyArn: alias/my-ecr-key
      ImageTagMutability: IMMUTABLE
    Tags:
      - Key: Environment
        Value: !Ref Environment

Outputs:
  RepositoryUri:
    Value: !GetAtt EcrRepositoryNestedStack.Outputs.RepositoryUri
  RepositoryArn:
    Value: !GetAtt EcrRepositoryNestedStack.Outputs.RepositoryArn
```

### 3. Deploy Directly with AWS CLI

The sample parameter file in `cloudformation/parameters.json` can be passed straight to `create-stack`:

```bash
aws cloudformation create-stack \
  --stack-name cfn-nested-aws-ecr-repository-stack \
  --template-body file://cloudformation/template.yaml \
  --parameters file://cloudformation/parameters.json

aws cloudformation wait stack-create-complete \
  --stack-name cfn-nested-aws-ecr-repository-stack
```

Read the repository URI from the stack outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name cfn-nested-aws-ecr-repository-stack \
  --query 'Stacks[0].Outputs[?OutputKey==`RepositoryUri`].OutputValue' \
  --output text
```

## Repository Naming Convention

The repository name is built from the following pattern:

**Without CI Suffix:**

```bash
{ProjectName}-{RepositoryBaseName}-{Environment}-{Region}
```

Example: `cfn-nested-ecr-nested-stack-devl-us-east-1`

**With CI Suffix:**

```bash
{ProjectName}-{RepositoryBaseName}-{Environment}-{Region}-{CiSuffix}
```

Example: `myapp-ecr-devl-us-east-1-pr42`

## Best Practices Implemented

- ✅ Immutable image tags available and recommended
- ✅ Scan on push enabled by default
- ✅ Encryption at rest with AES256 or a customer-managed KMS key
- ✅ Lifecycle rules to limit storage growth
- ✅ Cross-account pull access is opt-in
- ✅ Deletion policy set to `Delete`, with `ForceDelete` available for repositories that still contain images

## License

MIT
