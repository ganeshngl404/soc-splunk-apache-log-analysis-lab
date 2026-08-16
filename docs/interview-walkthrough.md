# Interview Walkthrough

Use this when explaining the project in an interview.

## 60-Second Version

I built a web log analysis lab around Apache access logs and Splunk-style SIEM investigation. The goal was to identify web scanning behavior, suspicious URI probes, error bursts, and scanner-like user agents. I documented reusable SPL searches, detection ideas, a triage playbook, and a final SOC report.

## Deep-Dive Explanation

1. **Data Source:** Apache `access.log` from an Ubuntu web server.
2. **Ingestion Goal:** Make web events searchable by time, source IP, status code, URI, user agent, and bytes.
3. **Hunting Questions:** Which sources generated errors? Which paths were probed? Did suspicious traffic hit sensitive resources?
4. **Detection Logic:** Alert on repeated error bursts, sensitive path probes, and scanner-like user agents.
5. **SOC Output:** Write the finding, confidence level, impact, recommended action, and evidence references.

## Good Interview Questions

- How would you tune the `404` error-burst alert?
- What response code would make a sensitive path probe more serious?
- How would you confirm whether the scanner is approved?
- What other logs would you correlate with Apache access logs?

