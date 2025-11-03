# Project Architecture

## Overview
This project demonstrates a cloud-native application architecture deployed on Azure Kubernetes Service (AKS) with load testing capabilities. The solution uses a reverse proxy pattern with YARP to route traffic to backend APIs, all instrumented with Application Insights for observability.

## High-Level Architecture

```
[Azure Load Testing] → [Load Balancer] → [AKS Cluster]
                                            ↓
                                    [YARP Reverse Proxy]
                                            ↓
                                        [ALT.Api]
                                            ↓
                                  [Application Insights]
```

## Components

### 1. ALT.Yarp (Reverse Proxy)
- **Purpose**: Acts as a reverse proxy and gateway to backend services
- **Technology**: ASP.NET Core with YARP (Yet Another Reverse Proxy)
- **Key Features**:
  - Request routing and transformation
  - Telemetry tracking for all proxied requests
  - Health check endpoints
  - Environment variable inspection endpoint
- **Port**: 8080
- **Configuration**: Routes defined in `appsettings.json`

### 2. ALT.Api (Backend API)
- **Purpose**: Backend API service providing test endpoints
- **Technology**: ASP.NET Core minimal APIs
- **Key Features**:
  - Health check endpoints (`/health`)
  - Status endpoint returning machine name and timestamp
  - Pause endpoint for testing delayed responses
  - Application Insights integration
- **Port**: 8080
- **Endpoints**:
  - `/` - Hello world with machine name
  - `/status` - Returns current status and instance
  - `/pause/{seconds}` - Delays response for testing
  - `/health` - Health check endpoint

### 3. Azure Infrastructure (IaC)

#### Networking
- **Virtual Network (VNet)**: Isolated network for AKS and VMSS
- **Subnets**: Separate subnets for AKS and VMSS
- **Load Balancer**: Distributes traffic to AKS nodes
- **DNS Zone**: Custom domain management

#### Compute
- **AKS Cluster**: Managed Kubernetes cluster
  - Configurable VM size (default: Standard_B2ms)
  - Integration with ACR for image pulling
  - VNet integration for network isolation
- **VMSS (Virtual Machine Scale Set)**: Optional compute resources

#### Storage and Registry
- **Azure Container Registry (ACR)**: Private Docker image registry
  - Stores ALT.Api and ALT.Yarp container images
  - Integrated with AKS for seamless image pulls

#### Monitoring and Testing
- **Application Insights**: Centralized logging and telemetry
  - Tracks all API requests
  - Custom events from YARP proxy
  - Performance metrics
- **Azure Load Testing**: Load testing service
  - Configurable concurrent users
  - JMeter test support

## Kubernetes Architecture

### Namespace
- **alt**: Dedicated namespace for the application components

### Deployments
1. **yarpdemo**: YARP reverse proxy deployment
   - Replicas: 1 (configurable with HPA)
   - Resource limits: 500m CPU, 256Mi memory
   - Resource requests: 100m CPU, 128Mi memory

2. **apidemo**: Backend API deployment
   - Replicas: 1 (configurable with HPA)
   - Resource limits: 500m CPU, 256Mi memory
   - Resource requests: 10m CPU, 128Mi memory

### Services
- **yarpdemo-service**: LoadBalancer service exposing YARP proxy
- **apidemo-service**: ClusterIP service for internal API access

### Configuration
- **Secrets**: Stores Application Insights connection strings and routing configuration
- **Network Policies**: Controls ingress/egress traffic between pods
- **HPA (Horizontal Pod Autoscaler)**: Auto-scales pods based on CPU/memory metrics

## Deployment Flow

1. **Infrastructure Provisioning**: Bicep templates create Azure resources
2. **Container Build**: Docker images built and pushed to ACR
3. **Kubernetes Deployment**: YAML manifests applied to AKS cluster
4. **Configuration**: Secrets and ConfigMaps applied
5. **Monitoring Setup**: Application Insights connected
6. **Load Testing**: Azure Load Testing configured and executed

## Security Considerations

- **Network Isolation**: VNet integration with separate subnets
- **Secret Management**: Kubernetes secrets for sensitive configuration
- **Network Policies**: Control traffic flow between pods
- **ACR Integration**: Secure image pulling from private registry
- **RBAC**: Role-based access control on AKS cluster

## Scalability Features

- **Horizontal Pod Autoscaling**: Automatic pod scaling based on metrics
- **Load Balancer**: Distributes traffic across multiple instances
- **Stateless Design**: Applications designed for easy horizontal scaling
- **Resource Limits**: Defined resource constraints for predictable scaling

## Observability

- **Application Insights**: Full-stack monitoring
  - Request tracking
  - Custom events and metrics
  - Performance counters
  - Exception tracking
- **Health Checks**: Built-in health endpoints for liveness/readiness probes
- **Logging**: Structured logging to Application Insights

## Data Flow

1. External request arrives at Azure Load Balancer
2. Load Balancer routes to YARP service (LoadBalancer type)
3. YARP receives request, logs telemetry to Application Insights
4. YARP forwards request to ALT.Api (ClusterIP service)
5. ALT.Api processes request, logs to Application Insights
6. Response flows back through YARP to client
