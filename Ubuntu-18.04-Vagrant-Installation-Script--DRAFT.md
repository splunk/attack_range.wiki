This will build a range automatically in Ubuntu 18.04.

```
#!/bin/bash
sudo apt-get update
sudo apt-get install -y python3-dev linux-headers-generic python-dev unzip python-pip vagrant virtualbox virtualbox-dkms python-virtualenv
sudo dpkg-reconfigure virtualbox-dkms
sudo modprobe vboxdrv
gem install winrm-elevated
gem install winrm
git clone https://github.com/splunk/attack_range && cd attack_range
cd terraform
terraform init
cd ..
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
```