# Jobs Automation

n8n workflow exports for discovering, scoring, tracking, and preparing job applications.

## Workflows

- `Workflow Automation (3).json` - Scheduled job discovery workflow that combines job sources, Tavily search, AI scoring, deduplication, and Google Sheets tracking.
- `Quick Add Job to Sheet.json` - Manual form workflow for pasting a job page, extracting structured job metadata, checking duplicates, and appending new jobs to Google Sheets.
- `Tailored CV JSON from n8n (2).json` - Tailoring workflow that reads a selected job, combines it with a master CV template, generates tailored CV JSON, and writes application insights back to Google Sheets.

## Stack

- n8n
- OpenAI nodes
- Google Sheets nodes
- Tavily search nodes
- JavaScript code nodes

## Import

1. Open n8n.
2. Import the workflow JSON file.
3. Reconnect credentials for Google Sheets, OpenAI, and Tavily.
4. Replace placeholder Google Sheet IDs and sheet names with your own tracking sheet.
5. Review prompts and scoring rules before activating scheduled workflows.

## Privacy Notes

The exported workflows in this repository are sanitized for public GitHub use. Credential references, webhook IDs, Google Sheet URLs, and personal CV details were removed or replaced with placeholders.
