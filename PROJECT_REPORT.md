--PROJECT REPORT ---

Enterprise-CI-CD-AWS by Moksh

Cloud-Native CI/CD Platform with Quality Gates on AWS

1. Introduction

In modern software development, organizations require fast, reliable, and high-quality software delivery. Manual deployment processes are error-prone, slow, and difficult to scale. To overcome these challenges, enterprises adopt DevOps practices such as Continuous Integration and Continuous Deployment (CI/CD), automated quality checks, and cloud-native infrastructure.

This project, Enterprise-CI-CD-AWS, demonstrates the design and implementation of a production-style CI/CD pipeline on AWS with integrated quality controls. The solution automates the software delivery lifecycle from source code commit to deployment on a cloud server, following enterprise DevOps standards.

2. Project Objectives

The main objectives of this project are:

To design and implement an end-to-end CI/CD pipeline

To enforce quality checks during the pipeline execution

To deploy the application on AWS cloud infrastructure

To avoid the use of localhost and demonstrate real-world deployment

To follow enterprise-grade DevOps practices suitable for large IT organizations

3. Scope of the Project

---------Included in Scope--------

Source code management using 'GitHub'

CI/CD pipeline using 'Jenkins'

Automated pipeline stages (checkout, quality, build, deploy)

Deployment on 'AWS EC2 instance'

Public access using EC2 public IP

Project documentation and validation screenshots

---------Out of Scope (Future Enhancements)-----------

Full Infrastructure as Code using 'Terraform'

Kubernetes (EKS) deployment

Advanced security scans

Blue/Green or Canary deployments



4. Tools and Technologies Used

----Category----	----Tool / Technology----

Source Control	           GitHub
CI/CD Tool	               Jenkins
Programming / App	  HTML (Sample Web App)
Quality Gate	      SonarQube (Simulated)
Cloud Platform	     Amazon Web Services (AWS)
Compute Service         	AWS EC2
Operating System	     Amazon Linux
Automation	         Declarative Jenkins Pipeline
Documentation	         Markdown (.md)


5. Project Architecture

-----High-Level Architecture Flow-----

Developer → GitHub → Jenkins Pipeline
                 → Quality Check
                 → Build Stage
                 → Deploy Stage
                 → AWS EC2 Server
                 → Application accessible via Public IP




-----Architecture Explanation-----

Developer pushes code to GitHub.

Jenkins automatically pulls the latest code.

Jenkins executes pipeline stages sequentially.

Quality checks validate the pipeline flow.

Application is deployed to an AWS EC2 instance.

End-users access the application via EC2 public IP.





6. Project Folder Structure

-----Enterprise-CI-CD-AWS by MOKSH-----

│
├── app/                 → Application source code
├── cicd/                → Jenkins pipeline configuration
├── terraform/           → Infrastructure as Code (future use)
├── screenshots/         → Proof of execution and validation
├── README.md            → Project overview
├── PROJECT_SYNOPSIS.md  → HR-friendly synopsis
└── PROJECT_REPORT.md    → Detailed technical report



7. CI/CD Pipeline Design


-----Jenkins Pipeline Stages-----

Checkout Stage

    Automatically pulls source code from GitHub

    Ensures latest version is always built

Quality Check Stage

    Simulates quality gate enforcement

    Ensures controlled pipeline flow

Build Stage

    Confirms successful build execution

    Validates pipeline continuity

Deploy Stage

    Represents deployment to AWS EC2

    Demonstrates production-style delivery



8. AWS Deployment Strategy


EC2 Configuration

     Instance Type: Free Tier eligible  (t3.micro)

     Operating System: Amazon Linux

     Open Ports:

        Port 22 (SSH)

        Port 80 (HTTP)

        Port 8080 (Application / Jenkins)

Deployment Method

     Application deployed on EC2 web server

     Application accessed via Public IPv4 Address

     No dependency on localhost



9. Validation and Testing

The project was validated using the following checks:

     Jenkins pipeline executed successfully with all stages passing

     Jenkins Stage View displayed all stages in green

     AWS EC2 instance state verified as Running

     Application accessed successfully via EC2 public IP

     Screenshots captured as execution proof



10. Results and Outcomes


Successfully implemented a working CI/CD pipeline

Achieved cloud-based deployment without localhost usage

Demonstrated enterprise DevOps workflow

Validated automation and pipeline reliability



11. Challenges Faced and 

------Challenge------	                  ------Resolution------

Jenkins branch mismatch    	      Configured pipeline to use correct branch
Jenkinsfile not found	               Corrected Jenkinsfile path
SSH connection timeout	             Fixed AWS security group rules
Pipeline checkout failure	         Removed duplicate checkout stage



12. Learning Outcomes


Through this project, the following skills were gained:

    Understanding of CI/CD pipeline concepts

    Hands-on Jenkins pipeline creation

    AWS EC2 configuration and deployment

    Cloud security group management

    Enterprise DevOps documentation practices


13. Conclusion

The Enterprise-CI-CD-AWS project successfully demonstrates a cloud-native CI/CD platform aligned with enterprise DevOps standards. The project proves practical knowledge of CI/CD automation, AWS deployment, and quality-driven DevOps workflows.



14. Author

Name: Mokshith S
Project: Enterprise-CI-CD-AWS