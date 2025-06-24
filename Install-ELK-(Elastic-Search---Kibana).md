Step 1: Install Java 

•	 Update package list in terminal:
`sudo apt update && sudo apt upgrade -y`
Note: This command is used on Ubuntu/Linux systems to refresh software information and install the latest available updates.

•	Install Java (required for Elasticsearch):
`sudo apt install openjdk-21-jdk -y`

Step 2: Install Elasticsearch on Ubuntu 24.04

•	Add the Elasticsearch GPG key:
     `wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic-keyring.gpg`
Note: This command downloads Elastic’s official security key converts it to a secure binary format, and stores it where Ubuntu can use it to trust Elastic packages (like Elasticsearch and Kibana).

•	Add the Elasticsearch APT repository:
`echo "deb [signed-by=/usr/share/keyrings/elastic-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list`
Note: It adds Elastic’s software repository to Ubuntu system so that cinstall Elasticsearch, Kibana, Logstash, etc. can using the apt command and it tells Ubuntu to trust this repo using the GPG key  saved earlier.

•	Update APT again:
`sudo apt update`
Note: Because Ubuntu needs to rebuild its package list to include the new software source

•	Install Elasticsearch:
`sudo apt install elasticsearch -y`




Step 3: Enable & Start Elasticsearch:

sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
sudo systemctl status elasticsearch

Step 4: Install Kibana on Ubuntu 24.04:

sudo apt install kibana -y
sudo systemctl enable kibana
sudo systemctl start kibana
sudo systemctl status kibana
