# SQLi Skills Test — 100 Questions

A self-contained, browser-based SQL Injection assessment. No server, no install — open the HTML file and start testing your knowledge.

## What's inside

100 questions across 6 categories, split into multiple-choice and open-ended payload writing:

- **General SQLi** (Q1–25) — injection types, comment syntax, blind vs. in-band, OOB, WAF bypass basics
- **SELECT / Read Injection** (Q26–45) — UNION-based extraction, column counting, GROUP_CONCAT, time-based blind
- **INSERT Injection** (Q46–60) — second-order SQLi, error-based via EXTRACTVALUE/UPDATEXML, subquery in VALUES
- **UPDATE Injection** (Q61–75) — WHERE clause manipulation, privilege escalation, token poisoning
- **DELETE Injection** (Q76–90) — mass deletion, blind DELETE extraction, stacked query destruction
- **Advanced / Hard** (Q91–100) — WAF bypass, polyglot payloads, IN-clause injection, ORDER BY boolean blind

Difficulty is tagged per question: Easy / Medium / Hard.

## How it works

MCQ answers are checked instantly on grade. Open-ended payload questions use pattern matching — if your answer hits 60% of the expected keywords, it passes. The expected payload is shown either way so you can compare your approach.

Score summary shows total correct, incorrect, unanswered, and percentage.

## Usage

```
git clone https://github.com/NetsecBandit/sqli-skills-test
cd sqli-skills-test
open sqli-skills-test.html   # or just double-click it
```

No dependencies. Works in any modern browser.

## Who it's for

Pentesters who want to check their SQLi fundamentals before an engagement, students working through web application security, or anyone doing CTF prep who needs reps on injection syntax across MySQL, MSSQL, PostgreSQL, and Oracle.

## Disclaimer

For educational and authorized testing only. Don't use this knowledge against systems you don't have permission to test.

---

Made by [NetsecBandit](https://github.com/NetsecBandit)
