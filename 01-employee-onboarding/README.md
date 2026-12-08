# Employee Onboarding Automation

**Project Status:** Core workflow implemented and tested

## 1. Overview

This project demonstrates an automated employee onboarding workflow designed to streamline manager approvals and IT task creation.

The solution uses Microsoft Power Automate and SharePoint to reduce manual administrative work and provide a consistent process for onboarding new employees.

## 2. Business Problem

Employee onboarding often requires coordination between managers and IT teams. Without a structured workflow, approval requests and IT setup tasks can be handled manually, creating delays and inconsistent tracking.

## 3. Solution

A Power Automate workflow connects employee records in SharePoint with an approval process and automated IT task creation.

When a new employee record is created:

1. A manager approval request is generated.
2. The manager can approve or reject the request.
3. Approved requests automatically update the employee's onboarding status.
4. Six IT onboarding tasks are created in a separate SharePoint list.
5. Rejected requests are marked as rejected and placed on hold.

## 4. Technologies

- Microsoft Power Automate
- Microsoft SharePoint
- Microsoft Lists
- Power Automate Approvals

## 5. Key Features

- Automated manager approval and rejection
- Conditional workflow branching
- Automatic creation of six IT tasks
- Employee onboarding status updates
- Separate tracking of employee records and IT tasks

## 6. Testing and Validation

The workflow was tested using fictional employee records.

| Test | Expected Result | Outcome |
|---|---|---|
| Manager approves request | Approval Status: Approved | Passed |
| Manager rejects request | Approval Status: Rejected | Passed |
| Approved employee onboarding | Status: In Progress | Passed |
| Approved request creates IT tasks | Six tasks created | Passed |

## 7. Screenshots

### Approval Workflow
![Successful approval workflow](screenshots/approval-workflow-success.png)

### Employee Onboarding Tracker
![Employee onboarding tracker](screenshots/employee-onboarding-tracker.png)

### Automatically Created IT Tasks
![IT onboarding tasks](screenshots/it-onboarding-tasks.png)

## 8. Current Limitations

Automatic completion tracking is not yet implemented. IT task completion currently requires manual status updates in the SharePoint list.

## 9. Future Enhancements

- Automatically mark onboarding as completed when all six IT tasks are finished.
- Add overdue task monitoring.
- Improve employee and task record matching.
- Add reporting and workflow performance metrics.

## 10. Project Goals

Demonstrate practical skills in workflow automation, approval management, SharePoint integration, conditional logic, and business process improvement.

*All project data is fictional and the implementation uses a personal learning environment.*
