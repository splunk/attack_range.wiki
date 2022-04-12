## Troubleshooting

### Missing subscriptions to Kali/NGINX in AWS Marketplace

_I enabled Kali and/or NGINX in Attack Range, and I get an error during the build phase on AWS. What's the issue?_

Attack Range relies on Amazon Machine Images (AMI) for these and you need to subscribe to them first.
For Kali, enable the following subscription in your AWS account:

[Kali Linux AWS Subscription](https://aws.amazon.com/marketplace/server/procurement?productId=804fcc46-63fc-4eb6-85a1-50e66d6c7215)

![image](https://user-images.githubusercontent.com/58239192/162964885-de9a226a-f9d0-4d71-965a-363cda86902c.png)

For NGINX, see here:

[NGINX AWS Subscription](https://aws.amazon.com/marketplace/pp/prodview-xogyq23b3mfge?sr=0-1&ref_=beagle&applicationId=AWSMPContessa)

![image](https://user-images.githubusercontent.com/58239192/162965660-f9424562-c95f-4f8d-8b61-dc955437a727.png)

### Maximum number of Elastic IP error

_When building my Attack Range environment on AWS, I get the following error:_

`Error: Error creating EIP: AddressLimitExceeded: The maximum number of addresses has been reached.
status code: 400, request id: 7dea3632-2ac6-4201-903b-5eea7c591b67`

Attack Range by default will use [Elastic IP addresses](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) when building AR instances on AWS, and they are quite [limited](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-limit) by default (5).

You can increase this limit in your AWS account (via the [AWS Service Quotas Console](https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html)) or configure Attack Range to use public IPs instead of EIPs by modifying your Attack Range configuration:

**attack_range.conf**

```
[aws]
use_elastic_ips = 0
# define if you want to use AWS EIPs or not
```