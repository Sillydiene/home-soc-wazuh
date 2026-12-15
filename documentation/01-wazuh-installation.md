
# Wazuh Home SOC Lab — Installation Guide

## 1. Project Overview

This guide documents the deployment of a local Security Operations Center (SOC) using Wazuh 4.14.11.

The environment uses Docker Compose on Ubuntu running through WSL2, with a Windows endpoint monitored by the Wazuh Agent.

## 2. Lab Architecture

The deployment contains three main services:

- **Wazuh Manager:** collects and analyzes endpoint security events.
- **Wazuh Indexer:** stores and indexes security events.
- **Wazuh Dashboard:** provides the monitoring and investigation interface.

The Windows endpoint communicates with the Wazuh Manager through the Wazuh Agent.

## 3. Environment

| Component | Configuration |
|---|---|
| Host OS | Windows |
| Linux environment | Ubuntu on WSL2 |
| Container platform | Docker Desktop |
| Orchestration | Docker Compose |
| Wazuh version | 4.14.11 |
| Deployment mode | Single-node |

## 4. Deployment Steps

### Step 1 — Prepare the environment

Install and configure:

- Docker Desktop
- WSL2
- Ubuntu
- Docker integration with Ubuntu

Verify Docker:

```bash
docker --version
docker compose version
```

### Step 2 — Obtain the Wazuh Docker deployment files

Clone the official repository:

```bash
git clone https://github.com/wazuh/wazuh-docker.git
cd wazuh-docker
git checkout v4.14.11
```

### Step 3 — Generate the certificates

Navigate to the single-node deployment directory:

```bash
cd single-node
```

Generate the certificates:

```bash
docker compose -f generate-indexer-certs.yml run --rm generator
```

The certificates are used for secure communication between Wazuh components.

**Security:** generated certificates and private keys must never be committed to a public repository.

### Step 4 — Configure Docker resources

The Indexer memory allocation was reduced to accommodate the available resources of the lab machine.

```yaml
OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m
```

### Step 5 — Validate and start the services

Validate the Compose configuration:

```bash
docker compose config --quiet
```

Start the services:

```bash
docker compose up -d
```

Check their status:

```bash
docker compose ps
```

The expected services are:

- wazuh.manager
- wazuh.indexer
- wazuh.dashboard

### Step 6 — Access the Dashboard

Open:

```text
https://localhost
```

The local dashboard uses HTTPS with certificates generated for the lab environment.

### Step 7 — Install the Windows Agent

Install the Wazuh Agent on the Windows endpoint.

Configure the manager address as:

```text
127.0.0.1
```

Start the Wazuh Agent Windows service and verify its status.

### Step 8 — Verify agent connectivity

On the Wazuh Manager, execute:

```bash
docker compose exec wazuh.manager \
  /var/ossec/bin/agent_control -l
```

Confirm that the Windows endpoint appears as active.

## 5. Validation

The deployment was validated through:

- Docker container status checks.
- Wazuh Dashboard access.
- Windows Agent connectivity.
- Windows security event collection.
- Threat Hunting dashboard.

## 6. Security Considerations

- Keep passwords outside public repositories.
- Never publish private keys or certificates.
- Exclude local environment files and generated data.
- Keep the lab services local unless a properly secured remote deployment is configured.

## 7. Project Status

The Wazuh single-node environment is deployed and the Windows endpoint is connected.

Further detection and investigation exercises are documented separately.
