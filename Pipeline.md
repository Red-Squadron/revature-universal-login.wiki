# Overview

Our entire pipeline is on three AWS EC2s running Ubuntu, and they depend on one RDS running Oracle Server 12c.

* EC2-2: ec2-54-86-38-65.compute-1.amazonaws.com
* EC2-3: ec2-54-161-12-137.compute-1.amazonaws.com
* EC2-4: ec2-52-90-123-142.compute-1.amazonaws.com

# EC2-2

This server is running Jenkins on port 8080 for the Revature Automation Framework. Triggers deploy-master-2 on success.

Admin Username: matt

Admin Password: revature1

# EC2-3

This server is running Jenkins on port 8080 for the Revature Universal Login. There are three jobs:

Admin Username: combat

Admin Password: wombat

### 1. revature-universal-login

pulls from staging, builds the project, sends it to SonarQube, triggers a build on EC2-2, deploys to Tomcat on EC2-4 with context path "rul", and sends a notification through Slack

An important flaw to note here is that the build does not wait for the other Jenkins job to complete, and does not fail if the remote build fails. To change this, navigate to Configure > Post Steps > Configure a remote parameterized job > Job Info and uncheck "Do not fail if remote fails". However, it will not be running on the most recent build unless the new .war is deployed to Tomcat first. Because of the sections these two actions are available in, it may require moving the remote trigger to another job. Right now, we are depending on the Tomcat deployment to happen before EC2-2 is done building the automation framework and begins testing.

### 2. deploy-master-2

Pulls from staging and builds, pushes to master if successful. Triggers rul-master if stable. Could use some re-working to prevent repeated builds of same code.

### 3. rul-master

Pulls from master, builds, and deploys to Tomcat.

# EC2-4

### SonarQube

Port: 8081

Admin Username: admin

Admin Password: admin

### Tomcat

Internal Port: 8080

External Port: 80


If you want an admin account, make one in /opt/tomcat/conf/tomcat-users.xml and give it the manager-gui role. The ports were mapped using the following commands as root:

> iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
> iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 80 -j REDIRECT --to-ports 8080
