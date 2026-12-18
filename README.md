# Material Master Management System

ERP | Master Data Management | Business Process Automation | Data Quality

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

## Live Demonstration

[![Live Demo](https://img.shields.io/badge/Launch%20Live%20Demo-00875A?style=for-the-badge&logo=github&logoColor=white)](https://saniya-cyber0311.github.io/Material-Master-Management-System/)

Explore a simplified interactive demonstration of the application
using fictional data and simulated user roles.

The production system, original source code and organizational
data remain confidential.

# Project Overview

During my internship in the IT and ERP department of a manufacturing
organization, I worked on developing a centralized web-based application
for managing material master data.

The project started with understanding how material creation requests
were being handled across departments and identifying gaps in the
existing process.

One of the key challenges was maintaining consistency in material
descriptions and identifying duplicate materials before creating new
records in the ERP system.

To address these challenges, I developed a Material Master Management
System that brings material requests, duplicate verification, approval
workflows and consolidated reporting into a single platform.

## Application Preview

The following demonstration illustrates the core functionality
of the Material Master Management System using fictional data
and a simplified user interface.

The original enterprise application and its confidential
implementation remain private.

### Dashboard Overview

![Dashboard](overview.png)

<details>
<summary><b>View Application Screenshots</b></summary>

### 1. Login Portal
![Login](login.png)

### 2. Material Creation Portal
![Material Creation](request.png)

### 3. Duplicate Detection
![Duplicate Detection](duplicate.png)

### 4. Accounts Approval Portal
![Accounts](accounts.png)

### 5. Consolidated Report
![Report](report.png)

### 6. Administration Portal
![Admin](admin.png)

</details>

# Business Problem

The existing material creation process involved several operational
challenges.

- Lack of a centralized platform for material requests
- Possibility of duplicate material creation
- Inconsistent material descriptions
- Manual verification of existing material records
- Difficulty in tracking requests and approval status
- Manual consolidation of material data
- Limited visibility into user-level accountability

# Project Objectives

- Centralize the material creation process
- Identify potential duplicate materials before submission
- Standardize material data entry
- Establish a structured approval workflow
- Implement role-based access control
- Improve data accuracy and accountability
- Simplify data consolidation for ERP processing

# Key Features

### Material Duplicate Detection
Checks existing material records during material creation to
identify potential duplicates and prevent redundant entries.

### Role-Based Access Control
Provides users with access to specific application modules
based on their assigned responsibilities.

### Automated Material ID Generation
Generates material identification numbers automatically
based on predefined business requirements.

### Data Validation and Standardization
Ensures consistency through mandatory field validations,
controlled dropdowns and standardized data entry.

### Approval and Rejection Management
Allows authorized users to review material requests,
approve or reject submissions and provide rejection reasons.

### Request Tracking and Accountability
Records user identification, submission details and
approval decisions to maintain accountability.

### Centralized Reporting
Consolidates material records into a single reporting
interface with Excel export functionality.

### User Administration
Enables administrators to manage user accounts, access
permissions, account status and password resets.

# My Role and Responsibilities

I was involved in multiple stages of the project, from understanding
business requirements to application development and deployment
preparation.

- Requirement gathering and process analysis
- Identification of gaps in the existing workflow
- Business process mapping
- Database design and development
- Backend API development
- Frontend interface development
- Duplicate detection and data validation
- User authentication and role management
- Functional testing and troubleshooting
- Server configuration and deployment preparation
- Technical documentation

# Technology Stack

| Category | Technologies |
|----------|-------------|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Application Server | Uvicorn |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Reverse Proxy | Nginx |
| Security | HTTPS, SSL/TLS, Role-Based Access Control |
| Reporting | Excel, OpenPyXL |
| Development Environment | Visual Studio Code |
| Operating Environment | Windows |

## Technical Challenges and Solutions

During development and testing, I encountered several challenges
that required a combination of business understanding, technical
troubleshooting and process improvements.

| Challenge | Approach |
|-----------|----------|
| Duplicate material descriptions | Implemented description normalization and similarity-based validation to identify potential duplicates. |
| Inconsistent data entry | Introduced controlled dropdowns, mandatory fields and input validations. |
| Managing existing material records | Imported and validated historical material data to support duplicate verification. |
| User accountability | Integrated authentication and automatic identification of employees performing transactions. |
| Access management | Implemented role-based permissions to restrict application functionalities according to user responsibilities. |
| Tracking approval decisions | Linked approval and rejection details to individual material requests. |
| Application availability | Configured automatic application startup to support availability after system restarts. |
| Secure application access | Configured HTTPS communication using SSL/TLS and a reverse proxy. |

## Expected Business Impact

The application was developed to address operational challenges
associated with material master data management and improve
coordination between departments.

| Business Area | Expected Improvement |
|---------------|----------------------|
| Data Quality | Reduced duplicate and inconsistent material records |
| Operational Efficiency | Reduced manual verification and repetitive activities |
| Process Standardization | Consistent material creation procedures across departments |
| Accountability | Improved traceability of material requests and approval decisions |
| Data Governance | Controlled access and standardized data entry |
| Reporting | Simplified consolidation and extraction of material records |
| ERP Readiness | Better preparation of validated material data for SAP processing |
| Process Visibility | Improved visibility into pending, approved and rejected requests |

## Key Learnings

Working on this project helped me understand how business
requirements are translated into a functional enterprise application.

Some of my key learnings include:

- Understanding the importance of master data quality in ERP systems.
- Translating business requirements into application functionalities.
- Designing relational databases and maintaining data consistency.
- Implementing business rules and data validation mechanisms.
- Understanding frontend and backend communication through APIs.
- Troubleshooting application, database and server-related issues.
- Understanding authentication and role-based access management.
- Gaining practical exposure to application deployment.

# Confidentiality

This repository presents a case study of an enterprise application
developed during my professional internship.

The original source code, organizational data, proprietary business
rules, internal infrastructure and deployment configurations are
excluded to protect organizational confidentiality.

All illustrative examples used in this repository are intended for
portfolio and demonstration purposes only.
