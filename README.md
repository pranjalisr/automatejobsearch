# 🤖 Automate Job Search with LinkedIn, Google Sheets & AI

An end-to-end **AI-powered job search automation** that collects job postings from LinkedIn, structures them into Google Sheets, and uses AI to analyze, filter, and streamline your job-hunting workflow — saving hours of manual effort.

---

## 🚀 Overview

Job hunting is repetitive, time-consuming, and inefficient when done manually.

This project automates the entire process:

* 🔍 Collects job listings from LinkedIn
* 📊 Stores and manages data in Google Sheets
* 🧠 Uses AI to analyze, enrich, and filter jobs
* ⚡ Runs automatically using workflow automation

Perfect for developers, students, and professionals actively applying for roles.

---

## 🧠 Key Features

* **Automated Job Data Collection**

  * Scrapes job postings from LinkedIn based on keywords, location, and role
* **Structured Storage**

  * Saves job details (company, role, location, link, date, etc.) into Google Sheets
* **AI-Powered Analysis**

  * AI summarizes job descriptions
  * Filters jobs based on relevance, skills, or experience
* **Zero Manual Tracking**

  * No copy-paste
  * No missing opportunities
* **Fully Extensible**

  * Add email alerts, resume matching, or application tracking

---

## 🛠 Tech Stack

* **LinkedIn** – Job source
* **Google Sheets API** – Data storage & tracking
* **OpenAI / LLM** – Job description analysis & filtering
* **n8n** – Workflow automation engine

---

## 🔄 Workflow Breakdown

1. Trigger workflow manually or on a schedule
2. Fetch job postings from LinkedIn
3. Parse and clean job data
4. Store structured data in Google Sheets
5. Send job descriptions to AI for analysis
6. Save AI insights back to the sheet


---


## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/automated-job-search-ai.git
cd automated-job-search-ai
```

### 2️⃣ Set Up n8n

* Install n8n locally or use n8n Cloud
* Import the provided workflow JSON

### 3️⃣ Configure Credentials

* Google Sheets API credentials
* OpenAI API key
* LinkedIn job source configuration

### 4️⃣ Run the Workflow

* Execute manually or schedule via cron
* Watch jobs flow into your Google Sheet automatically 🚀

---

## 📊 Google Sheet Columns (Example)

* Job Title
* Company
* Location
* Job URL
* Date Posted
* AI Summary
* Skill Match Score
* Apply Status

---

## 🎯 Use Cases

* Daily automated job tracking
* AI-based job filtering
* Resume-to-job matching (future scope)
* Application status tracking
* Personal job search CRM

---

## 🔮 Future Enhancements

* Resume matching & scoring
* Auto-apply integration
* Email / Slack job alerts
* Company research via AI
* Interview preparation automation







