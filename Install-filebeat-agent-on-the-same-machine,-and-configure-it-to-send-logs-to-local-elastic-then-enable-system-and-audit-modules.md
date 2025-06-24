•	Install Filebeat:
`sudo apt update && sudo apt install filebeat`





•	Point it at  cluster:

	change only the output block:
` output.elasticsearch: `
`hosts: ["https://127.0.0.1:9200"] `
`username: "elastic" `
`password: "Sabrinawork123$" `
`ssl.verification_mode: none`

•	Enable the two modules:
`sudo filebeat modules enable system auditd`

•	Load templates, dashboards, etc
`sudo filebeat setup --modules system,auditd -e`

•	Start & enable
`sudo systemctl restart filebeat`

