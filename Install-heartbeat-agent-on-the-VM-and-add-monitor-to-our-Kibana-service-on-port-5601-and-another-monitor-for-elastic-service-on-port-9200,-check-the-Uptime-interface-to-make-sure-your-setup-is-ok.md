•	Install Heartbeat:
`sudo apt update` 
`sudo apt install heartbeat-elastic`

•	Configure /etc/heartbeat/heartbeat.yml:

Elasticsearch output
`output.elasticsearch:
  hosts: ["https://127.0.0.1:9200"]
username: "elastic"
password: "Sabrinawork123$"
  ssl.verification_mode: none`
HTTP monitors
`heartbeat.monitors:
- type: http
name: "Elasticsearch-9200"
schedule: "@every 30s"
urls: ["https://127.0.0.1:9200"]
ssl.verification_mode: none`

`- type: http
    name: "Kibana-5601"
    schedule: "@every 30s"
    urls: ["http://127.0.0.1:5601"]Save/exit`

•	Load dashboards & start the service:
`sudo heartbeat setup -e `
`sudo systemctl enable --now heartbeat-elastic`

•	Watch logs for a minute:
`sudo journalctl -u heartbeat-elastic -f`

Note :should see entries like publish → Elasticsearch-9200 and Kibana-5601.

•	Extend the Safee role so test can read Heartbeat data:
`curl -k -u elastic:Sabrinawork123$ \
  -X PUT 'https://127.0.0.1:9200/_security/role/Safee' \
  -H 'Content-Type: application/json' \
  -d '{
        "cluster": [],
        "indices": [
          { "names": ["metricbeat-*"],  "privileges": ["read"] },
          { "names": ["filebeat-*"],    "privileges": ["read"] },
          { "names": ["heartbeat-*"],   "privileges": ["read"] }
        ],
        "run_as": [],
        "metadata": { "updated_by": "setup-script" }
      }'`
