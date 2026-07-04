# Terraform Labs

## AWS Resources

EC2

VPC

S3

IAM

Security Groups

RDS

Route53

---

## Files

main.tf

variables.tf

outputs.tf

provider.tf

---

## Sample Configuration

```terraform
provider "aws" {

region = "ap-south-1"

}

resource "aws_instance" "devops" {

ami = "ami-xxxx"

instance_type = "t2.micro"

}
```

---

## Future Enhancements

Modules

Remote Backend

Terraform Cloud

State Locking
