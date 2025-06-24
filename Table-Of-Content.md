Table Of Content

- Task 1	3
- Task 2	5
- Create Linux VM based on Ubuntu 24.04 using HyperV.	5
- Install ELK (Elastic Search + Kibana)	6
- Check the Kibana interface and make sure it is working (https://vm-IP:8080)	8
- Install Nginx	9
- Create new ELK role named “Safee” and new user named “test” and assign the role “Safee” to this user:	14
- Install metircbeat agent on the same machine, and configure it to send system metrics data to local elastic then enable the nginx module (You should setup metrics dashboard to check the metrics data using Kibana)	15
- Update the “Safee” role to get access to metrics data (read ONLY).	17
- Install filebeat agent on the same machine, and configure it to send logs to local elastic then enable system and audit modules:	18
- Update the “Safee” role to get access to logs data (read ONLY).	20
- Install heartbeat agent on the VM and add monitor to our Kibana service on port 5601 and another monitor for elastic service on port 9200, check the Uptime interface to make sure your setup is ok.	21
- 1. Create a dashboard that shows:	23
- 2. Create a dashboard that shows:	29

