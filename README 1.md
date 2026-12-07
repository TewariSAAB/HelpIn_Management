# HelpIn — Installation, Deployment and Handover Guide

**For organisations taking over or redeploying the HelpIn project**  
**Repository:** https://github.com/TewariSAAB/HelpIn_Management  
**Guide updated:** 7 December 2026  
**Deployment region used by the repository:** `us-east-1` (N. Virginia)

> **Read this first:** HelpIn is a university-developed application and reference deployment, not an automatically certified production service. The code can be adapted for an organisation, but its current infrastructure is partly automated and partly configured in AWS manually. Follow the checks below before serving real users. **Do not reuse the original developer's AWS credentials, administrator account, database, or user data.**
>
> **Permission to reuse:** At the time this guide was prepared, the repository did **not** contain a `LICENSE` file. A public repository is not automatically permission to copy, modify or use software commercially. Obtain permission from the owner and agree on an appropriate licence before organisational adoption.

## Contents

1. [What is HelpIn?](#1-what-is-helpin)
2. [What gets copied—and what does not](#2-what-gets-copiedand-what-does-not)
3. [Requirements and costs](#3-requirements-and-costs)
4. [Folder structure](#4-folder-structure)
5. [Deployment overview](#5-deployment-overview)
6. [Step 1 — Copy the project](#6-step-1--copy-the-project)
7. [Step 2 — Prepare AWS and check the templates](#7-step-2--prepare-aws-and-check-the-templates)
   - [7A. Secrets and variables: complete setup](#7a-secrets-and-variables-complete-setup)
8. [Step 3 — Create the organisation's Amplify app](#8-step-3--create-the-organisations-amplify-app)
9. [Step 4 — Deploy the core infrastructure](#9-step-4--deploy-the-core-infrastructure)
10. [Step 5 — Deploy the application infrastructure](#10-step-5--deploy-the-application-infrastructure)
11. [Step 6 — Initialise the database](#11-step-6--initialise-the-database)
12. [Step 7 — Create the first administrator](#12-step-7--create-the-first-administrator)
13. [Step 8 — Configure and publish the frontend](#13-step-8--configure-and-publish-the-frontend)
14. [Step 9 — Configure RDS Proxy](#14-step-9--configure-rds-proxy)
15. [Step 10 — Set up security, audit logs and cost alerts](#15-step-10--set-up-security-audit-logs-and-cost-alerts)
16. [Step 11 — Test the complete system](#16-step-11--test-the-complete-system)
17. [Everyday management and changes](#17-everyday-management-and-changes)
18. [Backup, incident response and recovery](#18-backup-incident-response-and-recovery)
19. [Troubleshooting](#19-troubleshooting)
20. [Before real-world use](#20-before-real-world-use)
21. [Handover and acceptance checklist](#21-handover-and-acceptance-checklist)
22. [Helpful official documentation](#22-helpful-official-documentation)

---

### Quick configuration rule

HelpIn uses **four different places for configuration**. Do not mix them up: **GitHub Actions secrets** are for giving the deployment workflow access to AWS; **AWS Secrets Manager** stores the private MySQL password; **Amplify environment variables** tell the React website where its API and Cognito user pool are; **CloudFormation/Lambda variables** connect backend components to the new AWS resources. Follow the complete [secrets and variables checklist](#7a-secrets-and-variables-complete-setup) before deploying.

## 1. What is HelpIn?

**HelpIn** is a web platform designed to help newcomers, immigrants and refugees find useful information and local support. Visitors can view and search **accommodation**, **food support**, **jobs** and **recommendations**, and can use the **contact** feature. Authorised administrators manage service and job listings and view administration-related logs. Which features are suitable for real users depends on the receiving organisation's content verification and operating procedures.

The React website is hosted through **AWS Amplify Hosting**. A visitor's request passes to **Amazon API Gateway**, which invokes **AWS Lambda** functions. Data is stored in **Amazon RDS MySQL**; service images are stored in a private **Amazon S3** bucket. **Amazon Cognito** authenticates administrators. **EventBridge**, **SQS**, **SNS** and **CloudWatch** support event processing, notifications and monitoring.

```mermaid
flowchart TD
    Visitor[Visitor or administrator] --> Web[React website / Amplify Hosting]
    Web --> API[API Gateway REST API]
    Web --> Cognito[Amazon Cognito / Admin accounts]
    API --> Search[Search & Recommendation Lambda]
    API --> Admin[Admin Lambda]
    Search --> Proxy[RDS Proxy - separately configured]
    Admin --> Proxy
    Proxy --> DB[(RDS MySQL / Multi-AZ)]
    Search --> S3[(Private S3 images)]
    Admin --> S3
    Admin --> EB[EventBridge]
    EB --> Q[SQS queue / dead-letter queue]
    Q --> Events[Event Processor Lambda]
    Events --> Logs[CloudWatch Logs]
    Logs --> Alerts[SNS / operational review]
```

**Important architecture distinction:** The repository's current CloudFormation templates deploy **RDS MySQL**, but **do not create RDS Proxy**. The developer has used RDS Proxy in their AWS environment; a new organisation must configure it separately (Step 9) or extend the infrastructure templates. Likewise, **CloudTrail**, **GuardDuty** and **AWS Budgets** were configured in the developer's AWS environment, but are **not provisioned by the two checked-in stack templates**.

## 2. What gets copied—and what does not

| Included in this GitHub repository | Not transferred just by copying GitHub |
|---|---|
| React/Vite frontend source code | AWS account, AWS credits or IAM permissions |
| Node.js Lambda source code | Deployed Lambda functions or their runtime secrets |
| Two CloudFormation YAML templates | Existing RDS database records, snapshots or database passwords |
| GitHub Actions deployment workflows | Cognito users, administrator passwords or user groups in the old account |
| Frontend application routes and API client | Original Amplify domain and custom domain |
| Database initialisation function | Original S3 objects, CloudTrail history or monitoring alerts |
| Architecture screenshot in repository root | Manually created RDS Proxy, GuardDuty, CloudTrail or AWS Budgets settings |

An organisation must deploy the code in **its own AWS account**, configure access, create its own admin users, add **verified** service content and accept ongoing responsibility for operating costs, security and legal compliance.

## 3. Requirements and costs

Before starting, the receiving organisation needs:

- A GitHub account with permission to fork or reuse this code; permission/licence agreement as noted above.
- An AWS account with an active payment method and permission to use VPC, EC2 networking, NAT Gateway, RDS MySQL, RDS Proxy (if required), Lambda, S3, CloudFormation, Secrets Manager, KMS, Cognito, API Gateway, Amplify, EventBridge, SQS, SNS and CloudWatch.
- The ability to create/pass suitable **IAM roles** and configure security, logging and billing services. The original project used an AWS Academy `LabRole` with student-account restrictions; an external company must **not** use that role ARN.
- An email address for the first administrator and an email inbox for alerts.
- Git; **Node.js compatible with Vite 8** (use a current supported version such as Node.js 24), npm and **AWS CLI v2** for the command examples. Windows users can use Git Bash/WSL or translate the commands to PowerShell.
- A deployment budget. **RDS Multi-AZ, NAT Gateway, RDS Proxy, data transfer, storage and other AWS services can incur ongoing charges**, including during testing. Check current AWS prices and quotas before deployment.

All CLI examples below assume you are inside a terminal at the **repository root**, signed in to the **organisation's own AWS account**, and using `us-east-1`.

```bash
aws --version
node --version
npm --version
aws sts get-caller-identity
aws configure get region
```

If the last command does not show the intended organisation/account, **stop before deploying**. Use your organisation's approved SSO or short-lived credentials rather than sharing long-lived access keys.

## 4. Folder structure

```text
HelpIn_Management/
├── README.md                           # This handover document
├── helpin-core-stack.yaml              # Network, RDS, Cognito, S3, Secrets Manager
├── helpin-app-stack.yaml               # Lambda, API, events, alarms, SNS
├── .github/workflows/
│   ├── blank.yml                       # Deploy core stack manually from Actions
│   └── helpin-app.yml                  # Package Lambda code and deploy app stack
├── frontend/
│   ├── package.json                    # React/Vite dependencies and npm scripts
│   ├── src/App.jsx                     # Public and admin routes
│   ├── src/pages/                      # Public pages
│   ├── src/pages/admin/                # Administrator pages
│   └── src/services/
│       ├── api.js                      # API endpoint and API requests
│       └── authService.js              # Cognito login/session handling
└── lambda/
    ├── search-function/                # Read jobs and services
    ├── admin-function/                 # Admin CRUD, contacts and image uploads
    ├── recommendation-function/        # Recommendations
    ├── event-processor-function/       # Event queue and admin logs
    └── database-init-function/         # Create tables and insert example records
```

**Do not edit build output (`dist`) or `node_modules` and commit those folders.** Update the source code instead.

## 5. Deployment overview

Follow this order. The order matters because each stage uses outputs from an earlier stage.

| Order | Task | Result |
|---|---|---|
| 1 | Fork/clone and review licence and IAM permissions | Organisation-owned copy |
| 2 | Create Amplify Hosting app / learn its frontend URL | New website origin for CORS |
| 3 | Deploy **core** CloudFormation stack | VPC, RDS, S3, Cognito, secrets |
| 4 | Build Lambda ZIPs, deploy **app** CloudFormation stack | API, Lambda, events and alerts |
| 5 | Run database initialisation Lambda **once** | Required MySQL tables |
| 6 | Create a user in Cognito, add to `Admin`, set permanent password with CloudShell | Working admin login |
| 7 | Set frontend environment variables and redeploy Amplify | Website connected to own backend |
| 8 | Set up RDS Proxy if required | Connection pooling between Lambda and RDS |
| 9 | Set up CloudTrail, GuardDuty, AWS Budgets, backups and alerts | Operational controls |
| 10 | Test public site, admin, image upload, monitoring and recovery | Handover evidence |

**Deployment is not complete when CloudFormation says `CREATE_COMPLETE`.** Confirm actual API behaviour, database connectivity and administrative permissions.

## 6. Step 1 — Copy the project

1. Obtain reuse permission/licence, then fork the GitHub repository into the organisation's GitHub account or approved organisation repository.
2. Clone **the organisation's fork**. Replace `your-company` with the actual GitHub organisation/username:

```bash
git clone https://github.com/your-company/HelpIn_Management.git
cd HelpIn_Management
git status
```

3. Protect the `main` branch, turn on pull-request review where appropriate, and confirm who may approve changes.
4. Store environment settings in AWS/approved secret management; **never commit** AWS access keys, database passwords, Cognito admin passwords, access tokens or `.env` files. The `.gitignore` already excludes `.env`/`.env.*` except `.env.example`.
5. Agree on the repository owner, infrastructure owner, service owner, billing contact and security contact before deployment.

## 7. Step 2 — Prepare AWS and check the templates

**Region:** The included GitHub Actions workflows use `us-east-1`, and the architecture was developed for that region. If your organisation changes region, review all region settings, availability and service quotas first.

### Essential changes before deploying

| Location | Existing setting | Change needed |
|---|---|---|
| `helpin-app-stack.yaml` | `LambdaRoleArn` defaults to an AWS Academy account's `LabRole` ARN | Supply an **organisation-owned Lambda execution role ARN**; never reuse the default |
| `.github/workflows/helpin-app.yml` | Hard-coded `CorsAllowedOrigin=https://main.d9xfmagw49mex.amplifyapp.com` | Replace with **your own** Amplify/custom-domain URL |
| `.github/workflows/blank.yml` | Does not pass `AssetsCorsAllowedOrigin` | Pass **your own** website origin for S3 uploads |
| Both templates | Some defaults are sized for student testing | Review DB size, backups, subnet ranges, alert email, project names and cost |
| Both workflows | They expect `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` GitHub secrets | Use organisation-approved secure credentials; preferably update workflows to short-lived GitHub OIDC role assumption |
| `helpin-core-stack.yaml` | Single NAT Gateway; RDS deletion protection is off; RDS stack deletion policy is `Delete` | Review resilience and change deletion/snapshot protection before putting real data into the service |
| `helpin-app-stack.yaml` | No `AWS::RDS::DBProxy` | Follow Step 9 if RDS Proxy is required |

**Lambda role permissions:** The new execution role must trust the Lambda service and permit necessary CloudWatch Logs writes, VPC ENI operations, read access to the database secret, S3 object operations, access to relevant KMS keys, EventBridge publishing and other permissions used by the individual functions. Use the **least privilege** supported by the application's actual code. The person deploying CloudFormation also needs permission to **pass** that role to Lambda (`iam:PassRole`). The template currently **references an existing role**; it does not create a replacement role.

**Check templates before deployment:**

```bash
aws cloudformation validate-template --template-body file://helpin-core-stack.yaml --region us-east-1
aws cloudformation validate-template --template-body file://helpin-app-stack.yaml --region us-east-1
```

These commands only validate template structure; they do not prove that resource permissions, cost limits or dependencies are correct.

## 7A. Secrets and variables: complete setup

This is the **configuration checklist for a company copying HelpIn**. You do not copy the original author's keys, database password or user accounts. AWS generates some values during deployment; you then copy **the correct non-secret outputs** to the right configuration screen.

### A. Understand the four different settings

| Type | Stored or configured where? | Used for | Is it secret? |
|---|---|---|---|
| **GitHub Actions secrets** | GitHub repository → **Settings → Secrets and variables → Actions → Secrets → New repository secret** | Let the two existing GitHub Actions workflows deploy AWS resources | **Yes**: access key, secret key and temporary token |
| **AWS Secrets Manager** | AWS Console → **Secrets Manager → Secrets** | Stores the RDS MySQL username and password generated by the core stack | **Yes**: the stored password; the ARN is an identifier |
| **Amplify environment variables** | AWS Console → **Amplify → your app → Hosting/Environment variables** (menu names may vary) | Tell the React browser app which API and Cognito pool to use | **No** for the three `VITE_` identifiers below. Every `VITE_` variable is exposed in the built frontend |
| **CloudFormation parameters / Lambda environment variables** | CloudFormation stack parameters, or **Lambda → function → Configuration → Environment variables** | Wire backend functions to the database, API origins and messaging services | Mostly resource IDs, hostnames and ARNs; do **not** put the database password directly here |

**Never put an AWS access key, database password, admin password or Cognito token into a `VITE_` variable.** Those are embedded in the public website bundle when it is built.

### B. GitHub Actions: exactly which secrets do you create?

The checked-in workflows (`.github/workflows/blank.yml` and `.github/workflows/helpin-app.yml`) currently use these **exact names**:

| GitHub secret name | Where the value comes from | Important detail |
|---|---|---|
| `AWS_ACCESS_KEY_ID` | Organisation-approved AWS access credentials with deployment permissions | Not the AWS account number; never paste a root-user key |
| `AWS_SECRET_ACCESS_KEY` | The matching AWS secret access key | Do not publish or commit it; it is different from the MySQL password |
| `AWS_SESSION_TOKEN` | Session token if the credentials are **temporary**, such as AWS Academy/STS credentials | Temporary credentials expire. A later workflow run needs fresh credentials |

**To add them:** Open the organisation's GitHub repository → **Settings → Secrets and variables → Actions** → under **Repository secrets**, choose **New repository secret**, type the **exact name**, paste its value and save. Repeat for each required secret. You cannot read the stored secret value back from GitHub. For an organisation using environment-specific secrets, ensure the workflow is actually configured to use that environment; the current workflows reference ordinary `secrets` without selecting an environment.

**Which setup works?** The workflow as currently written was made for **temporary AWS Academy credentials** and passes all three fields to `aws-actions/configure-aws-credentials@v4`. A business using ordinary access-key credentials without a session token should **remove the `aws-session-token:` line** rather than invent a token. Prefer **GitHub OIDC with an AWS IAM role** for a long-term company deployment: after adding the AWS OIDC identity provider, a tightly scoped IAM trust policy and `id-token: write` permission, update both workflows to use `role-to-assume` instead of stored access keys. This is a **workflow change**, not a setting that is already supported by the checked-in files.

A GitHub workflow with the **existing temporary-credential method** expects a credentials step like this (illustrative extract):

```yaml
- name: Configure AWS Credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-session-token: ${{ secrets.AWS_SESSION_TOKEN }}
    aws-region: us-east-1
```

**Important:** GitHub **Actions variables** (accessed as `vars.NAME`) are different from **Actions secrets** (accessed as `secrets.NAME`). The existing workflows do not read custom GitHub `vars.*` values. If the organisation wants reusable non-secret variables such as `AMPLIFY_ORIGIN`, `LAMBDA_ROLE_ARN` or `AWS_REGION`, it must **modify the workflow** to reference them. Simply creating variables in GitHub will not replace the hard-coded URL or `LabRole` ARN automatically.

**Before running Actions:** Confirm the credentials belong to the receiving organisation's AWS account and have only the permissions required for CloudFormation, S3, IAM role passing and the resources being deployed. Anyone with permission to edit a workflow that runs with these credentials can potentially misuse them; protect workflow changes and GitHub branch access.

### C. AWS Secrets Manager: where is the database password?

1. Deploy `helpin-core-stack` (Step 4). In `helpin-core-stack.yaml`, the resource named **`HelpInDBSecret`** creates an AWS Secrets Manager secret with the name **`helpin/rds/mysql/master`** when the default `ProjectName=helpin` is used. For another project name, the secret is named `<ProjectName>/rds/mysql/master`.
2. The template generates a random **20-character** MySQL password and uses the username **`helpinadmin`**. It then uses those credentials when creating the RDS MySQL instance. The credentials are not stored in the GitHub repository.
3. To find the secret, open **CloudFormation → `helpin-core-stack` → Outputs → `DBSecretArn`**, or open **AWS Secrets Manager → Secrets** and locate the name in the correct AWS region/account.
4. The Lambda execution role must be allowed to use **`secretsmanager:GetSecretValue`** on this specific secret and appropriate KMS decryption permissions when needed. The application code reads the secret's JSON `username` and `password` at runtime.
5. **Do not create a `DB_PASSWORD` GitHub secret or Amplify variable for this project.** The Lambda code needs the **secret ARN** in `DB_SECRET_ARN`, not the raw MySQL password. Also do not copy the original developer's database password when transferring the service.

**Safe verification:** You can inspect the secret's *metadata* without printing its password:

```bash
aws cloudformation describe-stacks \
  --stack-name helpin-core-stack \
  --query "Stacks[0].Outputs[?OutputKey=='DBSecretArn'].OutputValue | [0]" \
  --output text --region us-east-1

aws secretsmanager describe-secret \
  --secret-id helpin/rds/mysql/master \
  --query '{Name:Name,ARN:ARN}' \
  --region us-east-1
```

**If rotating the password:** Use an RDS-compatible Secrets Manager rotation process and test database connectivity afterwards. **Changing only the JSON password in Secrets Manager without updating the actual MySQL user password can break HelpIn.** Restrict access to view secret values, rotate credentials on staff changes or according to policy, and never paste them into logs, screenshots or support tickets.

### D. AWS CloudFormation: parameters an organisation must review

The CloudFormation templates use **parameters** (entered at stack creation/update). They are not all GitHub secrets:

| Template | Parameter or group | What to enter / review |
|---|---|---|
| `helpin-core-stack.yaml` | `ProjectName` | Default `helpin`. Changing this changes resource names, including the database secret name |
| Core | `AssetsCorsAllowedOrigin` | **Exact website origin**, such as `https://main.<YOUR_APP_ID>.amplifyapp.com` (no path or trailing slash); required for browser-to-S3 uploads |
| Core | `VpcCidr`, `PublicSubnet1Cidr`, `PublicSubnet2Cidr`, `PrivateAppSubnet1Cidr`, `PrivateAppSubnet2Cidr`, `PrivateDataSubnet1Cidr`, `PrivateDataSubnet2Cidr` | Check the network ranges do not overlap organisation networks |
| Core | `DBName`, `DBInstanceClass`, `DBAllocatedStorage`, `DBBackupRetentionDays` | Review database name, size, price and retention; templates have student-project defaults |
| `helpin-app-stack.yaml` | `CoreStackName` | Must match the deployed core stack's **stack name**, normally `helpin-core-stack` |
| App | `LambdaRoleArn` | **Your organisation's** approved Lambda execution role ARN. The existing default contains the original student AWS account and is **not portable** |
| App | `CorsAllowedOrigin` | The same **website origin** as above, for browser-to-API requests |
| App | `LambdaRuntime`, `LambdaMemory` | Review supported runtime (`nodejs24.x` in the checked-in template), memory and cost |
| App | `SearchFunctionS3Key`, `AdminFunctionS3Key`, `RecommendationFunctionS3Key`, `EventProcessorFunctionS3Key`, `DatabaseInitFunctionS3Key` | Lambda package paths uploaded into the core stack's deployment S3 bucket; the GitHub workflow fills these in |
| App | `AlertEmail` | Optional mailbox for SNS notifications. Confirm any SNS subscription email |

**Where to enter them:** In AWS Console, open **CloudFormation → Stacks → Create stack/Update stack → Specify stack details → Parameters**. When using the AWS CLI, add them to `aws cloudformation deploy --parameter-overrides` as shown in Steps 4–5. Avoid blindly accepting defaults.

**Important:** The current application workflow has the old website URL **written literally** in `.github/workflows/helpin-app.yml`; GitHub secrets or Amplify environment variables **do not change that string**. Replace the `CorsAllowedOrigin` workflow parameter yourself (and add `AssetsCorsAllowedOrigin` to the core workflow). The `LambdaRoleArn` also needs an organisation-owned value; otherwise the app stack will try the developer's AWS Academy role.

### E. Lambda environment variables: exact names and functions

The application CloudFormation template **creates these values automatically** by importing the core stack's outputs. Normally you do **not** type them into every Lambda console page. This table is for setup checks and troubleshooting.

| Variable | Meaning / source | Used by |
|---|---|---|
| `DB_HOST` | Database endpoint hostname exported by core stack; if using RDS Proxy, **change to the proxy endpoint and update infrastructure as code** | Search, Admin, Recommendation, Database Init |
| `DB_PORT` | MySQL port exported by core stack, normally `3306` | Search, Admin, Recommendation, Database Init |
| `DB_NAME` | Database name exported by core stack (`helpindb` by default) | Search, Admin, Recommendation, Database Init |
| `DB_SECRET_ARN` | ARN of **AWS Secrets Manager** database secret; **not the password** | Search, Admin, Recommendation, Database Init |
| `ASSETS_BUCKET` | Name of private S3 bucket for service images/assets | Search, Admin, Event Processor |
| `CORS_ALLOWED_ORIGIN` | Allowed website origin passed from app-stack `CorsAllowedOrigin` | Search, Admin, Recommendation, Event Processor |
| `EVENT_BUS_NAME` | EventBridge event bus generated by app stack | Admin |
| `ALERT_TOPIC_ARN` | SNS topic ARN generated by app stack | Admin, Event Processor |
| `REQUIRED_ADMIN_GROUP` | Cognito group name from core outputs (`Admin`) | Admin, Event Processor |
| `EVENT_LOG_GROUP_NAME` | CloudWatch Logs group for the Event Processor Lambda | Event Processor |

The **Event Processor** does not connect directly to MySQL and has no `DB_HOST`. The **Database Init** Lambda only receives the four `DB_*` values. API Gateway and Cognito protected routes are configured through the templates, not through a frontend admin password variable.

**How to check values:** AWS Console → **Lambda → Functions → select a HelpIn function → Configuration → Environment variables**. Read the values, compare them with CloudFormation outputs, and check whether the latest stack update has reset a previously manual RDS Proxy change. Alternatively:

```bash
aws lambda get-function-configuration \
  --function-name helpin-search-function \
  --query 'Environment.Variables' \
  --output table --region us-east-1
```

This displays resource names/ARNs, not the database password; still treat infrastructure details as internal operational information. **Do not put literal AWS database passwords, AWS keys or admin passwords into these Lambda variables.**

### F. Amplify / React: three required `VITE_` variables

After both stacks are deployed, copy the **non-secret outputs** to **AWS Amplify → your app → Environment variables** (and to the correct branch environment if applicable):

| Amplify variable (exact spelling) | Copy from CloudFormation | Example shape |
|---|---|---|
| `VITE_API_BASE_URL` | `helpin-app-stack` → Outputs → `ApiInvokeUrl` | `https://<API_ID>.execute-api.us-east-1.amazonaws.com/prod` |
| `VITE_COGNITO_USER_POOL_ID` | `helpin-core-stack` → Outputs → `CognitoUserPoolId` | `us-east-1_XXXXXXXXX` |
| `VITE_COGNITO_CLIENT_ID` | `helpin-core-stack` → Outputs → `CognitoUserPoolClientId` | `<APP_CLIENT_ID>` |

**Steps:** Add all three names and values; save; **redeploy/rebuild** the Amplify frontend. Vite embeds them during the frontend build—changing them in the console without starting a new build may leave the old API/Cognito IDs in the website. The API URL must include `/prod` and should not end with an extra `/`, because `frontend/src/services/api.js` appends paths such as `/jobs` and `/services`.

For local development only, place them in `frontend/.env.local` (which is ignored by Git). **Never place AWS credentials or MySQL passwords in this file**. The code reads these values in `frontend/src/services/api.js` and `frontend/src/services/authService.js`. See [Step 8](#13-step-8--configure-and-publish-the-frontend) for the complete local-development example.

### G. Final verification: where each value should be

- [ ] **GitHub Actions repository secrets:** Only the approved AWS deployment credentials (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` **for temporary credentials**) are configured for the current workflows; or the workflows are securely changed to OIDC.
- [ ] **CloudFormation core stack:** `AssetsCorsAllowedOrigin` is the organisation's actual website origin; the core stack created a **new** `DBSecretArn` and Cognito pool.
- [ ] **CloudFormation app stack:** `LambdaRoleArn` belongs to the organisation, `CorsAllowedOrigin` matches the website and all five Lambda S3 keys point to uploaded packages.
- [ ] **AWS Secrets Manager:** New `helpin/rds/mysql/master` secret exists; the Lambda role can read it; the password has **not** been pasted into GitHub/Amplify.
- [ ] **Lambda:** `DB_SECRET_ARN` refers to the new secret, `DB_HOST` points to the intended **RDS or RDS Proxy endpoint**, and S3/messaging/authorisation variables are correct.
- [ ] **Amplify:** All three `VITE_` settings come from the **new** stacks; a fresh build has completed.
- [ ] **Cognito administrator:** A new user is in `Admin`, has a permanent password set securely using CloudShell and can sign in through the new frontend.
- [ ] **Security check:** No secrets in committed `.env` files, public GitHub issues, build logs, screenshots or frontend JavaScript bundles. If credentials were exposed, revoke/rotate them promptly.

---

## 8. Step 3 — Create the organisation's Amplify app

The core and app templates need the **website origin** for S3/API cross-origin requests. The simplest approach is to create the Amplify application first, then finish its configuration after the backend exists.

1. In **AWS Console → Amplify → Create new app**, connect the organisation's GitHub fork and select the intended branch (normally `main`).
2. This is a React/Vite app in the **`frontend/` subfolder**, not the repository root. Configure Amplify for a monorepo with app root `frontend`, installation command `npm ci`, build command `npm run build` and build output `dist` **relative to that app root**. Confirm build settings shown by Amplify before starting a build.
3. Select a build image/Node version compatible with the current Vite version. Do **not** deploy your AWS credentials to browser environment variables.
4. Record the website origin shown by Amplify, for example `https://main.<NEW_AMPLIFY_APP_ID>.amplifyapp.com`. Copy the **exact** scheme and hostname **without a trailing `/`**.
5. You may need to postpone the first successful frontend build until Step 13, when the API and Cognito environment variables are available.
6. Add an Amplify **single-page application rewrite** so direct visits to `/jobs`, `/services/...`, `/login`, and `/admin` load React's `index.html`, without rewriting real static files.

If using the Amplify console's **monorepo** settings, the build specification is similar to:

```yaml
version: 1
applications:
  - appRoot: frontend
    frontend:
      phases:
        preBuild:
          commands:
            - npm ci
        build:
          commands:
            - npm run build
      artifacts:
        baseDirectory: dist
        files:
          - '**/*'
      cache:
        paths:
          - node_modules/**/*
```

Set the Amplify app's monorepo root/`AMPLIFY_MONOREPO_APP_ROOT` consistently to `frontend` if your console does not set it automatically. This example is **guidance for configuration**, not a file that already exists in this repository.

## 9. Step 4 — Deploy the core infrastructure

The **core stack** creates the network and stateful resources needed by the application: VPC, two Availability Zones and subnets, Internet Gateway, **one** NAT Gateway, security groups, RDS MySQL (Multi-AZ), encrypted S3 buckets, Secrets Manager, and Cognito User Pool/Client/groups.

### Easy option: AWS CloudFormation console

1. Go to **CloudFormation → Create stack → With new resources**.
2. Upload `helpin-core-stack.yaml`.
3. Enter stack name **`helpin-core-stack`**. The app stack imports outputs using this name.
4. Set `AssetsCorsAllowedOrigin` to the **new Amplify URL**; do not leave `*` for a production deployment.
5. Review the other parameters and their costs (for example RDS instance size, backup days and network CIDRs).
6. Check the changes and create the stack. Wait for `CREATE_COMPLETE` (or investigate the first failure in **Events**).
7. In the stack's **Outputs** tab, save these non-secret values: `CognitoUserPoolId`, `CognitoUserPoolClientId`, `AssetsBucketName`, `LambdaDeploymentBucketName` and `DBEndpointAddress`. Do not copy the database password into documents.

### Alternative: AWS CLI

Replace `YOUR_AMPLIFY_ORIGIN` with the real URL. **The value must be an origin, not a path.**

```bash
# Set this to your own Amplify website origin (no trailing slash).
FRONTEND_ORIGIN='https://main.your-amplify-id.amplifyapp.com'

aws cloudformation deploy \
  --stack-name helpin-core-stack \
  --template-file helpin-core-stack.yaml \
  --parameter-overrides \
    AssetsCorsAllowedOrigin="$FRONTEND_ORIGIN" \
  --region us-east-1

aws cloudformation describe-stacks \
  --stack-name helpin-core-stack \
  --query 'Stacks[0].Outputs' \
  --output table --region us-east-1
```

**Important:** `main.your-amplify-id.amplifyapp.com` is only an example. Replace it with your actual Amplify domain before running the command.

**How database credentials work:** The template automatically generates a database password and saves it in **AWS Secrets Manager**. Lambda reads the secret at runtime through its IAM role; the administrator should **not** put the password in source code or GitHub Actions secrets.

## 10. Step 5 — Deploy the application infrastructure

The **application stack** creates API Gateway, four main Lambda functions plus the **database initialisation Lambda**, CloudWatch log groups and alarms, an EventBridge event bus, an SQS processing queue with dead-letter queue, and an SNS topic.

### Recommended path: GitHub Actions, after fixing account-specific values

First complete the [GitHub secrets and variables setup](#7a-secrets-and-variables-complete-setup).

1. In the organisation's fork, open `.github/workflows/blank.yml` and `.github/workflows/helpin-app.yml`.
2. Change the old Amplify origin in **both deployment processes**. For the core workflow, pass `AssetsCorsAllowedOrigin` to the `aws cloudformation deploy` command. For the app workflow, replace the existing hard-coded `CorsAllowedOrigin`.
3. Change how the app workflow supplies `LambdaRoleArn`; it must be **your Lambda execution role**, not the student `LabRole` default. You can pass this with `--parameter-overrides LambdaRoleArn=<YOUR_LAMBDA_ROLE_ARN>`.
4. Give the workflow **approved short-lived AWS credentials**. The existing workflows expect repository secrets named `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN` because they were developed in a student lab. Those secrets do **not** copy when a repository is forked. Prefer adapting the workflow to **GitHub OIDC** instead of storing long-lived keys.
5. In **GitHub → Actions**, run **Deploy HelpIn Core CloudFormation Stack** (only if it has not already been deployed), then **Deploy HelpIn Application CloudFormation Stack**.
6. When launching the app workflow, you can enter an `alert_email`. If Amazon SNS sends an email, **confirm the subscription** or alerts will not arrive.
7. Check the app stack reaches `CREATE_COMPLETE` or `UPDATE_COMPLETE`; inspect its Outputs, especially `ApiInvokeUrl`.

**What the app workflow actually does:** It installs production packages for each Lambda folder, builds ZIP files, uploads them to the S3 **deployment bucket** exported by the core stack, and deploys `helpin-app-stack.yaml` with the uploaded S3 object keys.

### Alternative: manually package and deploy from a terminal

The following commands are **Bash examples** (Git Bash/WSL/Linux/macOS). Use them if your organisation is not using GitHub Actions.

```bash
mkdir -p build
for function in search-function admin-function recommendation-function event-processor-function database-init-function; do
  npm install --omit=dev --prefix "lambda/$function"
  (cd "lambda/$function" && zip -qr "../../build/$function.zip" .)
done

DEPLOY_BUCKET=$(aws cloudformation describe-stacks \
  --stack-name helpin-core-stack \
  --query "Stacks[0].Outputs[?OutputKey=='LambdaDeploymentBucketName'].OutputValue" \
  --output text --region us-east-1)

for function in search-function admin-function recommendation-function event-processor-function database-init-function; do
  aws s3 cp "build/$function.zip" \
    "s3://$DEPLOY_BUCKET/lambda/organisation-setup/$function.zip" \
    --region us-east-1
done
```

Before running the app deployment command, **set your organisation's actual Lambda role ARN and Amplify origin**. Replace the placeholders; never run the example unchanged.

```bash
# Set both values for your organisation before deploying.
LAMBDA_ROLE_ARN='arn:aws:iam::123456789012:role/HelpInLambdaExecutionRole'
FRONTEND_ORIGIN='https://main.your-amplify-id.amplifyapp.com'

aws cloudformation deploy \
  --stack-name helpin-app-stack \
  --template-file helpin-app-stack.yaml \
  --parameter-overrides \
    CoreStackName=helpin-core-stack \
    LambdaRoleArn="$LAMBDA_ROLE_ARN" \
    CorsAllowedOrigin="$FRONTEND_ORIGIN" \
    SearchFunctionS3Key=lambda/organisation-setup/search-function.zip \
    AdminFunctionS3Key=lambda/organisation-setup/admin-function.zip \
    RecommendationFunctionS3Key=lambda/organisation-setup/recommendation-function.zip \
    EventProcessorFunctionS3Key=lambda/organisation-setup/event-processor-function.zip \
    DatabaseInitFunctionS3Key=lambda/organisation-setup/database-init-function.zip \
  --region us-east-1

aws cloudformation describe-stacks \
  --stack-name helpin-app-stack \
  --query 'Stacks[0].Outputs' \
  --output table --region us-east-1
```

**Safety check:** The account ID `123456789012`, `HelpInLambdaExecutionRole` name and `main.your-amplify-id.amplifyapp.com` above are **examples**, not deployable organisation values. Replace them before executing the command.

**Tip:** Use a unique S3 prefix per new release (for example `lambda/<commit-sha>/...`). Reusing the same S3 key can make it difficult for CloudFormation to recognise a new Lambda package.

**After any API route change:** Confirm the API Gateway `prod` stage is using a new deployment. The template contains a named deployment resource (`HelpInApiDeploymentV8`); a code or method edit does not always produce the API deployment you expected. If routes are stale, create a new controlled API deployment and update infrastructure as code rather than only modifying the live console.

## 11. Step 6 — Initialise the database

Creating the RDS instance **does not create the application's tables**. The application stack deploys a Lambda named **`helpin-database-init-function`**, which creates tables such as `services` and `jobs`.

1. In **AWS → Lambda**, open `helpin-database-init-function`.
2. In **Test**, create a test event with `{}` and invoke the function **once** on a new, empty database.
3. Read the execution response and CloudWatch Logs. The response should indicate success and the number of records found/created.
4. Visit the API URLs `/services` and `/jobs` to confirm they return JSON rather than database errors.
5. Check that no migration or real data is overwritten if re-running the function.

**Critical content warning:** The current initializer also inserts **illustrative records** when tables are empty, including `example.com` URLs and placeholder telephone numbers. These are **not verified real service providers**. **Delete or replace them before serving real visitors**, and use a controlled migration/seed process for production.

There is also a `contact_messages` table, which the Admin Lambda creates when required. Confirm contact functionality and privacy/retention rules separately.

## 12. Step 7 — Create the first administrator (Cognito Console + CloudShell)

**Use this method for the current HelpIn application:** create the person in the **Amazon Cognito Console**, add them to the **`Admin`** group, then use **AWS CloudShell once** to set a permanent password. Repeat these steps for each new administrator. The core CloudFormation stack already creates the Cognito User Pool, App Client and groups, **but it does not create individual users**.

### Part A — Create the user in Cognito

1. Sign in to the **organisation's own AWS account** and select **US East (N. Virginia) `us-east-1`**. Do not use the original student's AWS account.
2. Open **Amazon Cognito → User pools** and choose the new **`helpin-user-pool`**. To avoid selecting the wrong pool, check the `CognitoUserPoolId` value under **CloudFormation → Stacks → `helpin-core-stack` → Outputs**.
3. Open **User management → Users → Create user**. Enter the person's chosen username and a working email address. Follow the Console's required fields and create the user. Record the **username** (not their password).
4. Open **User management → Groups → `Admin` → Add user to group**, select the new username and save. Alternatively, open the user and assign their group there. **The user must belong to `Admin`**; merely creating the account does not grant HelpIn administrator permissions.
5. The new user's **Confirmation status** will commonly show **`Force change password`** because Cognito assigned a temporary password. **This is expected.** In the current HelpIn version, signing in with that temporary password does *not* complete Cognito's `NEW_PASSWORD_REQUIRED` challenge. On this status, **Reset password may also be disabled in the Cognito Console**. Continue with Part B.

### Part B — Use AWS CloudShell to set a permanent password

1. In the same AWS Console, click the **CloudShell** terminal icon near the top navigation bar (or search for **CloudShell**). Make sure you are in `us-east-1`.
2. In CloudShell, first check the account. The account number must match **the receiving organisation's AWS account**, not the developer's old account:

```bash
aws sts get-caller-identity --query Account --output text
```

3. Copy the Cognito User Pool ID automatically from the new core stack's outputs, and specify the exact **username** created in Part A. **Change `YOUR_ADMIN_USERNAME`** before running the second line:

```bash
USER_POOL_ID=$(aws cloudformation describe-stacks \
  --stack-name helpin-core-stack \
  --query "Stacks[0].Outputs[?OutputKey=='CognitoUserPoolId'].OutputValue | [0]" \
  --output text --region us-east-1)

ADMIN_USERNAME='YOUR_ADMIN_USERNAME'

echo "Cognito User Pool: $USER_POOL_ID"
echo "Admin username: $ADMIN_USERNAME"
```

If the pool is blank or `None`, stop and check that you are using the correct AWS account, region and stack name. If you chose a different stack name, update the command to match.

4. Run these commands in **CloudShell Bash**. They ask for a new password **without printing it on the screen or writing the literal password into shell command history**. Type a unique, strong password that meets your Cognito password policy (the current template requires at least eight characters, with uppercase, lowercase and a number; a longer password is recommended). **Do not use the old temporary password**.

```bash
read -r -s -p 'Enter a NEW permanent admin password: ' ADMIN_PASSWORD
echo

aws cognito-idp admin-set-user-password \
  --user-pool-id "$USER_POOL_ID" \
  --username "$ADMIN_USERNAME" \
  --password "$ADMIN_PASSWORD" \
  --permanent \
  --region us-east-1

unset ADMIN_PASSWORD
```

An empty response with no error usually means the command succeeded. **Do not paste passwords into the README, GitHub, chat, screenshots or shared logs.** While this approach avoids a literal password in shell history, CLI arguments can briefly be visible to processes with access to the shell session; use only a trusted administrator session and follow company password-handling policies.

5. Check that Cognito now shows `CONFIRMED` and that the user belongs to `Admin`:

```bash
aws cognito-idp admin-get-user \
  --user-pool-id "$USER_POOL_ID" \
  --username "$ADMIN_USERNAME" \
  --query '{Username:Username,Status:UserStatus,Enabled:Enabled}' \
  --region us-east-1

aws cognito-idp admin-list-groups-for-user \
  --user-pool-id "$USER_POOL_ID" \
  --username "$ADMIN_USERNAME" \
  --query 'Groups[].GroupName' \
  --region us-east-1
```

The first result should include **`"Status": "CONFIRMED"`** and **`"Enabled": true`**; the second must include **`"Admin"`**. Refresh the Cognito user's page to see the updated confirmation status.

### Part C — Test the login

1. Make sure the HelpIn frontend has the **new** `VITE_COGNITO_USER_POOL_ID`, `VITE_COGNITO_CLIENT_ID` and `VITE_API_BASE_URL` (Step 8) and has been rebuilt.
2. Open the organisation's site at **`https://<YOUR_WEBSITE>/login`**.
3. Enter the **exact Cognito username** and the newly set permanent password. The temporary password is no longer needed.
4. Open `/admin`, then check the services/jobs dashboard and try a protected action. If the dashboard appears but updates return **403**, confirm `Admin` group membership and sign out/sign back in to obtain a fresh token.
5. Give every administrator their **own account**. When an administrator leaves, disable or remove their access in Cognito. Store any credentials or recovery information only using the organisation's approved secure process.

**Permissions needed:** Whoever uses CloudShell must have permission to view the CloudFormation stack outputs and use the Cognito operations `AdminSetUserPassword`, `AdminGetUser` and `AdminListGroupsForUser`. A restricted AWS Academy/student role may block these commands even if the Console lets you view users. Contact the AWS account administrator to grant appropriate permissions; do **not** weaken Cognito security to work around an access denial.

**Current security limitations:** The checked-in User Pool template has `MfaConfiguration: OFF` and `AllowAdminCreateUserOnly: false`. This first-admin procedure matches the existing code but **is not a complete production identity-management policy**. Before real-world use, review MFA, secure provisioning, self-registration, email verification, password recovery, audit logging and least-privilege access. The backend, not the frontend `/admin` route alone, must enforce `Admin` group authorisation.

## 13. Step 8 — Configure and publish the frontend

The frontend reads its backend settings from **three Vite environment variables** in `frontend/src/services/api.js` and `frontend/src/services/authService.js`. The complete cross-service mapping is also shown in [Section 7A](#7a-secrets-and-variables-complete-setup).

| Environment variable | Where to get it | Example format |
|---|---|---|
| `VITE_API_BASE_URL` | App stack output `ApiInvokeUrl` | `https://<API_ID>.execute-api.us-east-1.amazonaws.com/prod` |
| `VITE_COGNITO_USER_POOL_ID` | Core stack output `CognitoUserPoolId` | `us-east-1_XXXXXXXXX` |
| `VITE_COGNITO_CLIENT_ID` | Core stack output `CognitoUserPoolClientId` | `xxxxxxxxxxxxxxxxxxxxxxxxxx` |

**These are public browser configuration identifiers, not passwords.** Still avoid committing environment files so each environment uses its own values. In the Amplify console, open the application/branch's **Environment variables** and enter the organisation's values; trigger a new build after changes.

To run the site locally, create **`frontend/.env.local`** (it is excluded by `.gitignore`):

```dotenv
VITE_API_BASE_URL=https://<NEW_API_ID>.execute-api.us-east-1.amazonaws.com/prod
VITE_COGNITO_USER_POOL_ID=us-east-1_<NEW_POOL_ID>
VITE_COGNITO_CLIENT_ID=<NEW_APP_CLIENT_ID>
```

```bash
cd frontend
npm ci
npm run dev
# Open the local URL Vite prints (usually http://localhost:5173)
```

**For local testing:** API Gateway and S3 CORS are initially configured for the organisation's Amplify URL, not `http://localhost:5173`. Use a controlled temporary CORS change for local development and revert it before go-live. Do not solve CORS errors by leaving `*` in production.

**To check the production build:**

```bash
npm run build
npm run preview
```

**When you go live:** Confirm the Amplify deployed domain, browser devtools (network/console), React deep links, API CORS and S3 image-upload CORS. Any new domain (including a custom domain) must be reflected in both the **core stack `AssetsCorsAllowedOrigin`** and **app stack `CorsAllowedOrigin`**, followed by the necessary updates/redeployment.

**Token format:** The checked-in `frontend/src/services/api.js` sends the Cognito token **directly** as the `Authorization` header on protected routes. Do **not** add the word `Bearer` when manually reproducing the current app's protected API requests. Confirm the exact token and authorizer configuration before changing the authentication implementation.

## 14. Step 9 — Configure RDS Proxy

**RDS Proxy has been used in the original HelpIn deployment, but it is NOT created by the provided CloudFormation stacks.** Organisations can deploy the checked-in app without it, because the templates currently point Lambda `DB_HOST` to the **direct RDS endpoint**. To reproduce the developer's later architecture, do the following as a **separate, tracked change**:

1. In **AWS Console → RDS → Proxies → Create proxy**, create a **MySQL** proxy for the organisation's HelpIn RDS database.
2. Keep it in the **same VPC**, with suitable private subnets and security groups. Allow MySQL traffic from the Lambda security group to the proxy security group and from the proxy security group to the RDS database security group on **port 3306**. Keep the database private.
3. Configure the proxy to access the database credential in **Secrets Manager** with a suitable **IAM role**. Review KMS permissions if customer-managed encryption keys are used. Select appropriate authentication and TLS requirements (the current Lambda MySQL client configuration may need changes if TLS is enforced).
4. Wait for the proxy and its database target to become **Available**; confirm the target is healthy.
5. Copy the **proxy endpoint DNS name** (not the ARN). For each database-using Lambda—`helpin-search-function`, `helpin-admin-function`, `helpin-recommendation-function` and `helpin-database-init-function`—set **`DB_HOST`** to the proxy endpoint and test database connectivity.
6. **Make this setting permanent in infrastructure as code.** Otherwise a future `helpin-app-stack` deployment can reset `DB_HOST` to the RDS endpoint exported by the core stack. A long-term solution is to add proxy resources/outputs and import the proxy endpoint in the Lambda definitions.
7. Test searches, admin create/update/delete operations and database initialisation (on a safe test database only). Monitor connection errors, latency, proxy target health and RDS metrics.

**RDS Proxy is not an automatic backup system.** Keep RDS Multi-AZ, point-in-time recovery and tested restore procedures. The **Event Processor Lambda** does not currently have a `DB_HOST` environment variable, so it is not in the list of database connection changes above.

## 15. Step 10 — Set up security, audit logs and cost alerts

These controls exist in the original developer's AWS environment, but **copying this GitHub repository does not automatically reproduce all of them**.

| Control | New organisation should do |
|---|---|
| **CloudTrail** | Configure trails/event recording for important account and resource activity; define a secure log destination, retention and access controls. Verify events can be queried. |
| **GuardDuty** | Enable in the deployed region, designate a reviewer for findings, configure alert routing and record response actions. |
| **AWS Budgets** | Create monthly budgets and threshold notifications for the actual payer/account; confirm recipient email and who may approve spending changes. |
| **CloudWatch** | Check five Lambda log groups, Lambda error alarms, SQS queue-age alarm and SNS notifications. Confirm log retention is acceptable. |
| **SNS** | Subscribe an operations email if not already done; confirm the subscription invitation. |
| **KMS / Secrets Manager** | Use encrypted storage, restrict secret reading and protect/rotate database credentials in a controlled process. |
| **Cognito** | Review Admin membership, password recovery, MFA and access removal. Do not use a shared admin login. |
| **S3** | Keep public access blocked; review signed URL behaviour, object lifecycle and permitted CORS origins. |
| **API Gateway** | Check all protected routes require correct authentication and that rate limiting/throttling and appropriate edge protection are configured. |
| **IAM** | Replace the student role with least-privilege production roles; enable audit/change control and avoid permanent personal keys. |

**Cost note:** The architecture uses a **single NAT Gateway** to reduce costs. This is a resilience trade-off: if the NAT Gateway or its Availability Zone fails, internet-dependent functions can be affected. An organisation should review whether additional NAT capacity, private VPC endpoints or a different network design is justified.

## 16. Step 11 — Test the complete system

A successful deployment needs **real functional checks**, not just a green status in CloudFormation. Do not test deletion against irreplaceable data.

### Public read-only tests

```bash
# Replace with the ApiInvokeUrl output from helpin-app-stack.
API_URL='https://<NEW_API_ID>.execute-api.us-east-1.amazonaws.com/prod'

curl -i "$API_URL/services"
curl -i "$API_URL/jobs"
curl -i "$API_URL/recommendations"
```

Check that the result is HTTP 200 and valid JSON (it may contain an empty array until genuine content is added). If 500, inspect the Search/Recommendation Lambda logs and RDS connectivity. If `403`/`401`, check the correct public vs protected route.

### Website tests

- Homepage, About, Accommodation, Food Support, Jobs, Recommendations, details and Contact pages load on desktop and mobile.
- Filters/search show sensible results; verified links point to genuine service providers.
- Images load correctly from the private S3 bucket using signed URLs.
- Refreshing or opening a deep link directly works (Amplify SPA rewrite).
- The login page loads; password reset works with a verified email address.

### Administrator tests

- Sign in at **`/login`**, then visit **`/admin`**.
- Create, edit and delete a test service and a test job; confirm changes on the public website.
- Upload a **JPEG, PNG or WebP up to 5 MB** as a service image; test invalid format/oversize handling.
- Verify that a regular non-admin Cognito user cannot successfully call protected operations; backend should reject unauthorised requests.
- Check `/admin/logs`, EventBridge, SQS and event-processing Lambda logs after an admin change. Review any dead-letter queue messages.
- Test the contact form, storage of messages and authorised handling of personal details.

### Operations tests

- Confirm SNS alert email subscription, CloudWatch alarms and log access.
- Confirm CloudTrail logging, GuardDuty findings access and AWS Budgets notifications are enabled for **this** AWS account.
- Confirm the actual RDS endpoint/proxy target health and automatic backup settings.
- Use **Postman** (API checks) and **Chrome Lighthouse** (performance/accessibility) for evidence; capture dated test results, defects and retests.
- Define agreed availability, response targets, recovery time objectives (RTO) and recovery point objectives (RPO). Do **not** claim recovery objectives are met until a restore/failover exercise has been performed.

## 17. Everyday management and changes

Once HelpIn is handed over, the receiving organisation should name a **Service Owner**, **Technical Owner**, **Security/Privacy Owner** and **Billing Owner**; one person may hold more than one role if appropriate.

| Activity | Practical routine |
|---|---|
| Check health | Review error alarms, API/Lambda errors, queue depth, RDS/proxy health and user reports. |
| Update listings | Admin verifies the provider, details, website URL, phone number, date and consent/right to publish images. |
| Respond to an incident | Record the incident, severity, impact, start/end times, actions, user communication and cause. |
| Make a change | Make a Git commit and pull request, review, test in staging, approve, deploy, verify, record any rollback. |
| Handle access | Onboard/offboard individual Cognito admins and IAM operators, review membership periodically. |
| Watch costs | Check budgets and service spend; review NAT, RDS Multi-AZ, proxy and log/storage usage. |
| Improve service | Review incidents, user feedback, accessibility results and the Service Management Plan. |

**Keeping deployment and console changes in sync:** CloudFormation and GitHub should be the source of truth. A manual console fix (especially Lambda `DB_HOST`, Cognito settings, API CORS or security groups) can be **overwritten** at the next stack update. Record it, then add the equivalent change to infrastructure as code.

## 18. Backup, incident response and recovery

**Current stack defaults to note:** RDS uses **Multi-AZ** and sets automated backup retention to **7 days**. The database is **not publicly accessible**. The checked-in template sets **DeletionProtection: false** and **DeletionPolicy: Delete** for the RDS resource and assets bucket; this is **not safe as a production data-retention policy**. Review **retention, final snapshots, deletion protection and backup restoration** before any real-world service is launched.

### If something fails

| Symptom | First things to check | Recovery direction |
|---|---|---|
| Website blank / build fails | Amplify build logs, Node version, Vite environment variables, JS console | Fix build/configuration and redeploy known-good commit. |
| Public API returns 500 | API Gateway logs, Lambda logs, Secrets Manager access, DB/proxy status | Isolate the failing dependency; correct config or revert release. |
| Login fails | Cognito pool/client IDs, user status, password, Admin group and token | Fix account/group/config; do not disable API security. |
| RDS connection errors | RDS status, RDS Proxy target health, subnet/security groups, `DB_HOST`, Secrets Manager and NAT/network | Restore healthy connection route, fail over where supported; verify before reopening traffic. |
| Image upload fails | S3 bucket CORS, Lambda upload URL, IAM/KMS, file type/size, browser CORS error | Correct origin/permissions; retry a safe test upload. |
| Admin events missing | EventBridge rule, SQS queue, event Lambda logs, DLQ, SNS subscription | Fix event delivery, inspect failed messages and reprocess only after root cause is removed. |
| Sudden charge increase | AWS Budgets, Cost Explorer, NAT, RDS, RDS Proxy and logs | Investigate changes/usage; obtain approval before changing paid resources. |

### Basic recovery procedure

1. **Identify** the issue from CloudWatch, customer reports or security alerts.
2. **Record** affected services, severity, time, owner and evidence. Protect logs and personal information.
3. **Contain** security issues; pause risky deployments and change credentials/access when required.
4. **Restore service** using the safest supported option: redeploy a known-good release, correct configuration, use RDS Multi-AZ failover, or restore an RDS snapshot to a new verified environment.
5. **Validate** the public site, admin permissions, database records, image access and event processing before declaring recovery.
6. **Communicate** the outcome and document root cause, actions, prevention and any follow-on change.

**Recovery caution:** A backup is only useful if it can be restored. Regularly test database restore and review data loss/retention expectations. Do not remove CloudFormation stacks or production buckets while investigating a fault. Protect personal data and backups under the organisation's retention rules.

## 19. Troubleshooting

| Problem | Likely explanation and next action |
|---|---|
| `AccessDenied` or `iam:PassRole` error | The organisation's IAM deployer/role lacks permissions or the app stack still uses the old student `LabRole` ARN. |
| Stack stuck in `ROLLBACK_COMPLETE` | Open CloudFormation **Events**, fix the first failing resource/permission, and follow AWS guidance for retrying or replacing the failed stack safely. |
| Core deployed but app fails to import outputs | Confirm correct region and **exact** stack name `helpin-core-stack`; the app imports its exported resources. |
| Missing Lambda deployment ZIP in S3 | Run app workflow packaging/upload step, or upload all five ZIPs to the core deployment bucket and pass correct S3 keys. |
| `RDS Proxy` not found | It is **not** defined in the repo's CloudFormation templates. Create it manually or automate it separately. |
| Lambda cannot connect to RDS | Confirm RDS/proxy status, security groups, `DB_HOST`, subnet routes, secret access and KMS permissions. |
| `/services` returns empty list | Run database initialiser on a new DB and then create **real** approved listings through admin. |
| Frontend requests old API / Cognito | Set `VITE_API_BASE_URL`, `VITE_COGNITO_USER_POOL_ID` and `VITE_COGNITO_CLIENT_ID` for **new account** and redeploy the frontend. |
| CORS error on API requests | Check app stack `CorsAllowedOrigin` matches exact frontend **origin**; redeploy API as necessary. |
| S3 image upload blocked by CORS | Check core stack `AssetsCorsAllowedOrigin`, S3 CORS, allowed file type/size and presigned URL. |
| Deep-link refresh returns 404 | Add the SPA rewrite to `index.html` in Amplify Hosting. |
| New Cognito user shows `Force change password` or login says `new password required` | This is expected for a temporary password. Follow **Step 7, Part B** in AWS CloudShell to set a permanent password, then verify `CONFIRMED`. The current login page does not complete the first-login challenge. |
| Admin page loads but CRUD says 403 | Verify user belongs to `Admin` group; sign out/in to receive a fresh token; inspect Lambda `cognito:groups` check. |
| SNS alerts never arrive | Confirm SNS email subscription and CloudWatch alarm actions; verify email delivery and alert ownership. |
| Unexpected database reset after stack deletion | Current template has deletion/snapshot protection gaps; restore from a verified backup if available and change protection before further use. |
| GitHub workflow succeeds but wrong domain remains | Fix the **hard-coded** CORS value in `.github/workflows/helpin-app.yml`, ensure core S3 CORS origin matches, and redeploy. |

When asking for support, provide the **AWS region, affected stack/function, error message, a redacted log excerpt, commit SHA and expected/actual result**. Never provide passwords, access keys, ID tokens, signed S3 URLs or personal user records in a public issue.

## 20. Before real-world use

This repository is a useful starting point, but the receiving organisation must make an explicit **production-readiness decision**. At minimum:

- Obtain the necessary **licence/owner permission** and confirm ownership and support responsibilities.
- Replace the original AWS Academy/LabRole assumptions with dedicated **organisation IAM roles** and GitHub OIDC or another approved secure deployment identity.
- Fix **RDS deletion protection**, backup/retention policies, roles, snapshot handling and CloudFormation resource lifecycle; test recovery. Consider whether a second NAT Gateway and multi-AZ egress are required.
- Fully automate RDS Proxy if used; eliminate console-only configuration that a future stack deployment could overwrite.
- Enable/test admin MFA, secure first-login password completion, least privilege, audit trails, session management and appropriate web/API protection. The current Cognito template has MFA **off**.
- Remove placeholder data and use only **verified real providers** and permitted content/images. Check links regularly; document the process for inaccuracies or complaints.
- Complete UK GDPR/privacy notice, data retention and deletion procedures, contact-message handling, access requests, cookie/privacy review and accessibility testing relevant to the operating organisation. A university prototype's documentation is not a substitute for legal review.
- Set agreed availability, cost limits, incident response responsibilities and practical recovery objectives; use staging before production updates.
- Decide whether Cloudflare, Sentry, Datadog or Jira Service Management would add value **after** evaluating cost, security, data location, vendor risk and integration work. These are **possible future integrations**, not part of the present repository deployment.

## 21. Handover and acceptance checklist

Use this before the project owner closes the transfer.

- [ ] Software licence/permission and receiving organisation identified.
- [ ] New organisation GitHub repository created; code owner and reviewers agreed.
- [ ] AWS account, region, billing contact and IAM roles confirmed.
- [ ] Core stack deployed; CloudFormation Outputs recorded securely.
- [ ] App stack deployed with its **own** Lambda role and CORS origin.
- [ ] Database schema initialised; sample records removed/replaced by verified real content.
- [ ] Organisation's own Cognito admin account created through the Console; permanent password set securely through CloudShell; `CONFIRMED` status and `Admin` membership verified; website login works.
- [ ] Frontend configured with the **new** API URL/Cognito IDs and successfully published via Amplify.
- [ ] RDS Proxy configured, or a documented decision made not to use it; endpoint/proxy target verified.
- [ ] CloudTrail, GuardDuty and AWS Budgets configured **in the receiving AWS account**.
- [ ] Alerts, costs, backups, recovery plan and emergency contacts accepted.
- [ ] Public pages, admin CRUD, image upload, contact, logs and queue processing tested.
- [ ] Privacy, accessibility, security, content-accuracy and disaster-recovery risks reviewed.
- [ ] Outstanding issues and follow-on recommendations given a named owner and due date.
- [ ] Service Management Plan, architecture diagram, test evidence and operational runbook transferred.
- [ ] Receiving organisation signs off on what it has **actually tested and accepted**.

**Suggested handover record:** `Receiving organisation | Service owner | Technical owner | AWS account/region | Repository URL | Production URL | Date | Known issues | Outstanding risks | Acceptance decision | Approver`.

**Project closure is not service shutdown.** The original development project can close while the receiving organisation continues operating and improving HelpIn—once ownership and acceptance have been formally agreed.

## 22. Helpful official documentation

- [AWS CloudFormation user guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS Amplify Hosting monorepo configuration](https://docs.aws.amazon.com/amplify/hosting/userguide/monorepo-configuration.html)
- [AWS Cognito: creating user accounts as an administrator](https://docs.aws.amazon.com/cognito/latest/developerguide/how-to-create-user-accounts.html)
- [AWS Cognito: set a permanent user password](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-set-user-password.html)
- [AWS RDS Proxy: create a proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-creating.html)
- [AWS RDS Proxy with CloudFormation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-cfn.html)
- [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [GitHub Actions security hardening](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)

---

**Using this README in your organisation's GitHub:** Place this document at the repository root as `README.md` (replacing the short existing README), then commit and push the change through your normal review process. GitHub displays a root `README.md` automatically on the repository home page.

**Guide status:** This README was prepared from the checked-in repository configuration and the project owner's reported AWS additions. It **does not** confirm live resource health in a new organisation's AWS account. Treat all placeholders as required configuration values, test each stage and keep the guide up to date when deployment templates or the application change.
