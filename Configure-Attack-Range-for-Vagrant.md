### Prerequisite:
1. `git clone https://github.com/splunk/attack_range && cd attack_range` clone project and cd into the project dir
2. `pip install virtualenv && virtualenv -p python3 venv && source venv/bin/activate && pip install -r requirements.txt` create virtualenv and install requirements

### Vagrant configuration
1. `brew cask install virtualbox` if you don't already have virtual box installed on OSX, otherwise see their [installation instructions](https://www.virtualbox.org/wiki/Downloads).
2. `brew cask install vagrant` install Vagrant CLI on OSX, otherwise see: [guide](https://www.vagrantup.com/downloads.html)
3. Change splunk_admin_password and win_password in [attack_range.conf](https://github.com/splunk/attack_range/wiki/attack_range.conf)

### Notes

* linux endpoints like [Splunk](https://github.com/splunk/attack_range/blob/develop/vagrant/splunk_server/Vagrantfile#L3) can be logged into by using the default [vagrant credentials](https://www.vagrantup.com/docs/boxes/base.html#quot-vagrant-quot-user): username `vagrant` password `vagrant`. Alternatively the `vagrant ssh` [command](https://www.vagrantup.com/docs/cli/ssh.html) can be used.