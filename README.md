# AI-Powered Defect Reporting Automation

An AI-powered workflow automation prototype for industrial quality management, inspired by railway manufacturing processes.

## Project Overview

This project automates the reporting, classification, documentation and escalation of industrial defects using generative AI and low-code workflow automation.

The system transforms unstructured defect descriptions into structured quality reports, reducing the need for manual documentation and supporting human decision-making.

## Key Features

- Digital industrial defect reporting form
- AI-powered defect classification
- Automated severity assessment
- AI-generated summaries and recommended actions
- JavaScript-based JSON parsing and validation
- Automated Google Sheets documentation
- ID-based record matching to reduce duplicate entries
- Severity-based email notifications
- Dynamic quality management dashboard
- Mandatory human review flag

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI-powered defect analysis |
| JavaScript | Data processing and validation |
| Google Sheets API | Automated defect documentation |
| Gmail API | Automated priority notifications |
| OAuth 2.0 | Google account authentication |
| Google Sheets | KPI dashboard and data visualization |

## Workflow Architecture

```mermaid
flowchart TD
    A[Industrial Defect Reporting Form] --> B[Gemini AI Analysis]
    B --> C[JavaScript Processing and Validation]
    C --> D[Google Sheets Defect Register]
    D --> E{Severity Check}
    E -->|High or Unknown| F[Gmail Priority Alert]
    E -->|Low or Medium| G[Standard Human Review]
    D --> H[Dynamic Analytics Dashboard]
```

## Defect Classification

The system supports six defect categories:

- Mechanical
- Electrical
- Software
- Manufacturing
- Documentation
- Other

Severity levels:

- Low
- Medium
- High
- Unknown

High and Unknown severity reports are routed for priority human review.

## Analytics Dashboard

The dashboard provides automatically updated quality management indicators:

- Total reported defects
- High-severity defect count
- Open defects
- Defects requiring human review
- Severity distribution
- Category distribution
- Detection stage distribution

## Project Screenshots

### Automation Workflow
![Workflow](screenshots/workflow.png)

### Defect Reporting Form
![Form](screenshots/defect_form.png)

### Defect Register
![Register](screenshots/defect_register.png)

### Analytics Dashboard
![Dashboard](screenshots/dashboard.png)

### Email Notification — Redacted Illustration
![Email Alert](screenshots/email_alert.png)

## Demonstration Results

The prototype was tested using nine synthetic industrial defect records.

| KPI | Result |
|---|---:|
| Total defect records | 9 |
| High-severity defects | 4 |
| Open defects | 9 |
| Human review required | 9 |

End-to-end workflow execution, automated spreadsheet documentation and email delivery were successfully demonstrated.

## Business Value

- Reduced repetitive manual documentation
- Standardized defect reporting
- Automated preliminary defect classification
- Faster notification of priority defects
- Improved visibility into quality management data
- Support for industrial process digitalization

These are intended benefits of the prototype; quantitative time savings have not been measured.

## Installation and Setup

1. Install Node.js and n8n.
2. Start a local n8n instance.
3. Import `defect_automation.json`.
4. Configure Google Gemini API credentials.
5. Enable Google Sheets, Google Drive and Gmail APIs.
6. Configure Google OAuth credentials.
7. Create a Google Sheets worksheet named `Defect_Log`.
8. Add the following column headers:

```text
defect_id
submitted_at
reporter_name
component
original_description
detection_stage
category
severity
summary
recommended_action
human_review_required
status
```

9. Replace the spreadsheet ID and email placeholders.
10. Execute the workflow and submit a synthetic defect report.

## Security and Privacy

The published workflow has been sanitized to remove personal email addresses, private spreadsheet identifiers and credential references.

Users must configure their own credentials before execution.

## Limitations and Future Improvements

- AI-generated classifications require human verification.
- Invalid AI responses may interrupt workflow execution.
- ID-based matching does not prevent duplicate submissions with different IDs.
- Repeated email notifications require additional prevention logic.
- Updating an existing record may overwrite its review status.
- The sanitized public workflow requires configuration and execution testing after import.
- Future improvements could include approval workflows, database integration and classification accuracy evaluation.

## Disclaimer

This is an independent educational portfolio project using synthetic industrial defect data. It is not affiliated with any railway manufacturer and is not intended for safety-critical production use.

AI-generated recommendations do not authorize equipment operation or release.

## Author

**Arya Rahul Jagtap**

M.Sc. Artificial Intelligence and Robotics  
University of Technology Nuremberg (UTN), Germany

December 2026
