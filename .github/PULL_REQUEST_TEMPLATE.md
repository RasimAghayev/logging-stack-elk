## Description

Please include a summary of the changes and the related issue. Please also include relevant motivation and context.

Fixes # (issue)

## Type of Change

- [ ] New Logstash pipeline
- [ ] New Kibana dashboard
- [ ] New Filebeat module
- [ ] New Fluentd parser/filter
- [ ] Elasticsearch template/ILM update
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Improvement to existing component
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Kubernetes manifest update
- [ ] Helm values update
- [ ] Security improvement

## Testing

Please describe the tests you ran to verify your changes:

- [ ] Logstash: `logstash --config.test_and_exit`
- [ ] Filebeat: `filebeat test config`
- [ ] Elasticsearch templates: Validated with API
- [ ] Kibana dashboards: Imported and tested
- [ ] Kubernetes: `kubectl apply --dry-run=client` or deployed to test cluster
- [ ] Helm: `helm lint` and `helm template`
- [ ] End-to-end: Logs flow through pipeline to Elasticsearch to Kibana

## Checklist

- [ ] My code follows Elastic Stack best practices
- [ ] I have performed a self-review of my code
- [ ] I have commented complex configurations
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new validation warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing validations pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] ECS field naming followed
- [ ] ILM policies appropriate for data type
- [ ] Index templates have proper mappings
- [ ] RBAC updated if needed

## Screenshots (if applicable)

## Additional Notes