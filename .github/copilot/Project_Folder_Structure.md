# Project Folder Structure

## Root Directory Structure

```
azure-alt-aks-static-ip-test/
├── .github/                    # GitHub configuration and documentation
│   ├── agents/                 # GitHub Copilot agent configurations
│   └── copilot/               # Copilot documentation files
├── ALT/                        # Application source code
├── IaC/                        # Infrastructure as Code (Bicep templates)
├── containers/                 # Docker container definitions
├── scripts/                    # PowerShell automation scripts
├── tests/                      # Load testing files
├── yaml/                       # Kubernetes manifests
├── .gitignore                 # Git ignore rules
└── README.md                  # Main project documentation
```

## Detailed Folder Descriptions

### `.github/`
Contains GitHub-specific configuration and documentation.
- **agents/**: Custom agent configurations for GitHub Copilot
  - `readme.agent.md` - Agent for README generation
- **copilot/**: Documentation files for project understanding
  - Architecture, coding standards, technology stack, etc.

### `ALT/` - Application Source Code
Root directory for the .NET solution containing two microservices.

```
ALT/
├── .idea/                      # JetBrains IDE configuration
├── .run/                       # Run configurations
├── ALT.Api/                    # Backend API project
│   ├── ALT.Api.csproj          # Project file
│   ├── Program.cs              # Application entry point
│   ├── appsettings.json        # Configuration (production)
│   ├── appsettings.Development.json  # Configuration (development)
│   └── ALT.Api.http            # HTTP request examples
├── ALT.Yarp/                   # YARP reverse proxy project
│   ├── ALT.Yarp.csproj         # Project file
│   ├── Program.cs              # Application entry point
│   ├── appsettings.json        # Configuration including routing rules
│   ├── appsettings.Development.json  # Development configuration
│   └── ALT.Yarp.http           # HTTP request examples
├── ALT.sln                     # Visual Studio solution file
├── global.json                 # .NET SDK version specification
├── http-client.private.env.json  # HTTP client environment variables
└── README.md                   # Application-specific README
```

#### ALT.Api
- Minimal API implementation
- Health check endpoints
- Application Insights integration
- Test endpoints for load testing

#### ALT.Yarp
- YARP reverse proxy configuration
- Request transformation and telemetry
- Routing to backend services
- Environment variable inspection

### `IaC/` - Infrastructure as Code
Bicep templates for provisioning Azure resources.

```
IaC/
├── main.bicep                  # Main orchestration template
├── main.parameters.json        # Parameter file for deployment
├── acr.bicep                   # Azure Container Registry
├── aks.bicep                   # Azure Kubernetes Service
├── appinsights.bicep           # Application Insights
├── dnszone.bicep               # DNS Zone configuration
├── loadbalancer.bicep          # Load Balancer
├── loadtest.bicep              # Azure Load Testing
├── resource-group.bicep        # Resource Group
├── vmss.bicep                  # Virtual Machine Scale Set
├── vnet.bicep                  # Virtual Network
└── install-docker.sh           # Docker installation script
```

**Purpose**: Each Bicep file represents a modular Azure resource that can be deployed independently or as part of the main orchestration.

### `containers/`
Docker container build contexts and Dockerfiles.

```
containers/
├── ALTAKS-Api/                 # API container context
└── ALTAKS-Yarp/                # YARP container context
```

**Purpose**: Contains Dockerfiles and any additional files needed for building container images.

### `scripts/` - Automation Scripts
PowerShell scripts for setup, deployment, and management.

```
scripts/
├── Install-AZCLI.ps1           # Installs Azure CLI
├── Install-Bicep.ps1           # Installs Bicep CLI
├── Compile-Containers.ps1      # Builds and pushes containers to ACR
├── Create-Resources.ps1        # Creates Azure resources
├── Set-EnvVariables.ps1        # Sets environment variables
├── Add-DirToSystemEnv.ps1      # Adds directory to system PATH
└── README.md                   # Script documentation
```

**Purpose**: Automates common tasks in the development and deployment workflow.

### `tests/`
Load testing configuration and scripts.

```
tests/
└── jmx-to-test-100k.zip        # JMeter test configuration
```

**Purpose**: Contains JMeter test plans and configurations for Azure Load Testing.

### `yaml/` - Kubernetes Manifests
Kubernetes resource definitions for deploying to AKS.

```
yaml/
├── 00-hpa-metrics.yaml         # Metrics server for HPA
├── 01-namespace-creation.yaml  # Namespace definition
├── 02-yarp-secrets.yaml        # Secrets for YARP configuration
├── 03-yarp-deployment.yaml     # YARP deployment and service
├── 04-api-deployment.yaml      # API deployment and service
├── 05-network-policy.yaml      # Network policies
├── 06-ephemeral-pod.yaml       # Ephemeral debugging pod
└── 07-hpa.yaml                 # Horizontal Pod Autoscaler
```

**Purpose**: Defines all Kubernetes resources needed to run the application on AKS. Files are numbered to indicate deployment order.

## File Naming Conventions

### General
- **Lowercase with hyphens**: Kubernetes manifests (e.g., `yarp-deployment.yaml`)
- **PascalCase**: PowerShell scripts (e.g., `Install-AZCLI.ps1`)
- **Lowercase with dots**: Bicep templates (e.g., `main.bicep`)

### Kubernetes Manifests
- **Numbered prefix**: Indicates deployment order (e.g., `01-`, `02-`)
- **Descriptive names**: Clearly indicates the resource type and purpose

### Bicep Files
- **Resource-based naming**: Named after the Azure resource they create (e.g., `aks.bicep`, `vnet.bicep`)

## Key Configuration Files

- **ALT/global.json**: Specifies required .NET SDK version
- **IaC/main.parameters.json**: Infrastructure deployment parameters
- **yaml/02-yarp-secrets.yaml**: Sensitive configuration for applications
- **.gitignore**: Excludes build artifacts, IDE files, and sensitive data
