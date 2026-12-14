# FVSU Institutional Research Dashboard

A single-page institutional research (IR) dashboard for Fort Valley State University, built from public federal and survey data. It brings together the reporting an IR office maintains across separate systems (fact book figures, peer benchmarks, the external reporting calendar, accreditation evidence, assessment and surveys) in one place leadership can read at a glance.

Built by **Tyson Joseph**, [R & S Technologies](https://randstechnology.tech).

## What it shows

| Section | What it covers |
| --- | --- |
| Fact book | Enrollment (Fall 2018–2024), admissions funnel, first-year retention, graduation rates and degrees awarded |
| Benchmarking | Research spending (NSF HERD), finance per student, tuition, faculty salaries, library, outcomes, alumni giving and rankings |
| Where to focus next | The three measures with the most room to grow, shown after the institution's strengths |
| Data requests | One front door for data requests, with a tracked queue |
| Accreditation | Evidence readiness by standard |
| Assessment | Student learning outcomes and closing the loop |
| Reporting calendar | IPEDS, Common Data Set, U.S. News and internal cycles across one year |
| Surveys | A satisfaction report that flags where scores slipped |
| Strategic plan | Goals and KPIs, strongest first |

## How it's built

- **One HTML file, no frameworks or libraries.** Charts are drawn as inline SVG with plain JavaScript, so the page loads fast and runs anywhere.
- **Numbers live in `data.json`, separate from the page.** Updating a figure means editing data, not code. Each section reads its rows from the file and draws itself.
- **Public data only.** No student records or personally identifiable information.

## Data sources

- IPEDS and College Scorecard (U.S. Department of Education, via the Urban Institute Education Data Portal)
- NSF Higher Education Research and Development (HERD) Survey
- U.S. News & World Report and Peterson's

Data requests, accreditation, assessment and survey sections use sample entries to show how those workflows look.

## Run it locally

The page loads `data.json` with `fetch`, so it needs to be served rather than opened as a file:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## About this copy

This is a portfolio copy for demonstration. The production version runs as a private, sign-in protected portal with live data requests, role-based access and an admin console.

Want something like this for your institution? Start with the 5-minute [Data Readiness Review](https://randstechnology.tech/assessment.html) check.
