# Technology Stack

## Primary Technologies

### Backend Framework
- **.NET 9.0** - Modern, high-performance framework for building web applications and services
  - ASP.NET Core for web APIs
  - YARP (Yet Another Reverse Proxy) for reverse proxy functionality

### Cloud Platform
- **Microsoft Azure** - Primary cloud infrastructure provider
  - Azure Kubernetes Service (AKS) - Container orchestration
  - Azure Container Registry (ACR) - Docker image storage
  - Azure Load Testing - Performance and load testing service
  - Azure Application Insights - Application performance monitoring and telemetry

### Infrastructure as Code
- **Bicep** - Domain-specific language for deploying Azure resources
  - Version: Latest stable version
  - Modules for VNet, AKS, ACR, Load Balancer, DNS, VMSS, and Application Insights

### Container Orchestration
- **Kubernetes** - Container orchestration platform
  - Deployments, Services, Namespaces
  - Horizontal Pod Autoscaler (HPA)
  - Network Policies
  - ConfigMaps and Secrets management

### Containerization
- **Docker** - Container runtime and image building
  - Multi-stage builds for optimized images
  - Azure Container Registry Tasks for remote builds

### Scripting and Automation
- **PowerShell** - Primary scripting language for automation
  - Resource provisioning scripts
  - Container compilation and deployment
  - Environment variable management

### Development Tools
- **Azure CLI** - Command-line tool for Azure resource management
- **kubectl** - Kubernetes command-line tool
- **Bicep CLI** - For compiling and deploying Bicep templates

### Monitoring and Observability
- **Application Insights** - Distributed tracing and telemetry
  - Custom events and traces
  - Health checks monitoring
  - Performance metrics collection

### NuGet Packages (Key Dependencies)
- `Microsoft.ApplicationInsights.AspNetCore` - Application Insights integration
- `AspNetCore.HealthChecks.UI.Client` - Health check endpoints
- `Yarp.ReverseProxy` - Reverse proxy middleware
- `Microsoft.AspNetCore.HttpOverrides` - Forwarded headers support

### Version Control
- **Git** - Source control management
- **GitHub** - Repository hosting

## Development Environment Requirements

### Required Software
1. .NET SDK 9.0
2. Azure CLI
3. Bicep CLI
4. Docker
5. PowerShell (Core or Windows PowerShell)
6. kubectl (Kubernetes CLI)

### Optional Tools
- Visual Studio or Visual Studio Code
- Azure Portal access
- JMeter (for load testing)

## Target Runtime
- **Linux containers** on Azure Kubernetes Service
- **.NET 9.0 runtime**
- **Kubernetes 1.x** (AKS managed version)
