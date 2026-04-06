# Azure SRE Agent ↔ Splunk Integration (MCP)


## Overview
This repository contains the architecture, configuration, and deployment guidelines for integrating the **Azure SRE Agent** with **Splunk** via the **Model Context Protocol (MCP)**. 

This integration establishes a secure, AI-driven observability bridge, allowing an autonomous SRE Agent to query native Azure infrastructure telemetry (via Azure Resource Graph and Azure Monitor) and seamlessly correlate it with application logs, alerts, and security events indexed in Splunk. This is designed for enterprise environments requiring unified observability across Microsoft and Splunk ecosystems.

---

## Architecture

The architecture leverages MCP to extend the Azure SRE Agent's capabilities beyond its native environment without hardcoding third-party API logic into the agent itself.

```mermaid
graph TD
    %% Define styles
    classDef azure fill:#0078D4,stroke:#fff,stroke-width:2px,color:#fff;
    classDef splunk fill:#000000,stroke:#FF33A1,stroke-width:2px,color:#fff;
    classDef mcp fill:#68217A,stroke:#fff,stroke-width:2px,color:#fff;
    classDef ai fill:#107C10,stroke:#fff,stroke-width:2px,color:#fff;

    %% Nodes
    User([SRE / DevOps Engineer])
    Agent[Azure SRE Agent]:::azure
    LLM[Azure OpenAI / AI Engine]:::ai
    
    subgraph Native Azure Telemetry
        ARG[Azure Resource Graph]:::azure
        AM[Azure Monitor & Log Analytics]:::azure
        AppInsights[Application Insights]:::azure
    end

    subgraph Splunk Ecosystem
        MCPServer[Splunk MCP Server]:::mcp
        SplunkAPI[Splunk REST API]:::splunk
        SplunkIndex[(Splunk Indexes)]:::splunk
    end

    %% Relationships
    User -- Prompts / Queries --> Agent
    Agent -- Context / Prompts --> LLM
    LLM -- Structured Analysis --> Agent
    
    Agent -- Native RBAC Queries --> ARG
    Agent -- Native RBAC Queries --> AM
    Agent -- Native RBAC Queries --> AppInsights
    
    Agent -- MCP JSON-RPC over HTTPS --> MCPServer
    MCPServer -- API Requests --> SplunkAPI
    SplunkAPI -- Fetch Data --> SplunkIndex
```

## Deployment & Configuration

### Step 1: Deploy the Splunk MCP Server
Host the Splunk MCP server within your network. Ensure the server has outbound HTTPS access to your Splunk API endpoint and is securely accessible by the Azure SRE Agent network space.

Provide the server with the following environment variables:

```Bash
SPLUNK_HOST=https://your-splunk-instance:8089
SPLUNK_TOKEN=<your_secure_api_token>
```

### Step 2: Register the Connector in Azure

Navigate to the Azure Portal.

Go to Builder > Connectors. 

Add a new Custom MCP Connection.

Input the endpoint URL for your newly deployed Splunk MCP Server.

Save the configuration. The status should transition from Initializing (Yellow) to Connected (Green checkmark).

### Step 3: Configure the Custom Agent YAML
To grant your specialized custom agent access to the Splunk tools, you must update its YAML configuration.

You can use the wildcard pattern to grant access to all exposed Splunk MCP tools, ensuring the agent can search, list alerts, and retrieve dashboards:

```YAML
name: Cross-Platform-SRE-Agent
description: Specialized agent for correlating Azure infrastructure with Splunk application logs.
mcp_tools:
  # Wildcard pattern grants access to all tools hosted on the splunk-mcp connection
  - splunk-mcp/* # Optional: Mix with specific native tools
  - kusto-mcp_kusto_query
```



