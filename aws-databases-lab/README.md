# AWS Databases & Serverless Integration Lab (RDS, DynamoDB & Lambda)

A hands-on two-part AWS lab covering relational database provisioning and connectivity with Amazon RDS (MySQL) alongside NoSQL data operations and serverless compute using Amazon DynamoDB and AWS Lambda (Python).

---

## Architecture & Lab Overview

### Part 1: Relational Database Setup & Client Connectivity (Amazon RDS)
* Security First: Created a dedicated VPC security group to restrict inbound database traffic on port 3306 before launching the database instance.
* Managed MySQL Instance: Provisioned an Amazon RDS MySQL 8.4 instance (ble-uat-db-server).
* Remote Client Connection: Connected to the RDS endpoint (*.eu-north-1.rds.amazonaws.com) over SSL/TLS from MySQL Workbench to inspect schemas and manage databases.

### Part 2: NoSQL & Serverless Data Operations (DynamoDB & AWS Lambda)
* NoSQL Table Design: Created a DynamoDB table (StudentsTable) with student_id (String) as the partition key and inserted initial records via the console.
* Serverless Integration: Built and deployed a Python Lambda function (student-lambda-fxn) using boto3 to perform both write (put_item) and read (get_item) operations against StudentsTable.
* Testing & Verification: Configured a custom synchronous test event in the AWS Lambda console and verified successful 200 execution responses and item persistence.

---

## Key Troubleshooting & Lessons Learned

1. **MySQL Workbench Version Compatibility Warning (8.4.11):**
   * Connecting MySQL Workbench to an RDS MySQL 8.4 engine triggers an *"Incompatible/nonstandard server version or connection protocol detected"* warning.
   * Fix: Verified that the endpoint, port (3306), master username (admin), and security group rules were valid, then selected Continue Anyway to establish an encrypted SSL connection.
2. Navigating Schemas vs. Administration in MySQL Workbench:
   * After connecting, the default left panel opens on Administration. Switching to the Schemas tab reveals available databases and allows creating new schemas directly.
3. Lambda Test Event Configuration:
   * Clicking Test on a newly created Lambda function opens the Test event setup screen rather than running immediately because no payload exists yet.
   * Fix: Created and saved a private synchronous test event (student_test), enabling one-click execution for subsequent runs.
4. IAM Permissions & Key Type Alignment:
   * Ensured the Lambda execution role had DynamoDB permissions (PutItem / GetItem) and matched the partition key data type (String) in Python (str(uuid.uuid4()) and '1001') with the StudentsTable schema.

---

## Lab Screenshots

### 1. Amazon RDS Instance & Connectivity
![Amazon RDS Instance](images/rds_image.png)

### 2. MySQL Workbench Schema & Query View
![MySQL Workbench Schemas](images/workbench-image.png)

### 3. DynamoDB StudentsTable Items
![DynamoDB StudentsTable](images/dynamodb_image.png)

### 4. AWS Lambda Function Test Execution (200 OK)
![Lambda Test Result](images/lambda_test.png)
