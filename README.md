# AWS Invoice Management & Approval Platform

An end-to-end cloud-based Invoice Management and Approval Platform built using AWS services. The application allows employees to upload invoice PDFs, automatically extracts invoice information, and enables managers to review, approve, or reject invoices through a web-based dashboard.

## Project Overview

The platform automates invoice submission and approval using serverless AWS services. It provides secure user authentication, PDF processing, invoice storage, database integration, and approval history tracking.

## Architecture

### AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Frontend hosting and invoice PDF storage |
| Amazon CloudFront | Secure content delivery for the frontend |
| Amazon Cognito | User authentication and role-based access |
| Amazon API Gateway | REST API endpoints |
| AWS Lambda | Backend processing and business logic |
| Amazon RDS (MySQL) | Invoice records and approval history |
| Amazon SQS | Asynchronous invoice processing |
| AWS Secrets Manager | Secure database credential management |
| Amazon VPC | Private network connectivity |
| VPC Endpoints | Private access to AWS services |
| AWS IAM | Permissions and access management |

## Key Features

### 1. User Authentication
- User login through Amazon Cognito.
- Role-based access for Employees and Managers.
- Manager access controlled through the Cognito `Managers` group.

### 2. Invoice Upload
- Employees can upload invoice PDF documents.
- Pre-signed S3 URLs are used for uploading documents.
- Invoice PDFs are stored in a dedicated S3 bucket.

### 3. Automated Invoice Processing
- S3 event notifications trigger invoice processing.
- Amazon SQS provides asynchronous message handling.
- AWS Lambda processes uploaded PDF documents.
- PDF text is extracted using Python and the `pypdf` library.
- Invoice information is extracted and stored in Amazon RDS MySQL.

### 4. Invoice Management Dashboard
- Displays uploaded invoices.
- Shows invoice number, vendor, amount, and status.
- Provides pending, approved, and rejected invoice counts.

### 5. Approval and Rejection Workflow
- Managers can approve or reject pending invoices.
- Rejection comments are recorded.
- Approval actions are validated on the backend using Cognito identity and group claims.
- Invoice status is updated in the database.

### 6. Approval History
- Maintains invoice approval and rejection history.
- Records the action performed, user identity, comments, and timestamp.
- Allows users to view the approval history for individual invoices.

## Application Workflow

1. Employee logs in through Amazon Cognito.
2. Employee uploads an invoice PDF.
3. The PDF is stored in Amazon S3.
4. S3 event notification triggers the invoice processing Lambda.
5. The Lambda sends the processing message to Amazon SQS through the event handler.
6. The processing Lambda extracts invoice information from the PDF.
7. Extracted invoice details are stored in Amazon RDS MySQL.
8. Manager views pending invoices in the dashboard.
9. Manager approves or rejects the invoice.
10. The application updates the invoice status and records the approval history.

## Application Architecture Flow

```text
                 Employee / Manager
                         |
                         v
                 Amazon CloudFront
                         |
                         v
                   Amazon S3
                  (Frontend)
                         |
                         v
                 Amazon Cognito
                  (Authentication)
                         |
                         v
                 Amazon API Gateway
                         |
                         v
                    AWS Lambda
                         |
              +----------+----------+
              |                     |
              v                     v
          Amazon S3             Amazon RDS
       (Invoice PDFs)           (MySQL DB)
              |
              v
        S3 Event Notification
              |
              v
           AWS Lambda
          (Event Handler)
              |
              v
          Amazon SQS
              |
              v
           AWS Lambda
       (PDF Processing)
              |
              v
        Extract Invoice Data
              |
              v
           Amazon RDS
```

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python, AWS Lambda
- **Database:** MySQL
- **PDF Processing:** pypdf
- **Cloud Platform:** Amazon Web Services (AWS)
- **Authentication:** Amazon Cognito
- **API Integration:** Amazon API Gateway
- **Version Control:** Git and GitHub

## AWS Region

`ap-south-1` — Asia Pacific (Mumbai)

## Application URLs

- **Frontend:** https://d2xup7khhjutnh.cloudfront.net/
- **API Gateway:** https://kw0aa2gzxg.execute-api.ap-south-1.amazonaws.com/dev

## Repository Structure

```text
aws-invoice-management-platform/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── lambda/
│   ├── invoice-list-invoices/
│   ├── invoice-approval-history/
│   ├── invoice-get-invoice-details/
│   ├── invoice-s3-event-handler/
│   ├── invoice-generate-upload-url/
│   ├── invoice-approve-reject/
│   └── invoice-process-invoice/
│
├── layers/
│   ├── invoice-pymysql-layer/
│   └── invoice-pdf-processing-layer/
│
├── docs/
│   └── architecture/
│
├── .gitignore
└── README.md
```

*Adjust the repository structure to match the actual files committed.*

## Security Considerations

- Authentication is managed through Amazon Cognito.
- Manager authorization is validated on the backend.
- Database credentials are stored in AWS Secrets Manager.
- Invoice documents are stored in a dedicated S3 bucket.
- Private VPC connectivity is configured for backend database access.
- Avoid committing passwords, client secrets, access keys, database credentials, or other sensitive configuration values to GitHub.
- Use environment variables and secure AWS services for application configuration.

## Project Outcome

Successfully implemented an AWS-based invoice management solution with:

- Automated PDF invoice processing.
- Cloud-based invoice storage.
- Role-based authentication and authorization.
- Manager approval and rejection workflow.
- Approval history and audit tracking.
- Serverless backend architecture.

## Author

**Prasad Patil**
