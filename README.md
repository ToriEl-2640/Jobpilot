# JobPilot

A single-file, browser-only job-search assistant. It helps you refine CVs to Ireland/UK/Canada norms, find remote and visa-sponsorship-friendly jobs, and prepare applications that you review and approve before submitting.

## Features

- **CVs:** upload a CV (PDF or DOCX, read in the browser) and refine it to an international standard.
- **Job discovery:** pulls listings from public job APIs (Remotive, RemoteOK, Himalayas) and from company career pages on Greenhouse, Lever or Ashby that you add in Settings.
- **Scoring and eligibility:** scores jobs against your profile and keywords and checks eligibility for your country.
- **Application queue:** prepares a tailored cover letter per job. Nothing is submitted for you; you approve each one and mark it as submitted yourself.
- **AI advisor (optional):** Ask questions using your own free Google Gemini API key.
- **Backup:** export your data from Settings.

## Privacy

There is no server or account. Everything is stored in your browser's `localStorage`. Network requests go only to the public job APIs above, the pdf.js library on cdnjs, a reverse-geocoding service if you use "Use my location", and Google if you add a Gemini key and use the advisor. The key is stored only in your browser.

## Run locally

No build or install step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000   # then visit http://localhost:8000
```

Some job sources may only work when served over http(s) rather than `file://`.

## Stack

Plain HTML, CSS and JavaScript in one file (`index.html`). pdf.js is loaded from cdnjs.

## Deploy

Pushes to `main` publish `index.html` to GitHub Pages through `.github/workflows/pages.yml`. Set Settings > Pages > Source to **GitHub Actions**.
