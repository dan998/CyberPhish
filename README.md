# CyberPhish

A legacy Bash utility that takes a supplied URL and produces a shortened/masked URL-style string using an external URL-shortening service and a user-supplied display domain.

## Security warning

The source explicitly describes phishing URL masking and social-engineering wording. This technique can disguise destinations and deceive people. Do not use it to impersonate trusted websites, distribute deceptive links, collect credentials, or target people without informed authorization. Such activity can cause real harm and may be unlawful.

## Repository contents

- CyberPhish.sh — main Bash script.
- LICENSE — project license.

## Review before use

The script sends the supplied URL to an external URL-shortening service. Do not submit private URLs, access tokens, or other sensitive query strings. The external service may log submitted URLs.

## Status

This README is provided to identify the script's behavior and risks, not to provide instructions for phishing or evading link protections. Treat the project as a legacy security-awareness sample unless it is rewritten for a safe, consent-based training environment.
