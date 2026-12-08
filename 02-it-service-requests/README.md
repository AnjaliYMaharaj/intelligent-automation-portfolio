# IT Service Request Automation

**Project Status:** Implemented and tested

## 1. Overview

This project demonstrates an automated IT service request management system built with Microsoft SharePoint and Power Automate.

The solution manages requests from initial submission through technician assignment and resolution.

## 2. Business Problem

IT teams often manage service requests through manual processes, making it difficult to track ownership, prioritize work, and maintain visibility into request progress.

## 3. Solution

Three Power Automate workflows automate key stages of the request lifecycle.

### Workflow 1: IT Service Request Intake
- Detects newly created service requests.
- Automatically records the submission date.
- Calculates an initial due date three days after submission.
- Preserves the initial New status.

### Workflow 2: IT Service Request Assignment
- Detects when a technician is assigned.
- Automatically updates the request status from New to Assigned.
- Preserves existing request information.

### Workflow 3: IT Service Request Resolution
- Detects requests marked Resolved.
- Checks that resolution notes have been entered.
- Automatically changes the request status to Closed.
- Preserves resolution information.

## 4. Technologies

- Microsoft Power Automate
- Microsoft SharePoint
- Microsoft Lists
- Conditional logic and automated triggers

## 5. Key Features

- Centralized IT service request tracking
- Request categorization and prioritization
- Technician assignment
- Automated date calculations
- Request lifecycle management
- Automated status transitions
- Resolution documentation

## 6. Testing and Validation

All three workflows were tested using fictional employee and service request information.

| Test | Expected Result | Outcome |
|---|---|---|
| New request submitted | Submission and due dates populated | Passed |
| Technician assigned | Status changes to Assigned | Passed |
| Request marked Resolved with notes | Status changes to Closed | Passed |
| Existing request information | Preserved during updates | Passed |

## 7. Screenshots

### Request Intake
![Successful request intake](screenshots/request-intake-success.png)

### Request Record
![Request record](screenshots/request-record.png)

### Technician Assignment
![Successful assignment workflow](screenshots/request-assignment-success.png)

### Assigned Request
![Assigned request record](screenshots/request-assigned-record.png)

### Request Resolution
![Successful resolution workflow](screenshots/request-resolution-success.png)

### Closed Request
![Closed request record](screenshots/request-resolution-record.png)

## 8. Future Enhancements

- Priority-based response and resolution targets
- Overdue request monitoring
- Automated escalation for high-priority requests
- Reporting dashboards and operational metrics
- Request volume and resolution-time analysis

## 9. Project Goals

Demonstrate practical skills in workflow automation, IT service management, SharePoint integration, conditional logic, and business process improvement.

*All project data is fictional and the implementation uses a personal learning environment.*
