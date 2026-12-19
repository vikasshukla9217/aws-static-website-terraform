# AWS Static Website Hosting using Terraform

## Project Overview

This project demonstrates the deployment of a static website on AWS using Terraform (Infrastructure as Code).

The infrastructure is designed to host website files securely in an Amazon S3 bucket and deliver the content through Amazon CloudFront. Terraform is used to automate the creation and configuration of the required AWS resources.

The website includes interactive elements such as a theme switcher, click counter, and responsive content sections.

## Architecture

The project follows this request flow:

**User → Amazon CloudFront → Amazon S3**

CloudFront uses Origin Access Control (OAC) to securely access the private S3 bucket. Direct public access to the bucket is restricted.

### Architecture Components

- **Amazon S3:** Stores the static website files (HTML, CSS and JavaScript).
- **Amazon CloudFront:** Delivers website content through a content delivery network.
- **Origin Access Control (OAC):** Allows CloudFront to securely access the private S3 origin.
- **Terraform:** Automates infrastructure provisioning and configuration.




## AWS Infrastructure Implementation

The infrastructure is provisioned using Terraform to maintain a consistent and repeatable deployment process.

### Resources Created

| AWS Resource | Purpose |
|---|---|
| Amazon S3 Bucket | Stores static website files |
| Amazon CloudFront | Distributes website content |
| CloudFront Origin Access Control | Secures access between CloudFront and S3 |
| S3 Bucket Policy | Allows access only from the authorized CloudFront distribution |

### Terraform Configuration

The Terraform configuration is divided into separate files to keep the project organized and manageable.

- **provider.tf:** Configures the AWS provider.
- **main.tf:** Defines the AWS infrastructure resources.
- **variables.tf:** Contains configurable input variables.
- **output.tf:** Displays useful information such as the CloudFront website URL.

### Key Terraform Concepts Used

- `for_each` with `fileset()` to upload multiple website files to S3.
- `filemd5()` to track changes in website files.
- `lookup()` to assign appropriate content types to uploaded files.
- Resource references to connect AWS resources.
- Output blocks to display the CloudFront distribution URL.

### Security Configuration

- S3 bucket is configured for private access.
- CloudFront accesses S3 using Origin Access Control (OAC).
- S3 bucket policy restricts access to the authorized CloudFront distribution.
- CloudFront redirects HTTP requests to HTTPS.




## Website Features

The static website is built using HTML, CSS and JavaScript.

### Implemented Features

- **Responsive Layout:** Website layout adapts to different screen sizes.
- **Dark and Light Mode:** Users can switch between different website themes.
- **Interactive Click Counter:** A JavaScript-based counter responds to user interaction.
- **Content Cards:** Displays information in an organized card layout.
- **Architecture Section:** Provides an overview of the website infrastructure.

## Project Structure

```text
aws-static-website-terraform/
│
├── www/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── main.tf
├── provider.tf
├── variables.tf
├── output.tf
├── .terraform.lock.hcl
│
├── screenshots/
│   ├── website-desktop.png
│   └── website-dark-mode.png
│
└── README.md
```

**Note:** The screenshots directory contains the website screenshots added to the repository. The `.terraform/` directory and Terraform state files are excluded from version control.





##  Deployment Process

I followed these steps to provision the AWS infrastructure and deploy my static website using Terraform.

### Step 1: Clone the Repository

I cloned my project repository and navigated into the project directory.

```bash
git clone https://github.com/vikasshukla9217/aws-static-website-terraform.git

cd aws-static-website-terraform
```

### Step 2: Configure AWS Credentials

I configured my AWS CLI credentials to allow Terraform to interact with my AWS account.

```bash
aws configure
```

I verified the configured AWS identity using:

```bash
aws sts get-caller-identity
```

### Step 3: Initialize Terraform

I initialized the Terraform working directory to download the required AWS provider plugins.

```bash
terraform init
```

### Step 4: Format and Validate Configuration

I formatted my Terraform configuration files and checked them for configuration errors.

```bash
terraform fmt -recursive
terraform validate
```

### Step 5: Review the Execution Plan

Before creating any resources, I reviewed the execution plan to understand what Terraform would provision.

```bash
terraform plan
```

### Step 6: Provision AWS Infrastructure

After reviewing the plan, I applied my Terraform configuration to create the required AWS resources.

```bash
terraform apply
```

I confirmed the deployment when Terraform prompted for approval.

### Step 7: Access the Website

Once the deployment was successful, I retrieved the CloudFront distribution URL from my Terraform output.

```bash
terraform output website_url
```

I used this URL to access and test my static website through CloudFront.

### Step 8: Clean Up AWS Resources

After completing my testing, I destroyed the provisioned infrastructure to avoid unnecessary AWS charges.

```bash
terraform destroy
```

I confirmed the destruction when Terraform requested approval. 




## Key Learnings

While working on this project, I gained practical experience with the following concepts:

- **Infrastructure as Code:** Learned how to provision and manage AWS resources using Terraform instead of creating everything manually through the AWS Console.
- **Terraform Resource Management:** Understood how different Terraform resources reference and depend on each other.
- **Dynamic File Uploads:** Used `fileset()` and `for_each` to upload multiple website files to an S3 bucket.
- **AWS Security:** Implemented a private S3 bucket and configured CloudFront Origin Access Control (OAC) for secure origin access.
- **CloudFront Distribution:** Learned how CloudFront delivers static website content and handles HTTPS requests.
- **Terraform Outputs:** Used output blocks to retrieve useful deployment information, including the CloudFront distribution URL.
- **Infrastructure Cleanup:** Practised destroying provisioned resources to avoid unnecessary cloud costs.

## Project Status

I successfully provisioned the AWS infrastructure using Terraform, deployed the static website and tested its functionality through CloudFront.

After completing the testing phase, I destroyed the AWS resources to avoid ongoing infrastructure charges.

The source code and project documentation are available in this GitHub repository.

## Author

**Vikas Shukla**

GitHub: [@vikasshukla9217](https://github.com/vikasshukla9217)

---

*Built as a hands-on project to explore AWS infrastructure provisioning, Terraform automation and secure static website hosting.*
