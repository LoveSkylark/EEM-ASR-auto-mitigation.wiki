# An EEM TCL Customer Automated Mitigation Policy for Cisco ASR 9001.

This policy is built specifically to automatically react to a heavy network load but it can be easily altered to monitor other conditions and react to them.

## TURN ON MITIGATION
When a variable _CAM_script is set to "AUTO" the policy will monitor every few minute if ports that have been tagged are under heavy load, if so then the policy will change the router configuration (this would usually be a new BGP peering announcement), and turn of monitoring (_CAM_script = "SET").

## TURN OFF MITIGATION
An admin revert the policy to it original state by changing _CAM_script to RESET

All changes will get logged into a separate log file or they can be emailed.


### Variable need for the script to run:
* event manager environment _email_to noc@example.com
* event manager environment _log_file disk0a:/logs/mitigation.log
* event manager environment _CAM_script AUTO
* event manager environment _cron_entry */2 * * * *
* event manager environment _domainname example.com
* event manager environment _email_from router-1@example.com
* event manager environment _rxload_threshold 4
* event manager environment _interface_descriptor Peering
* event manager environment _mitigation_threshold 2
* event manager directory user policy disk0a:/scripts
* event manager policy tm_cust_activ_miti.tcl username eem persist-time 3600 type user








