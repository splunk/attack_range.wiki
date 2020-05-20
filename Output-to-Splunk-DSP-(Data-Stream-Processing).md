# Output to Splunk DSP

The attack_range can be configured in order to foward any events indexed by the Splunk search head to a [Splunk DSP](https://www.splunk.com/en_us/software/stream-processing.html) set's of nodes.  

### Requirements
* a DSP cluster with nodes listening on port 30001 which the attack_range network can reach
* a forwarder client key pair needs to be generated (example: `my_forwarder-keys.pem`). Find more information on how to generate a forwarder client cert here: https://docs.splunk.com/Documentation/DSP/latest/Data/Forwarder#Create_a_self-signed_certificate

### Configure 
To configure DSP in the attack range follow these steps:
1. edit attack_range.conf `dsp_install` parameters, to `install_dsp = 1` to enable DSP 
2. edit attack_range.conf `dsp_node` parameters, to `dsp_node = <ip_of_node1> , <ip_of_node2>, <ip_of_nodex>`  add nodes to forward data to.
3. edit attack_range.conf `dsp_client_cert_path` parameters, and include the path of the certificate generated from these [instructions](https://docs.splunk.com/Documentation/DSP/latest/Data/Forwarder#Create_a_self-signed_certificate)

example section:
Then just build an attack_range via

