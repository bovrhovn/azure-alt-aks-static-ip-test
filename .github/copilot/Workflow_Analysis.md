# Workflow Analysis

## Development Workflow

### 1. Local Development Setup

#### Initial Environment Setup
```powershell
# Step 1: Install prerequisites
.\scripts\Install-AZCLI.ps1      # Install Azure CLI
.\scripts\Install-Bicep.ps1      # Install Bicep CLI

# Step 2: Login to Azure
az login

# Step 3: Set environment variables
.\scripts\Set-EnvVariables.ps1

# Step 4: Verify .NET SDK
dotnet --version  # Should be 9.0.x
```

#### Local Code Development
```powershell
# Navigate to solution
cd ALT

# Build solution
dotnet build ALT.sln

# Run API locally
cd ALT.Api
dotnet run

# In another terminal, run YARP
cd ALT.Yarp
dotnet run
```

#### Local Testing
- Use `.http` files to test endpoints
- Verify health checks are working
- Test with different configurations in `appsettings.Development.json`

### 2. Infrastructure Provisioning Workflow

#### Option A: Automated Script
```powershell
# Run the automated resource creation script
.\scripts\Create-Resources.ps1
```

#### Option B: Manual Deployment
```powershell
# Create a resource group (if using resource-group.bicep)
az group create --name <rg-name> --location <location>

# Deploy infrastructure
az deployment sub create \
  --location <location> \
  --template-file ./IaC/main.bicep \
  --parameters ./IaC/main.parameters.json
```

**What Gets Created:**
1. Virtual Network with subnets
2. Azure Container Registry (ACR)
3. Azure Kubernetes Service (AKS) cluster
4. Load Balancer
5. DNS Zone
6. Virtual Machine Scale Set (optional)
7. Azure Load Testing resource
8. Application Insights

**Estimated Time:** 15-20 minutes

### 3. Container Build and Push Workflow

#### Option A: Using Azure Container Registry Tasks
```powershell
.\scripts\Compile-Containers.ps1 `
  -ResourceGroupName "demo-rg" `
  -RegistryName "acr-demo" `
  -FolderName "containers" `
  -TagName "latest" `
  -SourceFolder "src"
```

#### Option B: Manual Docker Build and Push
```bash
# Login to ACR
az acr login --name <acr-name>

# Build and push API container
docker build -t <acr-name>.azurecr.io/altaks/api:latest ./containers/ALTAKS-Api
docker push <acr-name>.azurecr.io/altaks/api:latest

# Build and push YARP container
docker build -t <acr-name>.azurecr.io/altaks/yarp:latest ./containers/ALTAKS-Yarp
docker push <acr-name>.azurecr.io/altaks/yarp:latest
```

**Container Build Process:**
1. Compiles .NET application
2. Creates optimized Docker image
3. Pushes to Azure Container Registry
4. Images are then available for AKS deployment

### 4. Kubernetes Deployment Workflow

#### Prerequisites
```bash
# Get AKS credentials
az aks get-credentials --resource-group <rg-name> --name <aks-name>

# Verify connection
kubectl cluster-info
kubectl get nodes
```

#### Deployment Sequence
The YAML files are numbered to indicate deployment order:

```bash
# Step 1: Create namespace
kubectl apply -f ./yaml/01-namespace-creation.yaml

# Step 2: Create secrets (update with your values first!)
kubectl apply -f ./yaml/02-yarp-secrets.yaml

# Step 3: Deploy YARP reverse proxy
kubectl apply -f ./yaml/03-yarp-deployment.yaml

# Step 4: Deploy API backend
kubectl apply -f ./yaml/04-api-deployment.yaml

# Step 5: Apply network policies
kubectl apply -f ./yaml/05-network-policy.yaml

# Optional: Deploy HPA metrics server
kubectl apply -f ./yaml/00-hpa-metrics.yaml

# Optional: Configure horizontal pod autoscaling
kubectl apply -f ./yaml/07-hpa.yaml

# Optional: Create ephemeral debugging pod
kubectl apply -f ./yaml/06-ephemeral-pod.yaml
```

#### Verification
```bash
# Check all resources in namespace
kubectl get all -n alt

# Check pod status
kubectl get pods -n alt

# Check logs
kubectl logs -n alt deployment/yarpdemo
kubectl logs -n alt deployment/apidemo

# Check services and external IP
kubectl get svc -n alt
```

**Wait for External IP:**
The YARP service uses type LoadBalancer, which provisions an Azure Load Balancer and assigns an external IP. This can take 2-5 minutes.

### 5. Configuration Update Workflow

#### Update Secrets
```bash
# Decode existing secret to see format
kubectl get secret yarp -n alt -o yaml

# Update secret
kubectl delete secret yarp -n alt
kubectl create secret generic yarp -n alt \
  --from-literal=appinsights='<connection-string>' \
  --from-literal=urltoredirect='<api-url>'

# Restart deployments to pick up new secrets
kubectl rollout restart deployment/yarpdemo -n alt
```

#### Update Application Configuration
1. Modify `appsettings.json` locally
2. Rebuild container images
3. Push new images to ACR
4. Update Kubernetes deployment (change image tag or restart)

```bash
# Force pull latest image
kubectl rollout restart deployment/yarpdemo -n alt
kubectl rollout restart deployment/apidemo -n alt
```

### 6. Load Testing Workflow

#### Prepare Load Test
1. Navigate to Azure Portal
2. Go to Azure Load Testing resource
3. Create new test or use existing test

#### Upload Test Configuration
- Upload `tests/jmx-to-test-100k.zip` (JMeter configuration)
- Or create test using Azure Portal UI

#### Configure Test Parameters
- **Target URL**: External IP from `kubectl get svc yarpdemo -n alt`
- **Concurrent Users**: Start with 100, increase gradually
- **Ramp-up Time**: 5-10 minutes
- **Test Duration**: 10-30 minutes
- **Region**: Same as AKS cluster for lowest latency

#### Run Test
1. Start test execution
2. Monitor real-time dashboard
3. Watch Application Insights for detailed telemetry
4. Observe AKS pod scaling (if HPA is configured)

#### Analyze Results
- Response time percentiles (p50, p90, p95, p99)
- Error rate and types
- Throughput (requests/second)
- Resource utilization (CPU, memory)

### 7. Monitoring and Debugging Workflow

#### Check Application Insights
```powershell
# Open Application Insights in Azure Portal
# Navigate to: <resource-group> → <app-insights-name>

# Common queries to run:
# - Failed requests
# - Slow requests
# - Custom events (YARP Proxy Request)
# - Exceptions
# - Live metrics
```

#### Kubernetes Debugging
```bash
# Describe pod for events and status
kubectl describe pod <pod-name> -n alt

# Get recent logs
kubectl logs -n alt <pod-name> --tail=100

# Follow logs in real-time
kubectl logs -n alt <pod-name> -f

# Check resource usage
kubectl top pods -n alt
kubectl top nodes

# Execute command in pod
kubectl exec -it <pod-name> -n alt -- /bin/bash

# Use ephemeral debugging pod
kubectl apply -f ./yaml/06-ephemeral-pod.yaml
kubectl exec -it debug-pod -n alt -- /bin/sh
```

#### Network Debugging
```bash
# Test connectivity from debug pod
kubectl exec -it debug-pod -n alt -- wget -O- http://apidemo:8080/health
kubectl exec -it debug-pod -n alt -- wget -O- http://yarpdemo:8080/health

# Check network policies
kubectl get networkpolicies -n alt
kubectl describe networkpolicy <policy-name> -n alt
```

### 8. Update and Redeployment Workflow

#### Code Changes
```powershell
# 1. Make code changes locally
# 2. Test locally
dotnet run

# 3. Commit changes
git add .
git commit -m "Description of changes"
git push

# 4. Rebuild containers
.\scripts\Compile-Containers.ps1 -TagName "v2"

# 5. Update Kubernetes deployments
kubectl set image deployment/apidemo -n alt \
  apidemo=<acr-name>.azurecr.io/altaks/api:v2

# 6. Check rollout status
kubectl rollout status deployment/apidemo -n alt

# 7. Verify new version
kubectl get pods -n alt
curl http://<external-ip>/status
```

#### Infrastructure Changes
```powershell
# 1. Update Bicep templates
# 2. Validate template
az deployment sub validate \
  --location <location> \
  --template-file ./IaC/main.bicep \
  --parameters ./IaC/main.parameters.json

# 3. Deploy changes
az deployment sub create \
  --location <location> \
  --template-file ./IaC/main.bicep \
  --parameters ./IaC/main.parameters.json
```

### 9. Cleanup Workflow

#### Delete Kubernetes Resources
```bash
# Delete specific resources
kubectl delete -f ./yaml/04-api-deployment.yaml
kubectl delete -f ./yaml/03-yarp-deployment.yaml

# Or delete entire namespace (removes all resources)
kubectl delete namespace alt
```

#### Delete Azure Resources
```powershell
# Delete entire resource group (CAUTION: Deletes everything)
az group delete --name <resource-group-name> --yes --no-wait

# Or delete specific resources
az aks delete --name <aks-name> --resource-group <rg-name> --yes
az acr delete --name <acr-name> --resource-group <rg-name> --yes
```

## Branching Strategy

### Recommended Git Workflow
- **main**: Production-ready code
- **develop**: Integration branch for features
- **feature/***: Individual feature branches
- **hotfix/***: Emergency fixes for production

### Development Process
1. Create feature branch from develop
2. Make changes and commit regularly
3. Test locally and in dev environment
4. Create pull request to develop
5. After review and testing, merge to develop
6. Periodically merge develop to main for releases

## CI/CD Considerations

### Potential GitHub Actions Workflow
```yaml
# .github/workflows/deploy.yml (example)
name: Build and Deploy

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build containers
        run: |
          # Build and push to ACR
      - name: Deploy to AKS
        run: |
          # Update Kubernetes deployments
```

### Automation Opportunities
- Automated building and pushing of containers on commit
- Automated deployment to staging environment
- Automated load testing after deployment
- Automated rollback on failed health checks
- Infrastructure drift detection

## Best Practices

### Development
✅ Test locally before deploying to AKS  
✅ Use feature branches for new development  
✅ Keep commits small and focused  
✅ Update documentation with code changes  

### Deployment
✅ Deploy to dev/test environment first  
✅ Verify health checks before load testing  
✅ Monitor Application Insights during rollouts  
✅ Have rollback plan ready  

### Operations
✅ Monitor resource utilization regularly  
✅ Set up alerts for error rates and latency  
✅ Review Application Insights weekly  
✅ Keep images and dependencies updated  
✅ Document configuration changes  

### Security
✅ Rotate secrets regularly  
✅ Use least privilege access  
✅ Scan container images for vulnerabilities  
✅ Keep AKS and node pools updated  
✅ Review network policies periodically
