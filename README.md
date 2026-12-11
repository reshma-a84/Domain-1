# Domain-1: Terraform Workflow and Policy-as-Code Scanning

My practice for **Domain 1 of the HashiCorp Terraform Professional** certification, following
the labs of a Udemy Terraform Professional course: the core `init → plan → apply` workflow, saved
plans as reviewable artefacts, and catching insecure configuration **before** it reaches the cloud
with [Checkov](https://www.checkov.io/). The scan results and remediation notes below are my own.

The rest of my practice for this course is in [Terra-Prof](https://github.com/reshma-a84/Terra-Prof).

---

## What's here

| Path | Purpose |
|---|---|
| [`plan/infra.tf`](plan/infra.tf) | Minimal configuration (`local_file`) to exercise the workflow without cloud cost |
| [`plan/infra.plan`](plan/infra.plan) | Binary saved plan from `terraform plan -out` |
| [`plan/infra.txt`](plan/infra.txt) | Human-readable plan rendered with `terraform show`, the artefact a reviewer reads |
| [`checkov/ec2.tf`](checkov/ec2.tf) | A deliberately insecure EC2 configuration used as a Checkov target |

---

## Workflow

```mermaid
flowchart LR
    W[Write HCL] --> S["Static analysis<br/>checkov -d ."]
    S -- "fails" --> W
    S -- "passes" --> I[terraform init]
    I --> P["terraform plan -out=infra.plan"]
    P --> R["terraform show infra.plan<br/>→ infra.txt for review"]
    R --> A["terraform apply infra.plan"]
```

Saving the plan means `apply` executes **exactly** what was reviewed. If anything changed in
between, Terraform rejects the stale plan instead of silently applying something different.
This is the same gate used in CI/CD pipelines with a manual approval step.

```bash
cd plan
terraform init
terraform plan -out=infra.plan
terraform show -no-color infra.plan > infra.txt   # attach to the change request
terraform apply infra.plan
```

---

## Shift-left security with Checkov

[`checkov/ec2.tf`](checkov/ec2.tf) is intentionally written the way insecure code often looks:
static credentials in the provider block and a bare EC2 instance with every default left in place.
The credentials are AWS's own documented placeholder values (`AKIAIOSFODNN7EXAMPLE`), not real keys.

![Checkov scan of checkov/ec2.tf: 2 passed, 6 failed](docs/checkov-scan.png)

_Real output of Checkov 3.4.14 run against this repository._

| Check | Finding | Fix |
|---|---|---|
| `CKV_AWS_41` | Access key and secret key hard-coded in the provider | Remove them; use an AWS CLI profile, SSO, or OIDC in CI |
| `CKV_AWS_79` | IMDSv1 allowed | `metadata_options { http_tokens = "required" }` |
| `CKV_AWS_8` | Root EBS volume not encrypted | `root_block_device { encrypted = true }` |
| `CKV2_AWS_41` | No IAM role attached | Attach an instance profile with a least-privilege role |
| `CKV_AWS_126` | Detailed monitoring off | `monitoring = true` |
| `CKV_AWS_135` | Not EBS-optimised | `ebs_optimized = true` on supported instance types |

A remediated version of the instance looks like this:

```hcl
provider "aws" {
  region = "us-east-1" # credentials come from the environment, never from code
}

resource "aws_instance" "myec2" {
  ami                  = data.aws_ami.al2023.id
  instance_type        = "t3.micro"
  iam_instance_profile = aws_iam_instance_profile.app.name
  monitoring           = true
  ebs_optimized        = true

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  root_block_device {
    encrypted = true
  }
}
```

### Running the scan

```bash
pip install checkov
checkov -d checkov --framework terraform --compact
```

In a pipeline, the same command runs before `terraform plan`, and a non-zero exit code blocks the
merge. Accepted risks are suppressed inline with `#checkov:skip=<ID>:<reason>`, so every exception
is documented next to the code it applies to.

---

## Tech

Terraform · Checkov · AWS provider · `local` provider

## Author

**Reshma A.** Senior Cloud Security Engineer: AWS, Terraform, network security and DevSecOps.
More work: [github.com/reshma-a84](https://github.com/reshma-a84)
