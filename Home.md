# Assignment #1: 
Q1: Virtualization 8M
1.Download and install Virtual Box 2M

![image](https://github.com/Akashastro/73772114104/assets/147330299/dac8e806-f94e-4ec3-b3ad-4feaa89f3501)


2.Download the Ubuntu VM from osboxes.org (https://www.osboxes.org/) 2M
a.Image: Ubuntu 23.10 Mantic Minotaur
b.Type: VirtualBox (VDI) 64bit

1)Visit [osboxes.org](https://www.osboxes.org/).
2)Navigate to the "Ubuntu" section.
3)Download the Ubuntu 23.10 Mantic Minotaur VirtualBox (VDI) image.

3.Import the Ubuntu VM in the virtual box by creating a new VM 3M
![image](https://github.com/Akashastro/73772114104/assets/147330299/229f3db1-ec27-48bf-8d27-f24797d538ec)

4.Take the screenshot of the login screen of the Ubuntu OS.  1M
![Screenshot 2023-12-07 101300](https://github.com/Akashastro/73772114104/assets/147330299/30bbc60c-8592-4160-bbff-f7b29ffde464)


Q2: Git + GitHub 8M
1.Install Git in the Ubuntu VM and take the screenshot of git version that you have installed. 1M
![Screenshot 2023-12-07 101528](https://github.com/Akashastro/73772114104/assets/147330299/e644ce2b-d627-4e27-8334-993cf00ef826)

2.Create GitHub account with personal mail ID. 1M
![Screenshot 2023-12-07 110851](https://github.com/Akashastro/73772114104/assets/147330299/b7224031-267d-4803-a109-8ba69e22f19b)

3.Create a remote repo in Github account with the name as register_number. 1M
![Screenshot (58)](https://github.com/Akashastro/73772114104/assets/147330299/2a3a4155-06b7-4b9a-a88b-2aa64af3ff12)

4.Create a file with in the format register_number.txt: 1M
a.Name:
b.Department:
c.Year:
d.Register Number:
e.Area of Interest:
5.Add the file to the staging area. 1M
6.Commit the file to the repo. 1M
7.Push the file to the remote repo. 1M
8.Add the screenshot for each step in GitHub Wiki with the topics and commands. 1M
![Screenshot (58)](https://github.com/Akashastro/73772114104/assets/147330299/6478d299-278e-4dea-bc43-c8b9faf097a1)

Q3: Jenkins 8M
1.Download and install Jenkins in the Ubuntu VM 2M
2.Configure Jenkins with the user name of your register number and take the screenshot of the homepage 3M
3.Create a freestyle project with the name of REGISTER_NUMBER_CI_JOB to display your register number using echo command 2M
4.Add the screenshot for each step in GitHub Wiki with the topics and commands. 1M
Update package list sudo apt update

Install Java Development Kit (JDK) sudo apt install openjdk-8-jdk -y

Import the GPG keys of the Jenkins repository wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -

Add the Jenkins repository to the system sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

Update the package list again sudo apt update

Install Jenkins sudo apt install jenkins -y

Start Jenkins service sudo systemctl start jenkins

Enable Jenkins to start on boot sudo systemctl enable jenkins
![image](https://github.com/Akashastro/73772114104/assets/147330299/07accb2a-530e-4022-a914-e56e3fab7f3c)

Q4: Create react app 8M
1.Create a basic react app 2M
2.Edit the app to display the below mentioned details: 2M
a.Name:
b.Department:
c.Year:
d.Register Number:
e.Area of Interest:
3.Test the app locally and take the screenshot 1M
4.Deploy the same app in Github Pages 2M
5.Add the screenshot for each step in GitHub Wiki with the topics and commands 1M
![Screenshot (60)](https://github.com/Akashastro/73772114104/assets/147330299/273d2162-1d90-407d-9452-a568175c63fc)
![Screenshot (61)](https://github.com/Akashastro/73772114104/assets/147330299/b149a5bf-ec94-460b-a3ab-52701f8b6d32)

Q5: Deploy the app in Github Pages via Jenkins 9M
1.Create a new freestyle job in Jenkins with the name of REGISTER_NUMBER_REACT_JOB 3M
2.Automate the deployment of above created code in this job. The job should be successfully executed 3M
3.Add the screenshot for each step in GitHub Wiki with the topics and commands 3M
![image](https://github.com/Akashastro/73772114104/assets/147330299/84b9c4f9-88c3-4a14-b332-c2064d363af3)

Assignment #2: 


Q1: Configuration Management | Ansible 8M
1.Download and install Ansible in the Ubuntu VM 1M
2.Write a playbook to perform the below mentioned things: 5M
a.Create a file named Registration_Number.txt 
b.Create a file named Registration_Number
c.Install the package called tree
3.Commit the Ansible playbook to GitHub repo 1M
4.Document all the steps with screenshots in GitHub Wiki 1M
![Screenshot 2023-12-27 200524](https://github.com/Akashastro/73772114104/assets/147330299/6d4972fd-860c-4289-a72a-7935dc0171b1)

Q2: Containerization and Orchestration | Docker 7M
1.Download and install Docker in the Ubuntu VM 1M
2.Create an account in DockerHub with the personal email ID 1M
3.Do the following things in the Docker: 4M
a.Pull the image called alpine
b.Tag the alpine image with your register_number
c.Push the new image to the dockerhub
4.Document all the steps with screenshots in GitHub Wiki 1M

Update package list sudo apt update

Install prerequisites sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

Add Docker's GPG key curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

Add Docker repository echo "deb [signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

Install Docker sudo apt update sudo apt install docker-ce docker-ce-cli containerd.io -y

Start Docker service sudo systemctl start docker

Enable Docker to start on boot sudo systemctl enable docker
![image](https://github.com/Akashastro/73772114104/assets/147330299/8bb65c4c-51a9-4364-92a8-56621febea4f)

Q3: Prometheus 5M
1.Download and install Prometheus in the Ubuntu VM 1M
![image](https://github.com/Akashastro/73772114104/assets/147330299/3755bd2f-891e-4744-8def-31d3fc3158b3)

2.Configure Prometheus to scrape basic metrics from the machine itself. 1M
![image](https://github.com/Akashastro/73772114104/assets/147330299/2c5888e9-b179-435b-9db7-22515d04f18b)

3.Confirm that Prometheus is up and running by accessing its web interface 1M
![image](https://github.com/Akashastro/73772114104/assets/147330299/eacf8ce5-6cd1-4c12-a346-af8a5f412abd)

4.Check the "Targets" page to ensure that Prometheus is successfully scraping metrics. 1M
5.Document all the steps in GitHub Wiki 1M
Screenshots added successfully

Q4: Grafana 5M
1.Download and install Grafana in the Ubuntu VM 1M
![image](https://github.com/Akashastro/73772114104/assets/147330299/bdc91409-471b-49e3-92ba-0e589bb4dc4b)

2.Configure Prometheus as a data source in Grafana. 1M
![image](https://github.com/Akashastro/73772114104/assets/147330299/ba5f7a00-2372-434b-995a-7f3d450ce0e8)

3.Create a simple Grafana dashboard that visualizes metrics collected by Prometheus 2M
![image](https://github.com/Akashastro/73772114104/assets/147330299/215bdf86-9e9f-4a1c-b8a9-e7832a3e6f0d)

![image](https://github.com/Akashastro/73772114104/assets/147330299/6985629a-fd43-44f7-b8f1-08060e9a3eeb)


4.Document all the steps in GitHub Wiki 1M
Screenshot added successfully

 Dev.to Post: 4M


