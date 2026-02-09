# Automated Startup Outreach System

An end-to-end pipeline for discovering Indian fintech startups and generating personalized outreach messages.

## Prerequisites

### Install Python Dependencies
```bash
pip install pandas openpyxl jupyter
```

### Optional (for web scraping features)
```bash
pip install requests beautifulsoup4
```

---

## Project Structure

```
assignment3/
├── 01_real_startup_data.ipynb      # Real startup data source
├── 02_filtering_classification.ipynb # Classify and filter by domain
├── 03_company_enrichment.ipynb     # Add emails, founder context
├── 04_message_generation.ipynb     # Create Email + WhatsApp messages
├── 05_sending_workflow.ipynb       # Execution plan + final export
├── COMPLETE_PIPELINE.ipynb         # Full pipeline with real data
├── data/                           # Generated CSV/Excel files
└── README.md
```

---

## How to Run

### Option 1: Step-by-Step Workflow (Recommended)

Run notebooks in order:

```bash
jupyter notebook
```

1. **01_real_startup_data.ipynb** → Generates 55 startups → `data/01_raw_startups.csv`
2. **02_filtering_classification.ipynb** → Classifies & filters to Fintech → `data/02_filtered_fintech.csv`
3. **03_company_enrichment.ipynb** → Adds emails, backgrounds → `data/03_enriched_startups.csv`
4. **04_message_generation.ipynb** → Creates personalized messages → `data/04_with_messages.csv`
5. **05_sending_workflow.ipynb** → Documents workflow → `data/05_final_outreach.xlsx`

Then run **COMPLETE_PIPELINE.ipynb** for summary with real startup data.

### Option 2: Quick Run

Run only **COMPLETE_PIPELINE.ipynb** - contains 50 real Indian fintech startups and runs the full pipeline.

---

## Notebook Descriptions

| Notebook | What It Does |
|----------|--------------|
| `01_real_startup_data` | Generates startup records, web scraping templates |
| `02_filtering_classification` | Domain classification using keywords, filters to Fintech |
| `03_company_enrichment` | Email finder, founder background generation |
| `04_message_generation` | Personalized Email (80-120 words) + WhatsApp (25-40 words) |
| `05_sending_workflow` | Sending architecture, tracking system, final export |
| `COMPLETE_PIPELINE` | All-in-one with 50 real Indian fintech startups |

---

## Output Files

| File | Description |
|------|-------------|
| `data/final_outreach.csv` | Final dataset with messages |
| `data/final_outreach.xlsx` | Excel export for easy sharing |

---

## Assignment Deliverables

| Requirement | Status |
|-------------|--------|
| 50+ Startups | 50 real Indian fintech companies |
| Domain Classification | Fintech with subsectors |
| Enrichment | Founder + Email + Context |
| Email (80-120 words) | Personalized templates |
| WhatsApp (25-40 words) | Concise pitches |
| Sending Workflow | Documented in Notebook 05 |
