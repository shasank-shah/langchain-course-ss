# AWS EC2, PostgreSQL RDS, and Secrets Manager Terraform Deployment

## Overview

This Terraform project deploys the following AWS resources:

* Amazon EC2 instance
* Amazon RDS for PostgreSQL
* AWS Secrets Manager secret for PostgreSQL credentials
* IAM role and instance profile for EC2
* RDS DB subnet group

The deployment reuses existing AWS networking resources instead of creating new networking components.

The following resources must already exist:

* VPC
* Private subnets
* Route tables
* Network ACLs
* NAT Gateway or VPC endpoints, where required
* EC2 security group
* RDS security group

Terraform creates only the application, database, secret, and IAM-related resources.

---

## Architecture

```text
                         Existing VPC
                              |
             -----------------------------------
             |                                 |
     Existing EC2 subnet               Existing RDS subnets
             |                                 |
        EC2 instance                    PostgreSQL RDS
             |                                 |
             |---------- TCP 5432 ------------>|
             |
             |
      AWS Secrets Manager
             |
             |
       PostgreSQL credentials
```

The EC2 instance retrieves the PostgreSQL credentials from AWS Secrets Manager using its IAM role.

---

## Resources Created

The Terraform configuration creates the following resources:

| Resource                            | Description                                     |
| ----------------------------------- | ----------------------------------------------- |
| `aws_instance`                      | Private EC2 instance for the application        |
| `aws_db_instance`                   | PostgreSQL RDS database                         |
| `aws_db_subnet_group`               | RDS subnet group using existing private subnets |
| `random_password`                   | Generates the PostgreSQL master password        |
| `aws_secretsmanager_secret`         | Creates the PostgreSQL credentials secret       |
| `aws_secretsmanager_secret_version` | Stores the secret JSON value                    |
| `aws_iam_role`                      | IAM role assumed by EC2                         |
| `aws_iam_instance_profile`          | Attaches the IAM role to EC2                    |
| `aws_iam_policy`                    | Allows EC2 to read the PostgreSQL secret        |
| `aws_iam_role_policy_attachment`    | Attaches SSM and secret-access policies         |

---

## Resources Not Created

This project does not create:

* VPC
* Subnets
* Security groups
* Internet Gateway
* NAT Gateway
* Route tables
* Network ACLs
* VPC endpoints
* KMS keys

The IDs of the existing networking resources must be supplied through `terraform.tfvars`.

---

## Project Structure

```text
terraform-aws-platform/
├── versions.tf
├── provider.tf
├── variables.tf
├── data.tf
├── locals.tf
├── secrets.tf
├── iam.tf
├── ec2.tf
├── rds.tf
├── outputs.tf
├── terraform.tfvars
├── .gitignore
└── README.md
```

### File descriptions

| File               | Purpose                                                     |
| ------------------ | ----------------------------------------------------------- |
| `versions.tf`      | Defines Terraform and provider version requirements         |
| `provider.tf`      | Configures the AWS provider and default tags                |
| `variables.tf`     | Declares input variables                                    |
| `data.tf`          | Reads existing VPC, subnet, security group, and AMI details |
| `locals.tf`        | Defines common naming and calculated values                 |
| `secrets.tf`       | Generates the PostgreSQL password and creates the secret    |
| `iam.tf`           | Creates the EC2 IAM role, policies, and instance profile    |
| `ec2.tf`           | Creates the EC2 instance                                    |
| `rds.tf`           | Creates the PostgreSQL RDS instance                         |
| `outputs.tf`       | Exposes selected deployment information                     |
| `terraform.tfvars` | Contains environment-specific input values                  |

---

## Prerequisites

Before deploying, ensure that the following tools and permissions are available.

### Required tools

* Terraform
* AWS CLI
* Git
* Access to an AWS account

Verify the installations:

```bash
terraform version
aws --version
git --version
```

### AWS authentication

Configure AWS CLI credentials:

```bash
aws configure
```

Alternatively, use one of the following:

* AWS IAM Identity Center
* Environment variables
* EC2 instance profile
* AWS named profile
* Temporary STS credentials

Verify access:

```bash
aws sts get-caller-identity
```

---

## Required AWS Permissions

The identity running Terraform requires permission to manage:

* EC2 instances
* RDS instances
* RDS subnet groups
* IAM roles
* IAM policies
* IAM instance profiles
* Secrets Manager secrets
* KMS permissions when customer-managed keys are used
* Systems Manager parameter reads
* Resource tags

The exact IAM policy should be restricted according to the organization’s security standards.

---

## Existing Network Requirements

### VPC

The supplied VPC must already exist.

Example:

```hcl
vpc_id = "vpc-0123456789abcdef0"
```

### EC2 subnet

The EC2 instance should normally be deployed in a private subnet.

Example:

```hcl
ec2_subnet_id = "subnet-0123456789abcdef0"
```

The subnet should have access to the AWS services required by the EC2 instance.

This can be provided through:

* A NAT Gateway, or
* Interface VPC endpoints

### RDS subnets

RDS requires a DB subnet group containing subnets in at least two Availability Zones.

Example:

```hcl
rds_subnet_ids = [
  "subnet-0123456789abcdef0",
  "subnet-0fedcba9876543210"
]
```

The RDS subnets should be private and should not provide direct internet access to the database.

---

## Security Group Requirements

The project reuses existing EC2 and RDS security groups.

### EC2 security group

The EC2 security group should allow the required outbound connectivity.

Typical outbound requirements include:

* TCP 5432 to the RDS security group
* HTTPS 443 to AWS APIs through NAT Gateway or VPC endpoints

Example input:

```hcl
ec2_security_group_ids = [
  "sg-0123456789abcdef0"
]
```

### RDS security group

The RDS security group should allow inbound PostgreSQL traffic from the EC2 security group.

Recommended inbound rule:

```text
Type: PostgreSQL
Protocol: TCP
Port: 5432
Source: EC2 security group ID
```

Example input:

```hcl
rds_security_group_ids = [
  "sg-0fedcba9876543210"
]
```

Avoid allowing PostgreSQL access from:

```text
0.0.0.0/0
```

The RDS instance is configured with:

```hcl
publicly_accessible = false
```

---

## VPC Endpoint Requirements

When the EC2 subnet does not have NAT Gateway access, create the required VPC endpoints outside this Terraform project.

Recommended interface endpoints include:

```text
com.amazonaws.<region>.ssm
com.amazonaws.<region>.ssmmessages
com.amazonaws.<region>.ec2messages
com.amazonaws.<region>.secretsmanager
```

A KMS VPC endpoint may also be required when using customer-managed KMS keys.

For Mumbai:

```text
com.amazonaws.ap-south-1.ssm
com.amazonaws.ap-south-1.ssmmessages
com.amazonaws.ap-south-1.ec2messages
com.amazonaws.ap-south-1.secretsmanager
com.amazonaws.ap-south-1.kms
```

The security group attached to the interface endpoints must allow HTTPS port `443` from the EC2 security group or the appropriate VPC CIDR.

---

## AWS Secrets Manager Design

The PostgreSQL password is generated using Terraform:

```hcl
resource "random_password" "postgres_master" {
  length  = 32
  upper   = true
  lower   = true
  numeric = true
  special = true
}
```

Terraform creates a Secrets Manager secret containing the database connection details.

Example secret structure:

```json
{
  "engine": "postgres",
  "host": "orders-dev-postgres.xxxxxx.ap-south-1.rds.amazonaws.com",
  "port": 5432,
  "dbname": "ordersdb",
  "username": "dbadmin",
  "password": "generated-password",
  "dbInstanceIdentifier": "orders-dev-postgres"
}
```

The secret name follows this pattern:

```text
<application-name>-<environment>/postgres/master
```

Example:

```text
orders-dev/postgres/master
```

The EC2 IAM role is allowed to perform:

```text
secretsmanager:GetSecretValue
secretsmanager:DescribeSecret
```

The access is limited to the PostgreSQL secret created by this project.

---

## Important Terraform State Security

The generated PostgreSQL password is stored in Terraform state because it is used by:

* `random_password`
* `aws_db_instance`
* `aws_secretsmanager_secret_version`

The Terraform state file must therefore be treated as sensitive.

Do not:

* Commit `terraform.tfstate` to Git
* Share the state file through email
* Store the state file in an unencrypted location
* Give broad access to the Terraform backend

For production environments, use an encrypted remote backend.

Example:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "orders/dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

The S3 bucket should have:

* Server-side encryption
* Versioning
* Restricted IAM access
* Public access blocked
* Access logging where required
* A customer-managed KMS key where required

---

## Configuration

Create or update `terraform.tfvars`.

Example:

```hcl
aws_region       = "ap-south-1"
application_name = "orders"
environment      = "dev"

vpc_id = "vpc-0123456789abcdef0"

ec2_subnet_id = "subnet-0123456789abcdef0"

rds_subnet_ids = [
  "subnet-0123456789abcdef0",
  "subnet-0fedcba9876543210"
]

ec2_security_group_ids = [
  "sg-0123456789abcdef0"
]

rds_security_group_ids = [
  "sg-0fedcba9876543210"
]

ec2_instance_type    = "t3.micro"
ec2_root_volume_size = 20

db_identifier            = "orders-dev-postgres"
db_name                  = "ordersdb"
db_username              = "dbadmin"
db_instance_class        = "db.t4g.micro"
db_allocated_storage     = 20
db_max_allocated_storage = 100

db_multi_az                = false
db_backup_retention_period = 7
db_deletion_protection     = true
db_skip_final_snapshot     = false

secret_recovery_window_in_days = 7

additional_tags = {
  Owner      = "data-platform"
  CostCenter = "12345"
}
```

---

## Input Variables

### General variables

| Variable           | Description                  | Default      |
| ------------------ | ---------------------------- | ------------ |
| `aws_region`       | AWS deployment region        | `ap-south-1` |
| `application_name` | Application name             | `sample-app` |
| `environment`      | Environment name             | `dev`        |
| `additional_tags`  | Additional AWS resource tags | `{}`         |

### Network variables

| Variable                 | Description                         | Required |
| ------------------------ | ----------------------------------- | -------- |
| `vpc_id`                 | Existing VPC ID                     | Yes      |
| `ec2_subnet_id`          | Existing EC2 subnet ID              | Yes      |
| `rds_subnet_ids`         | Existing private subnet IDs for RDS | Yes      |
| `ec2_security_group_ids` | Existing EC2 security-group IDs     | Yes      |
| `rds_security_group_ids` | Existing RDS security-group IDs     | Yes      |

### EC2 variables

| Variable               | Description             | Default    |
| ---------------------- | ----------------------- | ---------- |
| `ec2_instance_type`    | EC2 instance type       | `t3.micro` |
| `ec2_ami_id`           | Custom AMI ID           | `null`     |
| `ec2_root_volume_size` | Root volume size in GiB | `20`       |

When `ec2_ami_id` is `null`, the latest Amazon Linux 2023 AMI is obtained through the AWS Systems Manager public parameter.

### RDS variables

| Variable                     | Description                 | Default                                    |
| ---------------------------- | --------------------------- | ------------------------------------------ |
| `db_identifier`              | RDS instance identifier     | Generated from application and environment |
| `db_name`                    | Initial PostgreSQL database | `appdb`                                    |
| `db_username`                | PostgreSQL master username  | `dbadmin`                                  |
| `db_instance_class`          | RDS instance class          | `db.t4g.micro`                             |
| `db_engine_version`          | PostgreSQL version          | AWS default when `null`                    |
| `db_allocated_storage`       | Initial storage in GiB      | `20`                                       |
| `db_max_allocated_storage`   | Maximum autoscaling storage | `100`                                      |
| `db_multi_az`                | Enable Multi-AZ             | `false`                                    |
| `db_backup_retention_period` | Backup retention in days    | `7`                                        |
| `db_deletion_protection`     | Enable deletion protection  | `true`                                     |
| `db_skip_final_snapshot`     | Skip final snapshot         | `false`                                    |
| `rds_kms_key_id`             | Optional RDS KMS key ARN    | `null`                                     |

### Secrets Manager variables

| Variable                         | Description                         | Default |
| -------------------------------- | ----------------------------------- | ------- |
| `secret_kms_key_id`              | Optional KMS key ARN for the secret | `null`  |
| `secret_recovery_window_in_days` | Secret deletion recovery window     | `7`     |

---

## Deployment Steps

### 1. Clone or copy the project

```bash
git clone <repository-url>
cd terraform-aws-platform
```

### 2. Update the input values

Edit:

```text
terraform.tfvars
```

Replace all example resource IDs with values from the target AWS account.

### 3. Initialize Terraform

```bash
terraform init
```

### 4. Format the Terraform files

```bash
terraform fmt -recursive
```

### 5. Validate the configuration

```bash
terraform validate
```

### 6. Review the execution plan

```bash
terraform plan
```

For a saved plan:

```bash
terraform plan -out=tfplan
```

### 7. Apply the deployment

```bash
terraform apply tfplan
```

Or:

```bash
terraform apply
```

Enter:

```text
yes
```

when prompted.

---

## Terraform Outputs

After deployment, Terraform returns values similar to:

```text
ec2_instance_id
ec2_private_ip
rds_endpoint
rds_port
rds_database_name
postgres_secret_name
postgres_secret_arn
ssm_connect_command
```

Display all outputs:

```bash
terraform output
```

Display an individual output:

```bash
terraform output ec2_instance_id
```

Get the SSM connection command:

```bash
terraform output -raw ssm_connect_command
```

---

## Connect to EC2 Using Session Manager

The EC2 instance does not require a public IP address or an SSH key.

Run:

```bash
terraform output -raw ssm_connect_command
```

The command will resemble:

```bash
aws ssm start-session \
  --target i-0123456789abcdef0 \
  --region ap-south-1
```

For Session Manager to work, the following must be available:

* SSM Agent on the EC2 AMI
* IAM role containing `AmazonSSMManagedInstanceCore`
* Network connectivity to Systems Manager
* NAT Gateway or SSM VPC endpoints

---

## Retrieve the Database Secret

After connecting to EC2, load the database environment variables:

```bash
source /etc/profile.d/database.sh
```

Check the configured secret ARN:

```bash
echo "$DB_SECRET_ARN"
```

Retrieve the secret:

```bash
DB_SECRET=$(aws secretsmanager get-secret-value \
  --secret-id "$DB_SECRET_ARN" \
  --region "$AWS_REGION" \
  --query SecretString \
  --output text)
```

View the secret keys without printing the password:

```bash
echo "$DB_SECRET" | jq 'del(.password)'
```

Extract the PostgreSQL connection details:

```bash
export PGHOST=$(echo "$DB_SECRET" | jq -r '.host')
export PGPORT=$(echo "$DB_SECRET" | jq -r '.port')
export PGDATABASE=$(echo "$DB_SECRET" | jq -r '.dbname')
export PGUSER=$(echo "$DB_SECRET" | jq -r '.username')
export PGPASSWORD=$(echo "$DB_SECRET" | jq -r '.password')
```

Connect to PostgreSQL:

```bash
psql
```

Alternatively:

```bash
psql \
  --host="$PGHOST" \
  --port="$PGPORT" \
  --dbname="$PGDATABASE" \
  --username="$PGUSER"
```

Remove the password from the shell environment after use:

```bash
unset PGPASSWORD
unset DB_SECRET
```

---

## Retrieve the Secret Using AWS CLI

The secret can also be retrieved from an authorized workstation.

Get the secret ARN:

```bash
terraform output -raw postgres_secret_arn
```

Retrieve the secret:

```bash
aws secretsmanager get-secret-value \
  --secret-id "$(terraform output -raw postgres_secret_arn)" \
  --region ap-south-1 \
  --query SecretString \
  --output text
```

The caller must have permission to read the secret.

---

## Database Password Rotation

The current template creates and stores a generated password but does not configure automatic Secrets Manager rotation.

Changing the password requires coordinated updates to both:

* PostgreSQL RDS master password
* Secrets Manager secret value

A basic Terraform-generated password can be rotated by replacing the password resource:

```bash
terraform apply \
  -replace="random_password.postgres_master"
```

Review the Terraform plan carefully before applying this operation.

For automated rotation, a Secrets Manager rotation Lambda and rotation configuration must be added. Rotation should be tested in a non-production environment before enabling it in production.

---

## Production Recommendations

For production deployments, consider enabling:

```hcl
db_multi_az               = true
db_deletion_protection    = true
db_skip_final_snapshot    = false
```

Additional recommendations:

* Use a larger RDS instance class.
* Use customer-managed KMS keys.
* Enable CloudWatch log exports.
* Configure enhanced monitoring.
* Configure RDS Performance Insights.
* Configure alarms for CPU, storage, memory, and connections.
* Use an encrypted remote Terraform backend.
* Restrict Terraform execution permissions.
* Use separate AWS accounts for development, testing, and production.
* Use separate state files for each environment.
* Review backup and retention requirements.
* Test database restoration regularly.
* Enable AWS Config, CloudTrail, and GuardDuty where required.
* Restrict secret access to the minimum required IAM principals.

---

## Environment Separation

A recommended repository layout for multiple environments is:

```text
terraform-aws-platform/
├── modules/
│   └── platform/
│       ├── variables.tf
│       ├── ec2.tf
│       ├── rds.tf
│       ├── secrets.tf
│       ├── iam.tf
│       └── outputs.tf
└── environments/
    ├── dev/
    │   ├── main.tf
    │   ├── backend.tf
    │   └── terraform.tfvars
    ├── test/
    │   ├── main.tf
    │   ├── backend.tf
    │   └── terraform.tfvars
    └── prod/
        ├── main.tf
        ├── backend.tf
        └── terraform.tfvars
```

This avoids accidentally sharing resources or Terraform state between environments.

---

## Resource Destruction

To destroy the resources:

```bash
terraform destroy
```

The operation may fail when:

```hcl
db_deletion_protection = true
```

Disable deletion protection first:

```hcl
db_deletion_protection = false
```

Then apply the change:

```bash
terraform apply
```

Afterwards, run:

```bash
terraform destroy
```

When:

```hcl
db_skip_final_snapshot = false
```

Terraform creates a final database snapshot before deleting the RDS instance.

The Secrets Manager secret enters its configured recovery window instead of being immediately deleted.

---

## Recommended `.gitignore`

Create a `.gitignore` file with the following content:

```gitignore
# Terraform directories
**/.terraform/*

# Terraform state files
*.tfstate
*.tfstate.*

# Terraform crash logs
crash.log
crash.*.log

# Terraform variable files
*.tfvars
*.tfvars.json

# Saved Terraform plans
*.tfplan
tfplan

# Terraform override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Terraform CLI configuration
.terraformrc
terraform.rc

# OS and IDE files
.DS_Store
.idea/
.vscode/
```

Do not commit:

```text
terraform.tfvars
terraform.tfstate
terraform.tfstate.backup
```

A sanitized example file can be committed as:

```text
terraform.tfvars.example
```

---

## Troubleshooting

### EC2 does not appear in Systems Manager

Verify:

* EC2 IAM instance profile is attached.
* The role contains `AmazonSSMManagedInstanceCore`.
* The SSM Agent is running.
* Port `443` outbound connectivity is available.
* SSM VPC endpoints or a NAT Gateway are available.
* Endpoint security groups allow traffic from EC2.

Check the SSM Agent:

```bash
sudo systemctl status amazon-ssm-agent
```

Restart it:

```bash
sudo systemctl restart amazon-ssm-agent
```

### EC2 cannot retrieve the secret

Check the caller identity:

```bash
aws sts get-caller-identity
```

Verify that the environment variables are loaded:

```bash
source /etc/profile.d/database.sh
echo "$DB_SECRET_ARN"
echo "$AWS_REGION"
```

Test access:

```bash
aws secretsmanager describe-secret \
  --secret-id "$DB_SECRET_ARN" \
  --region "$AWS_REGION"
```

Possible causes include:

* Missing IAM permission
* Incorrect secret ARN
* Missing Secrets Manager VPC endpoint
* Customer-managed KMS key denying `kms:Decrypt`
* Incorrect KMS key policy

### EC2 cannot connect to PostgreSQL

Test DNS resolution:

```bash
getent hosts "$PGHOST"
```

Test port `5432`:

```bash
timeout 5 bash -c "</dev/tcp/$PGHOST/$PGPORT"
```

Review:

* RDS security-group inbound rules
* EC2 security-group outbound rules
* Network ACLs
* Route tables
* RDS subnet group
* RDS instance status
* PostgreSQL endpoint and port

### Terraform cannot delete RDS

Verify:

```hcl
db_deletion_protection = false
```

Apply the update before running `terraform destroy`.

### Secret name already exists

A deleted Secrets Manager secret may remain in its recovery window.

Options include:

* Restore the existing secret.
* Wait for permanent deletion.
* Use a different secret name.
* Force-delete the old secret only when organizational policy permits it.

### Password contains unsupported characters

The password resource uses a restricted set of special characters:

```hcl
override_special = "!#$%&*()-_=+[]{}<>:?"
```

Adjust this list if the application or database client has stricter password requirements.

---

## Security Considerations

* Do not expose the RDS instance publicly.
* Do not allow PostgreSQL access from `0.0.0.0/0`.
* Do not output the database password from Terraform.
* Do not log the secret value.
* Do not store database credentials in EC2 user data.
* Do not commit Terraform state or `.tfvars` files.
* Restrict access to the Terraform backend.
* Restrict Secrets Manager permissions to the specific secret ARN.
* Use IMDSv2 on EC2.
* Use encrypted EBS and RDS storage.
* Use customer-managed KMS keys when required.
* Regularly review IAM permissions and secret access activity.

---

## Validation Checklist

Before deployment:

* [ ] Existing VPC ID is correct.
* [ ] EC2 subnet belongs to the selected VPC.
* [ ] RDS subnets belong to the selected VPC.
* [ ] RDS subnets span at least two Availability Zones.
* [ ] EC2 security group exists.
* [ ] RDS security group exists.
* [ ] RDS security group allows TCP port `5432` from EC2.
* [ ] EC2 has outbound HTTPS connectivity.
* [ ] Required VPC endpoints or NAT Gateway exist.
* [ ] Terraform backend is secure.
* [ ] AWS credentials have the required permissions.
* [ ] `terraform validate` succeeds.
* [ ] `terraform plan` has been reviewed.

After deployment:

* [ ] EC2 status checks pass.
* [ ] EC2 appears in Systems Manager.
* [ ] RDS status is `available`.
* [ ] Secret contains the expected database properties.
* [ ] EC2 can retrieve the secret.
* [ ] EC2 can resolve the RDS endpoint.
* [ ] EC2 can connect to PostgreSQL.
* [ ] CloudWatch monitoring and alarms are configured as required.

---

## License

This Terraform configuration can be adapted according to the organization’s internal cloud, security, and compliance standards.
