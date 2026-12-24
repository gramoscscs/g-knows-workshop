# G-Knows Workshop

G-Knows Workshop is a long-term personal engineering project documenting my journey toward practical expertise in AWS DevOps, Infrastructure as Code, Python, containerization, Kubernetes, and agentic AI.

The project emphasizes understanding every component that is built. AI-assisted development will be used extensively, but generated code must remain explainable, maintainable, and troubleshootable.

## Project Philosophy

- Build incrementally and introduce complexity only when it has a meaningful engineering purpose.
- Understand every component before adding the next one.
- Prefer simple, reproducible solutions over unnecessary frameworks and abstractions.
- Use Infrastructure as Code for repeatable environment provisioning and teardown.
- Apply least-privilege security practices and never commit credentials or secrets.
- Control AWS costs and avoid unnecessary always-on resources.
- Validate implementations through meaningful testing and troubleshooting.
- Document architectural decisions, experiments, lessons learned, and operational procedures.

## Long-Term Objectives

- Develop practical expertise across the domains of the AWS Certified DevOps Engineer – Professional certification.
- Learn to design, build, deploy, secure, troubleshoot, and operate autonomous AI agents.
- Explore multi-agent systems, agent-to-agent communication, and AI orchestration.
- Develop proficiency with Terraform, Docker, Linux, Python, Ansible, Kubernetes, AWS CodeBuild, CodePipeline, and related technologies.
- Build a public GitHub portfolio that demonstrates genuine engineering knowledge and technical progression.

## Initial Architecture

Generation 1 will establish a minimal, reproducible foundation:

- Terraform for infrastructure provisioning and teardown
- Amazon EC2 running Amazon Linux 2023
- Docker hosting the application
- Python hosting one autonomous AI agent
- Amazon S3 for persistent agent memory and state
- SQLite for initial local agent memory
- GitHub for source control, documentation, and portfolio presentation

The application will eventually interact with an LLM and acquire tools, memory, and autonomous capabilities.

## Infrastructure and State Strategy

Disposable infrastructure will be provisioned and destroyed through Terraform. Persistent resources will be managed separately.

Terraform state will be preserved independently of the disposable infrastructure so that experiments can be performed without losing the state needed to manage or recover resources.

## Planned Evolution

Future generations may introduce:

- Ansible configuration management
- Automated testing and CI/CD
- AWS CodeBuild and AWS CodePipeline
- Kubernetes and Amazon EKS
- Monitoring and observability
- Automated incident response
- Agent skills and tool integrations
- MCP
- Specialized agents
- Multi-agent orchestration

These technologies will be introduced only when a meaningful engineering need exists.

## Current Status

The repository foundation is being established. Application code and AWS resources will not be added until the repository conventions and documentation are in place.