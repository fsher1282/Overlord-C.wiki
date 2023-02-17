# Database Network Setup
## Host MongoDB in AWS
*    Create M10 or higher DB
*    Create a VPC peering connection:
*    Open the MongoDB Atlas console at https://cloud.mongodb.com/
*    In the left navigation pane, choose "Network Access"
*    Click the "VPC Peering" button
*    Select the VPC that you want to peer with Atlas and follow the prompts to create the peering connection
   
## Update the route tables for the VPCs:
*    Open the AWS Management Console for your VPC at https://console.aws.amazon.com/vpc/
*    In the navigation pane, choose "Route Tables"
*    Select the main route table for the VPC containing your MongoDB
*    Choose "Edit Route"
*    Choose "Add another route"
*    In the "Destination" field, enter the CIDR block of the Atlas VPC
*    In the "Target" field, select the peering connection that you created in step 1
*    Configure security groups:
*    In the MongoDB Atlas console, navigate to the "Network Access" menu
*    Select the VPC Peering connection you created
*    Select the security group for the MongoDB instance to allow inbound traffic from the security group for the VPC
*    Edit the security group for the VPC to allow outbound traffic to the security group for the MongoDB instance

After following these steps, your VPC should be able to connect to your MongoDB through the VPC peering connection.*
* 	https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html


## Create a trigger with MongoDB
* Select which cluster Name, DB name, and Collection Name
* 	Operation Type (Insertion/Update)
* 	Select EventBridge and fill in AWS info

# AWS Setup
## Create a Batch Job
### Docker Image 
* Have Docker Project contain 2 environmental overrides
* Environmental Overrides will be used to provide MongoDB Credentials
     
![image](https://user-images.githubusercontent.com/42785665/215006736-e53f825a-454e-4e34-a9c4-f95f7413aa99.png)

### Elastic Container Registry
- AWS ECR can be used as a source of container images that are used to execute batch jobs. When you define a job in AWS Batch, you can specify the container image to use for the job, and you can choose to use a container image that is stored in an ECR repository. By using ECR to store your container images, you can benefit from the built-in security and compliance features provided by ECR, and you can easily share your container images across different AWS services and accounts.

- AWS ECR can also be used in conjunction with AWS Batch to manage the lifecycle of your container images. For example, you can use ECR to store and version your container images, and you can set up lifecycle policies to automatically clean up old or unused images. This can help you optimize your storage costs and ensure that you are using the latest and most secure versions of your container images for your batch jobs.

- Link: https://aws.amazon.com/ecr/getting-started/

**_Setup_**

1.  Create a Repository for DockerFile

![image](https://user-images.githubusercontent.com/42785665/215008410-042b0df8-fc40-4470-8362-879509e1ff34.png)

2.  Upload docker file to AWS Elastic Container Repository by viewing push Commands

![image](https://user-images.githubusercontent.com/42785665/215008358-a9f025cc-4cd1-4893-8c7b-83dc67864c7f.png)

### AWS Batch
- The purpose of AWS Batch is to provide an easy-to-use and scalable way to run batch computing workloads in the cloud. It provides a fully-managed environment for running batch jobs, and it allows you to easily schedule and manage your batch jobs without having to worry about the underlying infrastructure. With AWS Batch, you can focus on your batch computing workloads and leave the management of the compute resources to AWS.

Link: https://docs.aws.amazon.com/batch/latest/userguide/Batch_GetStarted.html

**_Setup_**
1.  Create a Compute Environment: Create a Compute Environment that defines the type of compute resources (e.g., instance types, vCPUs, memory, etc.) that you want to use to run your batch job. 

* > In the Instance Configuration select the desired Provisioning Model and the amount of vCPU's
![image](https://user-images.githubusercontent.com/42785665/219682945-c7fdd93e-5f25-4dd7-8de7-06e311a48af8.png)


* > In the Networking section Set Computer Environment on to the Network ID with Peering Connection to MongoDB (The VPC that we configured in Database Network Setup)


2. Create a Job Queue: Create a Job Queue to manage the jobs that you submit to Batch. You can configure the queue to prioritize jobs, manage job dependencies, and set a maximum number of concurrent jobs.
![image](https://user-images.githubusercontent.com/42785665/219683863-27784faa-35d9-4678-b5bf-d5e4898ee4ee.png)


3. Create a Job Definition: Create a Job Definition that specifies the Docker image that you want to use to run your job, as well as any other job parameters (e.g., environment variables, command arguments, etc.) that are required.
* > For AWS Batch to run the desired Docker Image Navigate to ECR Repositories and copy URI into Image section 
![image](https://user-images.githubusercontent.com/42785665/219687171-bd1577da-2ac4-4438-b409-cae93e71e890.png)
 

4. Submit a Job: Submit a job to the Job Queue using the Job Definition that you created in step 4. The job will be assigned to an available compute resource in the Compute Environment and will run until completion.

5. Monitor and Manage Jobs: Monitor the status of your jobs using the AWS Batch console or command line tools. You can also cancel or delete jobs as needed.


* Official Doc: https://docs.aws.amazon.com/batch/latest/userguide/Batch_GetStarted.html
* YT Tutorial: https://www.youtube.com/watch?v=EoC46x0jAas&t=603s

### AWS Lambda
- AWS Lambda is a compute service provided by Amazon Web Services (AWS) that allows you to run code in response to events and automatically manages the compute resources for you. 

- By using AWS Lambda to automate the process of submitting batch jobs, you can create a more streamlined and efficient workflow for your data processing pipeline. Additionally, by leveraging AWS Lambda's event-driven architecture, you can create a highly scalable and responsive system that can handle a high volume of events and process them in near-real-time.

- Link: https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html

**_Setup_**
1. Create Lambda Function and use Boto3 to have it launch a AWS Batch
> * Example Code below
`import boto3

# Set up a client for the AWS Batch service
batch_client = boto3.client('batch')

# Set the job queue and job definition to use
job_queue = 'my-job-queue'
job_definition = 'my-job-definition'

# Set the job name and job ID
job_name = 'my-job'
job_id = 'my-job-id'

# Set the command to run in the job
command = ['echo', 'Hello, world!']

# Define the job overrides
job_overrides = {
    'jobName': job_name,
    'jobQueue': job_queue,
    'jobDefinition': job_definition,
    'containerOverrides': {
        'command': command,
    },
}

# Submit the job to AWS Batch
response = batch_client.submit_job(jobName=job_name, jobId=job_id, jobQueue=job_queue, jobDefinition=job_definition, containerOverrides=job_overrides)

# Print the response from AWS Batch
print(response)
`
2. Add a Trigger

![image](https://user-images.githubusercontent.com/42785665/215009950-db114863-aee5-4f86-8534-7fce5c2c01bd.png)
 
* Select MongoDB

![image](https://user-images.githubusercontent.com/42785665/215010126-e1cbe952-fe62-4387-918e-cfd9fb300981.png)

* Create another function in Boto3 that will start Batch Job


### AWS Secrets Manager
- AWS Secrets Manager is a fully-managed service provided by Amazon Web Services (AWS) that allows you to easily and securely store, manage, and retrieve secrets such as database credentials, API keys, and other sensitive information. AWS Lambda is a compute service provided by AWS that allows you to run code in response to events and automatically manages the compute resources for you.

- You can use AWS Secrets Manager to store sensitive information that your Lambda functions need to access, such as database credentials. Then, when your Lambda function is triggered, it can use the AWS SDK to retrieve the secrets from Secrets Manager and use them to perform its tasks.


- YT Tutorial Here: [AWS Lambda and Secrets Manager Tutorial in Python](https://www.youtube.com/watch?v=pt9nAS4PVBI)
- Store MongoDB Credentials here in the section 'Other Type of Secret’