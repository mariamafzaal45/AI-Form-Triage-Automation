# AI Form Triage Automation

## Overview

AI Form Triage Automation is a workflow that automatically processes Google Form submissions using Claude AI and n8n. The system categorizes incoming messages, generates a draft response, updates the Google Sheet with AI-generated results, and optionally sends notifications through Slack or Gmail.

---

## Features

* Monitors new Google Form submissions
* Reads responses from Google Sheets
* Categorizes submissions using Claude AI
* Generates professional draft replies
* Updates Google Sheets with AI-generated results
* Sends Slack notifications
* Sends email notifications
* Fully automated workflow using n8n

---

## Technologies Used

* Python
* n8n
* Claude API (Anthropic)
* Google Forms
* Google Sheets API
* Slack API
* Gmail SMTP

---

## Project Structure

```text
AI-Form-Triage-Automation/
│
├── ai_triage_automation.py
├── n8n-ai-triage-workflow.json
├── requirements.txt
├── env.example
├── README.md
└── .gitignore
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/AI-Form-Triage-Automation.git
cd AI-Form-Triage-Automation
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Rename:

```text
env.example
```

to

```text
.env
```

Add the following variables:

```env
ANTHROPIC_API_KEY=your_api_key
SPREADSHEET_NAME=Your Spreadsheet Name
SLACK_BOT_TOKEN=optional
SLACK_CHANNEL=#channel
SMTP_EMAIL=your_email@gmail.com
SMTP_PASSWORD=your_app_password
NOTIFY_EMAIL=your_email@gmail.com
```

### Google Credentials

Download your Google Service Account credentials and save them as:

```text
credentials.json
```

---

## Run the Project

```bash
python ai_triage_automation.py
```

---

## Demo

Include screenshots of:

* Google Form
* Google Sheets
* n8n Workflow
* AI-generated response
* Slack notification
* Email notification

---

## Example

### Input

> The website keeps crashing when I try to log in.

### Category

```text
Technical
```

### Draft Reply

```text
Thank you for contacting us. We understand you're experiencing login issues. Our team is investigating the problem and will get back to you shortly.
```

---

## Future Improvements

* Multi-language support
* Sentiment analysis
* Priority prediction
* Automatic ticket creation
* CRM integration
* Analytics dashboard

