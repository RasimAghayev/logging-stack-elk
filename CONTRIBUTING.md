# Contributing to logging-stack-elk

Thank you for your interest in contributing to logging-stack-elk! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/logging-stack-elk.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/logging-stack-elk.git
cd logging-stack-elk

# Install tools
# Elasticsearch, Logstash, Kibana, Filebeat, Fluent Bit
# Helm, kubectl, kustomize
```

## Code Standards

### Configuration Style Guide

- Use YAML for configs, JSON for templates
- Follow Elastic best practices
- Use consistent field naming (ECS)
- Document all pipelines and processors
- Version dashboards with saved objects

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New pipeline, dashboard, or component
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add NGINX access log dashboard`

### Testing

- Test Logstash: `logstash --config.test_and_exit`
- Test Filebeat: `filebeat test config`
- Validate Elasticsearch templates
- Test dashboards in Kibana
- Deploy to test Kubernetes cluster

### Documentation

- Document all Logstash pipelines
- Document Filebeat modules
- Update README.md for new components
- Include dashboard screenshots
- Document index templates and ILM policies

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Validate all configs
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Elastic Stack versions
- Include relevant config snippets
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.