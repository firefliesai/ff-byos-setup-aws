# AGENTS.md

This Terraform root module sets up Fireflies Bring Your Own Storage (BYOS) in a customer AWS account.

## Local checks

Install the Terraform CLI and run these from the repository root. Initialization downloads the pinned AWS provider (`hashicorp/aws` 5.31.0). These commands do not need AWS credentials:

```sh
terraform init -backend=false
terraform validate
terraform fmt -check
```

`fmt -check` lists files with formatting differences without changing them. The baseline already reports `main.tf`, `permissions.tf`, and `terraform.tfvars`. There is no separate build, linter, or test suite in this repo. The [main branch rules](https://github.com/firefliesai/ff-byos-setup-aws/rules) require the organization OSV vulnerability scan, not Terraform validation.

## Customer AWS setup

Follow [README.md](README.md) for deployment. Set `bucket_name`, `access_key`, and `secret_key` in your local `terraform.tfvars`. The AWS provider reads the two key variables explicitly. Run the documented `terraform init`, review `terraform plan`, then run `terraform apply` only for an authorized deployment. Initialization needs network access but no AWS keys. Plan and apply need customer AWS credentials.

To reuse a bucket in the customer AWS account, set `bucket_name` to its name. The bucket must be in `us-east-2`, the provider region in [main.tf](main.tf), unless you confirm a region change with Fireflies first. After initialization and before plan or apply, run these imports with customer AWS credentials. Replace `BUCKET_NAME` with the bucket's name:

1. Import the bucket with `terraform import aws_s3_bucket.fireflies-ai-aws-byos-bucket BUCKET_NAME`.
2. If the bucket already has CORS rules, import them with `terraform import aws_s3_bucket_cors_configuration.fireflies-ai-aws-byos-bucket BUCKET_NAME`.

Review the plan before applying. Apply makes the bucket's CORS rules match [bucket.tf](bucket.tf).

Keep AWS keys with the customer. Do not commit populated variable files or Terraform state. Store the state securely after apply.

## Starting points

- [main.tf](main.tf) pins the AWS provider and sets its region to `us-east-2`.
- [bucket.tf](bucket.tf) defines the S3 bucket and its CORS rules. Consult Fireflies before changing the bucket settings.
- [permissions.tf](permissions.tf) defines the IAM policies, the role Fireflies assumes, and the outputs `role_arn`, `bucket_name`, and `bucket_region`. Check the policies directly for resource scope. The object policy uses the named bucket, but the bucket policy has `Resource = ["*"]`.
- [variables.tf](variables.tf) declares the three inputs in [terraform.tfvars](terraform.tfvars).

The Fireflies [GitHub rulesets](https://github.com/firefliesai/ff-byos-setup-aws/rules) block force pushes and branch deletion.
