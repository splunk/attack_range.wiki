# Access
The Web UI of the Splunk Server can be accessed over Port 8000:
..picture..

# Apps
The Splunk Server comes with the following Apps pre-installed and configured:
- [Enterprise Security Content Update App](https://splunkbase.splunk.com/app/3449/)
- [Analytics Story Execution App](https://github.com/splunk/analytic_story_execution)
- [Splunk Add-on for Microsoft Windows](https://splunkbase.splunk.com/app/742/)
- [Add-on for Microsoft](https://splunkbase.splunk.com/app/1914/)
- [Splunk Common Information Model (CIM)](https://splunkbase.splunk.com/app/1621/)
- [Splunk Machine Learning Toolkit](https://splunkbase.splunk.com/app/2890/)

# Indexes
The data are stored in the following indexes:
- index=win : Windows Event Logs, Sysmon Logs, PowerShell Logs
- index=attack : Log Events from the Attack Simulation with Atomic Red Team and Caldera
