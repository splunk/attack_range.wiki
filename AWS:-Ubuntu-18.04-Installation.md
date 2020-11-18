This will build a range automatically in Ubuntu 18.04, specifically tested on the [AMI](https://aws.amazon.com/marketplace/pp/Canonical-Group-Limited-Ubuntu-1804-LTS-Bionic/B07CQ33QKV). You will need also to sign up for an AWS account [here](aws.amazon.com/free) as a prerequisite 

```
#!/bin/bash
sudo apt-get update
sudo apt-get install -y python3-dev git python-dev unzip python-pip awscli python-virtualenv
wget https://releases.hashicorp.com/terraform/0.12.28/terraform_0.12.28_linux_amd64.zip
unzip terraform_0.12.28_linux_amd64.zip
sudo mv terraform /usr/local/bin/
git clone https://github.com/splunk/attack_range && cd attack_range
cd aws/terraform
terraform init
cd ../..
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
```

* edit attack range configuration: You need to change the attack range password
```
cp attack_range.conf.template attack_range.conf
vim attack_range.conf
```
* generates ssh keys `ssh-keygen` with no passphrase
* Navigate to https://aws.amazon.com/marketplace/pp?sku=3iplms73etrdhxdepv72l6ywj and press "Continue to Subscribe" then "Accept Terms". This will allow official Ubuntu images to be used by your AWS account.
* go to AWS, and select your preferred region
* import public key in your AWS region:

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_keys_1.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_keys_2.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_keys_3.png)

* create an AWS user with programmatic access, **make sure you safe the Access Key ID and AWS Secret Key, we will use it next**:

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_1.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_2.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_3.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_4.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_5.png)

![](https://raw.githubusercontent.com/splunk/attack_range/develop/docs/attack_range_iam_6.png)

* Run `aws configure` provide the credentials from the recently created user with programmatic access and region. 

Finally edit [attack_range.conf](https://github.com/splunk/attack_range/wiki/attack_range.conf) to include your newly created [key name](https://github.com/splunk/attack_range/blob/develop/attack_range.conf#L13), region, and also update the [whitelist](https://github.com/splunk/attack_range/blob/develop/attack_range.conf#L17) and [password](https://github.com/splunk/attack_range/blob/develop/attack_range.conf#L32). 

You can now build your first range using:

`python attack_range.py -a build`

p.s. make sure you destroy your range once you are done with it to not incur further costs. run: `python attack_range.py -a destroy` 
