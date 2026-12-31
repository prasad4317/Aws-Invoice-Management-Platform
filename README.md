# AWS Invoice Management & Approval Platform

An AWS-based invoice management application. Employees upload PDF invoices; AWS services process invoice content and store invoice records; Managers review, approve or reject invoices and can view approval history.

## Architecture diagram

![AWS Invoice Management Platform Architecture](architecture.png)

The diagram shows the main application components and the invoice processing and approval flow.

## Architecture and AWS services

- Amazon S3: frontend assets and invoice PDFs
- Amazon CloudFront: frontend delivery
- Amazon Cognito: user authentication and Manager group membership
- Amazon API Gateway: REST API
- AWS Lambda: invoice API, upload URL generation, S3 event handling, PDF processing and approval workflow
- Amazon SQS: asynchronous invoice processing
- Amazon RDS for MySQL: invoice and approval-history data
- AWS Secrets Manager: database credentials
- Amazon VPC and VPC endpoints: private backend connectivity
- IAM: service permissions

Region: `ap-south-1` (Mumbai)

## Features

- Employee and Manager sign-in
- PDF invoice upload to S3 using a pre-signed URL
- Event-driven processing through S3, Lambda and SQS
- PDF text extraction using `pypdf`
- Invoice data stored in MySQL
- Invoice status dashboard
- Manager-only approve/reject actions
- Rejection comments and approval history

## Repository layout

```text
aws-invoice-management-platform/
├── architecture.png             # Architecture diagram
├── frontend/                    # Frontend application files
│   └── app.js                   # Browser application logic
├── docs/                        # Project documentation
├── .gitignore
├── requirements.txt
└── README.md
```

## Backend source code and Lambda layers

The AWS Lambda function source files and Lambda layer code/packages are intentionally not included in this public repository for security and project-protection reasons. The repository documents the architecture and application workflow, but does not contain the deployed backend implementation or layer dependencies.

## Configuration and security

`frontend/app.js` contains `clientSecret: "app_secret"` as a redacted placeholder. This is not a valid secret and must not be replaced with a real client secret in browser code. The current token exchange logic uses HTTP Basic authentication with that value, so this redacted file is for source-code publication/reference and will not authenticate as-is. For a working public browser application, configure the Cognito app client as a public client and implement Authorization Code Flow with PKCE, removing the client-secret Basic authentication.

Never commit AWS access keys, database passwords, Cognito client secrets, real invoice PDFs, customer data, or other credentials. Store backend secrets in AWS Secrets Manager and configure runtime values through environment variables.

## Application endpoints

- Frontend: `https://d2xup7khhjutnh.cloudfront.net/`
- API base: `https://kw0aa2gzxg.execute-api.ap-south-1.amazonaws.com/dev`

These are deployment references, not credentials. Update them if deploying another environment.

## Technology

HTML, CSS, JavaScript, Python, MySQL, `pypdf`, Amazon Web Services, Git and GitHub.

## Author

Prasad Patil
