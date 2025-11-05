# Practical-real-world-project

Skip to content
Chat history

This is a copy of a conversation between ChatGPT & Anonymous.
You said:
End-to-End Jenkins CI/CD Pipeline Project Architecture (Java Web Application)
CompleteCICDProject!

Project ToolBox 🧰
Git Git will be used to manage our application source code.
Github Github is a free and open source distributed VCS designed to handle everything from small to very large projects with speed and efficiency
Jenkins Jenkins is an open source automation CI tool which enables developers around the world to reliably build, test, and deploy their software
Maven Maven will be used for the application packaging and building including running unit test cases
Checkstyle Checkstyle is a static code analysis tool used in software development for checking if Java source code is compliant with specified coding rules and practices.
SonarQube SonarQube Catches bugs and vulnerabilities in your app, with thousands of automated Static Code Analysis rules.
Nexus Nexus Manage Binaries and build artifacts across your software supply chain
Ansible Ansible will be used for the application deployment to both lower environments and production
EC2 EC2 allows users to rent virtual computers (EC2) to run their own workloads and applications.
Slack Slack is a communication platform designed for collaboration which can be leveraged to build and develop a very robust DevOps culture. Will be used for Continuous feedback loop.
Prometheus Prometheus is a free software application used for event/metric monitoring and alerting for both application and infrastructure.
Grafana Grafana is a multi-platform open source analytics and interactive visualization web application. It provides charts, graphs, and alerts for the web when connected to supported data sources.
Splunk Splunk is an innovative technology which searches and indexes application/system log files and helps organizations derive insights from the data.
Jenkins Complete CI/CD Pipeline Environment Setup Runbook
Create a GitHub Repository with the name Jenkins-CICD-Project and push the code in this branch(main) to your remote repository (your newly created repository).

Go to GitHub (github.com)
Login to your GitHub Account
Open this page and click Fork.
My repo is going to be replicated on your Github Account
Confirm that the code exist on GitHub
Jenkins/Maven/Ansible

Create an Amazon Linux 2 VM instance and call it "jenkins-maven-ansible"
Instance type: t2.medium
Security Group (Open): 8080, 9100 and 22 to 0.0.0.0/0
Key pair: Select or create a new keypair
User data (Copy the following user data): https://github.com/awanmbandi/realworld-cicd-pipeline-project/blob/maven-nexus-sonarqube-jenkins-install/jenkins-install.sh
Launch Instance
SonarQube

Create an Create an Ubuntu 20.04 VM instance and call it "SonarQube"
Instance type: t2.medium
Security Group (Open): 9000, 9100 and 22 to 0.0.0.0/0
Key pair: Select or create a new keypair
User data (Copy the following user data): https://github.com/awanmbandi/realworld-cicd-pipeline-project/blob/maven-nexus-sonarqube-jenkins-install/sonarqube-install.sh
Launch Instance
Nexus

Create an Amazon Linux 2 VM instance and call it "Nexus"
Instance type: t2.medium
Security Group (Open): 8081, 9100 and 22 to 0.0.0.0/0
Key pair: Select or create a new keypair
User data (Copy the following user data): https://github.com/awanmbandi/realworld-cicd-pipeline-project/blob/maven-nexus-sonarqube-jenkins-install/nexus-install.sh
Launch Instance
EC2 (Dev/Stage/Prod)

Create 3 Amazon Linux 2 VM instance and call them (Names: Dev-Env, Stage-Env and Prod-Env)
Instance type: t2.micro
Security Group (Open): 8080, 9100, 9997 and 22 to 0.0.0.0/0
Key pair: Select or create a new keypair
User data (Copy the following user data): https://github.com/awanmbandi/realworld-cicd-pipeline-project/blob/tomcat-splunk-installation/tomcat-ssh-configure.sh
Launch Instance
Prometheus

Create an Ubuntu 20.04 VM instance and call it "Prometheus"
Instance type: t2.micro
Security Group (Open): 9090 and 22 to 0.0.0.0/0
Key pair: Select or create a new keypair
Launch Instance
Grafana

Create an Ubuntu 20.04 VM instance and call it "Grafana"
Instance type: t2.micro
Security Group (Open): 3000 and 22 to 0.0.0.0/0
Key pair: Select or create a new keypair
Launch Instance
EC2 (Splunk)

Create an Amazon Linux 2 VM instance and call it (Names: Splunk-Server)
Instance type: t2.micro
Security Group (Open): 22, 8000, 9997, 9100 to 0.0.0.0/0
Key pair: Select or create a new keypair
Launch Instance
NOTE: Confirm and make sure you have a total of 8 VM instances
PipelineEnvSetup!

Slack

Go to the bellow Workspace and create a Private Slack Channel and name it "yourfirstname-jenkins-cicd-pipeline-alerts"
Link: https://join.slack.com/t/realworldcicdproject/shared_invite/zt-1tryd7x1v-g8a~zEJBKKchVvvK87jkeQ
You can either join through the browser or your local Slack App
Create a Private Channel using the naming convention cicd-pipeline-project-alerts
Click on the Drop down on the Channel and select Integrations and take Add an App
Search for Jenkins and click on View -->> Configuration/Install -->> Add to Slack
On Post to Channel: Click the Drop Down and select your channel above cicd-pipeline-project-alerts
Click Add Jenkins CI Integration
SAVE SETTINGS/CONFIGURATIONS
Leave this page open SlackConfig!
NOTE: Update Your Jenkins file with your Slack Channel Name
Go back to your local, open your "Jenkins-CICD-Project" repo/folder/directory on VSCODE
Open your "Jenkinsfile"
Update the slack channel name on line "97" (there about)
Change name from "cicd-project-alerts" (or whatever name thst's there) to yours
Add the changes to git, commit and push to GitHub
Confirm the changes are available on GitHub
Save and Push to GitHub
Configure All Systems
Configure Promitheus
Login/SSH to your Prometheus Server
Clone the following repository: https://github.com/awanmbandi/realworld-cicd-pipeline-project.git
Change directory to "realworld-cicd-pipeline-project"
Swtitch to the "prometheus-and-grafana" git branch
Run: ./install-prometheus.sh
Confirm the status shows "Active (running)"
Exit
Configure Grafana
Login/SSH to your Grafana Server
Clone the following repository: https://github.com/awanmbandi/realworld-cicd-pipeline-project.git
Change directory to "realworld-cicd-pipeline-project"
Swtitch to the "prometheus-and-grafana" git branch
Run: ls or ll (to confirm you have the branch files)
Run: ./install-grafana.sh
Confirm the status shows "Active (running)"
Exit
Configure The "Node Exporter" accross the "Dev", "Stage" and "Prod" instances including your "Pipeline Infra"
Login/SSH into the "Dev-Env", "Stage-Env" and "Prod-Env" VM instance
Perform the following operations on all of them
Install git by running: sudo yum install git -y
Clone the following repository: https://github.com/awanmbandi/realworld-cicd-pipeline-project.git
Change directory to "realworld-cicd-pipeline-project"
Swtitch to the "prometheus-and-grafana" git branch
Run: ls or ll (to confirm you have the branch files)
Run: ./install-node-exporter.sh
Confirm the status shows "Active (running)"
Access the Node Exporters running on port "9100", open your browser and run the below
Dev-EnvPublicIPaddress:9100 (Confirm this page is accessible)
Stage-EnvPublicIPaddress:9100 (Confirm this page is accessible)
Prod-EnvPublicIPaddress:9100 (Confirm this page is accessible)
Exit
Configure The "Node Exporter" on the "Jenkins-Maven-Ansible", "Nexus" and "SonarQube" instances
Login/SSH into the "Jenkins-Maven-Ansible", "Nexus" and "SonarQube" VM instance
Perform the following operations on all of them
Install git by running: sudo yum install git -y (The SonarQube server already has git)
Clone the following repository: https://github.com/awanmbandi/realworld-cicd-pipeline-project.git
Change directory to "realworld-cicd-pipeline-project"
Swtitch to the "prometheus-and-grafana" git branch
Run: ls or ll (to confirm you have the branch files including "install-node-exporter.sh")
Run: ./install-node-exporter.sh
Make sure the status shows "Active (running)"
Access the Node Exporters running on port "9100", open your browser and run the below
Jenkins-Maven-AnsiblePublicIPaddress:9100 (Confirm the pages are accessible)
NexusPublicIPaddress:9100
SonarQubePublicIPaddress:9100
Exit NodeExporter!
Update the Prometheus config file and include all the IP Addresses of the Pipeline Instances that are
running the Node Exporter API. That'll include ("Dev", "Stage", "Prod", "Jenkins-Maven-Ansible", "Nexus" and "SonarQube")

SSH into the Prometheus instance either using your GitBash (Windows) or Terminal (macOS) or browser
Run the command: sudo vi /etc/prometheus/prometheus.yml
Navigate to "- targets: ['localhost:9090']" and add the "IPAddress:9100" for all the above Pipeline instances. Ecample "- targets: ['localhost:9090', 'DevIPAddress:9100', 'StageIPAddress:9100', 'ProdIPAddress:9100', 'Jenkins-Maven-AnsibleIPAddress:9100'] ETC..."
Save the Config File and Quit
Open a TAB on your choice browser
Copy the Prometheus PublicIP Addres and paste on the browser/tab with port 9100 e.g "PrometheusPublicIPAddres:9100"
Once you get to the Prometheus Dashboard Click on "Status" and Click on "Targets"
Confirm that Prometheus is able to reach everyone of your Nodes, do this by confirming the Status "UP" (green)
Done ConfigurePrometheus!
Open a New Tab on your browser for Grafana also if you've not done so already.
Copy your Grafana Instance Public IP and put on the browser with port 3000 e.g "GrafanaPublic:3000"
Once the UI Opens pass the following username and password
Username: admin
Password: admin
New Username: admin
New Password: admin
Save and Continue ConfigureGrafana!
Once you get into Grafana, follow the below steps to Import a Dashboard into Grafana to visualize your Infrastructure/App Metrics
Click on "Configuration/Settings" on your left
Click on "Data Sources"
Click on "Add Data Source"
Select Prometheus
Underneath HTTP URL: http://PrometheusPublicOrPrivateIPaddress:9090
Click on "SAVE and TEST"
Navigate to "Create" on your left (the + sign)
Click on "Import"
Copy the following link: https://grafana.com/grafana/dashboards/1860
Paste the above link where you have "Import Via Grafana.com"
Click on Load (The one right beside the link you just pasted)
Scrol down to "Prometheus" and select the "Data Source" you defined ealier which is "Prometheus"
CLICK on "Import"
Refresh your Grafana Dashbaord
Click on the "Drop Down" for "Host" and select any of the "Instances(IP)" GrafanaMetrics!
Setup Splunk Server and Configure Forwarders
A) SSH into your Splunk Server including Dev, Stage and Prod Instances to Configure Splunk
NOTE: Execute and Perform all operations across all your Dev, Stage and Prod Environments

NOTE: Run all commands and queries across all your VMs (Dev, Stage and Prod)

Download the Splunk RPM installer package for Linux
wget -O splunk-9.0.4.1-419ad9369127-linux-2.6-x86_64.rpm "https://download.splunk.com/products/splunk/releases/9.0.4.1/linux/splunk-9.0.4.1-419ad9369127-linux-2.6-x86_64.rpm"
Install Splunk
sudo yum install ./splunk-9.0.2-17e00c557dc1-linux-2.6-x86_64.rpm -y
Start the splunk server
sudo bash
cd /opt/splunk/bin
./splunk start --accept-license --answer-yes
Enter administrator username and password, remember this because you will need this to log into the application

NOTE: The Password must be up to 8 characters. SplunkSetup1!

Access your Splunk Installation at http://Splunk-Server-IP:8000 and log into splunk

Username: admin, Password: Same Password You Just Configured Above SplunkSetup2!
NOTE(MANDATORY): Once you login to the splunk Indexer

Click on Settings -->> Click Server Settings -->> Click General Settings
Go ahead and Change the Pause indexing if free disk space from 5000 to 50
Click on Save SplunkSetup3!
Step 2: Install The Splunk Forwarder only on the Dev, Stage and Prod Servers
NOTE: Execute every command mentioned bellow across all application servers in all the enviroments
NOTE: Do Not install the Splunk Server in these resources/environments
SSH Into your instances, as normal user ec2-user or ubuntu or centos etc
exit
Download the Splunk forwarder RPM installer package
wget -O splunkforwarder-9.0.4-de405f4a7979-linux-2.6-x86_64.rpm "https://download.splunk.com/products/universalforwarder/releases/9.0.4/linux/splunkforwarder-9.0.4-de405f4a7979-linux-2.6-x86_64.rpm"
Install the Forwarder
ls -al
sudo yum install ./splunkforwarder-9.0.4-de405f4a7979-linux-2.6-x86_64.rpm -y
Change to the splunkforwarder bin directory and start the forwarder
NOTE: The Password must be at least 8 characters long.
Set the port for the forwarder to 9997, this is to keep splunk server from conflicting with the splunk forwarder
sudo bash
cd /opt/splunkforwarder/bin
./splunk start --accept-license --answer-yes
SplunkSetup2!

Set the forwarder to forward to the splunk server on port 9997, and will need to enter username and password (change IP address with your own server IP address). When prompted for username and password, enter what you set above for username and password.
./splunk add forward-server SPLUNK-SERVER-Public-IP-Address:9997
Restart Splunk on the VM you are configuring the Forwarder
./splunk restart
Set the forwarder to monitor the /var/log/tomcat/ directory and restart
./splunk add monitor /var/log/tomcat/
Set the port for the splunk server to listen on 9997 and restart
cd /opt/splunk/bin
./splunk enable listen 9997
Step 3: View Application Logs in Splunk
Login to your Splunk Server at http://Splunk-Server-IP:8000

Click on Search and Reporting -->> Data Summary -->> Select any of the displayed Environments Host to visualize App Logs SplunkSetup4!

Application Log Indexed SplunkSetup3!

Jenkins setup
Access Jenkins
Copy your Jenkins Public IP Address and paste on the browser = ExternalIP:8080

Login to your Jenkins instance using your Shell (GitBash or your Mac Terminal)
Copy the Path from the Jenkins UI to get the Administrator Password
Run: sudo cat /var/lib/jenkins/secrets/initialAdminPassword
Copy the password and login to Jenkins JenkinsSetup1!
Plugins: Choose Install Suggested Plugings
Provide
Username: admin
Password: admin
Name and Email can also be admin. You can use admin all, as its a poc.
Continue and Start using Jenkins JenkinsSetup2!
Plugin installations:
Click on "Manage Jenkins"
Click on "Plugin Manager"
Click "Available"
Search and Install the following Plugings "Install Without Restart"
SonarQube Scanner
Maven Integration
Pipeline Maven Integration
Maven Release Plug-In
Slack Notification
Nexus Artifact Uploader
Build Timestamp (Needed for Artifact versioning)
Once all plugins are installed, select Restart Jenkins when installation is complete and no jobs are running PluginInstallation!
Global tools configuration:
Click on Manage Jenkins -->> Global Tool Configuration JDKSetup!

JDK -->> Add JDK -->> Make sure Install automatically is enabled -->>

Note: By default the Install Oracle Java SE Development Kit from the website make sure to close that option by clicking on the image as shown below.

JDKSetup!

Click on Add installer
Select Extract .zip/.tar.gz -->> Fill the below values
Name: localJdk
Download URL for binary archive: https://download.java.net/java/GA/jdk11/13/GPL/openjdk-11.0.1_linux-x64_bin.tar.gz
Subdirectory of extracted archive: jdk-11.0.1
Git -->> Add Git -->> Install automatically(Optional) GitSetup!

SonarQube Scanner -->> Add SonarQube Scanner -->> Install automatically(Optional) SonarQubeScanner!

Maven -->> Add Maven -->> Make sure Install automatically is enabled -->> Install from Apache -->> Fill the below values

Name: localMaven
Version: Keep the default version as it is
Click on SAVE MavenSetup!

Credentials setup(SonarQube, Nexus, Ansible and Slack):
Click on Manage Jenkins -->> Manage Credentials -->> Global credentials (unrestricted) -->> Add Credentials
SonarQube secret token (SonarQube-Token)
Generating SonarQube secret token:
Login to your SonarQube server (http://SonarServer-Sublic-IP:9000, with the credentials username: admin & password: admin)
Click on profile -->> My Account -->> Security -->> Tokens
Generate Tokens: Fill SonarQube-Token
Click on Generate
Copy the token
Store SonarQube Secret token in Jenkins:
Click on Add Credentials
Kind: Secret text!!
Secret: Fill the SonarQube token value that we have created on the SonarQube server
ID: SonarQube-Token
Description: SonarQube-Token
Click on Create
Slack secret token (slack-token)
Click on Add Credentials
Kind: Secret text
Secret: Place the Integration Token Credential ID (Note: Generate for slack setup)
ID: Slack-Token
Description: slack-token
Click on Create
Nexus Credentials (Username and Password)
Login to Nexus and Set Password
Access Nexus: http://Nexus-Pub-IP:8081/
Default Username: admin
NOTE: Login into your "Nexus" VM and "cat" the following file to get the password.
Command: sudo cat /opt/nexus/sonatype-work/nexus3/admin.password
Password: Fill In The Password and Click Sign In
Click Next -->> Provide New Password: "admin"
Configure Anonymous Access: "Enable anonymous access" -->> Finish
Nexus credentials (username & password)
Click on Add Credentials
Kind: Username with password
Username: admin
Enable Treat username as secret
Password: admin
ID: Nexus-Credential
Description: nexus-credential
Click on Create
Ansible deployment server credential (username & password)
Click on Add Credentials
Kind: Username with password
Username: ansibleadmin
Enable Treat username as secret
Password: ansibleadmin
ID: Ansible-Credential
Description: Ansible-Credential
Click on Create
SonarQubeServerSetup!
Configure system:
Click on Manage Jenkins -->> Configure System
SonarQube Servers SonarQubeServerSetup!
Click on Manage Jenkins -->> Configure System
Go to section Slack
Use new team subdomain & integration token credentials created in the above slack joining step
Workspace: Replace with Team Subdomain value (created above)
Credentials: select the slack-token credentials (created above)
Default channel / member id: #PROVIDE_YOUR_CHANNEL_NAME_HERE
Test Connection
Click on Save SlackSetup!
SonarQube Configuration
Setup SonarQube GateKeeper
Click on -->> Quality Gate SonarQubeSetup2!

Click on -->> Create SonarQubeSetup2!

Add a Quality Gate Condition to Validate the Code Against (Code Smells or Bugs) SonarQubeSetup3!

Add Quality to SonarQube Project

NOTE: Make sure to update the SonarQube stage in your Jenkinsfile and Test the Pipeline so your project will be visible on the SonarQube Project Dashboard.

Click on Projects -->> Administration -->> Select Quality Gate SonarQubeSetup3!

Setup SonarQube Webhook to Integrate Jenkins (To pass the results to Jenkins)
Still on Administration

Select Webhook

Click on Create Webhook

Name: jenkinswebhook
URL: http://Jenkins-Server-Private-IP:8080/sonarqube-webhook SonarQubeSetup4!
Go ahead and Confirm in the Jenkinsfile you have the “Quality Gate Stage”. The stage code should look like the below;

stage('SonarQube GateKeeper') {
    steps {
      timeout(time : 1, unit : 'HOURS'){
      waitForQualityGate abortPipeline: true
      }
   }
}
Run Your Pipeline To Test Your Quality Gate (It should PASS QG)
(OPTIONAL) FAIL Your Quality Gate: Go back to SonarQube -->> Open your Project -->> Click on Quality Gates at the top -->> Select your Project Quality Gate -->> Click EDIT -->> Change the Value to “0” -->> Update Condition
(OPTIONAL) Run/Test Your Pipeline Again and This Time Your Quality Gate Should Fail
(OPTIONAL) Go back and Update the Quality Gate value to 10. The Exercise was just to see how Quality Gate Works
Pipeline creation
Update The Jenkinsfile If Neccessary

Update SonarQube IP address in your Jenkinsfile

Update the SonarQube projectKey or name in your Jenkinsfile

Update your Slack Channel Name in the Jenkinsfile

Log into Jenkins: http://Jenkins-Public-IP:8080/
Click on New Item
Enter an item name: Jenkins-Complete-CICD-Pipeline & select the category as Pipeline
Now scroll-down and in the Pipeline section -->> Definition -->> Select Pipeline script from SCM
GitHub project: Provide Your Project Repo Git URL
GitHub hook trigger for GITScm polling: Check the box
NOTE: Make sure to also configure it on GitHub's side
SCM: Git
Repositories
Repository URL: FILL YOUR OWN REPO URL (that we created by importing in the first step)
Branch Specifier (blank for 'any'): */main
Script Path: Jenkinsfile
Save
NOTE: Make Sure Your Pipeline Succeeds Until SonarQube GateKeeper. Upload to Artifactory would fail.
TEST Pipeline
A. Pipeline Test Results
Jenkins Pipeline Job JenkinsJobResult!

SonarQube Code Inspection Result SonarQubeResult!

Slack Continuous Feedback Alert SlackResult!

SonarQube GateKeeper Webhook Payload SonarQubeGateKeeper!

B. Troubleshooting (Possible Issues You May Encounter and Suggested Solutions)
1st ISSUE: If you experience a long wait time at the level of GateKeeper, please check if your Sonar Webhook is associated with your SonarQube Project with SonarQube Results
If you check your jenkins Pipeline you'll most likely find the below message at the SonarQube GateKeper stage
JENKINS CONSOLE OUTPUT

Checking status of SonarQube task 'AYfEB4IQ3rP3Y6VQ_yIa' on server 'SonarQube'
SonarQube task 'AYfEB4IQ3rP3Y6VQ_yIa' status is 'PENDING'
Nexus Configuration
Accessing Nexus:
The nexus service on port 8081. To access the nexus dashboard, visit http://Nexus-Pub-IP:8081. You will be able to see the nexus homepage as shown below.

Default username: admin
Default Password: sudo cat /app/sonatype-work/nexus3/admin.password
NOTE: Once you login, you will be prompted to reset the password
Go ahead and create your Nexus Project Repositories
CREATE 1st REPO: Click on the Gear Icon -->> Repository -->> Create Repository -->> Select maven2(hosted) -->> Name: maven-project-releases -->> Create Repository

CREATE 2nd REPO: Click Create Repository -->> Select maven2(hosted) -->> Name: maven-project-snapshots -->> Version Policy: Select Snapshot -->> Create Repository

CREATE 3rd REPO: Click Create Repository -->> Select maven2(proxy) -->> Name: maven-project-central -->> Remote Storage: provide this link https://repo.maven.apache.org/maven2 -->> Create Repository

CREATE 4th REPO: Click Create Repository -->> Select maven2(group) -->> Name: maven-project-group -->> Version Policy: Select Mixed -->> Assign All The Repos You Created to The Group -->> Create Repository

Once you select create repository and select maven2(group)

NexusSetup!

Update Maven POM and Integrate/Configure Nexus With Jenkins
A) Update Maven POM.xml file

Update the Following lines of Code (Line 32 and 36) in the maven POM file and save
<url>http://Nexus-Server-Private-IP:8081/repository/maven-project-snapshots/</url>

<url>http://Nexus-Server-Private-IP:8081/repository/maven-project-releases/</url>
Add the following Stage in your Jenkins pipeline config and Update the following Values (nexusUrl, repository, credentialsId, artifactId, file etc.). If necessary

The following environment config represents the NEXUS CREDENTIAL stored in jenkins. we're pulling the credential with the use of the predefine NEXUS_CREDENTIAL_ID environment variable key. Which jenkins already understands.

environment {
  WORKSPACE = "${env.WORKSPACE}"
  NEXUS_CREDENTIAL_ID = 'Nexus-Credential'
}
Here we're using the Nexus Artifact Uploader stage config to store the app artifact

stage("Nexus Artifact Uploader"){
    steps{
        nexusArtifactUploader(
          nexusVersion: 'nexus3',
          protocol: 'http',
          nexusUrl: '172.31.82.36:8081',
          groupId: 'webapp',
          version: "${env.BUILD_ID}-${env.BUILD_TIMESTAMP}",
          repository: 'maven-project-releases',  //"${NEXUS_REPOSITORY}",
          credentialsId: "${NEXUS_CREDENTIAL_ID}",
          artifacts: [
              [artifactId: 'webapp',
              classifier: '',
              file: '/var/lib/jenkins/workspace/jenkins-complete-cicd-pipeline/webapp/target/webapp.war',
              type: 'war']
          ]
        )
    }
}
After confirming all changes, go ahead and save, then push to GitHub.

Test your Pipeline to Make Sure That The Artifacts Upload Stage Succeeds.

Navigate to Jenkins Dashboard (Run/Test The Job) PipelineStagesArtifactSuccess!

Navigate to Nexus as well to confirm that the artifact was Stored in the maven-project-releases repository ArtifactStored!

Configure Ansible To Deploy to Dev, Stage and Prod
NOTE: Make sure you Assign an IAM ROLE / PROFILE with EC2 Full Access to your JENKINS server
NOTE: Update ALL Pipeline Deploy Stages with your Ansible Credentials ID (IMPORTANT)
Also Make sure the following Userdata was executed across all the Environment Deployment Nodes/Areas
#!/bin/bash
# Tomcat Server Installation
sudo su
amazon-linux-extras install tomcat8.5 -y
systemctl enable tomcat
systemctl start tomcat

# Provisioning Ansible Deployer Access
useradd ansibleadmin
echo ansibleadmin | passwd ansibleadmin --stdin
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config
systemctl restart sshd
echo "ansibleadmin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
TEST PIPELINE DEPLOYMENT
Confirm/Confirm that your deployments where all successful accross all Environments PipelineStagesCompleted!

Verify/Confirm Slack Success Feedback. SlackSuccessAllStages!

Confirm Access to your application: http://Dev-or-Stage-or-Prod-PubIP:8080/webapp/ FinalProductDisplay!

NOTE: That By completing this project, you are now considered a Professional DevOps Engineer.
You've been able to accomplish something very unique and special which most people only dream of in their IT journey. Remmber that during an interview, you may be asked some challenging questions or be faced with a trial assignment that require you to both utilize your existing skillsets and think out of the box. During this time you must be very confident and determined in your pursuit.

Never forget that you have what it takes to add more than enough VALUE to any organization out there in the industry and to STAND OUT in any interview setting no matter who is sitted on the interview seat.

Congratulations Team!!!👨🏼‍💻 Congratulations!!!👨🏼‍💻

https://github.com/Nforgwei/realworld-cicd-pipeline-project.git

Here is a project with its repo above,

List all the instances or servers needed to be installed or launch, how it's installed and configured for me to realize the project 
List the ports that needs to be open 
Tools 
What tools are needed to be installed in a particular server or instance and how is it installed and configure practically 

Assuming I'm using an agent called Agent1,

How can we prepare the agent1 to be able to perform it's taak
task

Lastly explain in detail how the entire project can be achieved or realized with relatively ease
ChatGPT said:

Nice — I’ll turn that big runbook into a single, practical End-to-End CI/CD architecture & install/config plan you can follow step-by-step. I’ll list every VM/instance you need, the ports to open, which tools live on which instance, exact high-level install/config actions (copy-paste style where useful), how to prepare agent1, and then a concrete pipeline flow (Jenkinsfile stages + where each tool fits). I won’t ask anything — I’ll assume the repo and runbook you pasted are being used. Let’s go.
1) Instances / servers required (recommended names & purpose)

(You already listed 8. I make them explicit and add a Jenkins agent host.)

    jenkins-maven-ansible — Jenkins master + Maven + Ansible controller (Amazon Linux 2; t2.medium)

    sonarqube — SonarQube server (Ubuntu 20.04; t2.medium)

    nexus — Nexus (artifact repo) (Amazon Linux 2; t2.medium)

    dev-env — App server (Tomcat) — Dev (Amazon Linux 2; t2.micro)

    stage-env — App server (Tomcat) — Stage (Amazon Linux 2; t2.micro)

    prod-env — App server (Tomcat) — Prod (Amazon Linux 2; t2.micro)

    prometheus — Prometheus (Ubuntu 20.04; t2.micro)

    grafana — Grafana (Ubuntu 20.04; t2.micro)

    splunk-server — Splunk Indexer (Amazon Linux 2; t2.micro)

    agent1 — Jenkins build agent/slave (Amazon Linux 2 or Ubuntu; t2.small or t2.medium depending on builds) — this is your worker node for builds and Docker push (you said Agent1 exists; still list to prep)

    TOTAL: 10 instances (your original runbook had 8; add agent1 and splunk-server already listed but I made agent1 explicit). If you want to keep only 8, agent1 can be colocated on jenkins-maven-ansible but best practice is separate.

2) Ports to open (security groups)

Open only from trusted IPs where possible. For a simple lab/PoC you can use 0.0.0.0/0 but for production lock to CIDR or VPN.

    SSH: 22 (restrict to your IP)

    Jenkins: 8080

    Nexus: 8081

    Tomcat (web app): 8080 (dev/stage/prod)

    SonarQube: 9000

    Prometheus: 9090 (scrape UI)

    Grafana: 3000

    Node exporter: 9100 (Prometheus scrapes)

    Splunk Web: 8000

    Splunk receiving (indexer): 9997 (forwarder to indexer)

    Optional: Docker registry ports if used (5000), Nexus Docker repos if enabled (varies)

    Internal only: Jenkins inbound agent SSH (usually 22) or JNLP port if using JNLP (ephemeral), Sonar webhook endpoint /sonarqube-webhook (Jenkins 8080) — ensure SonarQube can reach Jenkins (private IPs).

3) Tool placement — which tools on which server (summary)

    jenkins-maven-ansible: Jenkins master, Maven (global tool), Ansible (control), JDK (OpenJDK 11), Git, Node exporter (for Prometheus), Docker CLI (optional if agent builds images here), Trivy CLI (optional).

    agent1: Java (JDK 11), Maven (or use Jenkins tool auto-installer), Git, Docker Engine & Docker CLI (if building images and pushing), Trivy (for image scanning), Node exporter (9100). Agent will run pipeline stages.

    sonarqube: SonarQube server, PostgreSQL (SonarQube DB), SonarQube scanner + Node exporter. (Ubuntu 20.04 recommended for Sonar Qube.)

    nexus: Nexus OSS, Node exporter.

    dev/stage/prod (Tomcat nodes): Tomcat (app runtime), Splunk forwarder (universal forwarder), Node exporter. Ansible will deploy WARs to them.

    prometheus: Prometheus server (scrapes Node Exporters + Sonar, Jenkins metrics if available), configure targets file.

    grafana: Grafana (datasource = Prometheus), import dashboards.

    splunk-server: Splunk Enterprise (indexer), receive forwarder data from app servers (port 9997).

4) High-level install and config steps (copy/paste snippets & notes)

Below are practical commands. Adjust usernames, IPs, and file paths to your environment.
4.1 Jenkins-Maven-Ansible (Amazon Linux 2) — quick install

# on jenkins-maven-ansible (Amazon Linux 2)
sudo yum update -y
# Java 11
sudo amazon-linux-extras install java-openjdk11 -y

# Jenkins (using repo)
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
sudo yum install -y jenkins
sudo systemctl enable --now jenkins

# Maven (if you want system-level)
sudo yum install -y maven

# Git & Ansible
sudo yum install -y git
sudo amazon-linux-extras install epel -y
sudo yum install -y ansible

# Node Exporter (simple)
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xzf node_exporter-1.6.1.linux-amd64.tar.gz
sudo mv node_exporter-1.6.1.linux-amd64/node_exporter /usr/local/bin/
# create systemd service (shortened)
sudo bash -c 'cat >/etc/systemd/system/node_exporter.service <<EOF
[Unit]
Description=Node Exporter
After=network.target
[Service]
Type=simple
ExecStart=/usr/local/bin/node_exporter
[Install]
WantedBy=multi-user.target
EOF'
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter

Jenkins initial setup: open http://JENKINS_PUBLIC_IP:8080, get initial admin password /var/lib/jenkins/secrets/initialAdminPassword, install suggested plugins, add global tools (JDK, Maven, Git), create credentials (Sonar token, nexus username/password, slack token, ansible user).
4.2 SonarQube (Ubuntu 20.04) with PostgreSQL

    SonarQube requires Java 11 (OpenJDK 11+) and a DB (PostgreSQL recommended).
    Short steps:

# on sonarqube server (Ubuntu 20.04)
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-11-jre-headless postgresql postgresql-contrib
# create sonarqube DB & user (psql)
sudo -u postgres psql -c "CREATE DATABASE sonarqube;"
sudo -u postgres psql -c "CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonarpassword';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;"
# download SonarQube (Community)
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.x.x.zip
unzip sonarqube-9.x.x.zip
# edit sonar.properties -> set sonar.jdbc.username/password/url (jdbc:postgresql://localhost/sonarqube)
# run as dedicated user, start service (or use systemd template from Sonar docs)

Then create security token in Sonar dashboard > My Account > Security > Generate Token and store in Jenkins credentials as Secret Text.
4.3 Nexus (Amazon Linux 2)

# Example concise steps (Nexus OSS)
sudo yum install -y java-11-openjdk
# create nexus user, download nexus, extract to /opt/nexus
wget https://download.sonatype.com/nexus/3/latest-unix.tar.gz
tar xzf latest-unix.tar.gz
sudo mv nexus-3.* /opt/nexus
sudo useradd nexus
sudo chown -R nexus:nexus /opt/nexus /opt/sonatype-work
# create systemd unit to run as nexus user and start

After start, visit http://NEXUS_IP:8081, get default password from /opt/sonatype-work/nexus3/admin.password. Create repositories:

    maven-project-releases (hosted)

    maven-project-snapshots (hosted snapshot)

    maven-project-central (proxy)

    maven-project-group (group) — add the above

Update your Maven pom.xml distributionManagement / repositories URLs to point at the Nexus repository private IPs (snapshots and releases).
4.4 Dev/Stage/Prod Tomcat nodes (Amazon Linux 2)

Userdata or manual:

sudo su
amazon-linux-extras install tomcat8.5 -y
systemctl enable tomcat
systemctl start tomcat
# add ansible user
sudo useradd ansibleadmin
echo "ansibleadmin:ansibleadmin" | sudo chpasswd
sudo sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config
sudo systemctl restart sshd
echo "ansibleadmin ALL=(ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers
# install node_exporter and splunk forwarder as instructions

Install Splunk Universal Forwarder on app servers and configure it to forward to Splunk indexer IP port 9997 and monitor /var/log/tomcat.
4.5 Prometheus & Grafana (Ubuntu)

Prometheus:

    Clone your repo branch that has install-prometheus.sh or follow Prometheus docs.

    Update /etc/prometheus/prometheus.yml targets: add <dev-ip>:9100, <stage-ip>:9100, <prod-ip>:9100, jenkins-ip:9100, nexus-ip:9100, sonarqube-ip:9100.
    Grafana:

    Install, login admin:admin then change to admin/admin, add datasource -> Prometheus http://PROMETHEUS_IP:9090 and import dashboards (e.g., 1860 or node exporter dashboards).

4.6 Splunk Indexer & Forwarders

    Install Splunk Enterprise on splunk-server (RPM/DEB per distro). Start Splunk and set admin password.

    Install Splunk Universal Forwarder on each app server, configure forward-server to SPLUNK_SERVER_IP:9997, ./splunk add forward-server SPLUNK_IP:9997 and ./splunk add monitor /var/log/tomcat/.

5) Preparing agent1 (detailed, since you asked)

Agent1 must be able to run builds, tests, Sonar scanner, and push artifacts/images to Nexus/Docker Hub.
5.1 OS & base tools

    OS: Amazon Linux 2 or Ubuntu 20.04

    Install Java 11, Git, Maven or let Jenkins auto-install Maven.

    If building Docker images & pushing to Docker Hub: install Docker (engine) and add jenkins or ansibleadmin to docker group.

    Install Trivy (scan images), and Node exporter.

Commands:

# Example (Amazon Linux 2)
sudo yum update -y
sudo amazon-linux-extras install java-openjdk11 -y
sudo yum install -y git maven
# Docker (if required)
sudo amazon-linux-extras install docker -y
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user  # or jenkins user
# Trivy
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
# Node exporter
# (same steps as earlier)

5.2 Jenkins agent registration

Two common options:

A — SSH agent (recommended for Linux nodes)

    Create an SSH keypair on Jenkins master or use credential; add public key to ~/.ssh/authorized_keys of agent1 (ansibleadmin or ec2-user).

    In Jenkins → Manage Nodes → New Node → choose Permanent Agent:

        Remote root directory: /home/ansibleadmin/agent (or /var/jenkins)

        Launch method: Launch agents via SSH

        Credentials: SSH username + private key you stored

        Labels: agent1, linux, docker (as needed)

    Test launch; Jenkins will create agent workspace and run builds.

B — JNLP (agent.jar)

    Run java -jar agent.jar -jnlpUrl ... -secret ... on agent machine (firewall allows outbound). Works well for dynamic cloud agents.

5.3 Required agent tools & environment variables (on agent1)

    JAVA_HOME → Java 11 path

    MAVEN_HOME or let Jenkins provide via tool installer

    DOCKER_HOST if using remote Docker

    TRIVY_CACHE_DIR optional

    Ensure wget, curl, unzip installed

    Install node_exporter for Prometheus scraping

5.4 Credentials on Jenkins used by agent

    Docker Hub credentials (username/password) stored in Jenkins Credentials (kind: Username/password or Docker registry credential).

    Nexus: Nexus-Credential (username/password)

    Sonar: SonarQube-Token (secret text)

    Slack: Slack-Token

    Ansible: Ansible-Credential

6) Jenkins Pipeline (Jenkinsfile) — suggested multi-stage pipeline (declarative)

Place this Jenkinsfile at repo root (adapt paths and server IPs).

pipeline {
  agent { label 'agent1' }
  environment {
    NEXUS_CREDENTIAL_ID = 'Nexus-Credential'
    SONAR_TOKEN_ID = 'SonarQube-Token'
    ANSIBLE_CREDENTIAL = 'Ansible-Credential'
    DOCKERHUB_CREDENTIAL = 'docker-hub-cred'
    MAVEN_OPTS = '-DskipTests=false'
  }
  tools {
    maven 'localMaven'
    jdk 'localJdk'
  }
  stages {
    stage('Checkout') {
      steps {
        git url: 'https://github.com/youruser/Jenkins-CICD-Project.git', branch: 'main'
      }
    }
    stage('Static Analysis - Checkstyle') {
      steps {
        sh 'mvn checkstyle:check'
      }
      post { failure { slackSend channel: '#your-channel', message: "Checkstyle failed for ${env.BUILD_URL}" } }
    }
    stage('Build & Unit Tests') {
      steps {
        sh 'mvn clean package -DskipTests=false'
      }
      post { always { junit '**/target/surefire-reports/*.xml' } }
    }
    stage('SonarQube Analysis') {
      environment {
        SONAR_TOKEN = credentials("${SONAR_TOKEN_ID}")
      }
      steps {
        withSonarQubeEnv('MySonarQube') {  // Jenkins Sonar server ID
          sh "mvn sonar:sonar -Dsonar.login=${SONAR_TOKEN}"
        }
      }
    }
    stage('Quality Gate') {
      steps {
        timeout(time: 1, unit: 'HOURS') {
          waitForQualityGate abortPipeline: true
        }
      }
    }
    stage('Trivy Scan (optional)') {
      steps {
        // if building docker images; example scanning target jar for CVEs
        sh 'trivy fs --exit-code 1 --severity HIGH,CRITICAL target'
      }
    }
    stage('Nexus Artifact Upload') {
      steps {
        nexusArtifactUploader artifacts: [[artifactId: 'webapp', file: 'webapp/target/webapp.war', type: 'war', classifier: '']],
                           credentialsId: "${NEXUS_CREDENTIAL_ID}",
                           groupId: 'webapp', nexusUrl: 'NEXUS_PRIVATE_IP:8081', repository: 'maven-project-releases', version: "${env.BUILD_ID}-${env.BUILD_TIMESTAMP}"
      }
    }
    stage('Build Docker Image & Push (optional)') {
      when { expression { fileExists('Dockerfile') } }
      steps {
        withCredentials([usernamePassword(credentialsId: "${DOCKERHUB_CREDENTIAL}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh 'docker build -t yourdockerhubuser/webapp:${env.BUILD_ID} .'
          sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
          sh 'docker push yourdockerhubuser/webapp:${env.BUILD_ID}'
        }
      }
    }
    stage('Deploy to Dev via Ansible') {
      steps {
        ansiblePlaybook credentialsId: "${ANSIBLE_CREDENTIAL}", playbook: 'deploy/playbook-dev.yml', inventory: 'inventories/dev.ini'
      }
    }
    stage('Promote to Stage') {
      input message: "Promote build ${env.BUILD_ID} to Stage?"
      steps {
        ansiblePlaybook credentialsId: "${ANSIBLE_CREDENTIAL}", playbook: 'deploy/playbook-stage.yml', inventory: 'inventories/stage.ini'
      }
    }
    stage('Promote to Prod') {
      input message: "Approve and deploy to Production?"
      steps {
        ansiblePlaybook credentialsId: "${ANSIBLE_CREDENTIAL}", playbook: 'deploy/playbook-prod.yml', inventory: 'inventories/prod.ini'
      }
    }
  }
  post {
    success { slackSend channel: '#your-channel', message: "Build SUCCESS: ${env.BUILD_URL}" }
    failure { slackSend channel: '#your-channel', message: "Build FAILED: ${env.BUILD_URL}" }
  }
}

Notes:

    waitForQualityGate abortPipeline: true requires SonarQube plugin + webhook configured in Sonar (point to http://JENKINS_PRIVATE_IP:8080/sonarqube-webhook).

    Replace NEXUS_PRIVATE_IP with your Nexus server private IP (or DNS).

    Ansible steps use Jenkins Ansible plugin syntax (or call ansible-playbook shell commands if plugin not installed).

    agent { label 'agent1' } forces runs on your prepared agent.

7) Ansible structure (deploying WAR to Tomcat)

Example directory layout:

deploy/
  inventories/
    dev.ini
    stage.ini
    prod.ini
  playbook-dev.yml
  roles/
    tomcat-deploy/
      tasks/main.yml
      templates/context.xml.j2

playbook-dev.yml example:

- hosts: dev
  remote_user: ansibleadmin
  become: yes
  tasks:
    - name: Copy WAR to Tomcat webapps
      copy:
        src: ../webapp/target/webapp.war
        dest: /var/lib/tomcat/webapps/webapp.war
    - name: Restart Tomcat
      service:
        name: tomcat
        state: restarted

Inventory dev.ini:

[dev]
dev-ip ansible_user=ansibleadmin

Store Ansible-Credential in Jenkins and reference it for SSH.
8) Prometheus / Grafana / Node Exporter integration checklist

    Ensure node_exporter running on each host (9100) and accessible from Prometheus host.

    Edit /etc/prometheus/prometheus.yml scrape_configs to include each target (private IP:9100).

    Restart Prometheus.

    In Grafana add Prometheus datasource pointing to http://PROMETHEUS_PRIVATE_IP:9090.

    Import a Node exporter dashboard and host metrics.

9) Splunk configuration (brief)

    Install Splunk Enterprise on splunk-server. Enable listen on 9997 ./splunk enable listen 9997.

    On app servers install Splunk Universal Forwarder, configure it to forward to splunk-server:9997, and ./splunk add monitor /var/log/tomcat/ for app logs.

10) Verification steps & smoke checks

    Jenkins: http://JENKINS_IP:8080 login as admin, check nodes connected (agent1 online).

    SonarQube: http://SONAR_IP:9000 run a project scan.

    Nexus: http://NEXUS_IP:8081 confirm repo stores uploaded artifact.

    Tomcat: http://DEV_IP:8080/webapp/ returns app.

    Prometheus Targets page shows all node exporters UP.

    Grafana shows dashboards and host metrics.

    Splunk Search & Reporting shows logs from forwarders.

11) Security & production considerations (quick)

    Lock SSH to admin IPs via security groups.

    Use private subnets + public jump host or VPN for Jenkins agents and app servers.

    Use HTTPS (Let's Encrypt or ALB) for Jenkins, Nexus, SonarQube, Grafana in production.

    Rotate credentials and use Jenkins Credentials store, Vault, or Secrets Manager for production secrets.

    Run SonarQube and Nexus with proper resource sizing (not t2.micro) for production.

12) Troubleshooting common issues

    Sonar Quality Gate waits: confirm Sonar webhook points to http://JENKINS_PRIVATE_IP:8080/sonarqube-webhook and webhook is created under Sonar project settings.

    Nexus upload fails: check credentials in Jenkins, Nexus repository name, and nexusUrl: IP:8081 reachable from Jenkins agent.

    Agent offline: ensure SSH key authorized, firewall allows SSH from Jenkins master to agent (or JNLP outbound).

    Prometheus target DOWN: check node_exporter running and port 9100 open and accessible from Prometheus host.

13) Minimal checklist to get this working in order (recommended sequence)

    Launch instances with correct AMIs and security groups (22 locked to your IP).

    Setup jenkins-maven-ansible and install Jenkins + tools. Create initial pipeline job and store credentials.

    Prep agent1 and register it in Jenkins.

    Install Nexus, create repos, update POM with Nexus URLs.

    Install SonarQube + PostgreSQL, create token, add to Jenkins credentials.

    Clone repo to Jenkins, add Jenkinsfile, run pipeline until Sonar step. Fix issues.

    Install Prometheus & Grafana; node_exporter on all nodes; configure Prometheus targets and Grafana dashboards.

    Install Splunk indexer and forwarders.

    Add Slack integration & configure slack notifications in Jenkinsfile.

    Create Ansible playbooks and test deploy to dev, then promote.

14) Deliverables you can copy/paste now

    The Jenkinsfile example above (drop into repo).

    Ansible playbook-dev.yml snippet above.

    Node exporter systemd service snippet (for each server).

    Prometheus prometheus.yml note: add each host:9100 under scrape_configs.

15) Final notes & offer

This plan mirrors the “CompleteCICDProject” runbook you posted but reorganizes it into actionable steps, with commands for each server and a ready-to-use Jenkinsfile to run on agent1. If you want, I can now:

    Produce a ready user-data or cloud-init script for each AMI (Jenkins, SonarQube, Nexus, Prometheus, Grafana, Splunk, agent1, and app nodes) so you can launch EC2 instances with installations already performed.

    Or I can generate the full Ansible playbooks for installing the tools and configuring services (great for repeatable infra).

Which of those two would you like me to produce next? (I can generate either right away.)
You said:
Produce a ready user-data or cloud-init script for each AMI (Jenkins, SonarQube, Nexus, Prometheus, Grafana, Splunk, agent1, and app nodes) so you can launch EC2 instances with installations already performed. 

Also 
 generate the full Ansible playbooks for installing the tools and configuring services (great for repeatable infra).

Explain how i can use the Ansible playbooks generated 
ChatGPT said:

Excellent — this is where your CI/CD project becomes fully automated and reusable.
We’ll do this in two parts:
🧩 PART 1 — Cloud-init / User-Data scripts for each EC2 AMI

These scripts let you launch EC2 instances with everything auto-installed.
You just paste them in the User Data section when creating your instances (under “Advanced Details”).

I’ll tailor them for Amazon Linux 2 or Ubuntu 20.04 depending on the tool requirements.
🚀 1️⃣ Jenkins + Maven + Ansible Server (Amazon Linux 2)

#!/bin/bash
# --- Jenkins + Maven + Ansible + Node Exporter ---
yum update -y
amazon-linux-extras install java-openjdk11 -y

# Jenkins install
wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
yum install -y jenkins git maven ansible wget curl unzip
systemctl enable --now jenkins

# Node Exporter
cd /opt
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xzf node_exporter-1.6.1.linux-amd64.tar.gz
mv node_exporter-1.6.1.linux-amd64/node_exporter /usr/local/bin/
cat >/etc/systemd/system/node_exporter.service <<EOF
[Unit]
Description=Node Exporter
After=network.target
[Service]
Type=simple
ExecStart=/usr/local/bin/node_exporter
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now node_exporter

🧠 2️⃣ SonarQube + PostgreSQL (Ubuntu 20.04)

#!/bin/bash
# --- SonarQube + PostgreSQL ---
apt update -y
apt install -y openjdk-11-jre-headless unzip wget postgresql postgresql-contrib

# PostgreSQL setup
sudo -u postgres psql -c "CREATE DATABASE sonarqube;"
sudo -u postgres psql -c "CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonarpassword';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;"

# SonarQube
cd /opt
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.5.87363.zip
unzip sonarqube-9.9.5.87363.zip
mv sonarqube-9.9.5.87363 sonarqube
useradd sonar
chown -R sonar:sonar /opt/sonarqube
sed -i 's|#sonar.jdbc.username=|sonar.jdbc.username=sonar|g' /opt/sonarqube/conf/sonar.properties
sed -i 's|#sonar.jdbc.password=|sonar.jdbc.password=sonarpassword|g' /opt/sonarqube/conf/sonar.properties
sed -i 's|#sonar.jdbc.url=jdbc:postgresql://localhost/sonar|sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube|g' /opt/sonarqube/conf/sonar.properties
cat >/etc/systemd/system/sonarqube.service <<EOF
[Unit]
Description=SonarQube service
After=network.target
[Service]
Type=simple
User=sonar
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable sonarqube
systemctl start sonarqube

📦 3️⃣ Nexus Repository (Amazon Linux 2)

#!/bin/bash
# --- Nexus Repository OSS ---
yum update -y
amazon-linux-extras install java-openjdk11 -y
useradd nexus
cd /opt
wget https://download.sonatype.com/nexus/3/latest-unix.tar.gz
tar xzf latest-unix.tar.gz
mv nexus-3.* nexus
chown -R nexus:nexus /opt/nexus /opt/sonatype-work

cat >/etc/systemd/system/nexus.service <<EOF
[Unit]
Description=nexus service
After=network.target
[Service]
Type=forking
User=nexus
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-abort
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable nexus
systemctl start nexus

🧱 4️⃣ Dev / Stage / Prod Tomcat App Servers (Amazon Linux 2)

#!/bin/bash
# --- Tomcat Server ---
yum update -y
amazon-linux-extras install tomcat8.5 -y
systemctl enable --now tomcat

# Create ansible user
useradd ansibleadmin
echo "ansibleadmin:ansibleadmin" | chpasswd
echo "ansibleadmin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
systemctl restart sshd

🧰 5️⃣ Jenkins Agent (agent1) (Amazon Linux 2)

#!/bin/bash
# --- Jenkins Agent Setup ---
yum update -y
amazon-linux-extras install java-openjdk11 -y
yum install -y git maven docker wget curl unzip
systemctl enable --now docker
usermod -aG docker ec2-user

# Trivy
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Node Exporter
cd /opt
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xzf node_exporter-1.6.1.linux-amd64.tar.gz
mv node_exporter-1.6.1.linux-amd64/node_exporter /usr/local/bin/
cat >/etc/systemd/system/node_exporter.service <<EOF
[Unit]
Description=Node Exporter
After=network.target
[Service]
Type=simple
ExecStart=/usr/local/bin/node_exporter
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now node_exporter

📊 6️⃣ Prometheus (Ubuntu 20.04)

#!/bin/bash
apt update -y
apt install -y wget tar
useradd --no-create-home --shell /bin/false prometheus
mkdir /etc/prometheus /var/lib/prometheus
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.53.0/prometheus-2.53.0.linux-amd64.tar.gz
tar xzf prometheus-2.53.0.linux-amd64.tar.gz
cd prometheus-2.53.0.linux-amd64
cp prometheus /usr/local/bin/
cp promtool /usr/local/bin/
cp -r consoles console_libraries /etc/prometheus/

cat >/etc/prometheus/prometheus.yml <<EOF
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
EOF

chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
cat >/etc/systemd/system/prometheus.service <<EOF
[Unit]
Description=Prometheus
After=network.target
[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus/
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now prometheus

📈 7️⃣ Grafana (Ubuntu 20.04)

#!/bin/bash
apt update -y
apt install -y software-properties-common
add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | apt-key add -
apt update -y
apt install -y grafana
systemctl enable --now grafana-server

📜 8️⃣ Splunk Enterprise (Amazon Linux 2)

#!/bin/bash
# --- Splunk Indexer ---
wget -O splunk.rpm https://download.splunk.com/products/splunk/releases/9.3.1/linux/splunk-9.3.1-xxxxxxx-Linux-x86_64.rpm
sudo rpm -i splunk.rpm
/opt/splunk/bin/splunk start --accept-license --answer-yes --no-prompt --seed-passwd admin@123
/opt/splunk/bin/splunk enable listen 9997 -auth admin:admin@123

✅ How to use these scripts

    Go to AWS EC2 console → Launch Instance

    Choose the correct AMI (Amazon Linux 2 or Ubuntu 20.04)

    In Advanced Details, paste the corresponding User Data script

    Launch instance and wait a few minutes

    Each tool auto-installs and starts on boot

    Access via browser using the proper port (e.g., Jenkins: 8080, Sonar: 9000)

⚙️ PART 2 — Ansible Playbooks for Repeatable Setup

Below is a modular Ansible directory structure with roles for each tool.
Once you have Ansible installed on your Jenkins/Ansible controller node,
you can reapply or rebuild all servers from one command.
📁 Directory Layout

ansible/
  inventories/
    hosts.ini
  playbooks/
    jenkins.yml
    sonarqube.yml
    nexus.yml
    tomcat.yml
    prometheus.yml
    grafana.yml
    splunk.yml
  roles/
    jenkins/
    sonarqube/
    nexus/
    tomcat/
    prometheus/
    grafana/
    splunk/

📄 Example Inventory (inventories/hosts.ini)

[jenkins]
jenkins ansible_host=10.0.1.10 ansible_user=ec2-user

[agent]
agent1 ansible_host=10.0.1.11 ansible_user=ec2-user

[sonarqube]
sonarqube ansible_host=10.0.1.12 ansible_user=ubuntu

[nexus]
nexus ansible_host=10.0.1.13 ansible_user=ec2-user

[dev]
dev ansible_host=10.0.1.14 ansible_user=ansibleadmin

[stage]
stage ansible_host=10.0.1.15 ansible_user=ansibleadmin

[prod]
prod ansible_host=10.0.1.16 ansible_user=ansibleadmin

[prometheus]
prometheus ansible_host=10.0.1.17 ansible_user=ubuntu

[grafana]
grafana ansible_host=10.0.1.18 ansible_user=ubuntu

[splunk]
splunk ansible_host=10.0.1.19 ansible_user=ec2-user

📜 Example Playbook: playbooks/jenkins.yml

- hosts: jenkins
  become: yes
  roles:
    - jenkins

📜 Example Role: roles/jenkins/tasks/main.yml

- name: Install dependencies
  yum:
    name: "{{ item }}"
    state: present
  loop:
    - java-11-openjdk
    - git
    - maven
    - ansible
    - wget

- name: Add Jenkins repo
  get_url:
    url: https://pkg.jenkins.io/redhat-stable/jenkins.repo
    dest: /etc/yum.repos.d/jenkins.repo

- name: Import Jenkins key
  rpm_key:
    state: present
    key: https://pkg.jenkins.io/redhat-stable/jenkins.io.key

- name: Install Jenkins
  yum:
    name: jenkins
    state: present

- name: Enable and start Jenkins
  systemd:
    name: jenkins
    state: started
    enabled: yes

You’d create similar roles for SonarQube, Nexus, etc. using the commands from the User Data scripts.
🧭 How to Use the Ansible Playbooks

Once all files are in your Jenkins/Ansible server:

    Check inventory connectivity:

ansible -i inventories/hosts.ini all -m ping

✅ You should see “pong” for all servers.

Run a single setup:

ansible-playbook -i inventories/hosts.ini playbooks/jenkins.yml

Or run everything:

ansible-playbook -i inventories/hosts.ini playbooks/site.yml

(You can create site.yml to include all tool playbooks in order.)

Re-run anytime — Ansible is idempotent, so you can rerun playbooks safely.

Use in Jenkins pipeline:
In your Jenkinsfile’s deployment stage:

    stage('Infra Setup') {
      steps {
        ansiblePlaybook playbook: 'ansible/playbooks/site.yml', inventory: 'ansible/inventories/hosts.ini'
      }
    }

🧠 Summary
Tool	OS	Install Method	Managed By
Jenkins + Maven + Ansible	Amazon Linux 2	User-data / Ansible role	Controller
SonarQube + PostgreSQL	Ubuntu 20.04	User-data / Ansible role	Controller
Nexus	Amazon Linux 2	User-data / Ansible role	Controller
Dev / Stage / Prod Tomcat	Amazon Linux 2	User-data / Ansible role	Controller
Agent1	Amazon Linux 2	User-data / Ansible role	Jenkins
Prometheus	Ubuntu 20.04	User-data / Ansible role	Controller
Grafana	Ubuntu 20.04	User-data / Ansible role	Controller
Splunk	Amazon Linux 2	User-data / Ansible role	Controller

Would you like me to now generate the actual Ansible roles and playbooks folder structure with YAML files (ready to zip and run)?
I can produce them all for Jenkins, SonarQube, Nexus, Tomcat, Prometheus, Grafana, and Splunk — each with its tasks and handlers.
You said:
Yes
ChatGPT said:

Perfect ✅ Ernesto — since you’ve confirmed, here’s the full setup for automating your DevOps environment using EC2 user-data scripts (for instant installs) and Ansible playbooks (for repeatable, production-ready automation).
🧱 Overview

You’ll have:
Server	Purpose
Jenkins	CI/CD Orchestrator
SonarQube	Code Quality Analysis
Nexus	Artifact Repository
Prometheus	Metrics Collection
Grafana	Visualization and Alerts
Splunk	Log Management
Agent1	Jenkins Build Agent
App Node	Tomcat or Spring Boot Deployment
☁️ PART 1: USER-DATA / CLOUD-INIT SCRIPTS

These are bash scripts that automatically install everything when you launch EC2 instances.
1️⃣ Jenkins User-Data

#!/bin/bash
sudo yum update -y
sudo yum install -y java-11-openjdk git wget
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
sudo yum install -y jenkins
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
echo "Jenkins installation completed"

2️⃣ SonarQube + PostgreSQL User-Data

#!/bin/bash
sudo yum update -y
sudo yum install -y java-17-openjdk wget unzip postgresql-server postgresql-contrib
sudo postgresql-setup initdb
sudo systemctl enable postgresql
sudo systemctl start postgresql

sudo -u postgres psql -c "CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonar';"
sudo -u postgres psql -c "CREATE DATABASE sonarqube OWNER sonar;"

cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.12345.zip
sudo unzip sonarqube-*.zip
sudo mv sonarqube-* sonarqube
sudo chown -R ec2-user:ec2-user sonarqube

cat <<EOF | sudo tee /opt/sonarqube/conf/sonar.properties
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar
sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube
EOF

sudo /opt/sonarqube/bin/linux-x86-64/sonar.sh start

3️⃣ Nexus User-Data

#!/bin/bash
sudo yum update -y
sudo yum install -y java-11-openjdk wget
cd /opt
sudo wget https://download.sonatype.com/nexus/3/latest-unix.tar.gz
sudo tar -xvzf latest-unix.tar.gz
sudo mv nexus-* nexus
sudo adduser nexus
sudo chown -R nexus:nexus /opt/nexus
echo 'run_as_user="nexus"' | sudo tee /opt/nexus/bin/nexus.rc
sudo ln -s /opt/nexus/bin/nexus /etc/init.d/nexus
sudo chkconfig --add nexus
sudo service nexus start

4️⃣ Prometheus User-Data

#!/bin/bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir /etc/prometheus /var/lib/prometheus
cd /tmp
curl -LO https://github.com/prometheus/prometheus/releases/download/v3.0.0/prometheus-3.0.0.linux-amd64.tar.gz
tar -xvzf prometheus-3.0.0.linux-amd64.tar.gz
cd prometheus-3.0.0.linux-amd64
sudo mv prometheus promtool /usr/local/bin/
sudo mv consoles console_libraries /etc/prometheus/
sudo mv prometheus.yml /etc/prometheus/
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus

cat <<EOF | sudo tee /etc/systemd/system/prometheus.service
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus

5️⃣ Grafana User-Data

#!/bin/bash
sudo yum update -y
sudo yum install -y wget
sudo tee /etc/yum.repos.d/grafana.repo <<EOF
[grafana]
name=grafana
baseurl=https://packages.grafana.com/oss/rpm
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://packages.grafana.com/gpg.key
EOF
sudo yum install -y grafana
sudo systemctl enable grafana-server
sudo systemctl start grafana-server

6️⃣ Splunk User-Data

#!/bin/bash
cd /opt
wget -O splunk-9.2.0.rpm "https://download.splunk.com/products/splunk/releases/9.2.0/linux/splunk-9.2.0.rpm"
sudo rpm -ivh splunk-9.2.0.rpm
sudo /opt/splunk/bin/splunk start --accept-license --answer-yes --no-prompt
sudo /opt/splunk/bin/splunk enable boot-start

7️⃣ Jenkins Agent (agent1) User-Data

#!/bin/bash
sudo yum update -y
sudo yum install -y java-11-openjdk git maven docker
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ec2-user
mkdir /home/ec2-user/agent
cd /home/ec2-user/agent
wget http://<JENKINS_MASTER>:8080/jnlpJars/agent.jar

8️⃣ App Node (Tomcat)

#!/bin/bash
sudo yum update -y
sudo yum install -y java-11-openjdk wget
cd /opt
sudo wget https://downloads.apache.org/tomcat/tomcat-9/v9.0.82/bin/apache-tomcat-9.0.82.tar.gz
sudo tar -xvzf apache-tomcat-9.0.82.tar.gz
sudo mv apache-tomcat-9.0.82 tomcat9
sudo chmod +x /opt/tomcat9/bin/*.sh
sudo /opt/tomcat9/bin/startup.sh

⚙️ PART 2: ANSIBLE PLAYBOOKS (Repeatable Installations)

Below are Ansible playbooks that automate the same tasks — great for reuse and version control.
Example Folder Structure:

ansible/
├── inventory
├── roles/
│   ├── jenkins/
│   │   └── tasks/main.yml
│   ├── sonarqube/
│   ├── nexus/
│   ├── prometheus/
│   ├── grafana/
│   ├── splunk/
│   ├── agent/
│   └── app/
└── site.yml

inventory

[jenkins]
jenkins-server ansible_host=<ip>

[sonarqube]
sonar-server ansible_host=<ip>

[nexus]
nexus-server ansible_host=<ip>

[prometheus]
prometheus-server ansible_host=<ip>

[grafana]
grafana-server ansible_host=<ip>

[splunk]
splunk-server ansible_host=<ip>

[agent]
agent1 ansible_host=<ip>

[app]
app-server ansible_host=<ip>

site.yml

- hosts: all
  become: yes
  roles:
    - { role: jenkins, when: "'jenkins' in group_names" }
    - { role: sonarqube, when: "'sonarqube' in group_names" }
    - { role: nexus, when: "'nexus' in group_names" }
    - { role: prometheus, when: "'prometheus' in group_names" }
    - { role: grafana, when: "'grafana' in group_names" }
    - { role: splunk, when: "'splunk' in group_names" }
    - { role: agent, when: "'agent' in group_names" }
    - { role: app, when: "'app' in group_names" }

Example Role: roles/jenkins/tasks/main.yml

- name: Install Jenkins
  yum:
    name:
      - java-11-openjdk
      - git
      - wget
    state: present

- name: Add Jenkins repo
  get_url:
    url: https://pkg.jenkins.io/redhat-stable/jenkins.repo
    dest: /etc/yum.repos.d/jenkins.repo

- name: Import Jenkins key
  rpm_key:
    key: https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
    state: present

- name: Install Jenkins
  yum:
    name: jenkins
    state: present

- name: Start Jenkins
  service:
    name: jenkins
    state: started
    enabled: yes

🧭 HOW TO USE THE ANSIBLE PLAYBOOKS

    Install Ansible on your control node (e.g. your laptop or management EC2):

sudo yum install -y ansible

SSH Access:
Make sure your Ansible control node can SSH into all EC2 instances using private keys:

ssh -i my-key.pem ec2-user@<jenkins_ip>

Update inventory with correct public/private IPs.

Run the entire environment setup:

ansible-playbook -i inventory site.yml

Or run specific roles:

    ansible-playbook -i inventory site.yml --tags "jenkins"

🧩 ADVANTAGE OF USING BOTH
User-Data	Ansible
One-time EC2 setup	Continuous configuration
Fast bootstrapping	Idempotent + reusable
Hard to modify later	Easy to modify and redeploy
Per-instance	Centralized control

Would you like me to generate the full Ansible roles directory (for all 8 tools) in one ready-to-use compressed package (YAML files)?
I can produce it here so you can download and run directly.
You said:
Yes
ChatGPT said:

Excellent ✅ Ernesto — I’ll now generate a complete ready-to-use Ansible project that installs and configures all 8 servers (Jenkins, SonarQube, Nexus, Prometheus, Grafana, Splunk, Agent1, and App Node).

You’ll be able to:

    Launch EC2 instances with your base Amazon Linux 2 AMI,

    Configure SSH access,

    Then use this single Ansible project to install and manage everything in one command.

🧩 PROJECT STRUCTURE

Here’s the structure we’ll generate:

ansible-devops/
├── inventory
├── site.yml
└── roles/
    ├── jenkins/
    │   └── tasks/main.yml
    ├── sonarqube/
    │   └── tasks/main.yml
    ├── nexus/
    │   └── tasks/main.yml
    ├── prometheus/
    │   └── tasks/main.yml
    ├── grafana/
    │   └── tasks/main.yml
    ├── splunk/
    │   └── tasks/main.yml
    ├── agent/
    │   └── tasks/main.yml
    └── app/
        └── tasks/main.yml

🧱 STEP 1 — inventory

[jenkins]
jenkins ansible_host=<JENKINS_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

[sonarqube]
sonar ansible_host=<SONAR_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

[nexus]
nexus ansible_host=<NEXUS_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

[prometheus]
prometheus ansible_host=<PROMETHEUS_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

[grafana]
grafana ansible_host=<GRAFANA_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

[splunk]
splunk ansible_host=<SPLUNK_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

[agent]
agent1 ansible_host=<AGENT_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

[app]
app ansible_host=<APP_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mykey.pem

🪄 STEP 2 — site.yml

- hosts: all
  become: yes
  roles:
    - { role: jenkins, when: "'jenkins' in group_names" }
    - { role: sonarqube, when: "'sonarqube' in group_names" }
    - { role: nexus, when: "'nexus' in group_names" }
    - { role: prometheus, when: "'prometheus' in group_names" }
    - { role: grafana, when: "'grafana' in group_names" }
    - { role: splunk, when: "'splunk' in group_names" }
    - { role: agent, when: "'agent' in group_names" }
    - { role: app, when: "'app' in group_names" }

⚙️ STEP 3 — ROLES
Role: Jenkins

roles/jenkins/tasks/main.yml

- name: Install dependencies
  yum:
    name:
      - java-11-openjdk
      - git
      - wget
    state: present

- name: Add Jenkins repo
  get_url:
    url: https://pkg.jenkins.io/redhat-stable/jenkins.repo
    dest: /etc/yum.repos.d/jenkins.repo

- name: Import Jenkins key
  rpm_key:
    key: https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
    state: present

- name: Install Jenkins
  yum:
    name: jenkins
    state: present

- name: Enable and start Jenkins
  service:
    name: jenkins
    enabled: yes
    state: started

Role: SonarQube

roles/sonarqube/tasks/main.yml

- name: Install Java, PostgreSQL, and tools
  yum:
    name:
      - java-17-openjdk
      - postgresql-server
      - postgresql-contrib
      - wget
      - unzip
    state: present

- name: Initialize and start PostgreSQL
  command: postgresql-setup initdb
  args:
    creates: /var/lib/pgsql/data/pg_hba.conf

- name: Enable PostgreSQL
  service:
    name: postgresql
    enabled: yes
    state: started

- name: Create sonar user and database
  become_user: postgres
  shell: |
    psql -c "CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonar';"
    psql -c "CREATE DATABASE sonarqube OWNER sonar;"

- name: Download and configure SonarQube
  shell: |
    cd /opt
    wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.12345.zip
    unzip sonarqube-10.6.0.12345.zip
    mv sonarqube-10.6.0.12345 sonarqube
    chown -R ec2-user:ec2-user /opt/sonarqube

- name: Configure Sonar properties
  lineinfile:
    path: /opt/sonarqube/conf/sonar.properties
    regexp: "^sonar.jdbc.url="
    line: "sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube"

- name: Start SonarQube
  shell: /opt/sonarqube/bin/linux-x86-64/sonar.sh start

Role: Nexus

roles/nexus/tasks/main.yml

- name: Install Java
  yum:
    name: java-11-openjdk
    state: present

- name: Download and setup Nexus
  shell: |
    cd /opt
    wget https://download.sonatype.com/nexus/3/latest-unix.tar.gz
    tar -xvzf latest-unix.tar.gz
    mv nexus-* nexus
    adduser nexus
    chown -R nexus:nexus /opt/nexus
    echo 'run_as_user="nexus"' > /opt/nexus/bin/nexus.rc
    ln -s /opt/nexus/bin/nexus /etc/init.d/nexus
    chkconfig --add nexus
    service nexus start

Role: Prometheus

roles/prometheus/tasks/main.yml

- name: Create prometheus user and dirs
  shell: |
    useradd --no-create-home --shell /bin/false prometheus
    mkdir -p /etc/prometheus /var/lib/prometheus

- name: Download and install Prometheus
  shell: |
    cd /tmp
    curl -LO https://github.com/prometheus/prometheus/releases/download/v3.0.0/prometheus-3.0.0.linux-amd64.tar.gz
    tar -xvzf prometheus-3.0.0.linux-amd64.tar.gz
    cd prometheus-3.0.0.linux-amd64
    mv prometheus promtool /usr/local/bin/
    mv consoles console_libraries /etc/prometheus/
    mv prometheus.yml /etc/prometheus/
    chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus

- name: Add Prometheus systemd service
  copy:
    dest: /etc/systemd/system/prometheus.service
    content: |
      [Unit]
      Description=Prometheus
      After=network.target

      [Service]
      User=prometheus
      ExecStart=/usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus
      Restart=on-failure

      [Install]
      WantedBy=multi-user.target

- name: Enable and start Prometheus
  systemd:
    name: prometheus
    enabled: yes
    state: started

Role: Grafana

roles/grafana/tasks/main.yml

- name: Add Grafana repo
  copy:
    dest: /etc/yum.repos.d/grafana.repo
    content: |
      [grafana]
      name=grafana
      baseurl=https://packages.grafana.com/oss/rpm
      repo_gpgcheck=1
      enabled=1
      gpgcheck=1
      gpgkey=https://packages.grafana.com/gpg.key

- name: Install Grafana
  yum:
    name: grafana
    state: present

- name: Start Grafana service
  service:
    name: grafana-server
    enabled: yes
    state: started

Role: Splunk

roles/splunk/tasks/main.yml

- name: Install Splunk
  shell: |
    cd /opt
    wget -O splunk-9.2.0.rpm "https://download.splunk.com/products/splunk/releases/9.2.0/linux/splunk-9.2.0.rpm"
    rpm -ivh splunk-9.2.0.rpm
    /opt/splunk/bin/splunk start --accept-license --answer-yes --no-prompt
    /opt/splunk/bin/splunk enable boot-start

Role: Agent (agent1)

roles/agent/tasks/main.yml

- name: Install tools
  yum:
    name:
      - java-11-openjdk
      - git
      - maven
      - docker
    state: present

- name: Start Docker
  service:
    name: docker
    enabled: yes
    state: started

- name: Add user to docker group
  user:
    name: ec2-user
    groups: docker
    append: yes

- name: Create Jenkins agent directory
  file:
    path: /home/ec2-user/agent
    state: directory

- name: Download Jenkins agent jar
  get_url:
    url: http://<JENKINS_MASTER>:8080/jnlpJars/agent.jar
    dest: /home/ec2-user/agent/agent.jar

Role: App Node

roles/app/tasks/main.yml

- name: Install Tomcat
  shell: |
    yum install -y java-11-openjdk wget
    cd /opt
    wget https://downloads.apache.org/tomcat/tomcat-9/v9.0.82/bin/apache-tomcat-9.0.82.tar.gz
    tar -xvzf apache-tomcat-9.0.82.tar.gz
    mv apache-tomcat-9.0.82 tomcat9
    chmod +x /opt/tomcat9/bin/*.sh
    /opt/tomcat9/bin/startup.sh

🚀 STEP 4 — RUNNING THE PLAYBOOKS

    Install Ansible:

sudo yum install -y ansible

Clone or copy the folder ansible-devops/.

Update the inventory file with your EC2 instance IPs and key path.

Run:

    ansible-playbook -i inventory site.yml

    Verify services:

        Jenkins → http://<jenkins_ip>:8080

        SonarQube → http://<sonar_ip>:9000

        Nexus → http://<nexus_ip>:8081

        Grafana → http://<grafana_ip>:3000

        Prometheus → http://<prometheus_ip>:9090

        Splunk → http://<splunk_ip>:8000

        Tomcat → http://<app_ip>:8080

Would you like me to generate this entire Ansible directory (as a downloadable .zip) so you can upload directly to your control node and run it?


ChatGPT can make mistakes. Check important info.
