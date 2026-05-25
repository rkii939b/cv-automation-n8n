# CV Automation Workflow - n8n

Automated CV/Resume optimization and application tracking for German job market using n8n, Apify, OpenAI, and Google Workspace.

## 🎯 Workflow Overview

This workflow automates the job search and resume application process:

1. **Job Scraping** — Scrapes LinkedIn jobs using Apify's LinkedIn Jobs Scraper
2. **Relevancy Filtering** — Uses OpenAI (GPT-4) to filter jobs based on resume match
3. **Resume Optimization** — Customizes resume for each relevant job posting
4. **Document Generation** — Creates a Google Doc with optimized resume
5. **Tracking** — Logs all applications in Google Sheets database

## 📋 Prerequisites

Before running this workflow, you need:

### API Keys & Services
- [Apify Account](https://apify.com) — LinkedIn scraper API key
- [OpenAI API Key](https://platform.openai.com) — GPT-4 for job relevancy & resume optimization
- [Google Cloud Project](https://cloud.google.com) — OAuth credentials for Docs & Sheets
- n8n instance (cloud or self-hosted)

### Google Workspace Setup
- Google Drive folder for storing generated resumes
- Google Sheets document for application tracking database
- Google Doc containing your resume

## 🔧 Installation & Setup

### 1. Import Workflow Template

1. Open your n8n instance
2. Create new workflow
3. Import `CV-Automation-TEMPLATE.json`

### 2. Update Configuration

Replace all placeholders in the workflow:

```
{{GDOCS_FOLDER_ID}}                    → Your Google Drive folder ID (where resumes are stored)
{{GSHEETS_DATABASE_ID}}                → Your Google Sheets ID for tracking applications
{{RESUME_GDOC_URL}}                    → Full URL to your master resume document
{{APIFY_CREDENTIAL_ID}}                → Your Apify API key credentials
{{OPENAI_CREDENTIAL_ID}}               → Your OpenAI API key credentials
{{GOOGLE_DOCS_CREDENTIAL_ID}}          → Google OAuth credentials for Docs
{{GOOGLE_SHEETS_CREDENTIAL_ID}}        → Google OAuth credentials for Sheets
```

### 3. Configure Credentials in n8n

**Apify Credentials:**
- Type: Apify
- API Token: Your Apify API key

**OpenAI Credentials:**
- Type: OpenAI API
- API Key: Your OpenAI API key

**Google OAuth Credentials:**
- Set up separate OAuth2 credentials for Google Docs and Google Sheets
- Required scopes: `https://www.googleapis.com/auth/drive`, `https://www.googleapis.com/auth/spreadsheets`

### 4. Find Your IDs

#### Google Drive Folder ID
- Navigate to your folder in Google Drive
- Extract from URL: `https://drive.google.com/drive/folders/[FOLDER_ID]`

#### Google Sheets ID
- Open your tracking spreadsheet
- Extract from URL: `https://docs.google.com/spreadsheets/d/[SHEETS_ID]/edit`

#### Google Doc URL (Resume)
- Open your resume document
- Copy full URL: `https://docs.google.com/document/d/[DOC_ID]/edit`

## 📊 Google Sheets Database Schema

Your tracking spreadsheet should have these columns:

| Column | Type | Description |
|--------|------|-------------|
| Job Post Link | Text | LinkedIn job posting URL |
| Job Title | Text | Position title |
| Company Name | Text | Company name |
| Posted At | Date | Job posting date |
| Seniority Level | Text | Entry/Mid/Senior level |
| Company Website | Text | Company website URL |
| Work Hour | Text | Full-time/Part-time |
| No Applicants | Number | Applicant count |
| Application URL | Text | Direct apply link |
| Job Description | Text | Full job description |
| Resume URL | Text | Link to customized resume (auto-generated) |

## 🚀 Usage

### Running the Workflow

1. Click "Execute Workflow" in n8n
2. Workflow will:
   - Scrape job listings from LinkedIn
   - Filter jobs based on your resume match
   - Generate customized resumes for relevant jobs
   - Create Google Docs for each application
   - Log all data to tracking sheet

### Customizing Job Search

Edit the "Job Search URL" node to modify:
- Keywords
- Location (geoId parameter)
- Experience level filters
- Job type

Example URL structure:
```
https://www.linkedin.com/jobs/search/?keywords=DATA_ANALYST&geoId=101282230&f_E=1%2C2&f_TPR=r604800
```

## ⚙️ Workflow Nodes

### Job Searching Phase
- **When clicking 'Execute workflow'** — Manual trigger
- **Job Search URL** — Sets LinkedIn search parameters
- **Scrape Jobs** — Apify actor fetches LinkedIn jobs

### Filtering Phase
- **Loop Over Items** — Processes jobs in batches
- **Get a Resume** — Retrieves your master resume from Google Docs
- **checks relevancy** — OpenAI evaluates job-resume match
- **Filter** — Keeps only relevant jobs

### Optimization Phase
- **Customized Resume** — OpenAI tailors resume to job description
- **Create a document** — Generates new Google Doc
- **HTTP Request** — Uploads customized resume as HTML

### Tracking Phase
- **Append row in sheet** — Logs job data to Google Sheets

## 🔐 Security Notes

**Never commit:**
- `.env` files with API keys
- `.n8n/` folder (local n8n data)
- Original `CV-Automation.json` with credentials
- `google-credentials.json`
- `credentials/` folder

**Use this template instead:**
- `CV-Automation-TEMPLATE.json` (with placeholders)
- `.env.example` (template with no actual values)
- `.gitignore` (already configured)

## 🐛 Troubleshooting

### "Authentication failed" errors
- Verify API keys are current in n8n credentials
- Regenerate Google OAuth tokens if expired
- Check Apify account status

### Jobs not scraping
- Verify LinkedIn URL syntax in "Job Search URL" node
- Check Apify account has API credits
- Confirm actor ID is still valid

### Resumes not generating
- Ensure OpenAI account has active billing
- Check GPT-4 model is available to your account
- Verify resume document is accessible via shared link

### Google Sheets not updating
- Confirm folder/sheet IDs are correct
- Check Google OAuth scope includes `spreadsheets`
- Ensure sheet has all required columns

## 📝 Example Customizations

### Change AI Model
In "Customized Resume" and "checks relevancy" nodes:
```json
"modelId": "gpt-4-turbo"
```

### Adjust Batch Size
In "Loop Over Items" node:
```json
"batchSize": 8
```

### Modify Job Filters
In "Filter" node conditions, change the verdict criteria

## 📚 Resources

- [n8n Documentation](https://docs.n8n.io/)
- [Apify LinkedIn Jobs Scraper](https://apify.com/curious_coder/linkedin-jobs-scraper)
- [OpenAI API Reference](https://platform.openai.com/docs)
- [Google Workspace APIs](https://developers.google.com)

## 📄 License

This workflow template is provided as-is. Ensure compliance with:
- LinkedIn Terms of Service
- Apify usage policies
- OpenAI usage policies
- Your local job board regulations

---

**Made for German job market automation** | Last updated: May 2026
