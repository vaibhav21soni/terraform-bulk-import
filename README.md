# Terraform Bulk Import

Demonstrates importing multiple existing AWS resources into Terraform state with auto-generated configuration files using `terraform plan -generate-config-out`.

## Quick Start

```bash
# 1. Clone and initialize
git clone <repo-url>
cd terraform-bulk-import
terraform init

# 2. Configure AWS credentials
aws configure

# 3. Generate configuration from existing resources
terraform plan -generate-config-out=generated.tf

# 4. Apply import
terraform apply
```

## Project Structure

```
├── provider.tf    # AWS provider setup
├── variable.tf    # Region configuration
├── import.tf      # Import blocks for S3 buckets
├── s3.tf         # Placeholder for resources
├── generated.tf  # Auto-generated (created by terraform)
└── WORKFLOW.md   # Detailed step-by-step guide
```

## How It Works

1. **Import blocks** in `import.tf` define which existing AWS resources to import
2. **Empty resource blocks** or no blocks allow auto-generation
3. **terraform plan -generate-config-out** creates complete resource configurations
4. **terraform apply** imports resources into state

## Example Resources

This demo imports 3 existing S3 buckets:
- `terraform-import-bucket-01`
- `terraform-import-bucket-02`  
- `terraform-import-bucket-03`

## Key Features

- ✅ Secure credential handling (no hardcoded keys)
- ✅ Auto-generated resource configurations
- ✅ Complete documentation and workflow
- ✅ Ready-to-use example

## Important Notes

- Requires Terraform >= 1.5.0
- `-generate-config-out` only works when no resource blocks exist
- Always review generated configuration before committing
- See `WORKFLOW.md` for detailed instructions

## Security

AWS credentials are sourced from:
- AWS CLI configuration (`aws configure`)
- Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
- IAM roles (recommended for production)
