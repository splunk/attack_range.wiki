## Automated installation

This will build a range automatically in MacOS. You will need also to sign up for an AWS account [here](https://aws.amazon.com/free) as a prerequisite

1. Install all the project dependencies with this 1 liner: `source <(curl -s 'https://raw.githubusercontent.com/splunk/attack_range/develop/scripts/macos_deploy_aws.sh')`
2. Run `aws configure` to configure your AWS credentials on the local machine. If you are not sure how to create AWS credentials for the attack_range follow [these instructions](https://github.com/splunk/attack_range/wiki/Creating-AWS-Credentials).
3. Finally configure your attack_range by running `python attack_range.py configure`
4. Build Attack Range `python attack_range.py build`

## Manual installation



