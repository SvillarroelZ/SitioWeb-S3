

# Static Website Hosting on Amazon S3 Using AWS CLI

**Notice:** This project was developed in a test environment. All credentials and resources were destroyed after completion. Do not reuse any credentials or settings in production.

## Lab Summary

This lab demonstrates how to automate the deployment of a static website on Amazon S3 using the AWS CLI from an EC2 instance. The process covers secure credential management, IAM permissions, public access configuration, and update automation. The main goal was to understand the workflow and security implications of hosting static content in AWS.

---




## 1. Connect to EC2 and Configure AWS CLI

The process begins by connecting to the provided EC2 instance using Session Manager. Switching to ec2-user ensures proper permissions. The AWS CLI is configured with lab credentials and the identity is verified to ensure all actions are performed in the correct AWS account and region.

*Note: In this lab, credentials are configured directly for simplicity. In production, use IAM roles, temporary credentials, and AWS Secrets Manager for secure management.*

![AWS EC2 instance list showing CLI Host](screenshots/aws-ec2-instance-list.png)

```bash
sudo su -l ec2-user
pwd
aws configure
aws sts get-caller-identity
```

![Initial setup: switching to ec2-user, configuring AWS CLI, and validating identity](screenshots/ec2-initial-setup.png)

---



## 2. Create an S3 Bucket for Website Hosting

Next, a globally unique S3 bucket is created in the us-west-2 region. The output shows the endpoint where the website will be available after enabling hosting and uploading files.

```bash
aws s3api create-bucket \
  --bucket lab-bucket94 \
  --region us-west-2 \
  --create-bucket-configuration LocationConstraint=us-west-2
```

![S3 create bucket output showing location](screenshots/aws-s3api-create-bucket-output.png)
![S3 bucket creation output](screenshots/1fcbc94c-c413-409a-a760-bbb7ce92ecb2.png)

![S3 bucket list showing lab-bucket94](screenshots/aws-s3-bucket-list.png)

---



## 3. Create an IAM User with S3 Access

A dedicated IAM user is created for S3 management, a password is set for console login, and the AmazonS3FullAccess policy is attached. This approach makes it easy to test permissions and login flows in the lab.

*Note: For the lab, a simple password and full access policy are used for speed and clarity. In production, always use strong passwords, enable MFA, and grant only the minimum permissions required (principle of least privilege).* 

```bash
aws iam create-user --user-name awsS3user
```
![IAM create-user output for awsS3user](screenshots/aws-iam-create-user-output.png)

```bash
aws iam create-login-profile --user-name awsS3user --password Training123!
```
![IAM create login profile output](screenshots/aws-iam-create-login-profile-output.png)

```bash
aws iam list-policies --query "Policies[?contains(PolicyName,'S3')]"
```
![S3 policies listing](screenshots/aws-iam-list-policies-s3.png)
![Alternative S3 policies listing](screenshots/aws-iam-list-policies-s3-alt.png)

```bash
aws iam attach-user-policy \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess \
  --user-name awsS3user
```
![Attach AmazonS3FullAccess policy to user](screenshots/aws-iam-attach-user-policy-fullaccess.png)

```bash
aws iam list-attached-user-policies --user-name awsS3user
```
![User with AmazonS3FullAccess attached](screenshots/53daf81d-1f90-413c-a47e-bc4f1b66591f.png)

The new user is used to log in and verify access:
![IAM user login form](screenshots/aws-iam-user-login-form.png)
![AWS account bar showing IAM user](screenshots/aws-iam-account-bar.png)

---



## 4. Adjust S3 Bucket Public Access Settings

For this lab, "Block all public access" was disabled and ACLs were enabled to allow the S3 bucket to serve a public static website. This made it easy to test public access and permissions troubleshooting.

*Note: This is only safe in a lab. In production, public access should remain blocked and content should be served via CloudFront with the S3 bucket kept private. See the best practice note below for details.*

![Edit block public access panel for lab purposes](screenshots/s3-edit-block-public-access-lab.png)

---

**Best practice for production:**
For a secure, production-ready static website, the S3 bucket should remain private with "Block all public access" enabled. To serve the site publicly, use Amazon CloudFront as a content delivery network (CDN) with the S3 bucket as the origin. CloudFront can access the bucket using an Origin Access Control (OAC) or Origin Access Identity (OAI), so only CloudFront can read the files. Users access the site through CloudFront, not directly from S3. Optionally, Route 53 can be used for a custom domain. This approach provides HTTPS, caching, and DDoS protection, and keeps your S3 bucket secure.


## 5. Extract Website Content

The provided tarball is extracted to obtain the website files (index.html, css, images) and their presence is verified before uploading.

```bash
cd ~/sysops-activity-files
tar xvzf static-website-v2.tar.gz
cd static-website
ls
```
![Extracting and verifying static website files](screenshots/extract-static-website-files.png)

---


## 6. Enable Website Hosting and Upload Content

Static website hosting is enabled on the bucket and all files are uploaded, making the site accessible to the public. The upload is verified by listing the bucket contents.

```bash
aws s3 website s3://lab-bucket94/ --index-document index.html
```
```bash
aws s3 cp /home/ec2-user/sysops-activity-files/static-website/ \
  s3://lab-bucket94/ --recursive --acl public-read
```
![S3 upload output](screenshots/aws-s3-upload-output.png)

```bash
aws s3 ls lab-bucket94
```
![aws s3 ls lab-bucket94 output showing files and folders](screenshots/aws-s3-ls-bucket-output.png)

---



## 7. Create an Update Script for Automation

A Bash script is created to automate future uploads, reducing manual errors and making updates repeatable. In the lab, `aws s3 cp` with `--acl public-read` is used for simplicity.

*Note: In production, use `aws s3 sync` for efficiency and avoid using `--acl public-read` unless absolutely necessary. Consider automating deployments with CI/CD tools like AWS CodePipeline or GitHub Actions.*

```bash
touch update-website.sh
vi update-website.sh
```
```bash
#!/bin/bash
aws s3 cp /home/ec2-user/sysops-activity-files/static-website/ \
  s3://lab-bucket94/ --recursive --acl public-read
```
```bash
chmod +x update-website.sh
```

---


## 8. Modify the Site and Deploy Changes

The HTML file is edited to change background colors and redeployment is performed using the update script. This demonstrates how to quickly update and publish changes to the static site.

```bash
vi sysops-activity-files/static-website/index.html
```
Color changes: aquamarine → gainsboro, orange → cornsilk
![HTML file showing bgcolor modifications](screenshots/html-bgcolor-modification.png)

```bash
./update-website.sh
```
![update-website.sh script output showing file uploads](screenshots/update-website-sh-output.png)

Refresh the site URL:
http://lab-bucket94.s3-website-us-west-2.amazonaws.com
![S3 static website successfully loaded in browser](screenshots/s3-static-site-success.png)

---


## 9. What We Learned and Key Takeaways

Key takeaways from this lab include:

* The use of IAM users and policies for least-privilege access and security separation
* Recognizing the risks of public access and why it should only be enabled in test environments
* The value of automating deployments to reduce manual errors and speed up updates
* The importance of validating every step (identity, permissions, file uploads) to avoid misconfigurations
* Understanding the difference between `aws s3 cp` (copies all files) and `aws s3 sync` (copies only changed files), which is crucial for efficient updates
* Troubleshooting permissions and public access issues, which are common in real-world S3 deployments

---

**Author:**

Sofia Villarroel Zamora  
[LinkedIn](https://www.linkedin.com/in/svillarroelz)  
[GitHub](https://github.com/SvillarroelZ)
