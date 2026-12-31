# AWS Invoice Management & Approval Platform

An AWS-based invoice management application. Employees upload PDF invoices; AWS services process invoice content and store invoice records; Managers review, approve or reject invoices and can view approval history.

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
├── frontend/
│   └── app.js                 # Browser application logic
├── lambda/                    # Add the deployed Lambda source files here
│   ├── invoice-list-invoices/
│   ├── invoice-approval-history/
│   ├── invoice-get-invoice-details/
│   ├── invoice-s3-event-handler/
│   ├── invoice-generate-upload-url/
│   ├── invoice-approve-reject/
│   └── invoice-process-invoice/
├── layers/                    # Add layer build instructions/manifests here
├── docs/
│   └── architecture/          # Add architecture diagram/documentation here
├── .gitignore
├── requirements.txt
└── README.md
```

Only `frontend/app.js` is included in this starter package. Copy the actual deployed Lambda source files into their matching folders; do not use invented or placeholder Lambda code.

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

Vasim Bagwan — Cloud Infrastructure Specialist
