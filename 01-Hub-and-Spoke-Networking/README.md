# Project 01 — Enterprise Azure Hub-and-Spoke Networking

## Project Overview

Designed, deployed and tested a simulated enterprise Azure network infrastructure with centralized security, network segmentation and controlled communication between Production and Development environments.

## Project Objectives

- Build a hub-and-spoke network architecture.
- Implement secure communication between virtual networks.
- Centralize inter-spoke traffic inspection using Azure Firewall.
- Configure network security groups and user-defined routes.
- Troubleshoot and validate network connectivity.

## Azure Environment

- Resource Group: MCU-Enterprise
- Region: West US 2
- Operating System: Windows Server 2022 Datacenter

## Network Architecture

| Virtual Network | Address Space | Purpose |
|---|---|---|
| Management-Hub-Vnet | 10.0.0.0/16 | Centralized management and security |
| Production-spoke-Vnet | 10.1.0.0/16 | Production workloads |
| Development-spoke-Vnet | 10.2.0.0/16 | Development workloads |

## Deployed Resources

| Resource | Private IP | Purpose |
|---|---|---|
| vm-mgmt-01 | 10.0.1.4 | Management server |
| vm-prod-01 | 10.1.1.4 | Production web server |
| vm-dev-01 | 10.2.1.4 | Development server |
| AFW1 | 10.0.2.4 | Azure Firewall Standard |

## Implementation

### 1. Hub-and-Spoke Networking

- Created three separate virtual networks.
- Established bidirectional VNet peering between the Management Hub and both spokes.
- Configured private virtual machines without public IP addresses.
- Enabled forwarded traffic for centralized firewall routing.

### 2. Network Security Groups

- Configured subnet-level network security groups.
- Restricted unauthorized inbound connections.
- Allowed management RDP access to spoke virtual machines.
- Allowed Development HTTP access to the Production web server.

### 3. Route Tables and User-Defined Routes

Configured custom routes to direct inter-spoke traffic through Azure Firewall.

| Source Network | Destination Prefix | Next Hop Type | Next Hop IP |
|---|---|---|---|
| Production | 10.2.0.0/16 | Virtual Appliance | 10.0.2.4 |
| Development | 10.1.0.0/16 | Virtual Appliance | 10.0.2.4 |

Associated route tables with their respective subnets and verified active routes using effective routes on the virtual machine network interfaces.

### 4. Azure Firewall

- Deployed Azure Firewall Standard in the Management Hub.
- Configured a centralized firewall policy.
- Created a network rule allowing TCP port 80 from Development to Production.
- Restricted unauthorized traffic through firewall and NSG security controls.

### 5. Production Web Server

- Installed Internet Information Services (IIS).
- Verified local web server availability with PowerShell.
- Confirmed HTTP status code 200 locally.

## Connectivity Testing

| Source | Destination | Port | Result |
|---|---|---|---|
| Management | Production | TCP 3389 | Successful |
| Management | Development | TCP 3389 | Successful |
| Development | Production | TCP 80 | Successful |
| Development | Production | TCP 3389 | Blocked |

Connectivity was validated using PowerShell Test-NetConnection.

## Troubleshooting

### Virtual Machine Deployment

Identified a regional vCPU quota limitation preventing virtual machine deployment. Requested an increased quota and successfully deployed the required virtual machines.

### Network Connectivity

Investigated connectivity failures using Azure Network Watcher, IP Flow Verify, NSG Diagnostics and effective routes.

Identified that VNet peering is non-transitive and implemented centralized routing through Azure Firewall to enable controlled inter-spoke communication.

### Security Rule Configuration

Identified an inbound NSG deny rule that would block authorized HTTP traffic. Configured a higher-priority allow rule for the required source, destination and port.

## Monitoring

I verified both firewall decisions in a repeat deployment of the lab. A failed TCP test alone could have pointed to a routing problem or an NSG restriction. The Azure Firewall logs showed where the RDP attempt was denied.

| DEV to PROD test | Result on DEV | Azure Firewall network log |
|---|---|---|
| HTTP over TCP 80 | IIS returned HTTP 200 | Allow via `FW-Http-rule` |
| RDP over TCP 3389 | TCP connection failed | Deny, with no rule name shown |

![Log Analytics results showing HTTP allowed and RDP denied](Screenshots/Firewall-decisions.png)

### How I verified the traffic

1. I tested IIS locally on PROD, then requested the site from DEV. Both returned HTTP 200.
2. Azure Network Watcher reported the same next hop in both directions, the firewall at `10.0.2.4`.
3. I sent resource-specific network rule logs to Log Analytics, repeated the DEV tests and ran this KQL query.

```kusto
AZFWNetworkRule
| where TimeGenerated > ago(1h)
| where SourceIp == "10.2.1.4"
| where DestinationIp == "10.1.1.4"
| where DestinationPort in (80, 3389)
| project TimeGenerated, SourceIp, DestinationIp, DestinationPort, Action, Rule
| order by TimeGenerated desc
```

The query searches the preceding hour. For older runs, replace the time filter with the test window and filter by firewall resource ID if multiple deployments share the workspace.

## Technical Skills Demonstrated

- Azure Virtual Networks and Subnets
- Hub-and-Spoke Architecture
- Virtual Network Peering
- Network Security Groups
- Azure Firewall and Firewall Policies
- Route Tables and User-Defined Routes
- Azure Network Watcher
- Windows Server Administration
- IIS Web Server Deployment
- PowerShell Connectivity Testing
- Network Troubleshooting
- Azure Diagnostic Settings
- Azure Monitor, Log Analytics and KQL

## Project Evidence

[View the configuration, connectivity tests and firewall log results](Screenshots/).

## Project Status

Phase 1 is complete. I validated hub-and-spoke routing, network segmentation and firewall decisions using connectivity tests and logs.
