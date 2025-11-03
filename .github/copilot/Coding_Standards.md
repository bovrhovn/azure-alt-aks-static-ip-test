# Coding Standards

## General Principles

### Code Quality
- Write clean, readable, and maintainable code
- Follow SOLID principles
- Keep methods small and focused on a single responsibility
- Use meaningful names for variables, methods, and classes
- Avoid code duplication (DRY - Don't Repeat Yourself)

### Documentation
- Document complex logic with clear comments
- Use XML documentation comments for public APIs
- Keep comments up-to-date with code changes
- README files should be present in major directories

## .NET/C# Standards

### Language Version
- Use **C# 12** features (latest with .NET 9.0)
- Leverage modern C# features appropriately:
  - Top-level statements for simple programs
  - Minimal APIs for lightweight endpoints
  - Nullable reference types
  - Pattern matching

### Code Style

#### Naming Conventions
- **PascalCase** for class names, method names, and properties
  - Example: `public class ApplicationService`
  - Example: `public void ProcessRequest()`
- **camelCase** for local variables and parameters
  - Example: `var userId = GetUserId();`
- **PascalCase** for constants
  - Example: `public const int MaxRetryCount = 3;`

#### File Organization
- One class per file (generally)
- File name should match the class name
- Organize using directives alphabetically
- Remove unused using statements

#### Example from ALT.Api
```csharp
using HealthChecks.UI.Client;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.AspNetCore.HttpOverrides;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHealthChecks();
builder.Services.AddApplicationInsightsTelemetry();
```

### ASP.NET Core Patterns

#### Minimal APIs
- Use minimal APIs for simple endpoints
- Keep endpoint logic concise
- Extract complex logic to separate service classes

```csharp
app.MapGet("/status", () =>
    new
    {
        Status = $"Running at {DateTime.UtcNow}",
        Instance = Environment.MachineName
    });
```

#### Dependency Injection
- Register services in the builder configuration phase
- Use constructor injection for dependencies
- Validate service configuration on build:
```csharp
builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
```

#### Configuration
- Use `appsettings.json` for configuration
- Support environment-specific configuration (Development, Production)
- Use strongly-typed configuration objects when appropriate
- Never hardcode sensitive values (use secrets/environment variables)

### Application Insights Integration

#### Logging
- Use structured logging with Application Insights
- Log meaningful events and metrics
- Include context in log messages

#### Custom Events
```csharp
telemetryClient.TrackEvent("YARP Proxy Request", new Dictionary<string, string>
{
    { "Path", transformContext.Path },
    { "Destination", transformContext.DestinationPrefix }
});
```

#### Traces
```csharp
telemetryClient.TrackTrace(
    $"Proxying request to {transformContext.DestinationPrefix}{transformContext.Path}");
```

### Health Checks
- Implement health check endpoints for all services
- Use `/health` as the standard endpoint path
- Include readiness and liveness probes
- Return detailed health information using HealthChecks UI format

```csharp
app.MapHealthChecks("/health", new HealthCheckOptions
{
    Predicate = _ => true,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
}).AllowAnonymous();
```

## Infrastructure as Code (Bicep)

### File Organization
- One resource type per module file
- Use descriptive module names
- Main template orchestrates module deployment

### Naming Conventions
- **camelCase** for parameters and variables
  - Example: `param aksName string`
- **kebab-case** for resource names in Azure
  - Example: `name: 'my-aks-cluster'`

### Parameters
- Define parameters at the top of the file
- Use `@secure()` decorator for sensitive parameters
- Provide default values where appropriate
- Use descriptive parameter names

```bicep
param location string = resourceGroup().location
param aksName string = 'myAks'
@secure()
param adminPassword string
```

### Modularity
- Break down complex deployments into modules
- Use outputs to pass values between modules
- Keep modules reusable

```bicep
module aksMod './aks.bicep' = {
  name: 'aksDeployment'
  params: {
    aksName: aksName
    location: location
  }
}
```

## Kubernetes YAML Standards

### File Naming
- Use numbered prefixes for deployment order (01-, 02-, etc.)
- Use descriptive names indicating resource type
- Example: `03-yarp-deployment.yaml`

### Resource Definitions
- Include API version, kind, metadata, and spec for all resources
- Use meaningful names and labels
- Always specify namespaces explicitly

### Labels and Selectors
- Use consistent labeling:
  - `app`: Application name
  - Add additional labels for filtering and organization

```yaml
metadata:
  labels:
    app: yarpdemo
```

### Resource Limits
- Always define resource requests and limits
- Be conservative with requests, realistic with limits

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

### Health Checks
- Define readinessProbe for all deployments
- Use appropriate initial delay and period values

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```

## PowerShell Standards

### Script Organization
- One script per distinct function
- Use approved verb-noun naming (e.g., `Install-AZCLI.ps1`)
- Include script documentation and parameter descriptions

### Parameters
- Use `[Parameter()]` attributes for script parameters
- Provide help text and examples
- Support common parameters

### Error Handling
- Use try/catch blocks for error-prone operations
- Provide meaningful error messages
- Clean up resources on failure

### Comments
- Add comment-based help at the top of scripts
- Explain complex logic with inline comments
- Document assumptions and prerequisites

## Version Control

### Git Commit Messages
- Use clear, descriptive commit messages
- Start with a verb in imperative mood (Add, Fix, Update, etc.)
- Keep first line under 50 characters
- Add detailed description if needed

### Branching
- Use feature branches for development
- Keep commits atomic and focused
- Squash commits when merging if appropriate

### .gitignore
- Exclude build artifacts (`bin/`, `obj/`)
- Exclude IDE-specific files (`.vs/`, `.idea/`)
- Exclude sensitive files (credentials, local settings)
- Exclude dependencies that can be restored (`node_modules/`)

## Security Best Practices

### Secrets Management
- Never commit secrets to source control
- Use Kubernetes secrets for sensitive configuration
- Use Azure Key Vault for production secrets
- Use environment variables for runtime configuration

### Container Security
- Use minimal base images
- Don't run containers as root
- Scan images for vulnerabilities
- Keep images updated

### API Security
- Validate all input
- Use HTTPS in production
- Implement proper authentication/authorization
- Rate limit public endpoints

## Testing Standards

### Load Testing
- Use realistic test scenarios
- Gradually increase load (ramp-up)
- Monitor resource utilization during tests
- Document test parameters and results

### Health Checks
- Test health endpoints regularly
- Validate readiness vs liveness probes
- Ensure health checks don't impact performance
