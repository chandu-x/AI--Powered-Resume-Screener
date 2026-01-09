
# 🤖 AI-Powered Resume Screening Agent

## 📄 Overview
This project is an automated **AI Recruiter Agent** built using **n8n** and **Google Gemini**. It streamlines the hiring process by automatically parsing resumes received via email, comparing them against a specific Job Description (JD), and generating a detailed fitment report in Google Sheets.

**Role:** Product Creator & Developer
**Tech Stack:** n8n, LangChain, Google Gemini (AI), Google Workspace (Gmail, Drive, Sheets)

---

## ❓ Problem Statement
* **Context:** Recruitment teams receive hundreds of resumes in various formats (PDF, Word, Text), making manual screening slow and inconsistent.
* **Pain Point:** Screening a single resume takes ~5-10 minutes, and human reviewers may miss key technical nuances or suffer from fatigue.
* **Goal:** Automate the "Level 1" screening process to instantly grade candidates based on the Job Description with **zero manual effort**.

---

## 💡 Solution (The Workflow)
I designed an intelligent workflow in **n8n** that functions as a 24/7 recruiter assistant.

### **Step-by-Step Logic:**
1.  **Trigger (Ingestion):** The workflow watches a dedicated **Gmail** account for new emails containing attachments.
2.  **Format Handling:** A **Switch Node** detects the file type (PDF, DOCX, or TXT) and routes it to the correct parser to extract raw text.
    * *Edge Case Handled:* Automatically converts Word documents to PDF logic for consistent reading.
3.  **Context Loading:** Fetches the **Job Description** (JD) stored in **Google Drive** to use as the "Gold Standard" for comparison.
4.  **AI Analysis (The Brain):**
    * Passes both the *Resume* and *Job Description* to **Google Gemini** (via LangChain).
    * **Agent Prompt:** Acts as an expert technical recruiter to evaluate Strengths, Weaknesses, Risk Factors, and Reward Factors.
5.  **Structured Output:** Uses a **Structured Output Parser** to force the AI to return data in strict JSON format (not just random text).
6.  **Reporting:**
    * Extracts candidate contact info (Name, Email) automatically.
    * Appends a new row in **Google Sheets** with the Candidate Name, Fit Score (0-10), Strengths, Weaknesses, and a direct link to the resume.

---

## 📊 Key Metrics & Impact
* **Efficiency:** Reduced initial screening time from **10 mins** to **30 seconds** per candidate.
* **Scalability:** Capable of processing **1,000+** resumes concurrently without human intervention.
* **Standardization:** Ensures every candidate is judged against the exact same criteria defined in the Job Description.

---

## 🛠️ How to Setup
1.  **Prerequisites:** An n8n instance (Cloud or Local), a Google Cloud Project with Drive/Gmail/Sheets APIs enabled, and a Google Gemini API key.
2.  **Import:** Download the `workflow.json` from this repository and import it into n8n.
3.  **Credentials:**
    * Connect your **Gmail** (OAuth2).
    * Connect **Google Drive** & **Sheets** (OAuth2).
    * Add your **Google PaLM/Gemini** API Key.
4.  **Configuration:**
    * Update the "Get Job Description" node with the file ID of your specific JD.
    * Update the "Append Data" node with the Sheet ID of your Google Sheet.

---

## 🔮 Future Improvements
* Add a "Reply to Candidate" node to automatically send rejection or interview invite emails based on the "Fit Score."
* Integrate Slack notifications to alert the hiring manager when a "9/10" candidate is found.
