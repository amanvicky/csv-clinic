# Security Policy

A terminal tool to diagnose and clean messy CSVs.

## Reporting a vulnerability

Report vulnerabilities privately using GitHub's private vulnerability reporting for this repository (Security tab -> Report a vulnerability). Do not open a public issue for a suspected vulnerability, and never attach credentials, tokens or personal data to a report - redact first.

Especially in scope:

- Cleaning steps that silently delete or mangle rows
- Writing outside the requested output file, or overwriting the input without being asked
- Formula injection: cleaned output that becomes executable formulas when opened in a spreadsheet

## Supported versions

The latest code on the default branch is supported. Fixes land there first.
This is a personal project; support is best-effort.
