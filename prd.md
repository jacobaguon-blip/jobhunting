# Job Hunting App — Product Requirements Document

## Overview

A locally-hosted job hunting application to help track job applications and manage resumes/cover letters. Built with Python (Django) and designed to be self-hosted on a personal machine or home server, with a responsive web UI that works on both desktop and mobile browsers.

## Goals

- Provide a single place to organize and track all job applications
- Store and manage multiple resumes and cover letters, tailored per application
- Run entirely locally — no cloud dependency, no subscription, full data ownership
- Responsive design that works well on both desktop and mobile browsers

## Tech Stack

| Layer       | Technology                                   |
| ----------- | -------------------------------------------- |
| Backend     | Python 3.12+, Django 5.x                     |
| Database    | SQLite (local, zero-config)                  |
| Frontend    | Django templates + HTMX + Tailwind CSS       |
| File Storage| Local filesystem (media directory)           |
| Dev Server  | Django's built-in `runserver` for local use  |

**Why this stack:**
- **SQLite** — no database server to install; the entire DB is a single file, easy to back up
- **Django templates + HTMX** — server-rendered pages with dynamic interactions, no separate JS build step
- **Tailwind CSS** — utility-first CSS for rapid, responsive UI development
- **Local-first** — runs on `localhost`, all data stays on your machine

## Core Features

### 1. Job Search & Tracking

Track every job application through its full lifecycle.

**Job listing fields:**
- Company name
- Job title
- Job URL (link to the original posting)
- Location (remote / on-site / hybrid + city)
- Salary range (optional)
- Date applied
- Source (LinkedIn, Indeed, company site, referral, etc.)
- Notes (free-text)

**Application status pipeline:**
| Status        | Description                              |
| ------------- | ---------------------------------------- |
| Saved         | Bookmarked, not yet applied              |
| Applied       | Application submitted                   |
| Screening     | Phone screen or recruiter call scheduled |
| Interviewing  | In active interview rounds               |
| Offer         | Received an offer                        |
| Accepted      | Offer accepted                           |
| Rejected      | Rejected at any stage                    |
| Withdrawn     | Candidate withdrew                       |

**Key capabilities:**
- Dashboard view showing counts per status (Kanban-style board)
- List view with sorting and filtering (by status, date, company)
- Search across all job listings
- Quick status update (drag-and-drop on Kanban, or dropdown on list view)
- Activity log — timestamped history of status changes per application

### 2. Resume & Cover Letter Management

**Document storage:**
- Upload and store multiple resume versions (PDF, DOCX)
- Upload and store multiple cover letter versions (PDF, DOCX)
- Associate specific resume + cover letter pair with each job application
- Tag documents (e.g., "engineering-focused", "management-focused")

**Key capabilities:**
- Library view of all uploaded documents
- Preview documents in-browser (PDF viewer)
- Track which resume/cover letter was sent to which company
- Duplicate a document as a starting point for a new version

## Data Model (Simplified)

```
Job
  ├── id (PK)
  ├── company_name
  ├── job_title
  ├── job_url
  ├── location_type (remote | onsite | hybrid)
  ├── location_city
  ├── salary_min, salary_max
  ├── status (saved | applied | screening | interviewing | offer | accepted | rejected | withdrawn)
  ├── source
  ├── date_applied
  ├── notes
  ├── resume (FK → Document, nullable)
  ├── cover_letter (FK → Document, nullable)
  ├── created_at
  └── updated_at

Document
  ├── id (PK)
  ├── name
  ├── doc_type (resume | cover_letter)
  ├── file (uploaded file path)
  ├── tags
  ├── created_at
  └── updated_at

StatusChange
  ├── id (PK)
  ├── job (FK → Job)
  ├── from_status
  ├── to_status
  └── changed_at
```

## Pages / Routes

| Route                  | Description                                    |
| ---------------------- | ---------------------------------------------- |
| `/`                    | Dashboard — status counts, recent activity     |
| `/jobs/`               | Job list with filters and search               |
| `/jobs/board/`         | Kanban board view                              |
| `/jobs/new/`           | Add a new job application                      |
| `/jobs/<id>/`          | Job detail — full info, status history, docs   |
| `/jobs/<id>/edit/`     | Edit job application                           |
| `/documents/`          | Document library — all resumes & cover letters |
| `/documents/upload/`   | Upload a new document                          |
| `/documents/<id>/`     | Document detail / preview                      |

## Milestones

### M1 — Foundation (MVP)
- Django project scaffolding (settings, models, migrations)
- Job CRUD (create, read, update, delete)
- Job list view with basic filtering by status
- SQLite database

### M2 — Documents & Dashboard
- Document upload and management
- Associate documents with job applications
- Dashboard with status counts and recent activity

### M3 — Enhanced UX
- Kanban board with drag-and-drop (HTMX + Sortable.js)
- Status change activity log
- In-browser PDF preview
- Responsive mobile layout with Tailwind

### M4 — Polish & Quality of Life
- Search across all jobs
- Document tagging and filtering
- Export data (CSV)
- Dark mode

## Running Locally

```bash
# Clone and set up
git clone <repo-url> && cd jobhunting
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Initialize database and run
python manage.py migrate
python manage.py runserver
# Open http://localhost:8000
```

## Non-Goals (for now)

- User authentication / multi-user support (single-user, local app)
- Cloud deployment
- Email integration or automated job scraping
- AI-powered resume suggestions
