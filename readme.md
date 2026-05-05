# AWS Cloud Security Scanner

A full-stack cloud security scanner that analyzes AWS environments for potential security misconfigurations and displays findings through an interactive dashboard. The app allows users to select AWS services, run a scan, view severity-based results, and review governance, risk, and compliance summaries.

## Features

- Scan selected AWS services for security findings
- Validate AWS credentials before running scans
- View findings by service and severity level
- Display vulnerability and risk summaries through charts
- Review detailed security findings in a results table
- View GRC metrics including compliance score, risk score, and framework summaries
- Containerized with Docker Compose for easy local deployment

## Tech Stack

### Backend
- FastAPI (Python)
- boto3 (AWS SDK)
- Pydantic
- MongoDB
- STS-based authentication

### Frontend
- React + TypeScript
- TanStack Router & Query
- shadcn/ui
- Recharts (GRC trend visualization)

### Infrastructure
- Docker & Docker Compose
- Environment-based configuration

## Project Structure

```text
cloud-security-scanner/
│
├── backend/
├── frontend/
├── compose.yml
├── README.md
└── images/
    ├── main-page.png
    ├── scan-results.png
    └── grc-dashboard.png
```

## Screenshots

### Main Scan Page

Users can select which AWS services to scan, including IAM, EC2, S3, CloudTrail, GuardDuty, Lambda, RDS, EBS, SSM, and API Gateway.

<img width="1439" height="780" alt="Screenshot 2026-05-05 at 12 12 41 AM" src="https://github.com/user-attachments/assets/4f896d66-1238-4c20-a75a-59cfb99d1c25" />


### Scan Results Dashboard

The results dashboard shows severity distribution, vulnerability distribution by service, total scan findings, and a detailed findings table.

<img width="725" height="773" alt="Screenshot 2026-05-05 at 12 24 05 AM" src="https://github.com/user-attachments/assets/a19d7308-b438-4e79-8bb5-8f05b7d9d747" />

### GRC Dashboard

The GRC dashboard summarizes governance, risk, and compliance metrics, including overall compliance, risk score, framework results, and risk distribution.

<img width="1144" height="778" alt="Screenshot 2026-05-05 at 12 25 48 AM" src="https://github.com/user-attachments/assets/ba45c0e8-96b7-4912-91ab-f68d847e5363" />

## How to Run

Make sure Docker Desktop is installed and running.

From the project root folder, run:

```bash
docker compose up --build
```

Then open the frontend in your browser.

Common local URLs are:

```text
http://localhost:3000
```

or:

```text
http://localhost:5173
```

If you are not sure which port is being used, run:

```bash
docker ps
```

Then check the `PORTS` column for the frontend container.

## AWS Credentials

The app requires AWS credentials to scan an AWS account.

For safe testing, create a separate IAM user with limited permissions, such as:

```text
SecurityAudit
ReadOnlyAccess
```

## Supported AWS Services

The scanner interface supports checks for:

```text
S3
IAM
EC2
CloudTrail
GuardDuty
Lambda
RDS
EBS
SSM
API Gateway
```

## Example Findings

The scanner can identify findings such as:

```text
IAM user without MFA
Missing account password policy
Unused access keys
Multiple access keys on a user
Directly attached IAM policies
GuardDuty not enabled
VPC flow logs disabled
Default security group usage
Open security group egress
SSM-related configuration findings
```

## Limitations

This project is intended as a security scanning prototype. Some findings may require manual review to confirm whether they are true risks or false positives. Security scanner results should be used as guidance, not as final proof of compromise.

## Stopping the App

To stop the running containers, press:

```text
Control + C
```

Then run:

```bash
docker compose down
```

## Future Improvements

- Add user authentication
- Add exportable PDF or CSV reports
- Add remediation recommendations for each finding
- Add historical scan comparison
- Improve false-positive filtering
- Add scheduled scans
- Support additional cloud providers
