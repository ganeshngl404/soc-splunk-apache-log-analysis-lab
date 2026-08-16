# Apache Web Alert Triage Playbook

## Triage Steps

1. Confirm alert context: source IP, time window, URI path, status code, and user agent.
2. Determine whether the source is internal, partner, search engine, scanner, or unknown external host.
3. Review whether suspicious requests returned `200`, `301`, `302`, `401`, `403`, or `404`.
4. Pivot on the source IP across earlier and later events.
5. Check whether the same source attempted login, upload, shell, config, or backup paths.
6. Correlate with firewall, WAF, endpoint, authentication, and DNS logs.
7. Preserve screenshots of SPL query, event table, timeline, and dashboard panels.
8. Recommend closure, tuning, blocking, or escalation.

## Escalation Criteria

- Successful `200` response for a sensitive file.
- Login activity after path enumeration.
- Multiple targeted hosts from the same source.
- Known malicious IP reputation.
- Evidence of command execution, web shell upload, or credential access.

## Closure Note Template

```text
Alert reviewed for [source IP] during [time range]. Activity showed [summary].
No successful access to sensitive resources was observed / successful access was observed.
Recommended action: [monitor/block/escalate/tune].
Evidence saved: [screenshots, SPL query, event IDs].
```

