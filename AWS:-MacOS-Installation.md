### Prerequisite
1. Obtain a copy of the Attack Range on your local computer. For example, this can be done by copying or cloning Attack Range from GitHub:
 `git clone https://github.com/splunk/attack_range`
2. Go to the install directory of the Attack Range: `cd attack_range`
3. Install virtual environment and all default packages required for the Attack Range project: `pip install virtualenv && virtualenv -p python3 venv && source venv/bin/activate && pip install -r requirements.txt` 
4. If you don't have one, sign up for an AWS account     [here](https://aws.amazon.com/free)  

### Rest of Configuration
1. Install Terraform: Brew-install via `brew install terraform`, or download from this [link](https://www.terraform.io/downloads.html) 
2. Initialize Terraform: `cd terraform/aws && terraform init && cd ../..`  
3. Install AWS CLI: `brew install awscli`, otherwise see the [guide on installing AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)
4. Enable use of Ubuntu images/virtual machines in your AWS account; go to this [link](https://aws.amazon.com/marketplace/pp?sku=3iplms73etrdhxdepv72l6ywj) and press "Continue to Subscribe" and then "Accept Terms".
4. Also enable use of Kali Linux from the AWS Marketplace if needed, by going to [this link](https://aws.amazon.com/marketplace/pp?sku=7lgvy7mt78lgoi4lant0znp5h) and again pressing "Continue to Subscribe" and "Accept Terms".
5. Prepare public-private SSH keys for access to AWS - at your local machine, use existing default keys (`id_rsa` and `id_rsa.pub` stored at `ACCOUNT_HOME_FOLDER/.ssh`), or generate a new SSH key pair via `ssh-keygen` with no passphrase
6. Configure the public key and preferred region into AWS (see  [Configuring a public key into AWS and selecting a preferred AWS region]( #configuring-a-public-key-into-aws-and-selecting-a-preferred-aws-region))
7. Create a user account for programmatic access to Attack Range instances in AWS (see [Configuring a public key into AWS and selecting a preferred AWS region]( #configuring-a-public-key-into-aws-and-selecting-a-preferred-aws-region))
8. Configure access to AWS by running `aws configure` at the install directory of the Attack Range; in this configuration, you'd need to provide **Access key ID**, **Secret access key**, and ** name of the preferred region** - the parameters obtained while configuring AWS account for programmatic access to AWS. 
9. On your local machine, instantiate an Attack Range config file: `cp attack_range.conf.template attack_range.conf && vim attack_range.conf`. 
10. Modify these parameters in the local config file:
* `attack_range_password`, any password you chose
* `key_name`, the exact AWS name of the public key you imported earlier into AWS
* `ip_whitelist`, to improve security, allow only AWS access from your public IP addresses, i.e., replace default permissions from 0.0.0.0/0 to your exact public IP addresses and masks. 
* `private_key_path`, the path on your local machine to the private key corresponding to the public key you imported into AWS 
* `region`, name of the preferred region you used/logged in when importing the public key to AWS 

Finally, verify that access to AWS is configured successfully; make sure this command returns a populated JSON listing:

`aws ec2 describe-instances`

### Running and turning off Attack Range instances

After configurations are complete, run Attack Range:

`python attack_range.py build`

Verify that the instance is present in AWS:

`python attack_range.py show` 

Once done, shoot down Attack Range to save on AWS costs: 

`python attack_range.py destroy` 



### Configuring a public key into AWS and selecting a preferred AWS region

Log in to a *preferred region* on your AWS account and follow these steps to configure the public key from your local machine to AWS: 

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_keys_1.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_keys_2.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_keys_3.png)

### Create a user account for programmatic access to Attack Range instances in AWS 
At the end of this process, make sure to save  **Access Key ID** and **AWS Secret Key**!

These two parameters will be needed later when you'd need to configure AWS access on your local machine.

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_1.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_2.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_3.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_4.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_5.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_6.png)



