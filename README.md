# InfraPilot AI

**Build. Automate. Secure. Deploy.**

InfraPilot AI is a multi-tenant platform for AI-assisted DevOps, CI/CD, infrastructure operations, security remediation, incident response, and FinOps.

> Status: Early development. This repository is the project foundation, not a production-ready platform.

## Product direction

- Coordinate specialist agents through n8n workflows and authenticated MCP tools.
- Use a Python execution service for controlled infrastructure and code operations.
- Integrate with GitHub Actions first, with an extensible path to Azure DevOps, Jenkins, and GitLab CI/CD.
- Support Azure first while keeping cloud integrations portable across Azure, AWS, and Google Cloud.
- Provide a React + TypeScript customer portal and Node.js API.
- Use PostgreSQL (with pgvector where appropriate) for durable application data and Redis for background work.
- Route AI tasks across approved local and cloud models according to tenant policy.

## Initial architecture

| Area | Initial technology |
|---|---|
| Customer portal | React + TypeScript |
| API and tenant services | Node.js |
| Execution API | Python + FastAPI |
| Agent orchestration | n8n |
| Agent tool interface | MCP |
| Database | PostgreSQL |
| Background jobs | Redis |
| Infrastructure as code | Terraform / OpenTofu |
| Source control and CI | GitHub / GitHub Actions |
| Local development | Docker Compose |

## Security principles

- Never commit credentials, API keys, access tokens, customer data, environment files, or Terraform state.
- Use an environment example file for variable names and placeholders only.
- Enforce tenant isolation in API, database, queues, secrets, and execution environments.
- Prefer workload identity federation and short-lived credentials over static cloud keys.
- Apply least privilege and task-scoped permissions.
- Validate plans, scan code, record audit events, and verify outcomes before declaring success.
- Destructive, production-impacting, or otherwise high-risk actions must follow explicit policy and approval gates.

## Planned repository layout

```text
frontend/             Customer portal
backend/              Node.js API and platform services
agents/               Agent definitions and orchestration adapters
execution-engine/     FastAPI execution service and runners
workflows/n8n/        Exported n8n workflows (sanitized)
infrastructure/       Terraform, Docker, Kubernetes and Helm
database/             Schemas and migrations
security/             Policy-as-code and security controls
monitoring/           Telemetry and dashboards
tests/                Automated tests
docs/                 Architecture and implementation guides
```

## Development approach

Build in small, testable milestones. The first milestone establishes repository conventions and the local development environment. Subsequent milestones add the API, execution service, database, agent workflows, and customer portal.

## License

MIT License. Review licensing and third-party dependency obligations before commercial distribution.
