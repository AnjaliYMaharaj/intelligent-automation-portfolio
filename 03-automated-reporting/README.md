# Automated Operations Reporting System

## Project Overview

This project demonstrates an automated operational reporting system built with Microsoft SharePoint, Power Automate, and Excel.

The solution collects operational task data, identifies overdue and high-priority work, tracks blocked tasks, and generates a daily report automatically.

The goal was to reduce manual reporting, improve visibility into operational exceptions, and provide a centralized view of task performance.

## Tools & Technologies

- Microsoft SharePoint / Microsoft Lists
- Microsoft Power Automate
- Microsoft Excel
- OneDrive for Business

## Solution Architecture

### 1. Operations Reporting Tracker

Created a SharePoint list to manage operational tasks.

Tracked information includes:

- Task name and description
- Department and task category
- Assigned employee
- Task status
- Priority
- Start date and due date
- Completion date
- Notes

### 2. Scheduled Reporting Workflow

Developed a scheduled Power Automate cloud flow that runs daily at 8:00 AM Eastern Time.

The workflow:

1. Retrieves operational tasks from SharePoint.
2. Identifies overdue tasks that are not completed.
3. Identifies blocked tasks.
4. Identifies high-priority tasks.
5. Combines qualifying records into a consolidated exception list.
6. Calculates daily reporting metrics.
7. Logs the summary and exception records into Excel.

### 3. Automated Excel Reporting

Created an Excel reporting workbook containing two tables on one worksheet.

**Daily Summary**

Tracks:
- Report date
- Total tasks
- Overdue tasks
- Blocked tasks
- High-priority tasks

**Task Exceptions**

Captures:
- Report date
- Task name
- Department
- Status
- Priority
- Due date
- Exception type

Conditional formatting highlights overdue, blocked, and high-priority items to make exceptions easier to identify.

## Testing & Results

The workflow was successfully tested using six fictional operational tasks.

| Metric | Test Result |
|---|---:|
| Total tasks | 6 |
| Overdue tasks | 2 |
| Blocked tasks | 1 |
| High-priority tasks | 3 |
| Unique exception records | 3 |

The successful test confirmed that the workflow could retrieve task data, evaluate reporting conditions, calculate summary metrics, and write the results to both Excel tables.

## Screenshots

### Daily Operations Report
![Daily Operations Report](screenshots/daily-operations-report.png)

### Successful Power Automate Run
![Successful Reporting Flow](screenshots/successful-reporting-flow.png)

### SharePoint Operations Tracker
![Operations Reporting Tracker](screenshots/operations-tracker.png)

## Skills Demonstrated

- Workflow automation
- Scheduled cloud flows
- SharePoint data management
- Conditional filtering and expressions
- Exception identification
- Automated Excel reporting
- Data aggregation
- Process monitoring and testing

## Future Enhancements

- Automated notifications for overdue and blocked tasks.
- Additional reporting metrics and trend analysis.
- Interactive Power BI dashboard.
- Department-level performance reporting.

## Project Status

**Completed and successfully tested.**
