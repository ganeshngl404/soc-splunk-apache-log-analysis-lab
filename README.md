# SOC Splunk Apache Log Analysis Lab

Hiring-ready SOC Level 1/2 lab showing how Apache access logs from an Ubuntu web server can be collected, searched in Splunk, investigated, and converted into analyst-quality findings.

> Public safety note: the repository uses sanitized/synthetic log samples and screenshots-ready outputs. Replace them with your private lab screenshots only after removing IPs, tokens, usernames, and hostnames.

## What This Demonstrates

- Built an Ubuntu Apache web server in VirtualBox and forwarded web access logs into Splunk.
- Normalized Apache events into searchable security fields such as `src_ip`, `status`, `uri_path`, `user_agent`, and `bytes`.
- Investigated brute force, scanning, suspicious paths, HTTP error bursts, and unusual user agents.
- Converted raw log observations into SOC-style triage notes, SPL searches, detections, and response actions.

## Architecture

```mermaid
flowchart LR
    A["Ubuntu Apache VM"] --> B["/var/log/apache2/access.log"]
    B --> C["Splunk Universal Forwarder or file monitor"]
    C --> D["Splunk Index: web"]
    D --> E["SPL Hunts"]
    E --> F["SOC Findings Report"]
```

## Repository Map

| Path | Purpose |
| --- | --- |
| `reports/final-soc-report.md` | Executive summary, timeline, findings, and recommendations |
| `splunk/spl-queries.md` | Reusable SPL searches for Apache web hunting |
| `detections/apache-threat-detections.yml` | Detection ideas mapped to MITRE-style behavior |
| `sample-data/apache_access_sanitized.log` | Safe sample data for reproducing the analysis |
| `playbooks/apache-web-alert-triage.md` | Step-by-step analyst triage checklist |
| `evidence/evidence-register.md` | Evidence checklist for screenshots and lab proof |
| `docs/project-status.md` | Honest status of what is public, private, and sanitized |
| `docs/interview-walkthrough.md` | Interview-ready explanation of the investigation |
| `ROADMAP.md` | Next improvements for evidence and demo depth |

## Key Analyst Outcomes

- Identified repeated `404` and `403` bursts consistent with web content discovery.
- Flagged suspicious attempts against `/wp-admin`, `/phpmyadmin`, `/.env`, and shell-like paths.
- Built triage workflow for source IP reputation, request pattern review, containment, and documentation.
- Produced a recruiter-friendly report showing investigation process instead of only tool screenshots.

## Reproduce the Lab

1. Create Ubuntu VM in VirtualBox.
2. Install Apache: `sudo apt update && sudo apt install apache2 -y`.
3. Generate or collect web traffic.
4. Install Splunk or Splunk Universal Forwarder.
5. Monitor `/var/log/apache2/access.log`.
6. Run the searches in `splunk/spl-queries.md`.
7. Write findings using `reports/final-soc-report.md`.

## Skills Highlighted

`Splunk` · `Apache` · `Ubuntu` · `VirtualBox` · `SIEM triage` · `Log analysis` · `Incident reporting` · `Detection engineering`

## Authenticity Note

This repository is intentionally public-safe. It demonstrates the investigation workflow using sanitized sample data and clearly separates published evidence from private lab artifacts.

