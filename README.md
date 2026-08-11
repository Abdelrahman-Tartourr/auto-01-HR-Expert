# AI-Powered CV Screening & Candidate Feedback Automation

An n8n workflow that screens job applicants against a role's requirements automatically — scoring each candidate, logging results for HR, and sending every candidate a personalized response explaining the outcome, even when they're not selected.

## Problem

HR teams reviewing applications manually can't realistically read every CV closely, and most rejected candidates never receive any response at all — a bad experience that reflects poorly on the company. This workflow removes the manual screening step and closes that feedback gap without adding work for HR.

## Approach

- **Trigger:** A job application form (candidate name, email, CV) submission starts the workflow.
- **CV Parsing:** The CV is extracted from file and split into two separate AI extraction steps — qualifications and personal data — run in parallel rather than one combined prompt, then merged. Splitting them keeps each extraction prompt focused and makes the output more reliable to parse.
- **Profile Summarization:** The merged extraction is passed through a summarization chain to build a clean "wanted profile" of the candidate.
- **Job Matching:** HR provides the job description manually; a scoring node compares the candidate profile against it and produces a fit score.
- **Output:** The candidate's data and score are appended to a Google Sheet for HR to review, the CV is uploaded to a shared Google Drive folder, and the candidate receives an email — including a tailored reason when they aren't selected.

## Tech Stack

`n8n` `OpenRouter (LLMs)` `Google Forms` `Google Drive` `Google Sheets` `Gmail`

## Workflow Architecture

![n8n Workflow Canvas](https://raw.githubusercontent.com/Abdelrahman-Tartourr/auto-01-HR-Expert/main/Screenshot%202026-08-11%20052417.png)

## What I'd Improve with More Time

- **Validation Step:** Add a validation node after CV extraction to catch parsing failures (e.g., scanned/image-based CVs) before they silently produce a bad score.
- **Human-in-the-Loop:** Add an approval gate before the rejection email sends automatically, allowing HR sign-off on AI decisions.
- **Scoring Consistency:** Test and anchor the scoring prompt with a fixed rubric to reduce variance across reruns.
- **Multi-Role Handling:** Support candidates applying to multiple roles so scores don't mix across jobs.

## How to Run It

1. Import `workflow.json` into n8n.
2. Set up credentials for **OpenRouter**, **Google Forms**, **Google Sheets**, **Google Drive**, and **Gmail**.
3. Replace the Form ID, target Sheet ID, Drive Folder ID, and email settings with your own.
4. Enter a target job description in the "Job Description & Requirements" node before activating.

---

*Built as a demo workflow. No real candidate data was used or stored.*