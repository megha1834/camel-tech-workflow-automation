# BrightWave – Client Onboarding Automation

## Project Overview

An automated client onboarding workflow designed to reduce manual data entry, prevent duplicate client registrations, and streamline task management.

The system connects Google Sheets with ClickUp using n8n and custom JavaScript logic.

## Business Problem

Manual client onboarding can lead to incomplete submissions, duplicate records, inconsistent data, and delays in assigning tasks. This project addresses these challenges through workflow automation and structured data validation.

## Key Features

- Automated detection of new client submissions
- Input validation and data cleaning
- Email format and budget validation
- Duplicate client detection
- Conditional workflow routing
- Automated ClickUp task creation
- Automatic client registry updates
- Task deadline assignment

## Technology Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow automation |
| JavaScript | Data processing and validation |
| Google Sheets | Client data storage and registry |
| ClickUp | Task and project management |
| Notion | Project documentation |

## Workflow Architecture

Google Sheets Trigger → Retrieve Client Registry → Validate Data and Check Duplicates → Identify New Clients → Create ClickUp Task → Update Client Registry

Invalid and duplicate submissions are prevented from proceeding to task creation.

## Project Documentation

[View detailed project documentation on Notion](YOUR_NOTION_LINK)

## Setup Instructions

1. Download the workflow JSON file from this repository.
2. Import it into an n8n instance.
3. Configure your Google Sheets and ClickUp credentials.
4. Replace the placeholder spreadsheet and workspace identifiers.
5. Configure the required sheets and task assignment settings.
6. Test the workflow using sample client submissions.

## Project Status

This repository contains a sanitized portfolio version of the workflow. Account-specific credentials and identifiers have been removed for privacy and security. The workflow requires configuration before execution.
