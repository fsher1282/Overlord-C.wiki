Welcome to the Overlord-C Design!

# Workflow 

![image](https://user-images.githubusercontent.com/42785665/205807794-721b5c82-39eb-4d1e-945c-fc36743bac52.png)

# Docker Image
**Docker container** 
* Is a lightweight, standalone, executable package of software that includes everything needed to run an application

# MongoDb 
* A document-oriented NoSQL database used for high-volume data storage. Instead of using tables and rows as in the traditional databases
* Cost of Server per hour $0.18 

**MongoDB Trigger**
* A feature that allows us to run server-side logic after the occurrence of a particular event such as an Insertion, Deletion, or Update
* This feature allows us to send unprocessed data to our AWS environment.

**MongoDB VPC Peering**
* Enables you to connect VPC networks so that workloads in different VPC networks can communicate internally
* Cost of AWS Peering per hour $0.05

# AWS Components
**AWS Lambda**  
* Event-driven, serverless computing platform provided by Amazon as a part of Amazon Web Services. It is a computing service that runs code in response to events and automatically manages the computing resources required by that code.
* In our case it receives data from our MongoDb Trigger, we preprocess the data and then use Boto3 to submit a Batch Job to AWS Batch with specified parameters

**AWS Batch** 
* Lets developers, scientists, and engineers efficiently run hundreds of thousands of batch and ML computing jobs while optimizing compute resources
* This is where our scripts will run

**Elastic Container Registry (ECR)** 
* A fully managed Docker container registry that makes it easy to store, share, and deploy container images.
* This is where our Docker image will be contained
* ECR also allows versioning of images in case of regressions to earlier builds are necessary

**AWS Fargate** 
* A serverless, pay-as-you-go compute engine that lets you focus on building applications without managing servers
* In AWS Batch this is the configuration setting that will run the Docker image




