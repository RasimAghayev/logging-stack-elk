# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in the logging stack, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected component(s)
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated configurations
5. We publicly disclose after users have time to upgrade

## Security Best Practices for Logging

- Enable TLS for all Elasticsearch/Logstash/Kibana communications
- Use authentication (native realm, LDAP, SAML, OIDC)
- Configure RBAC for Kibana/Elasticsearch
- Encrypt data at rest
- Use Filebeat/Logstash TLS for log shipping
- Rotate certificates regularly
- Audit access logs
- Secure Logstash pipeline configurations
- Limit Kibana dashboard permissions
- Use ILM to manage data retention

## Scope

This security policy applies to all configurations, pipelines, dashboards, and manifests in this repository.