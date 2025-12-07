# Logs Training Lab

This project contains simple, hands-on exercises for analyzing real Linux log files and building technical skills required for SOC investigations.

## What this project is about
- Loading raw log files (e.g. `auth.log`)
- Extracting useful information with Python
- Identifying suspicious activity such as:
  - failed SSH logins
  - brute-force patterns
  - unknown users
  - repeated attempts from the same IP

## Files
- `auth.log` — sample Linux authentication log  
- `logs_training.ipynb` — Jupyter notebook with:
  - loading and parsing logs
  - counting failed logins
  - identifying top attacking IPs
  - simple Python automation for pattern detection

## Goal
Understand real log formats and practice the fundamentals of detection and investigation that SOC analysts use daily.
