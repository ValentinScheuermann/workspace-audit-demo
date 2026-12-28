# Workspace Audit & Lifecycle

Institutional identity and access, Classroom reconciliation, Drive workflows and a controlled CSV-based academic year transition.

[![Project preview](preview.jpg)](https://valentinscheuermann.com/demos/patris/index.html)

**[Open the interactive web demo →](https://valentinscheuermann.com/demos/patris/index.html)** · [Full portfolio](https://valentinscheuermann.com/)

## Architecture & technologies

Google Apps Script, Google Workspace APIs, HTML/CSS/JavaScript. This repository publishes a standalone interactive portfolio version, not the private production deployment. All example records and numbers are synthetic.

## Try locally

```bash
python -m http.server 8000
```

Open `http://localhost:8000/`. No credentials, API calls or database are required. Open the dashboard, inspect users and Classroom, then explore the cycle simulation and synthetic CSV export.

## Data and safety

This showcase is deliberately isolated from production: no real accounts, secrets, customer/student records or financial access. The production integrations remain private.
