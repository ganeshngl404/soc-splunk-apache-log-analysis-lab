# Splunk SPL Query Pack

## Confirm Apache Ingestion

```spl
index=web sourcetype=apache:access
| head 20
```

## Top Source IPs

```spl
index=web sourcetype=apache:access
| stats count by clientip
| sort - count
```

## HTTP Error Burst

```spl
index=web sourcetype=apache:access status>=400
| bin _time span=5m
| stats count values(uri_path) as uri_samples by _time clientip status
| where count >= 10
| sort - count
```

## Sensitive Path Probing

```spl
index=web sourcetype=apache:access
| eval uri_lower=lower(uri_path)
| search uri_lower IN ("*/.env*","*/wp-admin*","*/phpmyadmin*","*/server-status*","*/backup*","*/config*")
| stats count values(status) as statuses values(http_user_agent) as user_agents by clientip uri_path
| sort - count
```

## Scanner-Like User Agents

```spl
index=web sourcetype=apache:access
| eval ua=lower(http_user_agent)
| where match(ua, "curl|python|scanner|nikto|sqlmap|wget|masscan|nmap")
| stats count values(uri_path) as paths values(status) as statuses by clientip http_user_agent
| sort - count
```

## Potential Brute Force Against Login Pages

```spl
index=web sourcetype=apache:access
| eval uri_lower=lower(uri_path)
| where match(uri_lower, "login|admin|signin|wp-login")
| bin _time span=10m
| stats count values(status) as statuses by _time clientip uri_path
| where count >= 5
```

## Dashboard Panels

- Requests over time by status
- Top `clientip`
- Top suspicious `uri_path`
- User agents by request count
- Error responses by five-minute window

