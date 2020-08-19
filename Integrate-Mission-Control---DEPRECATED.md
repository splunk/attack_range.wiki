## DEPRECATED FEATURE - see branch https://github.com/splunk/attack_range/tree/mission_control

Mission Control is the new BETA program at Splunk. You can register for it [here](https://www.splunk.com/en_us/form/splunk-mission-control.html)


### Installation:

Once you have access to the Splunk Connect for Mission Control app, copy the file to the [apps](https://github.com/splunk/attack_range/tree/develop/apps) directory

### Configure Mission Control
To configure Mission Control in the attack range follow these steps:
1. edit attack_range.conf `install_mission_control` parameters, to `install_mission_control = 1` to integrate with Mission Control 
3. edit attack_range.conf `enterprise_security` parameters, to `install_es = 1`,  to install Enterprise Security 
 
The attack range does most of the heavy lifting to help users get setup with Mission Control, you will have to do some manual steps on the Mission Control Console to establish the connection successfully

For configuration details and troubleshooting Mission Control integration, please refer the [docs](https://docs.splunk.com/Documentation/MC/Current/GDI/SendData)