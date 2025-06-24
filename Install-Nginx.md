Step 1: Install & Configure NGINX as Reverse Proxy:
•	Install NGINX:
sudo apt install nginx -y

•	Create NGINX Config for Kibana:
sudo nano /etc/nginx/sites-available/kibana

server {
    listen 8080;

    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }}

•	Enable the Site:
sudo ln -s /etc/nginx/sites-available/kibana /etc/nginx/sites-enabled/

•	Restart NGINX:
sudo systemctl restart nginx



Step 2: access Kibana using VM IP

•	Change VM network must be Bridged Adapter.
•	Check the VM IP address
•	Test from browser

 





•	Edit the NGINX config:
server {
    listen 8080;
    server_name _;

    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }}
Note: added only the highlighted.This tells NGINX which domain names this server block should respond to.

•	Reload NGINX:
sudo systemctl reload nginx








•	Open Kibana via Browser:

 

•	The is two options to sign in:
1.	Use wizard with token
2.	Skip wizard

Step 1: skip wizard to sign in :

•	The kibana configuration file must be :
server.host: "0.0.0.0"
elasticsearch.hosts: ["https://127.0.0.1:9200"]
elasticsearch.username: "kibana_system"
elasticsearch.password: "Kibana123$"
elasticsearch.ssl.verificationMode: none


Note: login with elastic username and password 
