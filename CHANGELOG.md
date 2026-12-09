# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial project structure
- ELK logging stack
- Logstash pipelines, Filebeat configs, Kibana dashboards
- CI/CD pipeline with GitHub Actions

### Changed
- N/A

### Deprecated
- N/A

### Removed
- N/A

### Fixed
- N/A

### Security
- N/A

## [1.0.0] - 2024-01-15

### Added
- Initial release
- Elasticsearch configuration with templates and ILM
- Logstash pipelines (Beats, Syslog, JSON, Kubernetes)
- Kibana dashboards (Overview, Kubernetes, Nginx, Application)
- Filebeat modules (System, Nginx, Apache, MySQL, PostgreSQL)
- Fluentd/Fluent Bit for Kubernetes
- Kubernetes manifests (ECK and Helm)
- Docker Compose for local development
- Security configurations (TLS, Auth, RBAC)

---

## Version History

- 1.0.0 - Initial release