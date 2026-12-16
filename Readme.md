# Enterprise Agentic AI Platform

A .NET-based multi-agent AI platform that brings together specialized
agents, MCP (Model Context Protocol) endpoints, and Azure services
behind a centralized orchestration layer.

> **Repository:** [repository4poc/all-in-all --
> ai_agents](https://github.com/repository4poc/all-in-all/tree/main/ai_agents)

## Overview

This project explores an extensible Agentic AI architecture built with
.NET and Microsoft Agent Framework. A central orchestrator coordinates
specialized agents and their capabilities through MCP endpoints.

The solution is designed around three initial agent domains:

- **Cost Management Agent** -- assists with Azure cost analysis and
  cloud-resource optimization workflows.
- **AKS Debugger Agent** -- helps investigate Azure Kubernetes Service
  and Kubernetes workload issues.
- **Document Manager Agent** -- supports document handling,
  metadata-oriented workflows, and search/retrieval using Azure data
  services.

The architecture separates orchestration, agent-specific logic, tool
exposure, and data services so that additional agents and MCP
capabilities can be introduced independently.

## Architecture at a glance

```mermaid
flowchart TB
    U[User / Client] --> O[.NET Orchestrator]
    O --> AF[Microsoft Agent Framework]
    AF --> CM[Cost Management Agent]
    AF --> AKS[AKS Debugger Agent]
    AF --> DM[Document Manager Agent]

    CM <--> MCP1[Cost MCP Endpoint]
    AKS <--> MCP2[AKS MCP Endpoint]
    DM <--> MCP3[Document MCP Endpoint]

    CM --> AZ[Azure APIs and Services]
    AKS --> K8S[Azure Kubernetes Service]
    DM --> ST[Azure Storage Accounts]
    DM --> DL[Azure Data Lake Storage Gen2]
    DM --> SEARCH[Azure AI Search]
```

The diagram is a conceptual view based on the project description.
Confirm the actual service boundaries, request flow, and deployed
topology against the source before treating it as an implementation
diagram.

## Main components

### 1. .NET orchestrator

The orchestrator is the entry point for coordinating agent work. Its
intended responsibilities include:

- Receiving a user request.
- Determining which agent or capability is relevant.
- Delegating work to the appropriate agent.
- Invoking tools exposed through MCP endpoints.
- Coordinating results and returning a consolidated response.

Microsoft Agent Framework is the agent orchestration technology
identified for this project. The exact orchestration pattern, model
provider, conversation state strategy, and hand-off implementation
should be documented alongside the corresponding source code.

### 2. Cost Management Agent

The Cost Management Agent is intended to support Azure cost intelligence
and optimization scenarios, such as:

- Exploring cloud expenditure and cost trends.
- Reviewing resource usage and identifying potential optimization
  opportunities.
- Producing cost summaries and recommendations.

The available actions depend on the Azure APIs, permissions, and tools
configured by the implementation. Recommendations should be reviewed
before making changes to production resources.

### 3. AKS Debugger Agent

The AKS Debugger Agent focuses on Azure Kubernetes Service operations
and troubleshooting. Potential diagnostic areas include:

- Cluster and node health.
- Pod status and container restarts.
- Deployment and workload conditions.
- Service discovery and connectivity.
- Kubernetes events and diagnostic output.

The agent's actual read and write permissions must be checked before
enabling it in a production cluster. Prefer read-only diagnostic access
unless an explicitly approved remediation workflow is implemented.

### 4. Document Manager Agent

The Document Manager Agent is intended to work with document storage,
metadata, indexing, and retrieval.

The Azure services identified for this workflow are:

- **Azure Storage Accounts** -- durable object and document storage.
- **Azure Data Lake Storage Gen2** -- data lake storage and
  hierarchical organization.
- **Azure AI Search** -- indexing and search over document content and
  metadata.

Depending on the implementation, these services can form the foundation
for document discovery and retrieval-augmented generation (RAG). Confirm
the ingestion pipeline, supported file types, metadata schema, indexing
strategy, and retrieval approach in the code.

### 5. MCP endpoints

Model Context Protocol (MCP) provides a standardized way to expose tools
and context to compatible clients. In this project, separate MCP
endpoints are described for the specialized agent capabilities.

For each endpoint, document the following from the implementation:

- Endpoint address and transport.
- Tools and input/output schemas.
- Authentication and authorization requirements.
- Required environment variables and service dependencies.
- Whether the endpoint is intended for local development or remote
  deployment.

Do not expose credentials, access tokens, connection strings, or
sensitive infrastructure details in this README.

## Technology stack

Area Technology

---

Application development .NET, C#
Agent framework Microsoft Agent Framework
Agent integration Model Context Protocol (MCP)
Agent architecture Multi-agent orchestration
Container orchestration Azure Kubernetes Service (AKS)
Object storage Azure Storage Accounts
Data lake Azure Data Lake Storage Gen2
Search Azure AI Search

The table lists technologies identified in the project description; it
is not a verified dependency inventory. Check project files and
deployment manifests for exact versions and additional components.

## Repository layout

The linked repository path is `ai_agents/`. The directory and file
layout has not been independently verified here. A useful structure to
document in this section after inspecting the repository is:

```text
ai_agents/
├── <orchestrator-project>/
├── <cost-management-agent>/
├── <aks-debugger-agent>/
├── <document-manager-agent>/
├── <mcp-server-projects>/
├── <shared-libraries>/
├── <configuration-and-deployment>/
└── README.md
```

Replace the placeholders with the actual directory and project names.

## Getting started

### Prerequisites

Confirm the repository's target framework and package versions before
installing tools. The expected prerequisites may include:

- The .NET SDK version required by the solution.
- Git.
- Access to the Azure subscription and services used by the agents.
- Azure CLI, if the implementation uses it for local authentication or
  resource operations.
- Access to the configured AI model provider.
- Any MCP client or inspector required to test the MCP servers.

### Clone the repository

```bash
git clone https://github.com/repository4poc/all-in-all.git
cd all-in-all/ai_agents
```

### Configure settings

Use the configuration templates supplied by the repository, if
available. Typical configuration categories may include:

- Model provider and model deployment settings.
- Azure tenant, subscription, and resource identifiers.
- Storage account and Data Lake configuration.
- Azure AI Search endpoint, index, and credential configuration.
- MCP endpoint and transport settings.

Use environment variables, managed identities, or a secure secret store
for sensitive values. Never commit populated secrets or production
connection strings.

### Restore, build, and run

The exact solution and project names have not been verified. From the
relevant solution or project directory, the usual .NET workflow is:

```bash
dotnet restore
dotnet build
dotnet test
```

Run the orchestrator and individual MCP services using the repository's
actual project paths and documented launch profiles. For example, once
the correct project path is known:

```bash
dotnet run --project <path-to-project.csproj>
```

Replace the placeholder with a real project path. Check each service's
configuration and dependencies before starting it.

## Security considerations

When connecting agents to cloud infrastructure and enterprise documents:

- Apply least-privilege access to Azure resources.
- Prefer managed identities where supported.
- Store secrets in a secure secret manager; do not commit them.
- Authenticate and authorize MCP clients and protect remote endpoints.
- Treat retrieved documents and tool output as untrusted input.
- Validate tool arguments and constrain agent actions to explicitly
  permitted operations.
- Require human approval for destructive or cost-impacting actions
  where appropriate.
- Use logging and monitoring while avoiding sensitive data in logs.

## Current scope and extension ideas

The described platform includes a central orchestrator and three
specialized agent domains. Potential future extensions include:

- Additional MCP-enabled agents for monitoring, security, and incident
  response.
- Human approval steps for operational remediation.
- Agent-level telemetry, tracing, and evaluation.
- Conversation and workflow persistence.
- Automated tests for agent routing, tool contracts, and failure
  handling.

These are extension ideas, not claims that the features are already
implemented.

## Contributing

Contributions should include a clear description of the change, relevant
configuration updates, and tests for new or modified agent and MCP
behavior. Avoid including secrets, tenant-specific identifiers, or
sensitive operational data in commits and issue reports.
