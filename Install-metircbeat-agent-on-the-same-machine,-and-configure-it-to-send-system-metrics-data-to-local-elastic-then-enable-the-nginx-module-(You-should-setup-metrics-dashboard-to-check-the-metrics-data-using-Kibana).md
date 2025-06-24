Step 1: install metircbeat:
•	Install Metricbeat:
sudo apt-get install -y metricbeat

•	Tell Metricbeat where to send data:
•	Open the config:
sudo nano /etc/metricbeat/metricbeat.yml

`output.elasticsearch:
  hosts: ["https://127.0.0.1:9200"] 
  username: "elastic"
  password: "Sabrinawork123$"
  ssl.verification_mode: none        
  setup.kibana:
  host: “http://127.0.0.1:5601/”`

Step2: Enable & configure the desired Metricbeat modules:

•	Enable system metrics:
`sudo metricbeat modules enable system`

Note: It enables the system module in Metricbeat so that Metricbeat can start collecting metrics

•	Enable nginx metrics:
`sudo metricbeat modules enable nginx`

•	Load the default dashboards:
`sudo metricbeat setup --dashboards -e`

Note: This command loads all the built-in Metricbeat dashboards, visualizations, and index patterns into Kibana

•	Start and enable the Metricbeat service:
`sudo systemctl enable --now metricbeat`

•	Verify it’s publishing:
`sudo journalctl -u metricbeat -n 20 --no-pager`

`curl -s -k -u elastic:Sabrinawork123$ 'https://127.0.0.1:9200/metricbeat-*/_count?pretty'`