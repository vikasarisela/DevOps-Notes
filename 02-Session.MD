What is computer >
Ip enabled device 

Linux
======
Why Linux is better than windows?
OS --> Bridge between Hardware and Software

Server -> Speed

Windows
=========
heavy graphics
more Cost
Slow
heavy resources consumption
performance -> frequent restarts
Security -> Anti virus installation is mandatory
upgrade to other version is little tough

Linux Server edition
===================
Opensource
Free
no graphics, only text
super fast
less resources -> 9MB of OS can be installed
run for years without restart
by default security is present in OS
upgrade is easy
Learning curve

Create Linux Server
Connect to it
start issuing basic commands

Region and Availability Zone
============================
North virginia is the first AWS region. Cost is less compared to any other regions

us-east-1

AZ --> region has multiple AZ, atleast 2 AZ

EC2 -> Elastic compute cloud

AMI(Amazon machine image) -> OS

t2.micro or t3.micro --> free tier

t3.micro -> 2 CPU, 1GB RAM

Firewall and authentication
===========================

Authentication
===================
what you know? -> Username and password
what you have? -> Username, RSA/OTP/Google/Microsoft auth
what you are? -> finger prints, retina, palm, etc.

keys
====
SSH keys
public key and private key algorithm

SSH -> Secure Shell

Client Server architecture
==========================
Whoever provide service they are servers

Lawyer -> Servers
Public -> Clients

facebook.com server, client is browser

Linux Server -> clients -> putty, mobaxterm, cmd, mac terminal, git bash, etc..

git bash is one of the SSH client, git client and a mini linux in windows, etc.

once we open git bash, it lands into user directory

C:\Users\<your-lap-username>

C:\Users\siva

Windows -> \(backward)
Linux -> /(forward)

Git Bash -> You can run basic linux commands in windows, but not completely

pwd -> present working directory

C:\devops\daws-86s

cd /c/devops/daws-86s

change directory --> cd
 
ssh-keygen -f daws-86s

firewall == Security Groups
=========
incoming and outgoing

inbound and outbound

SSH -> Secure Shell
Port -> 22

98.80.251.7

ec2-user

ssh -i <private-key> ec2-user@98.80.251.7

ec2 -user
ec2- user

ls -l -> list the file


“In general, a firewall controls which network traffic is allowed based on IPs and ports, while authentication verifies the identity of the user or system accessing the application.”
