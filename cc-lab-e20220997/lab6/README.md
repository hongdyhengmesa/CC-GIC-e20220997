# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name:Hong Dyhengmesa**
- **Student ID:e20220997**
- **Learner Lab user name:voclabs/user5619585=HONG_DYHENGMESA**
- **Bucket name:my-bucket-046111454440**
- **Date completed:12/12/2026**

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
 When I click Upload, the file is stored in an Amazon S3 bucket. S3 detects the PUT event and triggers AWS Lambda to execute the function automatically. After execution, Lambda sends the log messages to Amazon CloudWatch, where I can view the results.
2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?
The trigger was limited to PUT events because we only wanted the Lambda function to run when a file was uploaded using PUT. If we selected All object create events, the function could also run for POST, Copy, and CompleteMultipartUpload operations.
3. The function uses `LabRole`. Which two permissions does this role need for the function to work?
The LabRole needs two important permissions. First, Amazon S3 permissions to access and read uploaded files. Second, CloudWatch Logs permissions to create log groups, create log streams, and write logs.
4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?
AWS Lambda runs my code automatically without requiring me to manage a server. I only pay for the number of requests and the compute time used when my function executes, according to AWS pricing.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.