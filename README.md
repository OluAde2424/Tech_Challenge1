<<<<<<< HEAD
# Overview
This repository contains a React frontend, and an Express backend that the frontend connects to.

# Objective
Deploy the frontend and backend to somewhere publicly accessible over the internet. The AWS Free Tier should be more than sufficient to run this project, but you may use any platform and tooling you'd like for your solution.

Fork this repo as a base. You may change any code in this repository to suit the infrastructure you build in this code challenge.

# Submission
1. A github repo that has been forked from this repo with all your code.
2. Modify this README file with instructions for:
* Any tools needed to deploy your infrastructure
* All the steps needed to repeat your deployment process
* URLs to the your deployed frontend.

# Evaluation
You will be evaluated on the ease to replicate your infrastructure. This is a combination of quality of the instructions, as well as any scripts to automate the overall setup process.

# Setup your environment
Install nodejs. Binaries and installers can be found on nodejs.org.
https://nodejs.org/en/download/

For macOS or Linux, Nodejs can usually be found in your preferred package manager.
https://nodejs.org/en/download/package-manager/

Depending on the Linux distribution, the Node Package Manager `npm` may need to be installed separately.

# Running the project
The backend and the frontend will need to run on separate processes. The backend should be started first.
```
cd backend
npm ci
npm start
```
The backend should response to a GET request on `localhost:8080`.

With the backend started, the frontend can be started.
```
cd frontend
npm ci
npm start
```
The frontend can be accessed at `localhost:3000`. If the frontend successfully connects to the backend, a message saying "SUCCESS" followed by a guid should be displayed on the screen.  If the connection failed, an error message will be displayed on the screen.

# Configuration
The frontend has a configuration file at `frontend/src/config.js` that defines the URL to call the backend. This URL is used on `frontend/src/App.js#12`, where the front end will make the GET call during the initial load of the page.

The backend has a configuration file at `backend/config.js` that defines the host that the frontend will be calling from. This URL is used in the `Access-Control-Allow-Origin` CORS header, read in `backend/index.js#14`

# Optional Extras
The core requirement for this challenge is to get the provided application up and running for consumption over the public internet. That being said, there are some opportunities in this code challenge to demonstrate your skill sets that are above and beyond the core requirement.

A few examples of extras for this coding challenge:
1. Dockerizing the application
2. Scripts to set up the infrastructure
3. Providing a pipeline for the application deployment
4. Running the application in a serverless environment

This is not an exhaustive list of extra features that could be added to this code challenge. At the end of the day, this section is for you to demonstrate any skills you want to show that’s not captured in the core requirement.
=======
# Tech_Challenge1
Tech_Challenge1

Prerequisites for this challenge include: 
    AWS CLI configured with appropriate credentials
    Terraform installation 
    Docker installation (for local testing)
    Jenkins server running with necessary plugins (AWS, Docker, Git webhook)

1. To begin this project, clone using: gh repo clone OluAde2424/Tech_Challenge1
2. Navigate to the directory: cd devop-code-challenge1
3. Containerize the frontend and backend code with the following (Be sure your are in the project working dir and your Docker application on your desktops is open):  
    "docker build -t frontend"
    "docker build -t backend" 
4. Run the container you just built using the following commands in your terminal (bash):
    docker run -d --name backend -p 8080:8080 backend-app
    docker run -d --name frontend -p 3000:3000 frontend-app
5. Verify the containers have been created in your Docker Desktop Application. 
6. Write youre terraform code (This is your blueprint for terraform. Be sure that all your files end with .tf This signals to terraform, "I want this file included")
    Create a provider.tf file (AWS provider or whatever cloud provider you like)
    Create a resource.tf file (The resources or services you plan to utilize from the provider) 
    Create a ECS_Cluster.tf file (Cluster configuration)
    Create a ECR_Repository.tf file (Repository configuration)
    Create a security.tf file (Security configuration)
    Create a loadbalancer.tf file  (Load balancer configuartion, this is where your frontend code points)
    Create a Fargate_autoscale.tf file (Auto scaling configurations)
    Create a Master_Jenkinsfile.tf file (CI/CD configuration for testing your code)
    Create a variables.tf file (Defines all the variables that will be called in previous .tf files) 
7. Provision your AWS User details on the terminal with the proper credentials then run your Terraform (Infrastructure as Code)
    Run "terraform init" to intialize your environment
    Run "terraform plan" for a mock of the terraform steps that you plan to execute
    Run "terraform apply" to execute your current terraform files. 
8. Jenkins Setup in AWS ECS (Docker)
    SSH into your Master_Jenksins EC2 and setup your environment as instructed
9. Setup your global credentials in Jenkins.
    Create your credentials using your known AWS ID credentials
    Once you've verfied all your credentials and your build is successful, check the webpage according to the Load balancer URL.
10. Load Test your application
    Run the following siege command to simulate an overload of users on your application
    siege -c 250 -t 10M https://<frontend-alb-dns> (I had to adjust the duration of the siege in order to recieve an autoscaling event in my console)
11. Scaling Results: 
    The application ran successfully with 1 task with CPU utilization near 0%.
    During the siege CPU utilization spiked to over 55%.
    Auto-Scaling Action: ECS successfully detected the high CPU and scaled the service out to 2 tasks. 
    After the siege ended, the CPU dropped, and the service scaled back down to minimum (1). 

   

















































>>>>>>> ba095e52ba2f2eeb4ad12775c48e1d7dc07c0fba
