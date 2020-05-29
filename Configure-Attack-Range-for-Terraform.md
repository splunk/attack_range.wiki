
### Prerequisite
1. `git clone https://github.com/splunk/attack_range && cd attack_range` clone project and cd into the project dir
2. `pip install virtualenv && virtualenv -p python3 venv && source venv/bin/activate && pip install -r requirements.txt` create virtualenv and install requirements

### Terraform configuration
1. `brew install terraform` install Terraform CLI on OSX [other platforms](https://www.terraform.io/downloads.html)
2. Run Terraform init `cd terraform && terraform init && cd ..`  
3. `brew install awscli`  install AWS CLI on OSX otherwise see: [guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)
4. `aws configure` configure your AWS CLI and credentials. Specify the same region, which you specified in attack-range.conf. 
5. Generate a ssh keypair with `ssh-keygen`. This generates a keypair under the folder ~/.ssh/ with id_rsa and id_rsa.pub .
6. Import the public key id_rsa.pub under the name **attack-range-key-pair** into AWS under EC2/Network & Security/Key Pairs. For more information visit the [documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) of AWS. Please use this keys only for attack range EC2 instances because they are used to identify the EC2 instances for stop and resume.
7. Change splunk_admin_password and win_password in [attack_range.conf](https://github.com/splunk/attack_range/wiki/attack_range.conf) (be sure to follow [the default windows password policy](https://docs.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements)) 
8. Navigate to https://aws.amazon.com/marketplace/pp?sku=3iplms73etrdhxdepv72l6ywj and press "Continue to Subscribe" then "Accept Terms". This will allow official Ubuntu images to be used by your AWS account.
9. (for kubernetes only) Install [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) and [Helm](https://helm.sh/docs/intro/install/)

