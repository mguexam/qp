# MGUMST Question Paper Portal

**Mahatma Gandhi University of Medical Sciences & Technology, Jaipur**  
Controller of Examinations — Question Paper Setting System

---

## Live URLs

| Portal | URL |
|---|---|
| Examiner Portal | https://mguexam.github.io/qp/ |
| CoE Dashboard | https://mguexam.github.io/qp/coe.html |

---

## About

This repository hosts the redirect pages for the MGUMST Question Paper Setting Portal. The pages redirect to the secure Google Apps Script web application where all data processing and storage takes place.

### What this repository contains

| File | Purpose |
|---|---|
| `index.html` | Examiner login redirect page |
| `coe.html` | CoE Dashboard redirect page |
| `README.md` | This file |

### What this repository does NOT contain

- No question paper data
- No examiner credentials or passwords
- No CoE login credentials
- No university data of any kind

All data is stored securely in Google Sheets and processed by Google Apps Script under the university's Google account.

---

## System Overview

```
Examiner visits exam portal
        ↓
Redirected to Google Apps Script Web App
        ↓
Login with Examiner No. + Password
(Validated against MailMeteor campaign sheet)
        ↓
Guidelines & Declaration Form
        ↓
Question Paper Template
(Auto-filled from campaign sheet)
        ↓
Edit → Protect → Freeze → Submit to CoE
        ↓
Success + Remuneration Claim
```

---

## Technical Stack

| Component | Technology |
|---|---|
| Frontend hosting | GitHub Pages |
| Backend | Google Apps Script |
| Database | Google Sheets |
| Email | Gmail via MailApp |
| SMS | MSG91 / Truvalueinfosoft |
| Campaign management | MailMeteor |

---

## Contact

Controller of Examinations  
Mahatma Gandhi University of Medical Sciences & Technology  
Sitapura, Jaipur, Rajasthan  
**exam@mgumst.org**  
**mgumst.ac.in**
