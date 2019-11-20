
1. `brew install terraform` install Terraform CLI on OSX [other platforms](https://www.terraform.io/downloads.html)
2. Run Terraform init `cd terraform && terraform init && cd ..`  
3. Set up Terraform with AWS as described in this [tutorial](https://blog.gruntwork.io/an-introduction-to-terraform-f17df9c6d180)
4. `brew install awscli`  install and configure AWS CLI on OSX otherwise see: [guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)
5. Generate a ssh keypair with `ssh-keygen`
6. Import key pair under the name **attack-range-key-pair** into AWS under EC2/Network & Security/Key Pairs. For more information visit the [documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) of AWS. Please use this keys only for attack range EC2 instances because they are used to identify the EC2 instances for stop and resume.
7. (optional) Adapt the terraform variables under [terraform/terraform.tfvars](https://github.com/splunk/attack_range/blob/develop/terraform/terraform.tfvars.example)
8. `virtualenv -p python3 venv && source venv/bin/activate && pip install -r requirements.txt` create virtualenv and install requirements
