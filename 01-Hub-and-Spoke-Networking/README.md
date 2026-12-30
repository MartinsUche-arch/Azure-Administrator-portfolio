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

Configured Azure Firewall diagnostic settings and a Log Analytics workspace for centralized network rule logging.

Firewall log ingestion and independent verification remain pending.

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

## Project Evidence

Configuration screenshots and connectivity test results will be included in the Screenshots directory.

## Project Status

Phase 1 completed: Hub-and-spoke networking, network segmentation, centralized firewall routing and connectivity validation.

Additional networking services will be implemented in subsequent phases.
