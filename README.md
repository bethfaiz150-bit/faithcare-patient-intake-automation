# FaithCare – Automated Patient Intake System

## Project Overview
FaithCare is a no-cost healthcare patient intake automation prototype built using Google Forms, Google Sheets and Make.com.

The project demonstrates how simple automation can streamline the collection and organisation of patient intake information while keeping clinical decisions under human control.

## Project Objectives
- Collect patient intake information through Google Forms.
- Store submitted information in Google Sheets.
- Automatically identify unprocessed submissions.
- Transfer intake records into a dedicated human-review queue.
- Track processing status to reduce duplicate entries.

## Tools and Technologies
- Google Forms – intake form.
- Google Sheets – data storage and review queue.
- Make.com – workflow automation.
- GitHub – project documentation and portfolio.

## Workflow Architecture

1. A user submits the intake form.
2. Google Forms records the response in Google Sheets.
3. Make.com searches for unprocessed records.
4. Make.com copies the records into the Review Queue.
5. The original record is marked as `PROCESSED`.
6. A human reviewer examines the submitted information.

**Workflow:** Google Forms → Google Sheets → Make.com → Review Queue → Human Review.

## Automation Modules
- Search Rows
- Add a Row
- Update a Row

## Safety, Privacy and Limitations
This is an educational prototype, not a clinical triage or diagnostic system.

- It does not diagnose patients or determine clinical urgency.
- All clinical decisions remain with qualified healthcare professionals.
- Only synthetic data should be used during development and demonstration.
- Real-world deployment would require appropriate organisational approval, privacy safeguards, access controls and compliance with applicable data-protection requirements.
- Anyone experiencing an emergency should seek immediate medical attention rather than wait for an online form response.

## Learning Outcomes
Through this project, I gained practical experience in:
- No-code workflow automation.
- Healthcare information management.
- Google Forms and Google Sheets integration.
- Data processing and status tracking.
- Human-in-the-loop healthcare workflows.
- Responsible use of automation in healthcare.

## Project Status
**Completed initial automation prototype.**

Further improvements may include notifications for human reviewers, audit tracking and enhanced data validation.

## Author
**Faith Chebet**

Clinical Medicine and Surgery Graduate | Healthcare Technology | Health Informatics | AI Automation
## Workflow Screenshot

![FaithCare Make.com Automation Workflow](<Screenshot (6).png>)
## AI-Assisted Clinical Documentation (Version 2)

The next development phase explores integrating Google's Gemini AI to organise synthetic patient intake information into structured documentation for human review.

### Planned capabilities
- Organise patient intake information.
- Identify missing or unclear information.
- Preserve the original meaning of submitted information.
- Generate structured documentation summaries.
- Flag every summary for human clinical review.

### Safety and limitations
- No autonomous diagnosis.
- No medication prescriptions or treatment recommendations.
- No automated clinical triage decisions.
- Human healthcare professionals remain responsible for clinical decisions.
- Synthetic data only during development and testing.
- ## Version 3: AI-Assisted Medical Document Processing

### Project objective
Explore how generative AI can extract and organise information from synthetic clinical documents while preserving the original meaning and identifying missing information.

### Capabilities tested
- Structured clinical information extraction
- Missing-information identification
- Preservation of numerical observations and units
- Differentiation between NOT DOCUMENTED, NOT RECORDED, UNKNOWN, and UNCLEAR
- Identification of potential documentation gaps
- Human-in-the-loop review

### Testing
Synthetic clinical documentation examples were tested using Google AI Studio and a custom clinical documentation prompt.

### Safety principles
- No autonomous diagnosis or treatment recommendations
- No automated clinical triage
- No invented patient information
- Human professional review remains mandatory
- Synthetic data only

### Development status
Prompt testing completed successfully on several synthetic examples. Automated API integration remains a future development step.

### Development status
The Gemini prompt was successfully tested in Google AI Studio. API integration through Make.com is currently under troubleshooting due to a temporary service availability error (503).

This feature is a prototype and is not intended for real-world clinical use.
## Version 4: AI Clinical Document Quality Checker

### Project Overview
FaithCare Version 4 explores the use of generative AI to assess the completeness and consistency of synthetic clinical documentation.

The prototype uses Google AI Studio and custom clinical prompts to identify documentation gaps, conflicting entries, and duplicated information while preserving the original source content.

### Key Capabilities
- Structured clinical information extraction
- Missing documentation detection
- Identification of conflicting clinical entries
- Duplicate documentation detection
- Differentiation between NOT DOCUMENTED, NOT RECORDED, UNKNOWN, and UNCLEAR
- Preservation of recorded numerical observations and units
- Human-in-the-loop review flagging

### Testing and Validation
Three synthetic clinical documentation test cases were evaluated:

| Test | Scenario | Result |
|---|---|---|
| FC004 | Missing documentation | Passed |
| FC005 | Conflicting entries | Passed |
| FC006 | Duplicate documentation | Passed |

These results demonstrate successful performance on the three designed examples, not clinical validation or proof of general accuracy.

### Technology
- Google AI Studio
- Gemini
- Clinical Prompt Engineering
- Synthetic clinical documentation

### Safety and Ethical Considerations
- No autonomous diagnosis
- No treatment recommendations
- No automated clinical triage
- No invented patient information
- Human professional review remains mandatory
- Synthetic data only during development and testing

### Development Status
Prompt development and initial testing completed. Future work includes structured report generation, improved validation, and potential integration with the existing FaithCare automation workflow.

**Developer:** Faith Chebet  
**Project:** FaithCare – Healthcare AI Automation Portfolio
 

## Version 5: FaithCare AI Document Checker – Interactive Web Prototype

### Overview
Version 5 introduces a user-facing web application built using Google AI Studio Build. The application is designed to help healthcare documentation professionals review the completeness and consistency of synthetic clinical notes.

### Key Features
- Clinical note text input.
- Sample outpatient note, discharge summary and intake note presets.
- Document review workflow.
- Patient reference identification.
- Identification of fields present and missing.
- Identification of unclear information.
- Potential inconsistencies and duplicate documentation.
- Data quality observations.
- Mandatory `PENDING HUMAN REVIEW` status.

### Technology Used
- Google AI Studio Build
- Gemini AI
- HTML/CSS/JavaScript generated through the app-building environment

### Testing
Tested the application using three built-in synthetic document samples:
1. Outpatient Note
2. Discharge Summary
3. Intake Note

The initial test output displayed the expected documentation review sections and human-review status.

### Safety and Limitations
- Synthetic test data only.
- No real patient information.
- Not a diagnostic or clinical decision-making tool.
- Does not prescribe medication or recommend treatment.
- Does not determine patient urgency.
- Does not invent missing clinical information.
- All documentation outputs require professional human review.
- The prototype has not undergone clinical validation.

### Development Status
The interactive web prototype has been generated and tested in Google AI Studio Build. Further development, security review and integration testing are required before any real-world deployment.

**Developer:** Faith Chebet
### FaithCare Version 5 – Application Screenshots

**1. FaithCare Application Interface**

![FaithCare Application](<Screenshot (12).png>)

**2. FaithCare Document Review Output**

![FaithCare Document Review](<Screenshot (11).png>)
### Try the FaithCare Demo

[Open FaithCare AI Document Checker](https://ai.studio/apps/940bc158-7842-42c0-92e7-e43e72c48885)
### Project Case Study

Read the full [FaithCare Portfolio Case Study](FAITHCARE_CASE_STUDY.md) to explore the project background, development process, technologies, testing and future improvements.

