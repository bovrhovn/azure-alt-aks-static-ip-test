# Azure Load Testing with AKS - Demonstration Project

[![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com)
[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=flat&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io)

A comprehensive demonstration of cloud-native application deployment and load testing using Azure Kubernetes Service (AKS), YARP reverse proxy, and Azure Load Testing. This project showcases best practices for building, deploying, and testing scalable .NET applications on Azure.

## 🎯 Project Overview

This repository demonstrates how to:

- Deploy .NET 9.0 microservices to Azure Kubernetes Service
- Implement a reverse proxy pattern using YARP (Yet Another Reverse Proxy)
- Provision infrastructure using Bicep (Infrastructure as Code)
- Configure monitoring and observability with Application Insights
- Execute large-scale load tests using Azure Load Testing
- Implement horizontal pod autoscaling based on resource metrics

### Architecture at a Glance

```
[Azure Load Testing] → [Load Balancer] → [AKS Cluster]
                                            ↓
                                    [YARP Reverse Proxy] → [Application Insights]
                                            ↓
                                        [ALT.Api]
```

The solution consists of two containerized .NET applications:
- **ALT.Yarp**: Reverse proxy that routes traffic and tracks telemetry
- **ALT.Api**: Backend API with test endpoints designed for load testing

## 🚀 Technology Stack

### Core Technologies
- **.NET 9.0** - Modern web application framework
- **YARP** - High-performance reverse proxy
- **Azure Kubernetes Service (AKS)** - Managed Kubernetes orchestration
- **Azure Bicep** - Infrastructure as Code
- **Docker** - Container runtime and image building

### Azure Services
- **Azure Container Registry (ACR)** - Private Docker image storage
- **Azure Load Testing** - Cloud-based load testing service
- **Application Insights** - Application performance monitoring
- **Azure Load Balancer** - Traffic distribution
- **Azure Virtual Network** - Network isolation

### DevOps Tools
- **PowerShell** - Automation scripting
- **Azure CLI** - Azure resource management
- **kubectl** - Kubernetes CLI
- **JMeter** - Load testing scenarios

For detailed technology information, see [Technology Stack](/.github/copilot/Technology_Stack.md).

## 📋 Prerequisites

Before you begin, ensure you have:

- **Active Azure subscription** ([Create free account](https://azure.microsoft.com/free/))
- **[.NET SDK 9.0](https://dotnet.microsoft.com/download)** or later
- **[Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli)** installed
- **[Bicep CLI](https://learn.microsoft.com/azure/azure-resource-manager/bicep/install)** installed
- **[Docker](https://docs.docker.com/get-docker/)** installed and running
- **[kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)** installed
- **[PowerShell](https://docs.microsoft.com/powershell/scripting/install/installing-powershell)** 7.0 or later

### Quick Installation

Use the provided scripts to install Azure CLI and Bicep:

```powershell
# Install Azure CLI
.\scripts\Install-AZCLI.ps1

# Install Bicep CLI
.\scripts\Install-Bicep.ps1
```

## 🏗️ Project Architecture

### High-Level Components

1. **YARP Reverse Proxy (ALT.Yarp)**
   - Routes incoming requests to backend services
   - Tracks all requests with Application Insights telemetry
   - Provides health check endpoints
   - Exposes environment diagnostics

2. **Backend API (ALT.Api)**
   - Minimal API with test endpoints
   - Returns instance identification for load balancing verification
   - Supports delayed response testing
   - Fully instrumented with health checks

3. **Azure Infrastructure**
   - VNet with isolated subnets for AKS and VMSS
   - AKS cluster with configurable node pools
   - Azure Container Registry for image storage
   - Load Balancer for external traffic
   - Application Insights for observability

### Key Features

- ✅ **Cloud-Native Design**: Stateless applications designed for horizontal scaling
- ✅ **Observability**: Full Application Insights integration with custom telemetry
- ✅ **Auto-Scaling**: Horizontal Pod Autoscaler for demand-based scaling
- ✅ **Health Checks**: Kubernetes readiness and liveness probes
- ✅ **Network Policies**: Controlled ingress/egress traffic between pods
- ✅ **Infrastructure as Code**: Modular Bicep templates for reproducible deployments
- ✅ **Load Testing**: Pre-configured JMeter tests for 100k+ concurrent users

For detailed architecture information, see [Architecture Documentation](/.github/copilot/Architecture.md).

## 📁 Project Structure

```
azure-alt-aks-static-ip-test/
├── .github/
│   ├── copilot/              # Project documentation
│   └── copilot-instructions.md
├── ALT/                      # .NET application source code
│   ├── ALT.Api/              # Backend API project
│   ├── ALT.Yarp/             # YARP reverse proxy project
│   └── ALT.sln               # Visual Studio solution
├── IaC/                      # Bicep infrastructure templates
│   ├── main.bicep            # Main orchestration template
│   ├── aks.bicep             # AKS cluster
│   ├── acr.bicep             # Container Registry
│   └── ...                   # Additional modules
├── containers/               # Docker container contexts
│   ├── ALTAKS-Api/
│   └── ALTAKS-Yarp/
├── scripts/                  # PowerShell automation scripts
│   ├── Install-AZCLI.ps1
│   ├── Create-Resources.ps1
│   └── Compile-Containers.ps1
├── yaml/                     # Kubernetes manifests
│   ├── 01-namespace-creation.yaml
│   ├── 03-yarp-deployment.yaml
│   ├── 04-api-deployment.yaml
│   └── ...
└── tests/                    # Load testing configurations
    └── jmx-to-test-100k.zip
```

For detailed structure information, see [Project Folder Structure](/.github/copilot/Project_Folder_Structure.md).

## 🚦 Getting Started

### Step 1: Login to Azure

```bash
az login
```

Or using PowerShell:

```powershell
Login-AzAccount
```

### Step 2: Set Environment Variables

```powershell
.\scripts\Set-EnvVariables.ps1
```

### Step 3: Create Azure Resources

Deploy infrastructure using Bicep:

```powershell
# Option A: Use the automated script
.\scripts\Create-Resources.ps1

# Option B: Deploy manually
az deployment sub create \
  --location eastus \
  --template-file ./IaC/main.bicep \
  --parameters ./IaC/main.parameters.json
```

**Resources Created:**
- Resource Group
- Virtual Network and Subnets
- Azure Kubernetes Service cluster
- Azure Container Registry
- Load Balancer
- Application Insights
- Azure Load Testing resource

⏱️ **Estimated time**: 15-20 minutes

### Step 4: Build and Push Container Images

```powershell
# Compile containers using Azure Container Registry Tasks
.\scripts\Compile-Containers.ps1 `
  -ResourceGroupName "your-rg-name" `
  -RegistryName "your-acr-name" `
  -FolderName "containers" `
  -TagName "latest"
```

Or manually with Docker:

```bash
# Login to ACR
az acr login --name <acr-name>

# Build and push images
docker build -t <acr-name>.azurecr.io/altaks/api:latest ./containers/ALTAKS-Api
docker push <acr-name>.azurecr.io/altaks/api:latest

docker build -t <acr-name>.azurecr.io/altaks/yarp:latest ./containers/ALTAKS-Yarp
docker push <acr-name>.azurecr.io/altaks/yarp:latest
```

### Step 5: Deploy to AKS

Get AKS credentials and deploy applications:

```bash
# Connect to AKS cluster
az aks get-credentials --resource-group <rg-name> --name <aks-name>

# Verify connection
kubectl get nodes

# Deploy in sequence (update image references in YAML files first!)
kubectl apply -f ./yaml/01-namespace-creation.yaml
kubectl apply -f ./yaml/02-yarp-secrets.yaml      # Update secrets first!
kubectl apply -f ./yaml/03-yarp-deployment.yaml
kubectl apply -f ./yaml/04-api-deployment.yaml
kubectl apply -f ./yaml/05-network-policy.yaml

# Optional: Enable autoscaling
kubectl apply -f ./yaml/00-hpa-metrics.yaml
kubectl apply -f ./yaml/07-hpa.yaml
```

**Important**: Update the following before deploying:
- Container image references in deployment YAML files
- Application Insights connection string in `02-yarp-secrets.yaml`
- API backend URL in `02-yarp-secrets.yaml`

### Step 6: Verify Deployment

```bash
# Check pod status
kubectl get pods -n alt

# Check services
kubectl get svc -n alt

# Get external IP (may take a few minutes)
kubectl get svc yarpdemo -n alt

# Test endpoints
curl http://<external-ip>/
curl http://<external-ip>/status
curl http://<external-ip>/health
```

### Step 7: Configure and Run Load Tests

1. Navigate to **Azure Load Testing** in the Azure Portal
2. Go to your Load Testing resource
3. Create a new test:
   - Upload `tests/jmx-to-test-100k.zip` (JMeter configuration)
   - Set target URL to the external IP from Step 6
   - Configure concurrent users (start with 100-1000)
   - Set test duration (10-30 minutes recommended)
   - Configure ramp-up time (5-10 minutes)
4. Run the test and monitor real-time metrics
5. Review results and Application Insights data

### Step 8: Monitor and Analyze

**Application Insights**: View telemetry, custom events, and performance metrics
- Navigate to Application Insights in Azure Portal
- Check "Live Metrics" during load tests
- Review "Performance" for response times
- Analyze custom events (search for "YARP Proxy Request")

**Kubernetes Metrics**:
```bash
# Pod resource usage
kubectl top pods -n alt

# Node resource usage
kubectl top nodes

# HPA status
kubectl get hpa -n alt
```

## 🧪 Development Workflow

### Local Development

```powershell
# Navigate to solution
cd ALT

# Build solution
dotnet build ALT.sln

# Run API locally (in one terminal)
cd ALT.Api
dotnet run

# Run YARP locally (in another terminal)
cd ALT.Yarp
dotnet run
```

### Testing Locally

Use the provided `.http` files to test endpoints:
- `ALT/ALT.Api/ALT.Api.http` - API endpoint tests
- `ALT/ALT.Yarp/ALT.Yarp.http` - YARP proxy tests

### Updating and Redeploying

```bash
# After code changes, rebuild containers
.\scripts\Compile-Containers.ps1 -TagName "v2"

# Update deployment to use new version
kubectl set image deployment/apidemo -n alt \
  apidemo=<acr-name>.azurecr.io/altaks/api:v2

# Check rollout status
kubectl rollout status deployment/apidemo -n alt
```

For detailed workflow information, see [Workflow Analysis](/.github/copilot/Workflow_Analysis.md).

## 📖 Coding Standards

This project follows established .NET and Kubernetes best practices:

- **C# Conventions**: PascalCase for classes/methods, camelCase for variables
- **Minimal APIs**: Used for lightweight endpoint definitions
- **Health Checks**: All services implement `/health` endpoints
- **Resource Limits**: All Kubernetes deployments define requests and limits
- **Telemetry**: Application Insights integration throughout
- **Security**: Secrets stored in Kubernetes secrets, never in code

For detailed standards, see [Coding Standards](/.github/copilot/Coding_Standards.md) and [Code Exemplars](/.github/copilot/Code_Exemplars.md).

## 🧪 Testing

### Load Testing
- **Tool**: Azure Load Testing with JMeter
- **Configuration**: `tests/jmx-to-test-100k.zip`
- **Scenarios**: Up to 100,000 concurrent users
- **Metrics**: Response time, throughput, error rate, resource utilization

### Health Checks
- Kubernetes readiness probes for zero-downtime deployments
- Liveness probes for automatic pod recovery
- Detailed health status using HealthChecks.UI

### Integration Testing
- `.http` files for endpoint validation
- Application Insights for real-time monitoring
- Custom telemetry events for YARP proxy tracking

For detailed testing information, see [Unit Tests](/.github/copilot/Unit_Tests.md).

## 🧹 Cleanup

To avoid unnecessary Azure costs, delete resources when finished:

```bash
# Delete Kubernetes resources
kubectl delete namespace alt

# Delete Azure resource group (CAUTION: Deletes all resources)
az group delete --name <resource-group-name> --yes --no-wait
```

## 📚 Additional Documentation

Comprehensive documentation is available in the `.github/copilot/` directory:

- **[Architecture](/.github/copilot/Architecture.md)** - Detailed system architecture and component descriptions
- **[Technology Stack](/.github/copilot/Technology_Stack.md)** - Complete list of technologies and versions
- **[Project Structure](/.github/copilot/Project_Folder_Structure.md)** - Detailed folder organization and file descriptions
- **[Coding Standards](/.github/copilot/Coding_Standards.md)** - Development guidelines and conventions
- **[Code Exemplars](/.github/copilot/Code_Exemplars.md)** - Code examples and best practices
- **[Testing](/.github/copilot/Unit_Tests.md)** - Testing strategies and approaches
- **[Workflow Analysis](/.github/copilot/Workflow_Analysis.md)** - Development and deployment workflows
- **[Copilot Instructions](/.github/copilot-instructions.md)** - Guidelines for AI-assisted development

## 🤝 Contributing

This is a demonstration project. When contributing:

1. Follow the established coding standards
2. Test changes locally before submitting
3. Update documentation for significant changes
4. Ensure health checks remain functional
5. Verify Application Insights integration works
6. Test in AKS environment when possible

See [Coding Standards](/.github/copilot/Coding_Standards.md) for detailed guidelines.

## 📄 License

This project is provided as-is for demonstration and educational purposes.

## 🔗 Additional Resources

- [Azure Load Testing Documentation](https://learn.microsoft.com/azure/load-testing/)
- [Azure Kubernetes Service Documentation](https://learn.microsoft.com/azure/aks/)
- [YARP Documentation](https://microsoft.github.io/reverse-proxy/)
- [.NET Documentation](https://docs.microsoft.com/dotnet/)
- [Azure Bicep Documentation](https://learn.microsoft.com/azure/azure-resource-manager/bicep/)
- [Application Insights Documentation](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)

## 🙋 Support

For questions about this project:
- Review the documentation in `.github/copilot/`
- Check the existing README files in subdirectories
- Examine the code examples in the repository

---

**Built with** ❤️ **using .NET 9.0, YARP, Azure Kubernetes Service, and Azure Load Testing**
