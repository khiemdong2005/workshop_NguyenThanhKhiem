---
report_key: "workshopChapters"
report_language: "en"
report_fields: {"shortTitle": "Future Enhancements", "customTitle": "5.8. Future Enhancements", "summary": "Planned next steps for MediMind Clinical AI after the internship: practical user features, a Hybrid OCR pipeline to cut latency and boost accuracy, and AWS upgrades for long-term production.", "content": "Planned post-internship enhancements for MediMind Clinical AI covering user-facing features, a Hybrid OCR model for lower latency and higher accuracy, and long-term AWS infrastructure upgrades (ECS Fargate, SQS, Route 53 + ACM, RDS Multi-AZ).", "notes": "", "steps": [{"num": "5.8.1", "title": "User-Facing Feature Extensions", "summary": "Practical additions planned to make daily health tracking easier for families and elderly users:", "bullets": ["**Family Member Profiles:** Currently each account holds a single personal profile. Supporting multiple profiles under one account will let users track prescriptions and medication schedules for parents or children.", "**Automated Medication Reminders:** Currently medication schedules are viewed inside the web app. Adding scheduled email or mobile push reminders at dosing times will help users stay on track.", "**Voice Symptom Input:** Adding Vietnamese Speech-to-Text input will make the assistant easier for older adults to use without typing long messages on a phone.", "**Daily Health Vitals Log:** Allowing users to record daily blood pressure, blood glucose, and weight will enable simple trend charts that can be attached directly to pre-visit summaries."]}, {"num": "5.8.2", "title": "AI, Hybrid OCR & Dataset Improvements", "summary": "Planned improvements focused on response speed, prescription reading accuracy, and broader medical coverage:", "bullets": ["**Build a Hybrid Model for Prescription OCR:** Combine a lightweight fast OCR engine (to detect text regions and medication tables quickly) with a Vision LLM (focused on blurry, abbreviated, or hard-to-read fields) to **reduce latency** on uploaded photos and **improve accuracy** for drug names, strengths, and dosages.", "**Cross-Prescription Duplicate & Interaction Checks:** Currently each prescription is reviewed on its own. Adding a check across active prescriptions will warn users about duplicate active ingredients or potential drug interactions.", "**Expand Medical & Facility Datasets:** Add curated clinical guidance for common conditions in Vietnam (diabetes, hypertension, dengue fever, etc.) and expand the hospital/clinic directory beyond HCMC and Hanoi.", "**Evaluate Migration to Amazon Bedrock:** For long-term operation, moving LLM inference to **Amazon Bedrock** keeps clinical prompts inside AWS infrastructure and reduces third-party API rate-limit (`429`) issues."]}, {"num": "5.8.3", "title": "AWS Infrastructure Upgrades for Long-Term Production", "summary": "Planned AWS architecture refinements when scaling beyond the internship demo environment:", "bullets": ["**Move from EC2 to Amazon ECS Fargate:** Currently Docker runs on self-managed EC2 instances requiring Golden AMI rebuilds for major updates. Moving to **ECS Fargate** removes OS maintenance overhead and simplifies container scaling.", "**Offload Heavy OCR & Emails to Amazon SQS:** Moving large prescription OCR jobs and scheduled reminder emails into background queues keeps web responses fast under concurrent traffic.", "**Attach a Custom Domain & Enable RDS Multi-AZ:** Configure a custom domain with **Route 53 + ACM** instead of the default CloudFront URL, and enable **RDS Multi-AZ** (the 2-AZ DB subnet group is already in place) to avoid database downtime if one AZ fails."]}]}
report_index: 7
report_shared: {"code": "5.8"}
title: "Future Enhancements"
date: "2026-11-28"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

# 5.8. Future Enhancements

> The items below are **planned post-internship improvements** rather than features already implemented in the current release.

## 5.8.1 — User-Facing Feature Extensions

- **Family Member Profiles:** Currently each account holds a single personal profile. Supporting multiple profiles under one account will let users track prescriptions and medication schedules for parents or children.
- **Automated Medication Reminders:** Currently medication schedules are viewed inside the web app. Adding scheduled email or mobile push reminders at dosing times will help users stay on track.
- **Voice Symptom Input:** Adding Vietnamese Speech-to-Text input will make the assistant easier for older adults to use without typing long messages on a phone.
- **Daily Health Vitals Log:** Allowing users to record daily blood pressure, blood glucose, and weight will enable simple trend charts that can be attached directly to pre-visit summaries.

## 5.8.2 — AI, Hybrid OCR & Dataset Improvements

- **Build a Hybrid Model for Prescription OCR:** Combine a lightweight fast OCR engine (to detect text regions and medication tables quickly) with a Vision LLM (focused on blurry, abbreviated, or hard-to-read fields) to **reduce latency** on uploaded photos and **improve accuracy** for drug names, strengths, and dosages.
- **Cross-Prescription Duplicate & Interaction Checks:** Currently each prescription is reviewed on its own. Adding a check across active prescriptions will warn users about duplicate active ingredients or potential drug interactions.
- **Expand Medical & Facility Datasets:** Add curated clinical guidance for common conditions in Vietnam (diabetes, hypertension, dengue fever, etc.) and expand the hospital/clinic directory beyond HCMC and Hanoi.
- **Evaluate Migration to Amazon Bedrock:** For long-term operation, moving LLM inference to **Amazon Bedrock** keeps clinical prompts inside AWS infrastructure and reduces third-party API rate-limit (`429`) issues.

## 5.8.3 — AWS Infrastructure Upgrades for Long-Term Production

- **Move from EC2 to Amazon ECS Fargate:** Currently Docker runs on self-managed EC2 instances requiring Golden AMI rebuilds for major updates. Moving to **ECS Fargate** removes OS maintenance overhead and simplifies container scaling.
- **Offload Heavy OCR & Emails to Amazon SQS:** Moving large prescription OCR jobs and scheduled reminder emails into background queues keeps web responses fast under concurrent traffic.
- **Attach a Custom Domain & Enable RDS Multi-AZ:** Configure a custom domain with **Route 53 + ACM** instead of the default CloudFront URL, and enable **RDS Multi-AZ** (the 2-AZ DB subnet group is already in place) to avoid database downtime if one AZ fails.
