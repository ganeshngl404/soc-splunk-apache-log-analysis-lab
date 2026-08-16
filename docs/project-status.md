# Project Status

## Current Stage

This is a public, recruiter-safe version of a Splunk + Apache log analysis lab. The repository documents the investigation workflow, SPL searches, detection ideas, report structure, and a sanitized sample dataset.

## What Is Real

- The lab scenario is based on an Ubuntu Apache server and Splunk-style SIEM workflow.
- The investigation steps, triage questions, SPL searches, and report structure reflect how a SOC analyst would work the case.
- Public sample logs are intentionally sanitized/synthetic so private system details are not exposed.

## What Is Not Published

- Raw private VM logs.
- Local hostnames, usernames, IP mappings, screenshots with sensitive fields, or Splunk instance details.
- Credentials, tokens, `.env` files, or VM exports.

## Evidence To Add Next

- Sanitized screenshot of Apache events in Splunk.
- Sanitized screenshot of sensitive URI path search.
- Sanitized dashboard view with source IPs blurred if needed.
- Short screen-recording walkthrough of the investigation.

## Why This Matters

This project is designed to show analyst thinking: ingest logs, search, identify suspicious behavior, document findings, and recommend defensible next steps.

