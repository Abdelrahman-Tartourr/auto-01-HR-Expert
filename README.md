# \# AI-Powered CV Screening \& Candidate Feedback Automation

# 

# An n8n workflow that screens job applicants against a role's requirements automatically —

# scoring each candidate, logging results for HR, and sending every candidate a

# personalized response explaining the outcome, even when they're not selected.

# 

# \## Problem

# 

# HR teams reviewing applications manually can't realistically read every CV closely,

# and most rejected candidates never receive any response at all — a bad experience

# that also reflects poorly on the company. This workflow removes the manual screening

# step and closes that feedback gap without adding work for HR.

# 

# \## Approach

# 

# \- \*\*Trigger:\*\* a job application form (candidate name, email, CV) submission starts the workflow.

# \- \*\*CV parsing:\*\* the CV is extracted from file and split into two separate AI

# &#x20; extraction steps — qualifications and personal data — run in parallel rather

# &#x20; than one combined prompt, then merged. Splitting them kept each extraction

# &#x20; prompt focused and made the output more reliable to parse.

# \- \*\*Profile summarization:\*\* the merged extraction is passed through a summarization

# &#x20; chain to build a clean "wanted profile" of the candidate.

# \- \*\*Job matching:\*\* HR provides the job description manually; a scoring node compares

# &#x20; the candidate profile against it and produces a fit score.

# \- \*\*Output:\*\* the candidate's data and score are appended to a Google Sheet for

# &#x20; HR to review, the CV is uploaded to a shared Google Drive folder, and the

# &#x20; candidate receives an email — including a reason, when they aren't selected.

# 

# \## Stack

# 

# `n8n` `OpenRouter (LLM chat models)` `Google Forms` `Google Drive` `Google Sheets` `Gmail`

# 

# \## Result

# 

# The workflow canvas (below) shows the full pipeline from form submission to

# scored output. Each candidate's fit score and extracted profile land in a

# single sheet row HR can scan in seconds, instead of opening every CV.

# 

# !\[Workflow canvas](screenshots/canvas.png)

# 

# \*(Add a second screenshot here if you can: a sample row in the Google Sheet, and/or

# the actual feedback email a test candidate received — that's the most convincing

# part of this project, since it's the outcome a non-technical reader will understand fastest.)\*

# 

# \## What I'd improve with more time

# 

# \- Add a validation step after CV extraction to catch parsing failures (e.g. a

# &#x20; scanned/image-based CV) before they silently produce a bad score.

# \- Add a human-review gate before the rejection email sends automatically —

# &#x20; right now the AI score directly drives an outbound message with no HR sign-off step.

# \- Test the scoring prompt for consistency across reruns of the same CV/JD pair,

# &#x20; since LLM scoring can vary between calls without a fixed rubric.

# \- Handle candidates who apply to multiple roles, so scores don't mix across jobs.

# 

# \## How to run it

# 

# 1\. Import `workflow.json` into n8n.

# 2\. Set up credentials for: OpenRouter, Google Forms, Google Sheets, Google Drive, Gmail.

# 3\. Replace the form ID, target Sheet, Drive folder, and email templates with your own.

# 4\. Enter a job description in the "Job Description \& Requirements" node before activating.

# 

# \---

# \*Built as a demo workflow. No real candidate data used or stored.\*

