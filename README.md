# 🔍 Automated Job Search Pipeline

An **n8n workflow automation** that fetches fresh job listings from the Adzuna API, intelligently filters by role, experience level, and recency, deduplicates results, and exports a clean XLSX report — all running on a daily schedule.

![n8n Workflow Screenshot](n8n-job-workflow.png)

---

## 📌 Problem Statement

Manually searching for relevant fresher-level job openings across multiple roles and locations is **time-consuming and repetitive**. I needed an automated pipeline that:
- Runs daily without any manual intervention
- Pulls fresh listings from a reliable job API
- Filters out irrelevant or senior-level positions
- Delivers a clean, deduplicated Excel file of only the most relevant opportunities

---

## 🏗️ How It Works

The workflow is built using **n8n** (a workflow automation tool) and follows a 10-step pipeline:

```
Schedule Trigger → Skills/Roles/Locations → Split Roles → Split Locations
    → Adzuna API → Filter Roles → Filter by Date → Extract Fields
    → Remove Duplicates → Export to XLSX
```

### Step-by-Step Breakdown

| # | Node | What It Does |
|---|------|-------------|
| 1 | **Schedule Trigger** | Runs the workflow automatically every day at **8:00 AM** |
| 2 | **Skills, Roles, Locations** | Configurable inputs — defines **19 target job roles**, **4 locations**, skills, and API credentials |
| 3 | **Split Roles** | Splits the roles array into individual items for per-role API calls |
| 4 | **Split Locations** | Splits the locations array so each role is searched across all locations |
| 5 | **Get the Job Links** | Calls the **Adzuna API** to fetch 50 job listings per role-location combination, sorted by date |
| 6 | **Filter Roles** | Intelligent JavaScript-based filtering — keeps only whitelisted roles, blocks senior/lead/manager titles, and applies **strict fresher-only experience filtering** |
| 7 | **Filter with Date** | Keeps only jobs posted within the **last 3 days** to ensure freshness |
| 8 | **Filter Relevant Fields** | Extracts only the important fields: Job Title, Company, Location, Apply Link, Posted Date |
| 9 | **Remove Duplicate Links** | Smart deduplication by Job ID, URL, or Title+Company+Location combination |
| 10 | **Convert to File** | Exports the final clean data to an **XLSX (Excel) file** |

---

## 🎯 Target Roles

The workflow searches for **19 fresher/entry-level roles**:

| Category | Roles |
|----------|-------|
| **Data & Analytics** | Data Analyst, Junior Data Analyst, Business Analyst, BI Analyst, MIS Executive, Reporting Analyst, Data Operations Analyst |
| **Database & SQL** | SQL Developer, Junior SQL Developer |
| **Visualization** | Power BI Developer |
| **Development** | Junior Python Developer, Associate Software Engineer, Frontend Developer, React Developer |
| **AI & ML** | AI Engineer (Junior), Generative AI Engineer (Trainee), Prompt Engineer, LLM Trainer, AI Trainer |

---

## 📍 Target Locations

- 🏙️ Hyderabad
- 🏙️ Chennai
- 🏙️ Bangalore
- 🌐 Remote

---

## 🛡️ Intelligent Filtering

### ✅ Role Whitelist
Only jobs matching the **19 allowed titles** are kept. Everything else is discarded.

### 🚫 Senior Title Blocking
Jobs with these keywords in the title are automatically blocked:
`senior`, `sr`, `lead`, `manager`, `principal`, `architect`, `staff`, `head`, `director`

### 🎓 Fresher-Only Experience Filter
The workflow applies **strict experience filtering**:
- ❌ **Blocks** jobs requiring 3+ years, "prior experience", or "experienced candidates"
- ✅ **Allows** jobs explicitly marked as: `fresher`, `entry-level`, `graduate`, `0-2 years`

---

## 📊 Output Format

The final XLSX file contains these columns:

| Column | Description |
|--------|-------------|
| `job_title` | Title of the job position |
| `company` | Company name |
| `location` | Job location |
| `apply_link` | Direct link to apply |
| `posted_date` | When the job was posted |

---

## 🔧 Tech Stack

| Technology | Purpose |
|-----------|---------|
| **n8n** | Workflow automation platform |
| **Adzuna API** | Job listings data source |
| **JavaScript** | Custom filtering, deduplication, and data processing logic |
| **XLSX** | Output format for easy review |

---

## 🚀 How to Use

### Prerequisites
- [n8n](https://n8n.io/) installed (self-hosted or cloud)
- [Adzuna API](https://developer.adzuna.com/) credentials (free tier available)

### Setup
1. **Import the workflow** — Open n8n and import `job-links-provider.json`
2. **Configure credentials** — Update the `Skills, Roles, Locations` node with your Adzuna `app_id` and `app_key`
3. **Customize** (optional):
   - Edit the **Roles** array to add/remove target job titles
   - Edit the **Locations** array to search different cities
   - Change the **date filter** (default: last 3 days) in the date filter node
4. **Activate** — Toggle the workflow to active, and it will run daily at 8 AM
5. **Get results** — The XLSX file is generated automatically after each run

---

## 📈 Results & Impact

- 🤖 **Fully automated** — zero daily effort required
- 📋 Processes **hundreds of raw listings** down to a clean, relevant shortlist
- ⏱️ Saves **hours of manual job searching** every day
- 🔄 Runs daily with **fresh results** (only last 3 days)
- 🧹 **No duplicates** — smart deduplication ensures clean output

---

## 📂 Project Structure

```
n8n-job-automation/
├── job-links-provider.json   # n8n workflow (importable)
├── n8n-job-workflow.png      # Workflow screenshot
└── README.md                 # This file
```

---

## 👤 Author

**Bhaskar Purimitla**
- GitHub: [@BhaskarPurimitla8](https://github.com/BhaskarPurimitla8)
- Portfolio: [Personal Portfolio](https://github.com/BhaskarPurimitla8/Personal-Portfolio)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
