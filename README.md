# CLOUD-STORAGE-CREATION-S3-AND-LAUNCHING-AN-EC2-INSTANCE-IN-AWS-

### NAME: SAMYUKTHA.S
### REG NO: 212225040363

# Aim:
To create a Simple Storage Service (S3) in AWS and to launch an EC2 instance in AWS.

# Procedure
### a) Steps to Create a first S3 Bucket:

Step 1: Sign in to the AWS Management Console Go to https://console.aws.amazon.com/s3. 

Step 2: Open the S3 Service In the console, type S3 in the search bar and select S3 to open the service dashboard. 

Step 3: Create Bucket Click the Create bucket button. 

Step 4: Configure Bucket Settings

• Bucket name: Choose a globally unique name. • AWS Region: Select the region where you want to store your data.

Step 5: Object Ownership Choose between: ▪ ACLs disabled (recommended) – Bucket owner has full control. ▪ ACLs enabled – Control access via access control lists.

Step 6: Block Public Access Settings By default, all public access is blocked. Leave it as-is unless you need public access. 

Step 7: Bucket Versioning (optional) Choose whether to enable versioning for objects in the bucket.

Step 8: Encryption (optional) Select encryption options (SSE-S3, SSE-KMS, or none). 

Step 9: Advanced Settings (optional) Add tags, configure logging, etc. 

Step 10: Create the Bucket Click Create bucket at the bottom of the page.

### b) Steps to launch an EC2 Instance

Go to the EC2 Dashboard in AWS Console.

Click on “Launch Instance”.

Choose an Amazon Machine Image (AMI) (e.g., Amazon Linux).

Select an instance type (e.g., t2.micro for Free Tier).

Create or choose a key pair for SSH access.

Configure network settings (use default VPC/subnet).

Configure storage (default root volume is fine).

Review the settings and click “Launch Instance”.

Wait for the instance to enter the running state.

### c) Step 3: Connect to Your Instance

• Linux: Use SSH command with your .pem key. • Windows: Use RDP with decrypted admin password.

### d) Steps to Clean Up (Terminate the Instance)

Go to EC2 Instances.
Select your instance → Instance State → Terminate.

# Output:

## Creating S3 Bucket:
<img width="1364" height="736" alt="image" src="https://github.com/user-attachments/assets/2b2fd142-250c-407c-9e00-99e9e4c90e8a" />





## Uploading Files in Bucket:
<img width="1381" height="704" alt="image" src="https://github.com/user-attachments/assets/18d843e7-b147-41b8-8b9b-8bb034c378fc" />




## Launching EC2 Instance:
<img width="1489" height="672" alt="image" src="https://github.com/user-attachments/assets/631dd026-b0b1-4ce7-8b89-26e05dfa2f53" />




## Connecting Instance:
<img width="1489" height="672" alt="image" src="https://github.com/user-attachments/assets/280aa0b2-2adf-4f53-81bb-8c76963497fa" />




## Stopping the Instance:

<img width="1479" height="672" alt="image" src="https://github.com/user-attachments/assets/10a83094-cca4-4d62-9bcf-4ab49472a2aa" />




# Result:
Thus, a Simple Storage Service (S3) and EC2 (Elastic Compute Cloud) - instance has been successfully created and launched in AWS

