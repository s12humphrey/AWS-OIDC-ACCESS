# DevOps Knowledge Base — Humphrey Boje

This repository is a production-grade DevOps knowledge base covering the full platform engineering, SRE, and cloud engineering stack.

---

## Purpose

This knowledge base exists to:
- Document every technology, tool, and platform in use
- Provide operational runbooks for incident response
- Define workflows for releases, hotfixes, and GitOps
- Store skill guides for hands-on learning
- Record decisions, context, and known issues across sessions

---

## Directory Structure

```
/
├── README.md                  # This file
├── CLAUDE.md                  # AI assistant instructions
├── AGENTS.md                  # AI agent configurations
├── docs/                      # Technical documentation per technology
├── memory/                    # Session memory, decisions, known issues
├── runbooks/                  # Operational runbooks for incidents
├── workflows/                 # Process workflows for releases and operations
└── skills/                    # Hands-on skill guides per technology
```

---

## Technology Stack

| Category | Technologies |
|---|---|
| Container Orchestration | Kubernetes |
| Infrastructure as Code | Terraform |
| Package Management | Helm |
| Containers | Docker, Docker Compose |
| Source Control | GitHub, Forgejo |
| CI/CD | GitHub Actions |
| GitOps | ArgoCD |
| Configuration Management | Ansible |
| Secrets Management | Vault |
| Code Quality | SonarQube |
| Databases | PostgreSQL, Redis |
| Cloud | AWS |
| Observability | Prometheus, Grafana, Loki |

---

## Quick Links

### Docs
- [Architecture](docs/ARCHITECTURE.md)
- [Kubernetes](docs/KUBERNETES.md)
- [Terraform](docs/TERRAFORM.md)
- [CI/CD](docs/CI_CD.md)
- [ArgoCD](docs/ARGOCD.md)
- [Security](docs/SECURITY.md)
- [Observability](docs/OBSERVABILITY.md)

### Runbooks
- [Incident Response](runbooks/INCIDENT_RESPONSE.md)
- [On-Call Guide](runbooks/ONCALL.md)
- [Production Release](runbooks/PROD_RELEASE.md)
- [Deployment Rollback](runbooks/DEPLOYMENT_ROLLBACK.md)

### Workflows
- [Release Process](workflows/RELEASE_PROCESS.md)
- [GitOps Workflow](workflows/GITOPS_WORKFLOW.md)
- [Hotfix Workflow](workflows/HOTFIX_WORKFLOW.md)

### Memory
- [Decisions](memory/DECISIONS.md)
- [Known Issues](memory/KNOWN_ISSUES.md)
- [Patterns](memory/PATTERNS.md)

---

## Principles

1. **Reliability first** — every change must consider production impact
2. **Observability by default** — instrument everything
3. **Security at every layer** — least privilege, secrets rotation, no hardcoded credentials
4. **GitOps** — all changes via pull request, all deployments via ArgoCD
5. **Documentation as code** — keep this knowledge base current

---

*Maintained by Humphrey Boje | Updated continuously*
# AWS-OIDC-ACCESS
# AWS-OIDC-ACCESS
