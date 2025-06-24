Step 1:Give Safee access to the new log indices:

`curl -k -u 'elastic:Sabrinawork123$' \
  -X PUT "https://127.0.0.1:9200/_security/role/Safee" \
  -H 'Content-Type: application/json' \
  -d '{
        "cluster": [],
        "indices": [
          { "names": ["metricbeat-*"], "privileges": ["read"] },
          { "names": ["filebeat-*"],   "privileges": ["read"] }
        ],
        "run_as": [],
        "metadata": { "updated_by": "setup-script" },
        "applications": [
          {
            "application": "kibana-.kibana",
            "privileges": ["read"],
            "resources": [ "space:default" ]
          }
        ] }'`
