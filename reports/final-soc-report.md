# SOC Report: Apache Web Log Analysis With Splunk

## Executive Summary

This lab simulates a SOC investigation of Apache web server activity ingested into Splunk from an Ubuntu VirtualBox environment. The analysis focuses on identifying reconnaissance, brute-force style behavior, suspicious URI access, error bursts, and abnormal client tooling.

The final result is a practical SOC workflow: ingest logs, normalize fields, hunt with SPL, triage indicators, document evidence, and recommend defensive actions.

## Environment

| Component | Details |
| --- | --- |
| Host | Windows workstation |
| Virtualization | Oracle VirtualBox |
| Server VM | Ubuntu running Apache HTTP Server |
| SIEM | Splunk |
| Data Source | Apache `access.log` |
| Public Data | Sanitized/synthetic sample logs |

## Investigation Questions

1. Which source IPs generated the highest number of failed requests?
2. Are there signs of web directory brute forcing or vulnerability scanning?
3. Which URLs are most frequently targeted?
4. Are there suspicious user agents such as scanners, scripts, or command-line tools?
5. What response actions should a SOC analyst recommend?

## Findings

### Finding 1: Web Content Discovery

Repeated requests to sensitive or commonly probed paths were observed:

- `/.env`
- `/wp-admin`
- `/phpmyadmin`
- `/server-status`
- `/backup.zip`

**Assessment:** This pattern is consistent with automated reconnaissance and opportunistic web scanning.

**Recommended Action:** Block repeat offenders at the firewall or reverse proxy, harden exposed directories, and alert on sensitive path access.

### Finding 2: HTTP Error Burst

Several sources generated high counts of `404` and `403` responses in short time windows.

**Assessment:** Error bursts often indicate content discovery attempts, broken automation, or probing for exposed resources.

**Recommended Action:** Create a Splunk alert for source IPs exceeding a threshold of failed requests within five minutes.

### Finding 3: Suspicious User Agents

Some requests used tooling-style user agents such as `curl`, `python-requests`, and scanner-like strings.

**Assessment:** Command-line or automation user agents are not always malicious, but they deserve review when paired with suspicious paths or high request volume.

**Recommended Action:** Correlate user agent, URI path, response code, and source IP before escalating.

## Timeline

| Time | Event |
| --- | --- |
| 10:02 | Apache logs ingested into Splunk index |
| 10:08 | Top error-producing source IPs identified |
| 10:15 | Sensitive path probing confirmed |
| 10:23 | Suspicious user agents reviewed |
| 10:35 | Triage recommendations documented |

## SOC Analyst Notes

- Validate whether suspicious IPs are internal, trusted scanners, or external sources.
- Check if targeted resources actually exist on the server.
- Review adjacent logs such as authentication logs, WAF logs, firewall logs, and endpoint telemetry.
- Preserve evidence screenshots with timestamps and query context.

## Recommendations

1. Create a Splunk saved search for sensitive URI probes.
2. Alert on repeated `403/404` responses by `src_ip`.
3. Enable Apache security headers and reduce exposed server metadata.
4. Add reverse proxy or WAF rules for repeat offenders.
5. Maintain a SOC evidence register for repeatable investigations.

## Conclusion

This project demonstrates end-to-end SOC investigation thinking: data ingestion, SPL hunting, evidence handling, detection logic, and clear reporting for technical and non-technical readers.

