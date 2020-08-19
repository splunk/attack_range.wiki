## DEPRECATED FEATURE - see branch https://github.com/splunk/attack_range/tree/data_stream_processor

The attack_range can be configured in order to forward any events indexed by the Splunk search head to a [Splunk DSP](https://www.splunk.com/en_us/software/stream-processing.html) set's of nodes.  

### Requirements
* a DSP cluster with nodes listening on port 30001 which the attack_range network can reach
* a forwarder client key pair needs to be generated (example: `my_forwarder-keys.pem`). Find more information on how to generate a forwarder client cert here: https://docs.splunk.com/Documentation/DSP/latest/Data/Forwarder#Create_a_self-signed_certificate

### Configure 
To configure DSP in the attack range follow these steps:
1. edit attack_range.conf `dsp_install` parameters, to `install_dsp = 1` to enable DSP 
2. edit attack_range.conf `dsp_node` parameters, to `dsp_node = <ip_of_node1>,<ip_of_node2>,<ip_of_nodex>`  add nodes to forward data to.
3. edit attack_range.conf `dsp_client_cert_path` parameters, and include the path and file name relative to the attac_range folder of the certificate generated from these [instructions](https://docs.splunk.com/Documentation/DSP/latest/Data/Forwarder#Create_a_self-signed_certificate). For example `dsp_client_cert_path = dsp-client-cert.pem` when the file is under `attack_range/dsp-client-cert.pem`

example configuration section:

```
[dsp]
install_dsp = 1
# specify whether enable DSP output in Splunk or not

dsp_client_cert_path = attack_range-keys.pem
# specify the certificate path for the DSP client. A certificate must be generated using the following instructions:
# https://docs.splunk.com/Documentation/DSP/1.1.0/Data/Forwarder#Configure_your_forwarder_to_use_the_client_certificate
# specifically the path to the generated my_forwarder-keys.pem

dsp_node = 54.202.x.x,54.186.x.x
# specify a comma delimited list of DSP nodes to forward data to.
# Please verify that your attack_range network can connect to port 30001

nxlog_url = https://nxlog.co/system/files/products/files/348/nxlog-ce-2.10.2150.msi
# url to download the nxlog application for collecting and sending event logs in json format

```

Then just [build](https://github.com/splunk/attack_range#build-attack-range) an attack_range.

## How does it work
This feature works by installing & configuring nxlog (https:/nxlog.co), which allows us to collect the windows event logs (including sysmon if configured) in JSON format as opposed to XML. These events are written to a file and sent to DSP via a Universal Forwarder file monitor. *** Note that the sourcetype for these events will be nxlog, to distinguish them from the typical XMLEventLog format.

To get data to DSP, we simply place an [`outputs.conf`](https://github.com/splunk/attack_range/blob/dsp_integration/ansible/roles/search_head/templates/outputs.conf.j2) file on the Splunk server configured to send data to the DSP nodes. Here is an example once deployed:

```
/opt/splunk/etc/apps/dsp_outputs_app$ cat local/outputs.conf
[tcpout]
defaultGroup=dsp


[tcpout:dsp]
server=54.201.x.x:30001,54.202.x.x:30001,
clientCert=/opt/splunk/etc/apps/dsp_outputs_app/client.pem
sslVerifyServerCert=false
useACK=true
indexAndForward = true
```

