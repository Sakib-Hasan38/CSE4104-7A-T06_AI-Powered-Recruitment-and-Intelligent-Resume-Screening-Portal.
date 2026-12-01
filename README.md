##Project Info

| | |
|---|---|
| **Team Name** | CSE4104-7A-T06 |
| **Course** | CSE 4104 – Software Development III |
| **Department** | Computer Science & Engineering |
| **Institution** | Northern University of Business & Technology, Khulna |
| **Course Teacher** | Md. Riaz Mahmud, Assistant Professor |

### Team Members

| No. | Name | Student ID | Role |
|---|---|---|---|
| 01 | Sakib Hasan (Team Leader) | 11230321522 | Team Leader, Project Coordinator, QA & AI Integration |
| 02 | Ayan Das | 11230321280 | Frontend & UI Developer |
| 03 | MST. Setara Khatun | 11230321387 | Backend Developer |

# AI-Powered Recruitment and Intelligent Resume Screening Portal

A centralized, web-based recruitment platform with separate workspaces for **Admins**, **Recruiters**, and **Candidates**, combined with machine-learning-based resume screening. Final hiring decisions always remain under human control.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Django](https://img.shields.io/badge/Django-REST_Framework-092E20)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E)

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Features](#features)
  - [Admin](#admin)
  - [Recruiter](#recruiter)
  - [Candidate](#candidate)
- [AI-Based Resume Screening](#ai-based-resume-screening)
- [Smart Job Recommendation and Skill Gap Analysis](#smart-job-recommendation-and-skill-gap-analysis)
- [Additional Advanced Features](#additional-advanced-features)
- [Technology Stack](#technology-stack)
- [Development and Deployment](#development-and-deployment)
- [Expected Outcome](#expected-outcome)

---

## Problem Statement

Recruiters often receive hundreds or thousands of applications for a single vacancy and must review resumes manually, which is slow and inefficient. Most traditional recruitment systems only publish vacancies, collect applications, and manage candidate data. They lack intelligent resume analysis, automated job-role prediction, and effective resume-job matching. As a result, recruiters struggle to find suitable candidates quickly, and job seekers struggle to find vacancies that match their skills.

This project proposes a portal that simplifies recruitment management and uses Machine Learning to support preliminary resume screening, improve candidate-job matching, and help recruiters make better-informed decisions.

## Objectives

1. Develop a centralized web-based recruitment management platform.
2. Provide separate dashboards and functionality for Admins, Recruiters, and Candidates.
3. Simplify recruiter registration, verification, and Admin approval.
4. Enable recruiters to create, publish, update, and manage job vacancies.
5. Allow candidates to create profiles, upload resumes, search for jobs, and apply.
6. Build an AI-based resume job-role prediction model.
7. Build an intelligent resume-job matching model that estimates relevance between resumes and job requirements.
8. Identify matching and missing skills through skill-gap analysis.
9. Provide personalized job recommendations based on skills and qualifications.
10. Improve application tracking, interview scheduling, and recruitment communication.
11. Keep candidate information and recruitment records secure.
12. Improve recruitment efficiency while keeping final hiring decisions with recruiters.

---

## Features

### Admin

**Dashboard overview:** total / pending / approved / rejected recruiters, total candidates, total / active jobs, total applications, shortlisted and rejected applicants, scheduled interviews, recent activities, and ML analytics.

| Module | Capabilities |
|---|---|
| **Authentication** | Login/logout, forgot password, secure email reset link, change password, account settings |
| **Recruiter Management** | View registrations and company details, approve/reject accounts, record rejection reasons, on-site and email notifications |
| **Candidate Management** | View candidates, profiles, application history, monitor activity where authorized |
| **Job & Application Management** | View all postings, monitor active/inactive vacancies, activate/deactivate or remove inappropriate posts, monitor applications |
| **ML Monitoring** | Job-role prediction stats, matching stats, model accuracy and evaluation metrics, screening results |
| **Activity Log & Audit Trail** | Track admin/recruiter actions, approvals/rejections, job creation/updates/deletion, security events |

### Recruiter

**Dashboard overview:** total / active / inactive jobs, total applicants, pending applications, shortlisted and rejected candidates, interviews, recent applications, AI screening results, and notifications.

| Module | Capabilities |
|---|---|
| **Authentication** | Registration, login/logout, password reset, Google/LinkedIn login (where enabled), approval status display, job-management access restricted until Admin approval |
| **Profile Management** | Personal and company information, profile picture, company description and contact info |
| **Job Management** | Create, view, edit, delete, activate/deactivate jobs; title, description, required skills, education, experience, salary range, location, deadline |
| **Applicant Management** | View applicants, profiles, and resumes; download resumes; view predicted role, match score, matching/missing skills; filter and sort; set status (Under Review, Shortlisted, Rejected, Interview, Hired); bulk status updates |
| **AI Resume Screening** | Analyze resumes, view predicted categories and match percentages, identify matching/missing skills, compare candidates |
| **Interview Management** | Schedule interviews, set date/time, online or offline type, location or meeting link, update/cancel, view history, notify candidates |
| **Pre-Screening Questionnaire** | Create multiple-choice or short-answer questions, assign to candidates, review responses |
| **Communication & Notifications** | New-application alerts, approval/rejection notices, messaging with candidates, email notifications, read/unread status |
| **Activity Tracking** | Job posting activity, status updates, bulk actions, recruiter activity history |

### Candidate

**Dashboard overview:** profile completion, available jobs, total / pending / shortlisted / rejected applications, interviews, AI-recommended jobs, resume analysis, skill-gap analysis, recent job posts, and notifications.

| Module | Capabilities |
|---|---|
| **Authentication** | Registration, login/logout, password reset, Google/LinkedIn login, secure account management |
| **Profile Management** | Personal info, education, technical/professional skills, work experience, contact info, profile picture, preferred roles and locations |
| **Resume Management** | Upload PDF/DOCX resumes, view, replace, download; resume builder with preview and download |
| **Job Search & Application** | Browse and search jobs by title/keywords, filter by skills and location, view salary and deadline, apply, duplicate-application prevention, share via referral links |
| **Application Tracking** | View applications and statuses (Pending, Under Review, Shortlisted, Rejected, Interview, Hired), status-change updates, application history |
| **AI Resume Analysis** | Predicted job role, match score, matching/missing skills, skill-gap feedback, personalized job recommendations |
| **Interview & Questionnaire** | Upcoming interviews (date, time, type, location/link), notifications, assigned questionnaires, submit responses, track submission status |
| **Communication & Notifications** | Application and status notifications, email notifications, messaging with recruiters, read/unread status |
| **Referral & Sharing** | Share vacancies, generate candidate referral links, track referral activity where supported |

---

## AI-Based Resume Screening

### Model 1: Resume Job-Role Prediction

| | |
|---|---|
| **Input** | Extracted resume text |
| **Data** | Labeled resume dataset |
| **Processing** | Text cleaning, preprocessing, feature extraction, classification |
| **Training** | Machine-learning classification model |
| **Output** | Predicted job category (e.g., Python Developer, Web Developer, Data Analyst, Software Engineer) |

### Model 2: Intelligent Resume-Job Matching

| | |
|---|---|
| **Input** | Candidate resume text, job description, required skills |
| **Data** | Labeled resume-job pairs or an appropriately designed evaluation dataset |
| **Processing** | Text preprocessing, feature extraction, similarity or classification-based matching |
| **Training** | Train and evaluate the matching model |
| **Output** | Resume-job relevance score or matching category |

**Example output**

| Matching information | Example result |
|---|---|
| Resume-job match score | 85% |
| Matching skills | Python, Django, SQL |
| Missing skills | Docker, AWS |
| Match category | High Match |

## Smart Job Recommendation and Skill Gap Analysis

- Recommend relevant job vacancies based on candidate skills and qualifications.
- Identify missing skills compared with job requirements.
- Provide skill-gap information to help candidates understand areas for improvement.

## Additional Advanced Features

- **Resume Builder:** create, preview, and download professional resumes.
- **Pre-Screening Questionnaire:** recruiters create questions, candidates submit answers.
- **Job Sharing and Referral:** generate and share job vacancy links.
- **Social Authentication:** Google and LinkedIn login.
- **Activity Log:** records of important user and recruitment activities.

---

## Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Frontend | React.js | Interactive user interface and dashboards |
| Backend | Python, Django | Server-side development and business logic |
| API Development | Django REST Framework | Frontend-backend communication |
| Database | SQLite or PostgreSQL | Users, jobs, applications, recruitment data |
| Programming Language | Python | Backend development and machine learning |
| Machine Learning | Scikit-learn | Resume classification and intelligent matching |
| Data Processing | Pandas, NumPy | Dataset preparation and processing |
| Resume Processing | PyMuPDF, python-docx | Extract text from PDF and DOCX resumes |
| Model Storage | Joblib | Save and load trained ML models |
| Styling | CSS3, Bootstrap | Responsive interface design |
| Frontend Programming | JavaScript | Frontend interactions |
| API Communication | Axios | Connect React frontend with Django backend |
| Email Integration | Django Email / SMTP | Password reset and email notifications |
| Version Control | Git and GitHub | Source code management |

## Development and Deployment

The project is first developed and tested in a local development environment. Suitable cloud deployment platforms may be selected during the deployment phase.

## Expected Outcome

- **For Admins:** a centralized platform to manage users, approve recruiters, monitor recruitment activity, and oversee the system.
- **For Recruiters:** an efficient platform to publish vacancies, review applications, analyze resumes, identify suitable candidates, and manage interviews.
- **For Candidates:** an accessible platform to build profiles, upload resumes, search jobs, apply, receive recommendations, and track progress.
- **For the Recruitment Process:** reduced manual effort, better-organized applications, and improved workflow management.
- **Through AI Integration:** automated preliminary resume analysis, job-role prediction, resume-job matching, and skill-gap identification, supporting but never replacing human hiring decisions.

---

## Getting Started

> Setup instructions will be added as development progresses.

🔗 **Repository Link:** [https://github.com](https://github.com)

```bash
# Clone the repository
git clone https://github.com.git

# Navigate into the project directory
cd CSE4104-7A-T06_AI-Powered-Recruitment-and-Intelligent-Resume-Screening-Portal.
```


## Project Info

- **Course Code:** CSE4104
- **Institute:** Northern University of Business and Technology Khulna

## License

Add your license here (e.g., MIT).
