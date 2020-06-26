# Quickstart - AWS (Terraform)

## Supported Provisioners
* Terraform

## Additional Required Software
* An AWS account
* [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)
* git

## Quickstart description
**Expected time to completion:** 25 minutes

By building DetectionLab in AWS, we can take advantage of the pre-built Windows AMIs that have been completely provisioned. Here is what happens when `terraform apply` is called:

1. A VPC is created
2. A subnet is created
3. An internet gateway is created to give our subnet access to the outside world
4. A security group is created to allow inbound traffic from whitelisted IP addresses. These IP addresses are configured in the `terraform.tfvars` file you create in step 4 below.
5. The logger host is fully provisioned from an Ubuntu base AMI. 
6. The Windows host are pre-provisioned and are spun up from an AMI. No provisioning is necessary.
7. Instances can then be accessed via RDP, SSH, and via your browser.

## Quickstart instructions
1. Clone the DetectionLab repo to your filesystem: `git clone https://github.com/clong/DetectionLab.git`
2. [Configure the AWS command line utility](https://docs.aws.amazon.com/polly/latest/dg/setup-aws-cli.html) and set up a user for Terraform via `aws configure --profile terraform`.
3. Create a private/public keypair to use to SSH into logger: `ssh-keygen -b 2048 -f ~/.ssh/id_logger`
4. Copy the file at [/DetectionLab/AWS/Terraform/terraform.tfvars.example](./terraform.tfvars.example) to `/DetectionLab/AWS/Terraform/terraform.tfvars`
5. In `terraform.tfvars` (the file you just copied), provide overrides for the variables specified in [variables.tf](./variables.tf). **Failing to complete this step will cause the lab to be unreachable.**
6. From the `/DetectionLab/AWS/Terraform` directory, run `terraform init` to setup the initial Terraform configuration
7. Run `terraform apply` to begin the provisioning process

## Quickstart Video
A sample video of the setup process can be viewed here: 
[![DetectionLab - Terraform](https://i.vimeocdn.com/video/777172792_640.webp)](https://vimeo.com/331695321)

## Building your own AMIs
For more information about creating your own AMIs (as opposed to using the pre-built ones), please read this wiki page: [Terraform: Building Your Own AMIs](https://github.com/clong/DetectionLab/wiki/Terraform:-Building-Your-Own-AMIs)