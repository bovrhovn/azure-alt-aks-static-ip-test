# Code Exemplars

This document provides examples of well-written code from the project that follow best practices and coding standards.

## Minimal API Design - ALT.Api

### Simple Endpoint with Anonymous Object Response

```csharp
app.MapGet("/", () => $"Hello from {Environment.MachineName} at {DateTime.UtcNow}!");
```

**Best Practices Demonstrated:**
- Concise, readable endpoint definition
- Returns meaningful information (machine name, timestamp)
- Useful for load testing to identify which instance handled the request

### Structured Response Endpoint

```csharp
app.MapGet("/status", () =>
    new
    {
        Status = $"Running at {DateTime.UtcNow}",
        Instance = Environment.MachineName
    });
```

**Best Practices Demonstrated:**
- Returns structured data (anonymous object)
- Provides both status and instance identification
- Consistent response format

### Async Endpoint with Parameters

```csharp
app.MapGet("/pause/{pause}", async (int pause) =>
{
    var timeToWait = TimeSpan.FromSeconds(pause);
    await Task.Delay(timeToWait);
    var result = new
    {
        Status = $"Running at {DateTime.UtcNow}",
        Instance = Environment.MachineName
    };
    return result;
});
```

**Best Practices Demonstrated:**
- Route parameter binding (`{pause}`)
- Async/await pattern for non-blocking operations
- Meaningful variable names (`timeToWait`)
- Useful for testing delayed responses in load testing scenarios

## Service Configuration - Dependency Injection

### Application Insights Setup

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHealthChecks();
builder.Services.AddApplicationInsightsTelemetry();
builder.Logging.AddApplicationInsights();
```

**Best Practices Demonstrated:**
- Service registration in builder phase
- Health checks integration
- Structured logging with Application Insights
- Telemetry collection for monitoring

### Service Provider Validation

```csharp
builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
```

**Best Practices Demonstrated:**
- Validates dependency injection configuration at startup
- Catches configuration errors early
- Prevents runtime DI errors in production

## Health Check Implementation

```csharp
app.MapHealthChecks("/health", new HealthCheckOptions
{
    Predicate = _ => true,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
}).AllowAnonymous();
```

**Best Practices Demonstrated:**
- Standard `/health` endpoint path
- Rich health check response format (HealthChecks.UI)
- Anonymous access for Kubernetes probes
- Comprehensive health status reporting

## YARP Reverse Proxy Configuration

### Reverse Proxy with Request Transforms

```csharp
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(builderContext =>
    {
        builderContext.AddRequestTransform(transformContext =>
        {
            var telemetryClient = transformContext.HttpContext.RequestServices
                .GetRequiredService<TelemetryClient>();
            telemetryClient.TrackTrace(
                $"Proxying request to {transformContext.DestinationPrefix}{transformContext.Path}");
            telemetryClient.TrackEvent("YARP Proxy Request", new Dictionary<string, string>
            {
                { "Path", transformContext.Path },
                { "Destination", transformContext.DestinationPrefix }
            });
            return ValueTask.CompletedTask;
        });
    });
```

**Best Practices Demonstrated:**
- Configuration-driven routing (loaded from appsettings.json)
- Request transformation for telemetry
- Service locator pattern for TelemetryClient
- Custom event tracking with context
- Structured logging with key-value pairs

### YARP Application Setup

```csharp
var app = builder.Build();
app.UseRouting();
app.MapReverseProxy();
```

**Best Practices Demonstrated:**
- Proper middleware ordering
- Routing before reverse proxy
- Clean, minimal configuration

## Diagnostic Endpoint

```csharp
app.MapGet("/envs", () =>
    $"Environment Variables:\n{string.Join("\n", 
        Environment.GetEnvironmentVariables()
            .Cast<DictionaryEntry>()
            .Select(kv => $"{kv.Key}={kv.Value}"))}");
```

**Best Practices Demonstrated:**
- Useful for debugging environment configuration in development
- LINQ for data transformation
- String interpolation and formatting

**⚠️ Security Warning:**
- This endpoint exposes potentially sensitive information
- **Must be removed or secured in production environments**
- Consider protecting with authentication or disabling based on environment
- Alternative: Use conditional compilation or environment-based endpoint registration:
  ```csharp
  if (app.Environment.IsDevelopment())
  {
      app.MapGet("/envs", () => /* ... */);
  }
  ```

## Bicep Infrastructure Templates

### Module Pattern

```bicep
module vnetMod './vnet.bicep' = {
  name: 'vnetDeployment'
  params: {
    vnetName: vnetName
    location: location
  }
}
```

**Best Practices Demonstrated:**
- Modular infrastructure components
- Clear module naming
- Parameter passing between modules
- Reusable infrastructure code

### Output Usage for Module Communication

```bicep
module aksMod './aks.bicep' = {
  name: 'aksDeployment'
  params: {
    aksName: aksName
    location: location
    vnetSubnetId: vnetMod.outputs.aksSubnetId        
    acrName: acrName
  }
}
```

**Best Practices Demonstrated:**
- Modules depend on outputs from other modules
- Clear dependencies between infrastructure components
- Subnet ID passed from VNet module to AKS module

### Secure Parameters

```bicep
@secure()
param adminPassword string
```

**Best Practices Demonstrated:**
- Secure decorator for sensitive data
- Prevents password from appearing in logs or deployment history

## Kubernetes Resource Definitions

### Deployment with Resource Limits

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: yarpdemo
  namespace: alt
spec:
  replicas: 1
  selector:
    matchLabels:
      app: yarpdemo
  template:
    metadata:
      labels:
        app: yarpdemo
    spec:
      containers:
        - name: yarpdemo
          image: altsomanual.azurecr.io/altaks/yarp:latest
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
```

**Best Practices Demonstrated:**
- Explicit namespace declaration
- Resource requests and limits defined
- Readiness probe for zero-downtime deployments
- Consistent labeling strategy
- Health check integration

### Secret-Based Configuration

```yaml
env:
  - name: ApplicationInsights__ConnectionString
    valueFrom:
      secretKeyRef:
        name: yarp
        key: appinsights
  - name: ReverseProxy__Clusters__production-cluster__Destinations__destination-api__Address
    valueFrom:
      secretKeyRef:
        name: yarp
        key: urltoredirect
```

**Best Practices Demonstrated:**
- Sensitive data stored in Kubernetes secrets
- Configuration through environment variables
- ASP.NET Core configuration naming convention
- Hierarchical configuration using double underscores

## PowerShell Script Pattern

### Script with Error Handling (Concept Example)

```powershell
# Install-AZCLI.ps1 pattern
# Prompts for confirmation
# Downloads installer
# Executes installation
# Configures environment
# Logs in to Azure
```

**Best Practices Demonstrated:**
- User confirmation before destructive operations
- Step-by-step execution with feedback
- Post-installation validation
- Environment setup automation

## Anti-Patterns to Avoid

### ❌ Don't: Hardcode Configuration

```csharp
// Bad - hardcoded values
var connectionString = "Server=myserver;Database=mydb;";
```

### ✅ Do: Use Configuration

```csharp
// Good - configuration from appsettings
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
```

### ❌ Don't: Ignore Health Checks

```csharp
// Bad - no health checks
app.Run();
```

### ✅ Do: Implement Health Checks

```csharp
// Good - health checks for container orchestration
builder.Services.AddHealthChecks();
app.MapHealthChecks("/health");
```

### ❌ Don't: Skip Resource Limits

```yaml
# Bad - no resource limits
containers:
  - name: myapp
    image: myimage:latest
```

### ✅ Do: Define Resource Limits

```yaml
# Good - defined limits for predictable behavior
containers:
  - name: myapp
    image: myimage:latest
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
```

## Key Takeaways

1. **Keep it simple**: Minimal APIs for straightforward scenarios
2. **Configure, don't hardcode**: Use configuration files and environment variables
3. **Observability first**: Integrate Application Insights from the start
4. **Health checks everywhere**: Essential for Kubernetes and production readiness
5. **Resource limits**: Always define requests and limits for containers
6. **Security by default**: Use secrets for sensitive data, validate inputs
7. **Modular infrastructure**: Break down Bicep templates into reusable modules
8. **Structured logging**: Use telemetry and custom events for debugging
