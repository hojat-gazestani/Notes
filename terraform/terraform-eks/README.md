# terraform-eks

This directory documents a Terraform-based Amazon EKS setup. The screenshots below are part of the original tutorial and are intentionally retained.

![first](https://github.com/hojat-gazestani/terraform-eks/blob/main/pic/01.png)

+ second

![second](https://github.com/hojat-gazestani/terraform-eks/blob/main/pic/02.png)

- install aws cli
- install iam authenticator
- intall terraform

```shell
terrafrom init
terraform plan
terraform apply
```

## Before provisioning

The commands above are retained from the original notes. Before using them, verify the AWS account and region, credentials, Terraform version, provider configuration, IAM permissions, and the EKS prerequisites for the selected module.

Run `terraform plan` and review the proposed changes before applying them. Be especially careful with resources that incur ongoing costs or affect shared networking and IAM. Store Terraform state securely and do not commit credentials or sensitive state files.

The screenshots and their original image addresses have not been changed.
