# logging-stack-elk

A complete ELK (Elasticsearch, Logstash, Kibana) logging stack with Filebeat, Fluentd, and Kubernetes integration.

## Features

- Elasticsearch for log storage and search
- Logstash for log parsing and enrichment
- Kibana for visualization and dashboards
- Filebeat for log shipping
- Fluentd/Fluent Bit for Kubernetes logging
- Index lifecycle management (ILM)
- Security (TLS, authentication, RBAC)
- Pre-configured dashboards and pipelines
- Multi-cluster log aggregation
- Hot-warm-cold architecture ready

## Structure

```
.
├── elasticsearch/           # Elasticsearch configuration
│   ├── elasticsearch.yml    # Main config
│   ├── jvm.options          # JVM settings
│   ├── templates/           # Index templates
│   │   ├── logs-template.json
│   │   ├── metrics-template.json
│   │   └── apm-template.json
│   ├── ilm/                 # Index Lifecycle Policies
│   │   ├── logs-policy.json
│   │   └── metrics-policy.json
│   └── security/            # Security config
├── logstash/                # Logstash configuration
│   ├── pipelines/           # Pipeline configs
│   │   ├── beats-input.conf
│   │   ├── syslog-input.conf
│   │   ├── kubernetes-filter.conf
│   │   ├── json-filter.conf
│   │   ├── enrichment-filter.conf
│   │   └── elasticsearch-output.conf
│   ├── patterns/            # Grok patterns
│   └── config/              # Logstash settings
├── kibana/                  # Kibana configuration
│   ├── kibana.yml           # Main config
│   ├── dashboards/          # Saved objects (NDJSON)
│   │   ├── overview.ndjson
│   │   ├── kubernetes.ndjson
│   │   ├── nginx.ndjson
│   │   └── application.ndjson
│   ├── saved-searches/      # Saved searches
│   └── index-patterns/      # Index patterns
├── filebeat/                # Filebeat configuration
│   ├── filebeat.yml         # Main config
│   ├── modules.d/           # Module configs
│   │   ├── system.yml
│   │   ├── nginx.yml
│   │   ├── apache.yml
│   │   ├── mysql.yml
│   │   └── postgresql.yml
│   └── processors/          # Custom processors
├── fluentd/                 # Fluentd/Fluent Bit config
│   ├── fluent.conf          # Fluentd main config
│   ├── parsers/             # Custom parsers
│   ├── filters/             # Custom filters
│   └── fluent-bit/          # Fluent Bit configs
├── kubernetes/              # Kubernetes manifests
│   ├── elasticsearch/       # ECK or StatefulSet
│   ├── logstash/            # Logstash deployment
│   ├── kibana/              # Kibana deployment
│   ├── filebeat/            # Filebeat DaemonSet
│   ├── fluentd/             # Fluentd DaemonSet
│   └── rbac/                # RBAC manifests
├── helm/                    # Helm charts
│   ├── elasticsearch/
│   ├── logstash/
│   ├── kibana/
│   └── filebeat/
├── docker-compose/          # Docker Compose for local dev
└── docs/                    # Documentation
```

## Quick Start

### Kubernetes (ECK - Elastic Cloud on Kubernetes)

```bash
# Install ECK operator
kubectl apply -f https://download.elastic.co/downloads/eck/2.11.0/crds.yaml
kubectl apply -f https://download.elastic.co/downloads/eck/2.11.0/operator.yaml

# Deploy Elasticsearch cluster
kubectl apply -k kubernetes/elasticsearch/

# Deploy Kibana
kubectl apply -k kubernetes/kibana/

# Deploy Filebeat
kubectl apply -k kubernetes/filebeat/
```

### Kubernetes (Helm)

```bash
# Add Elastic repo
helm repo add elastic https://helm.elastic.co
helm repo update

# Install Elasticsearch
helm install elasticsearch elastic/elasticsearch -f helm/elasticsearch/values.yaml -n logging --create-namespace

# Install Kibana
helm install kibana elastic/kibana -f helm/kibana/values.yaml -n logging

# Install Filebeat
helm install filebeat elastic/filebeat -f helm/filebeat/values.yaml -n logging
```

### Docker Compose (Local Development)

```bash
cd docker-compose
docker-compose up -d

# Access:
# Kibana: http://localhost:5601 (elastic/changeme)
# Elasticsearch: http://localhost:9200
# Logstash: http://localhost:9600 (monitoring)
```

## Components

| Component | Version | Port | Description |
|-----------|---------|------|-------------|
| Elasticsearch | 8.11+ | 9200/9300 | Search & analytics |
| Logstash | 8.11+ | 5044/9600 | Log processing |
| Kibana | 8.11+ | 5601 | Visualization |
| Filebeat | 8.11+ | - | Log shipper |
| Fluent Bit | 2.2+ | 2020 | K8s log forwarder |

## Default Pipelines

- **Beats Input** → Kubernetes Filter → Enrichment → Elasticsearch
- **Syslog Input** → Parsing → GeoIP → Elasticsearch
- **JSON Input** → Validation → Elasticsearch

## Default Dashboards

- Logs Overview
- Kubernetes Logs
- Nginx Access/Error Logs
- Application Logs
- System Metrics

## Development

### Prerequisites

- Kubernetes 1.28+
- Helm 3.12+
- kubectl
- Docker/Podman
- Elasticsearch CLI (esctl)

### Validation

```bash
# Test Logstash config
logstash --config.test_and_exit -f logstash/pipelines/

# Validate Filebeat config
filebeat test config -c filebeat/filebeat.yml

# Test Elasticsearch template
curl -X PUT "localhost:9200/_index_template/test" -H 'Content-Type: application/json' -d @elasticsearch/templates/logs-template.json

# Validate K8s manifests
kustomize build kubernetes/ | kubectl apply --dry-run=client -f -
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.