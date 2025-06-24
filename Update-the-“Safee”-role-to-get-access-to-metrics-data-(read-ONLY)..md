Step 1: Update the role in one command:

curl -k -u elastic:Sabrinawork123$ \
  -X PUT "https://127.0.0.1:5601/api/security/role/Safee" \
  -H "kbn-xsrf: true" \
  -H "Content-Type: application/json" \
  -d '{
        "elasticsearch": {
          "cluster": [],
          "indices": [
            { "names": [ "metricbeat-*", ".ds-metricbeat-*", ".metrics-*"],
              "privileges": [ "read", "view_index_metadata" ]
            }
          ]
        },
        "kibana": [
          { "base": ["read"], "spaces": ["default"], "feature": {} }
        ]
      }'

 
