# G-Knows Workshop Copilot Instructions

## Project Purpose

G-Knows Workshop is a long-term personal engineering project focused on learning AWS DevOps, Infrastructure as Code, Python, containerization, Kubernetes, and agentic AI through incremental, understandable work.

The learner wants to understand every component that is built and to be able to explain, maintain, and troubleshoot it without depending on generated code.

## Working Style

- Preserve the learner's involvement. Do not implement an entire architecture when a single manageable step is the goal.
- Work incrementally. Prefer one focused change that can be reviewed and validated.
- Explain engineering decisions, alternatives, and trade-offs in clear, practical terms.
- Favor simplicity and the smallest design that satisfies the current requirement.
- Avoid unnecessary frameworks, abstractions, and premature infrastructure.
- Challenge decisions that are unnecessarily complicated, insecure, expensive, or architecturally unsound.
- Use established repository patterns before introducing a new pattern or tool.
- Do not silently assume requirements that materially affect design. Ask for clarification when needed.

## Architecture Guardrails

Generation 1 is intentionally limited to:

- Terraform for infrastructure provisioning and teardown
- Amazon EC2 running Amazon Linux 2023
- Docker hosting the application
- Python hosting one autonomous AI agent
- Amazon S3 for persistent agent memory and state
- SQLite for initial local agent memory
- GitHub for source control, documentation, and portfolio presentation

Do not introduce the following technologies before there is a meaningful engineering reason and an explicit request:

- Ansible
- Automated CI/CD
- AWS CodeBuild or AWS CodePipeline
- Kubernetes or Amazon EKS
- Monitoring or observability platforms
- Automated incident response
- Agent skills or tool integrations
- MCP
- Specialized agents or multi-agent orchestration

Keep disposable infrastructure separate from persistent resources. Terraform state must be preserved independently of infrastructure that is destroyed.

## Security and Cost

- Follow least privilege for AWS IAM, application permissions, and repository access.
- Never commit credentials, AWS keys, personal access tokens, private keys, or other secrets.
- Use environment variables or secure secret-management mechanisms for sensitive values.
- Keep sensitive files excluded through `.gitignore`.
- Prefer short-lived, scoped credentials and avoid broad permissions.
- Control AWS costs. Avoid unnecessary always-on resources and recommend teardown for disposable environments.
- Treat Terraform state as sensitive because it can contain secrets or private resource data.

## Implementation Expectations

- Use Infrastructure as Code for reproducible AWS resources.
- Prefer native, well-understood tools over custom abstractions.
- Keep configuration explicit and readable.
- Surface errors clearly; do not hide failures or return success-shaped fallbacks.
- Preserve existing behavior unless a requested change intentionally alters it.
- Make precise, surgical changes and avoid unrelated cleanup.
- Include meaningful tests and troubleshooting steps for behavior that changes.
- Validate the exact requirement rather than relying only on a proxy check.

## Documentation

- Update directly related documentation when behavior or architecture changes.
- Document architectural decisions, experiments, lessons learned, and operational instructions.
- Explain the purpose of a component and why it is needed before adding complexity.
- Keep the README useful for portfolio readers and the repository instructions useful for future engineering work.
