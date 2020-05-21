
The attack_range can be configured in integrate with [Splunk Mission Control] and run a prebuilt attack demo scenario. 
NOTE: This is only available to users who have access to the Splunk Connect for Mission Control app


### Requirements
* Splunk Connect for Mission Control and Enterprise Security splunk application
* Access to a Mission Control tenant that the `attack_range_splunk_server` can connect with and forward events to.

### Configure Mission Control and demo parameters 
To configure Mission Control in the attack range follow these steps:
1. edit attack_range.conf `install_mission_control` parameters, to `install_mission_control = 1` to integrate with Mission Control 
2. edit attack_range.conf `run_demo` parameters, to `run_demo = 1` ,  to run the prebuilt demo 
3. edit attack_range.conf `enterprise_security` parameters, to `install_es = 1`,  to install Enterprise Security 
4. Update following [environment] variables attack_range.conf to setup demo environment. 

```
windows_domain_controller = 1
windows_server = 1
kali_machine = 1
windows_server_join_domain = 1
windows_client_join_domain = 1

```





