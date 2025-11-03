# Copilot Instructions for Azure AKS Load Testing Project

## Project Overview

This repository contains a demonstration project for Azure Load Testing with applications deployed on Azure Kubernetes Service (AKS). The project showcases:

- Cloud-native .NET 9.0 applications
- YARP reverse proxy pattern
- Infrastructure as Code using Bicep
- Kubernetes orchestration
- Azure Load Testing integration
- Application Insights monitoring

## Architecture

The solution consists of two main .NET applications:

1. **ALT.Yarp** - A reverse proxy built with YARP (Yet Another Reverse Proxy) that routes traffic to backend services and tracks telemetry
2. **ALT.Api** - A minimal API backend that provides test endpoints for load testing scenarios

Both applications are containerized, deployed to AKS, and instrumented with Application Insights for observability.

## Working with This Repository

### Understanding the Codebase

When providing assistance with this codebase:

1. **Review Documentation First**: Check the `.github/copilot/` directory for detailed documentation on:
   - Architecture patterns used in the project
   - Technology stack and versions
   - Coding standards and conventions
   - Project structure and organization
   - Testing strategies
   - Development workflows

2. **Follow Established Patterns**: 
   - Use minimal APIs for simple endpoints
   - Implement health checks for all services
   - Configure Application Insights for observability
   - Define resource limits for Kubernetes deployments
   - Use Bicep modules for infrastructure components

3. **Maintain Consistency**:
   - Follow C# naming conventions (PascalCase for classes, camelCase for variables)
   - Use the existing project structure
   - Keep Kubernetes manifests numbered for deployment order
   - Follow PowerShell verb-noun naming for scripts

### Key Technologies

- **.NET 9.0** - Primary development framework
- **YARP** - Reverse proxy middleware
- **Azure Kubernetes Service** - Container orchestration
- **Azure Bicep** - Infrastructure as Code
- **Application Insights** - Monitoring and telemetry
- **PowerShell** - Automation scripting

### Common Tasks

#### Adding New API Endpoints

When adding endpoints to ALT.Api or ALT.Yarp:
- Use minimal API syntax (`app.MapGet()`, `app.MapPost()`, etc.)
- Include appropriate logging/telemetry
- Add health checks if introducing dependencies
- Test locally before containerizing
- Update `.http` files with new endpoint examples

Example:
```csharp
app.MapGet("/new-endpoint", () => 
{
    // Implementation
    return Results.Ok(new { message = "Success" });
});
```

#### Modifying Infrastructure

When updating Bicep templates:
- Keep modules focused on single resource types
- Use parameters for configurable values
- Mark sensitive parameters with `@secure()`
- Update `main.bicep` if adding new modules
- Test deployments in a dev environment first

#### Updating Kubernetes Deployments

When modifying Kubernetes manifests:
- Maintain the numbered prefix system
- Always specify resource requests and limits
- Include readiness probes for new deployments
- Use the `alt` namespace consistently
- Store sensitive data in Kubernetes secrets

### Code Quality Standards

#### For C# Code
- Enable nullable reference types
- Use `async`/`await` for I/O operations
- Validate service configuration on build
- Implement proper error handling
- Add XML documentation for public APIs

#### For Infrastructure Code
- Use Bicep modules for reusability
- Provide default values where sensible
- Use outputs to share values between modules
- Follow Azure naming conventions
- Document parameter purposes

#### For Kubernetes Manifests
- Define both requests and limits
- Use health checks (readiness/liveness)
- Apply labels for organization
- Namespace resources explicitly
- Version container images explicitly

### Security Considerations

When making changes:
- ✅ Store secrets in Kubernetes secrets or Azure Key Vault
- ✅ Use managed identities where possible
- ✅ Apply network policies to control traffic
- ✅ Scan container images for vulnerabilities
- ❌ Never commit credentials or connection strings
- ❌ Don't expose sensitive endpoints publicly
- ❌ Avoid running containers as root

### Testing Guidance

Before suggesting changes:
- Ensure health check endpoints remain functional
- Verify Application Insights integration works
- Confirm resource limits are appropriate
- Test locally when possible
- Consider impact on load testing scenarios

### Helpful Context

#### Application Insights Usage
Both applications extensively use Application Insights:
- Request tracking is automatic
- Custom events use `TrackEvent()`
- Traces use `TrackTrace()`
- All telemetry includes relevant context

#### YARP Configuration
YARP routing is configured in `appsettings.json`:
- Routes defined under `ReverseProxy` section
- Clusters define destination services
- Transforms add telemetry tracking
- Configuration can be overridden via environment variables

#### Kubernetes Patterns
The project uses standard Kubernetes patterns:
- Deployments for stateless applications
- Services for network access
- Secrets for sensitive configuration
- ConfigMaps for non-sensitive configuration
- HPA for automatic scaling

### Documentation Updates

When making significant changes:
- Update relevant documentation in `.github/copilot/`
- Update README files in affected directories
- Keep code comments current
- Update `.http` files with new endpoints
- Document breaking changes clearly

### Common Pitfalls to Avoid

1. **Hardcoding values**: Always use configuration or environment variables
2. **Skipping health checks**: Every service should have a `/health` endpoint
3. **Missing resource limits**: All containers need requests and limits defined
4. **Ignoring telemetry**: Use Application Insights for observability
5. **Breaking deployment order**: Respect the numbered sequence in YAML files
6. **Local-only testing**: Always test in AKS before considering complete

### Getting Help

For questions about:
- **Architecture**: Review `.github/copilot/Architecture.md`
- **Coding standards**: Check `.github/copilot/Coding_Standards.md`
- **Project structure**: See `.github/copilot/Project_Folder_Structure.md`
- **Testing**: Read `.github/copilot/Unit_Tests.md`
- **Workflows**: Consult `.github/copilot/Workflow_Analysis.md`
- **Examples**: Reference `.github/copilot/Code_Exemplars.md`
- **Technology details**: Review `.github/copilot/Technology_Stack.md`

## Assistance Priorities

When helping with this codebase, prioritize:

1. **Correctness**: Ensure solutions work in the AKS environment
2. **Performance**: Consider load testing scenarios and scalability
3. **Observability**: Maintain telemetry and monitoring capabilities
4. **Security**: Follow security best practices
5. **Maintainability**: Write clear, documented, and consistent code
6. **Cloud-native patterns**: Leverage Kubernetes and Azure features appropriately

## Project-Specific Conventions

- **Namespace**: Use `alt` for Kubernetes resources
- **Container registry**: Images are stored in Azure Container Registry
- **Monitoring**: Application Insights is the primary observability tool
- **Secrets**: Use Kubernetes secrets for deployment-specific configuration
- **Scaling**: Horizontal Pod Autoscaler for automatic scaling
- **Load testing**: Azure Load Testing with JMeter configurations

Remember: This is a demonstration project focused on load testing scenarios. Solutions should be practical, observable, and scalable.
