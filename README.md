
# n8n Automated Lead Generation System

An automated lead generation workflow built using **n8n, Apify, and Gotenberg**.

The system discovers businesses through Google Maps, cleans and filters the collected data, prevents duplicate records, stores leads in an n8n Data Table, and generates PDF reports in configurable batches.

## Workflow Overview

![Workflow Overview](./screenshots/workflow-overview.png)

## Features

- Automated business discovery using Apify Google Maps Scraper.
- Industry-based search queries.
- Configurable city and industry.
- Duplicate prevention using Google Maps Place IDs.
- Filters out permanently and temporarily closed businesses.
- Stores collected leads in an n8n Data Table.
- Generates PDF reports in configurable batch sizes.
- Assigns unique lead IDs (`LG000`, `LG001`, etc.) within each PDF.
- Updates exported leads so they aren't exported again.

## Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Apify | Google Maps business data collection |
| Gotenberg | HTML-to-PDF conversion |
| JavaScript | Data cleaning and processing |
| n8n Data Tables | Lead storage and duplicate prevention |

## Project Structure

```text
n8n-automated-lead-generation/
├── README.md
├── workflow/
│   └── lead-generation-workflow.json
├── screenshots/
│   ├── workflow-overview.png
│   └── .gitkeep
└── LICENSE
```

## Requirements

Before using this workflow, you need:

- A working n8n instance.
- An Apify account.
- The Apify Google Maps Scraper actor.
- A Gotenberg instance accessible from n8n.
- An n8n Data Table.

## Setup Instructions

### 1. Import the Workflow

1. Download `lead-generation-workflow.json` from the `workflow` folder.
2. Open your n8n instance.
3. Import the JSON workflow.
4. Save the imported workflow.

### 2. Configure Apify Authentication

1. Open the **Apify Google Map Scraper** node.
2. Create or select an HTTP Header Auth credential.
3. Configure it using your own Apify API token.
4. Save the credential.

Never publish your API token or credentials.

### 3. Configure the Data Table

Create an n8n Data Table with these columns:

| Column | Type |
|---|---|
| place_id | String |
| company_name | String |
| phone | String |
| email | String |
| website | String |
| address | String |
| city | String |
| industry | String |
| date_discovered | String |
| pdf_status | String |

Select this same Data Table in all four Data Table nodes:

- If row does not exist
- Insert row
- Get Pending Leads
- Update row(s)

### 4. Configure Gotenberg

The workflow uses Gotenberg to convert generated HTML into PDF files.

1. Set up a Gotenberg instance.
2. Make sure it is reachable from your n8n environment.
3. Open the **Generate PDF** node.
4. Replace the placeholder URL with your Gotenberg endpoint:

```text
http://YOUR_GOTENBERG_HOST:3000/forms/chromium/convert/html
```

The hostname must be reachable from n8n, not just from your computer's browser.

### 5. Configure Workflow Inputs

Open the **Edit Fields** node.

Set the following values:

| Field | Description | Example |
|---|---|---|
| city | Target city and country | London, United Kingdom |
| industry | Business industry | Dental Clinic |
| leads_per_pdf | Number of leads per PDF | 10 |

Use a city and country together to reduce location ambiguity.

## How It Works

1. **Manual Trigger:** Starts the workflow.
2. **Edit Fields:** Defines the target city, industry, and PDF batch size.
3. **Generate Industry Queries:** Creates relevant search queries.
4. **Apify Google Map Scraper:** Collects business information.
5. **Clean & Filter Lead:** Normalizes data, filters records, and removes duplicates.
6. **If row does not exist:** Checks whether the business is already stored.
7. **If:** Checks whether a phone number is available.
8. **Insert row:** Saves new leads in the Data Table.
9. **Get Pending Leads:** Retrieves leads waiting for PDF export.
10. **Code in JavaScript:** Keeps only complete batches.
11. **Loop Over Items:** Processes each batch.
12. **Prepare PDF HTML:** Generates the report and assigns lead IDs.
13. **Generate PDF:** Converts HTML into a PDF.
14. **Prepare Export Status Update:** Prepares the exported lead records.
15. **Update row(s):** Marks exported leads as Exported.

## Batch Processing

The default batch size is **10 leads per PDF**.

You can change this using the `leads_per_pdf` field in the Edit Fields node.

Only complete batches are exported.

| Available Pending Leads | Batch Size | PDFs Generated |
|---:|---:|---:|
| 10 | 10 | 1 |
| 20 | 10 | 2 |
| 25 | 10 | 2 |
| 30 | 10 | 3 |

Incomplete batches remain pending for a future run.

## Lead ID Format

Each PDF uses sequential lead IDs:

```text
LG000
LG001
LG002
LG003
...
```

Numbering restarts from `LG000` in each new PDF.

## Important Notes

- This is a reusable template. You must configure your own credentials, Data Table, and Gotenberg endpoint.
- The workflow does not include private credentials or personal API tokens.
- Apify results depend on search coverage and available business data.
- The requested batch size is not a guarantee that Apify will return that many valid leads.
- The workflow currently requires a phone number before inserting a new lead.
- City matching is based on the returned city field; results may need checking where city names overlap across countries.

## License

This project is licensed under the MIT License.
