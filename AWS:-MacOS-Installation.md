This will build a range automatically in MacOS. You will need also to sign up for an AWS account [here](https://aws.amazon.com/free) as a prerequisite

1. Install all the project dependencies with this 1 liner: `source <(curl -s 'https://raw.githubusercontent.com/splunk/attack_range/develop/scripts/macos_deploy_aws.sh')`
2. Run `aws configure` to configure your AWS credentials on the local machine. If you are not sure how to create AWS credentials for the attack_range follow [these instructions](https://github.com/splunk/attack_range/wiki/Creating-AWS-Credentials).
3. Finally configure your attack_range by running `python attack_range.py configure`

### Running and turning off Attack Range instances

After configurations are complete, run Attack Range:

`python attack_range.py build`

Verify that the instance is present in AWS:

`python attack_range.py show` 

Once done, shutdown down Attack Range to save on AWS costs: 

`python attack_range.py destroy` 

p.s. make sure you destroy your range once you are done with it to not incur further costs. run: `python attack_range.py destroy`. 

Also if you get an error regarding Ubuntu AMI subscription navigate to https://aws.amazon.com/marketplace/pp?sku=3iplms73etrdhxdepv72l6ywj and press "Continue to Subscribe" then "Accept Terms". This will allow official Ubuntu images to be used by your AWS account.



