Task 1
Tools Used:
-	DBeaver
-	PostgreSQL (Database)
-	Docker
-	NGINX

Step 1: Install and Open DBeaver

Step 2: Run PostgreSQL 17 in Docker
docker run --name pg17-container -e POSTGRES_PASSWORD=Sabrinawork123 -p 5432:5432 -d postgres:17

Step 3: Connect DBeaver to PostgreSQL
connected DBeaver using:
•	Host: localhost
•	Port: 5432
•	Database: postgres
•	Username: postgres
•	Password: Sabrinawork123
Step 4: Run NGINX Web Server in Docker:
docker run --name nginx-container -p 8080:80 -d nginx
•	Access from your browser at http://localhost:8080/.

Step 5: Modify the Web Page (Inside Container):
ran:
docker exec -it nginx-container bash
cd /usr/share/nginx/html
echo "<h1>Hello from Sabrina</h1>" > index.html

Note:This replaced the homepage inside the container with Hello from Sabrina
Step 6: Mount Local HTML File into NGINX:
1.	Created a folder on my PC
2.	Put HTML file there using:
echo ^<h1^>Hello again from a mounted volume!^</h1^> > %USERPROFILE%\nginx-custom\index.html
3.	Ran NGINX again with this command:
docker run --name nginx-vol -p 8080:80 -v %USERPROFILE%\nginx-custom:/usr/share/nginx/html:ro -d nginx
Note: This linked a folder on your PC into the container