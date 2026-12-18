# Project-workflow

# Complete Git, Github, Git action and Docker Project

1. Create Ec2-instance with Public IP address
2. login to MobaXterm with key pair (.pem)
3. Install Docker in this instance after login

   Command to install docker

Sudo yum update -y
sudo yum install docker -y
sudo service docker start 

4. Add ec2-user to docker group by exceuting below command
   sudo usermod -aG docker ec2-user

5. Restart sesesion - exit
6. verify docker version now - docker -v, docker info
7. install git
   sudo yum install git -y
8. verify git installation and version - git -version
9. configure git your Git account

git config --global user.name "*"
git config --global user.email "*"
git config --list

10. Check Docker service - sudo systemctl status docker
11. If it says inactive, start it - sudo systemctl start docker
12. Enable Docker to start automatically after EC2 reboots - sudo systemctl enable docker
13. Check any docker images and containers

    docker images
    docker ps -a (to see all running and stopped container)

14. Create Git repository and clone to your instance
     git clone https://github*
15. Now you see your repo
16. Create your project folder inside repo (In ec2-users)
     mkdir my-docker-website
     cd my-docker-website
17. Create html simple file with below code - vim index.html

    <!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>

<body style="text-align:center; padding-top:100px; background-color:lightblue;">

    <h1>Hello World!</h1>

    <h2>My First Docker Project</h2>

    <p>This website is running on AWS EC2 using Docker.</p>

</body>
</html>

18. create docker file insde -  cd my-docker-website
19. vim dockerfile
20. write these in this docker file
   
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80

21. Understand these three lines:
FROM nginx:alpine – Downloads and uses a lightweight Nginx web server image.
COPY index.html /usr/share/nginx/html/index.html – Copies your website into the Nginx web server's default website directory.
EXPOSE 80 – Documents that the web server listens on port 80 inside the container.

[ec2-user@ip-172-31-14-42 my-docker-website]$ ll
total 8
-rw-r--r--. 1 ec2-user ec2-user  79 Dec 18 14:04 Dockerfile
-rw-r--r--. 1 ec2-user ec2-user 299 Dec 18 13:58 index.html

23. Build your Docker image
     docker build -t my-first-website .
24. Now you see docker image create
    
[ec2-user@ip-172-31-14-42 my-docker-website]$ docker images
REPOSITORY         TAG       IMAGE ID       CREATED          SIZE
my-first-website   latest    cd4eabd7469e   31 seconds ago   69.1MB

25. Create and run your Docker container
    docker run -d -p 8080:80 --name my-website my-first-website

Running: 
[ec2-user@ip-172-31-14-42 my-docker-website]$ docker ps -a
CONTAINER ID   IMAGE              COMMAND                  CREATED         STATUS         PORTS                                   NAMES
c580ea221083   my-first-website   "/docker-entrypoint.…"   7 seconds ago   Up 6 seconds   0.0.0.0:8080->80/tcp, :::8080->80/tcp   my-website

<img width="453" height="256" alt="image" src="https://github.com/user-attachments/assets/bb1bb032-6f90-481b-84df-5d94f4af81c3" />

26. Allow port 8080 in AWS - add security group - Inbound Rule - 8080

[ec2-user@ip-172-31-14-42 my-docker-website]$ curl localhost:8080
<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>

<body style="text-align:center; padding-top:100px; background-color:lightblue;">

    <h1>Hello World!</h1>

    <h2>My First Docker Project</h2>

    <p>This website is running on AWS EC2 using Docker.</p>

</body>
</html>

27. Run website http://(Public IP):8080/

    Now you see your first website - project 1 Completed

    ![Uploading image.png…]()




    


    
