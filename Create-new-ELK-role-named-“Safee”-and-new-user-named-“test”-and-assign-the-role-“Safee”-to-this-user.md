Note: I choose to create the role and the user using terminal.

Step1: create role “Safee”:

`curl -k -u elastic:'Sabrinawork123$' \`
  `-X PUT "https://127.0.0.1:5601/api/security/role/Safee" \`
  `-H "kbn-xsrf: true" \`
  `-H "Content-Type: application/json" \`
  `-d '{`
        `"elasticsearch": {`
          `"cluster": [],`
          `"indices": []`
        `},`
        `"kibana": [`
          `{ "base": ["read"], "feature": {}, "spaces": ["default"] }`
        `]  }`

Note: This command uses the Kibana API to create a new role called "Safee" 



Step 2: create user test and attach the Safee role:

`curl -k -u elastic:'Sabrinawork123$' \`
  `-X POST "https://127.0.0.1:9200/_security/user/test" \`
  `-H "Content-Type: application/json" \`
  `-d '{`
        `"password" : "TestUser123$",`
        `"roles"    : [ "Safee" ],`
        `"full_name": "Test Kibana User",`
        `"email"    : "test@example.com"`
      `}'`

