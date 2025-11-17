



**# 🚀 AWS Project 1 – Deploying a Simple Apache Web Server on EC2**



This is my first hands-on project in my AWS Cloud learning journey.

In this project, I deployed a \*\*web server on an EC2 instance\*\* and hosted a basic webpage to understand core AWS concepts such as \*\*EC2, Security Groups, SSH, and Linux commands\*\*.



---



**## 📌 \*\*Project Overview\*\***



This project demonstrates how to:



\* Launch an Amazon EC2 instance

\* Configure security groups

\* Connect using EC2 Instance Connect

\* Install Apache Web Server

\* Host a simple HTML webpage

\* Test server accessibility using a public IP



---



**## 🛠️ \*\*Tech Stack Used\*\***



\* \*\*AWS EC2\*\*

\* \*\*Amazon Linux 2\*\*

\* \*\*Apache HTTP Server\*\*

\* \*\*Security Groups\*\*

\* \*\*Linux CLI\*\*

\* \*\*GitHub (Documentation)\*\*



---



**## 📂 \*\*Steps Followed\*\***



**### \*\*1️⃣ Launch EC2 Instance\*\***



\* Selected \*\*Amazon Linux 2 AMI\*\*

\* Instance type: \*\*t2.micro (Free Tier)\*\*

\* Created/selected a \*\*Key Pair\*\*

\* Configured \*\*Security Group\*\*:



&nbsp; \* Allowed \*\*SSH (port 22)\*\* from My IP

&nbsp; \* Allowed \*\*HTTP (port 80)\*\* from anywhere



---



**### \*\*2️⃣ Connect to EC2\*\***



Connected using \*\*EC2 Instance Connect\*\* (browser-based SSH)



---



**### \*\*3️⃣ Update Server Packages\*\***



```sh

sudo yum update -y

```



---



**### \*\*4️⃣ Install Apache Web Server\*\***



```sh

sudo yum install httpd -y

sudo systemctl start httpd

sudo systemctl enable httpd

```



---



\### \*\*5️⃣ Create a Simple Webpage\*\*



```sh

echo "<h1>Welcome to My First AWS Project 🚀</h1>" | sudo tee /var/www/html/index.html

```



---



**### \*\*6️⃣ Test the Web Server\*\***



Opened the browser and visited:



```

http://<Public-IP>

```



Apache webpage loaded successfully ✔️



---



**## ✅ \*\*Project Outcome\*\***



\* Apache web server successfully deployed on EC2

\* Learned basics of cloud computing, networking, firewalls, and Linux

\* First step towards becoming a \*\*Cloud Engineer (AWS)\*\*



---



**## 🌱 \*\*What I Learned\*\***



\* How EC2 works

\* Importance of Security Groups

\* Basics of Linux administration

\* How web servers host content

\* Hands-on AWS configuration



---



**## 🔜 \*\*Next Steps\*\***



\* Deploy a website using S3

\* Host a static website

\* Launch EC2 with user-data

\* Create a simple VPC



