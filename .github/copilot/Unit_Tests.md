# Unit Tests

## Testing Overview

Currently, this project focuses on **load testing** and **integration testing** rather than traditional unit tests. The testing strategy emphasizes validating the application's performance and behavior under load conditions in a realistic Azure Kubernetes Service environment.

## Testing Strategy

### Load Testing with Azure Load Testing

The primary testing approach uses **Azure Load Testing** service to simulate concurrent users and measure application performance.

#### Test Configuration
- **Tool**: Azure Load Testing with JMeter
- **Test File**: `tests/jmx-to-test-100k.zip`
- **Purpose**: Simulate high-concurrency scenarios (up to 100,000 concurrent users)
- **Metrics Measured**:
  - Response times
  - Throughput
  - Error rates
  - Resource utilization (CPU, memory)

### Health Check Testing

#### Liveness and Readiness Probes
Every service includes health check endpoints that are automatically tested by Kubernetes:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```

**What's Tested:**
- Service availability
- Dependencies health
- Application startup success

#### Health Check Implementation
```csharp
builder.Services.AddHealthChecks();

app.MapHealthChecks("/health", new HealthCheckOptions
{
    Predicate = _ => true,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
}).AllowAnonymous();
```

**Testing Approach:**
- Kubernetes periodically calls `/health`
- Returns 200 OK when healthy
- Detailed health status in response body
- Kubernetes restarts pods on repeated failures

### Integration Testing

#### API Endpoint Testing
The project includes `.http` files for manual/automated API testing:

- `ALT.Api/ALT.Api.http` - API endpoint tests
- `ALT.Yarp/ALT.Yarp.http` - YARP proxy endpoint tests

**Sample Test Requests:**
```http
### Test root endpoint
GET http://localhost:8080/

### Test status endpoint
GET http://localhost:8080/status

### Test pause endpoint with 5 second delay
GET http://localhost:8080/pause/5

### Test health check
GET http://localhost:8080/health
```

#### Testing Approach
1. Deploy application to AKS
2. Use `.http` files to validate endpoints
3. Run load tests through Azure Load Testing
4. Monitor Application Insights for errors and performance

### Monitoring and Observability Testing

#### Application Insights Integration
Every request is tracked and logged:

```csharp
builder.Services.AddApplicationInsightsTelemetry();
builder.Logging.AddApplicationInsights();
```

**Metrics Tracked:**
- Request duration
- Success/failure rates
- Exception tracking
- Custom events
- Performance counters

**Validation:**
- Check Application Insights dashboard during tests
- Verify telemetry data is being collected
- Validate custom events are logged
- Review traces for proxied requests

### Test Endpoints

#### Delay Testing Endpoint
Special endpoint designed for testing delayed responses:

```csharp
app.MapGet("/pause/{pause}", async (int pause) =>
{
    var timeToWait = TimeSpan.FromSeconds(pause);
    await Task.Delay(timeToWait);
    return new
    {
        Status = $"Running at {DateTime.UtcNow}",
        Instance = Environment.MachineName
    };
});
```

**Purpose:**
- Test timeout handling
- Validate request queuing
- Test connection pool behavior
- Measure impact of slow requests

#### Instance Identification
Endpoints return machine name to verify load balancing:

```csharp
app.MapGet("/", () => $"Hello from {Environment.MachineName} at {DateTime.UtcNow}!");
```

**Testing Purpose:**
- Verify load balancer distribution
- Confirm multiple instances are serving requests
- Validate horizontal pod autoscaling

## Test Execution Workflow

### 1. Pre-Deployment Validation
```powershell
# Build and verify compilation
cd ALT
dotnet build ALT.sln

# Check for compilation errors
# Verify no build warnings
```

### 2. Infrastructure Testing
```powershell
# Deploy infrastructure
az deployment sub create --location <location> --template-file ./IaC/main.bicep

# Verify all resources created successfully
# Check resource group in Azure Portal
```

### 3. Application Deployment Testing
```bash
# Apply Kubernetes manifests in order
kubectl apply -f ./yaml/01-namespace-creation.yaml
kubectl apply -f ./yaml/02-yarp-secrets.yaml
kubectl apply -f ./yaml/03-yarp-deployment.yaml
kubectl apply -f ./yaml/04-api-deployment.yaml

# Verify deployments
kubectl get pods -n alt
kubectl get services -n alt

# Check pod health
kubectl describe pod <pod-name> -n alt
```

### 4. Endpoint Validation
```bash
# Get service external IP
kubectl get svc yarpdemo -n alt

# Test endpoints
curl http://<external-ip>/
curl http://<external-ip>/status
curl http://<external-ip>/health
```

### 5. Load Testing Execution
1. Navigate to Azure Load Testing in Azure Portal
2. Upload JMeter test configuration (`tests/jmx-to-test-100k.zip`)
3. Configure test parameters:
   - Target URL (YARP external IP)
   - Number of concurrent users
   - Ramp-up time
   - Test duration
4. Run load test
5. Monitor real-time metrics
6. Review detailed results after completion

### 6. Post-Test Validation
- Review Application Insights for errors
- Check pod autoscaling behavior
- Verify no pod restarts during test
- Analyze response time distribution
- Check resource utilization metrics

## Testing Best Practices

### For Load Testing
✅ **Do:**
- Start with low concurrent users and ramp up gradually
- Monitor resource utilization (CPU, memory) during tests
- Run tests for sufficient duration to observe steady state
- Test from multiple regions if applicable
- Document test parameters and results

❌ **Don't:**
- Start with maximum load immediately
- Run tests without monitoring
- Ignore error rates in results
- Test without proper resource limits set

### For Health Checks
✅ **Do:**
- Keep health checks lightweight
- Return quickly (< 1 second)
- Check actual dependencies when possible
- Use structured health check responses

❌ **Don't:**
- Perform expensive operations in health checks
- Include long timeouts
- Return success when dependencies are failing
- Skip health check implementation

### For API Testing
✅ **Do:**
- Test all endpoints before load testing
- Validate response formats
- Test error scenarios
- Document expected responses

❌ **Don't:**
- Skip manual testing before automation
- Assume endpoints work without validation
- Ignore error handling

## Future Testing Enhancements

### Recommended Additions

1. **Unit Tests**
   - Add xUnit test project
   - Test business logic in isolation
   - Mock external dependencies
   - Aim for 70%+ code coverage

2. **Integration Tests**
   - Test API contracts
   - Validate YARP routing configuration
   - Test Application Insights integration
   - Database integration tests (if added)

3. **Automated Testing Pipeline**
   - GitHub Actions workflow for tests
   - Automated build and test on PR
   - Automated load test execution
   - Performance regression testing

4. **Contract Testing**
   - API contract validation
   - Schema validation for responses
   - Backward compatibility tests

### Example Unit Test Structure (Future)
```csharp
// Future: ALT.Api.Tests/StatusEndpointTests.cs
public class StatusEndpointTests
{
    [Fact]
    public async Task Status_Endpoint_Returns_200_OK()
    {
        // Arrange
        var factory = new WebApplicationFactory<Program>();
        var client = factory.CreateClient();

        // Act
        var response = await client.GetAsync("/status");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }

    [Fact]
    public async Task Status_Endpoint_Returns_Valid_Json()
    {
        // Arrange
        var factory = new WebApplicationFactory<Program>();
        var client = factory.CreateClient();

        // Act
        var response = await client.GetAsync("/status");
        var content = await response.Content.ReadAsStringAsync();
        var status = JsonSerializer.Deserialize<StatusResponse>(content);

        // Assert
        status.Should().NotBeNull();
        status.Instance.Should().NotBeNullOrEmpty();
    }
}
```

## Monitoring Test Results

### Application Insights Queries

**Average Response Time:**
```kusto
requests
| where timestamp > ago(1h)
| summarize avg(duration) by bin(timestamp, 1m)
| render timechart
```

**Error Rate:**
```kusto
requests
| where timestamp > ago(1h)
| summarize errorRate = countif(success == false) * 100.0 / count() by bin(timestamp, 1m)
| render timechart
```

**Top Slow Requests:**
```kusto
requests
| where timestamp > ago(1h)
| top 20 by duration desc
| project timestamp, name, url, duration, resultCode
```

## Conclusion

While traditional unit tests are not currently implemented, the project employs a comprehensive testing strategy focused on:
- Load and performance testing
- Health check validation
- Integration testing
- Real-time monitoring and observability

This approach is well-suited for cloud-native applications where performance under load and production-like behavior are critical success factors.
