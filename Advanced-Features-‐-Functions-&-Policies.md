# Advanced Usage Guide

This guide covers advanced features introduced in Mythosia.AI v3.0.0, including Function Calling, Policy System, and Enhanced Streaming capabilities.

## Table of Contents
- [[Function Calling](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#function-calling)](#function-calling)
  - [[Basic Function Registration](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#basic-function-registration)](#basic-function-registration)
  - [[Attribute-Based Functions](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#attribute-based-functions)](#attribute-based-functions)
  - [[Function Builder Pattern](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#function-builder-pattern)](#function-builder-pattern)
  - [[Async Functions](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#async-functions)](#async-functions)
  - [[Function Execution Flow](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#function-execution-flow)](#function-execution-flow)
- [[Policy System](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#policy-system)](#policy-system)
  - [[Pre-defined Policies](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#pre-defined-policies)](#pre-defined-policies)
  - [[Custom Policies](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#custom-policies)](#custom-policies)
  - [[Per-Request Overrides](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#per-request-overrides)](#per-request-overrides)
- [[Enhanced Streaming](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#enhanced-streaming)](#enhanced-streaming)
  - [[StreamingContent Structure](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#streamingcontent-structure)](#streamingcontent-structure)
  - [[Stream Options](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#stream-options)](#stream-options)
  - [[Function Streaming](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#function-streaming)](#function-streaming)
- [[Advanced Patterns](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#advanced-patterns)](#advanced-patterns)
- [[Performance Optimization](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#performance-optimization)](#performance-optimization)
- [[Debugging and Monitoring](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#debugging-and-monitoring)](#debugging-and-monitoring)

## Function Calling

Function Calling allows AI models to execute custom code during conversations, enabling dynamic interactions with external systems, calculations, and data retrieval.

### Basic Function Registration

#### Simple Functions

```csharp
// Parameterless function
var service = new ChatGptService(apiKey, httpClient)
    .WithFunction(
        "get_current_time",
        "Gets the current system time",
        () => DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss")
    );

// Single parameter function
service.WithFunction(
    "calculate_square",
    "Calculates the square of a number",
    ("number", "The number to square", required: true),
    (double n) => $"The square of {n} is {n * n}"
);

// Two parameter function
service.WithFunction(
    "add_numbers",
    "Adds two numbers together",
    ("a", "First number", true),
    ("b", "Second number", true),
    (double a, double b) => $"{a} + {b} = {a + b}"
);

// Three parameter function
service.WithFunction(
    "create_meeting",
    "Creates a calendar meeting",
    ("title", "Meeting title", true),
    ("date", "Meeting date", true),
    ("duration", "Duration in minutes", false),
    (string title, string date, int duration = 60) => 
        $"Meeting '{title}' scheduled for {date} ({duration} minutes)"
);
```

#### How It Works

```csharp
// When you ask a question that requires a function:
var response = await service.GetCompletionAsync(
    "What's the square of 15 and what time is it?"
);

// The AI will:
// 1. Recognize it needs to call functions
// 2. Call calculate_square(15)
// 3. Call get_current_time()
// 4. Formulate a natural response using the results
// Output: "The square of 15 is 225, and the current time is 2024-01-15 14:30:45."
```

### Attribute-Based Functions

For cleaner code organization, use attributes to mark methods as AI functions:

```csharp
public class WeatherService
{
    private readonly HttpClient _httpClient;
    
    public WeatherService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }
    
    [AiFunction("get_weather", "Gets the current weather for a city")]
    public async Task<string> GetWeather(
        [AiParameter("City name", required: true)] string city,
        [AiParameter("Country code", required: false)] string country = "US")
    {
        // Call weather API
        var response = await _httpClient.GetStringAsync(
            $"https://api.weather.com/v1/current?city={city}&country={country}"
        );
        return response;
    }
    
    [AiFunction("get_forecast", "Gets weather forecast")]
    public string GetForecast(
        [AiParameter("City name")] string city,
        [AiParameter("Number of days")] int days = 3)
    {
        // Implementation
        return $"Forecast for {city}: Sunny for the next {days} days";
    }
}

// Register all functions from the class
var weatherService = new WeatherService(httpClient);
var aiService = new ChatGptService(apiKey, httpClient)
    .WithFunctions(weatherService);

// For static methods
public static class MathUtils
{
    [AiFunction("factorial", "Calculates factorial of a number")]
    public static string Factorial([AiParameter("Number")] int n)
    {
        long result = 1;
        for (int i = 2; i <= n; i++)
            result *= i;
        return $"{n}! = {result}";
    }
}

// Register static functions
aiService.WithStaticFunctions<MathUtils>();
```

### Function Builder Pattern

For complex functions with detailed configurations:

```csharp
var function = FunctionBuilder.Create("database_query")
    .WithDescription("Executes a database query")
    .AddParameter("query", "string", "SQL query to execute", required: true)
    .AddParameter("database", "string", "Database name", required: true)
    .AddParameter("timeout", "integer", "Query timeout in seconds", required: false, defaultValue: 30)
    .AddEnumParameter("format", "Result format", 
        values: new List<string> { "json", "csv", "xml" },
        required: false,
        defaultValue: "json")
    .WithHandler(async (args) =>
    {
        var query = args["query"].ToString();
        var database = args["database"].ToString();
        var timeout = Convert.ToInt32(args.GetValueOrDefault("timeout", 30));
        var format = args.GetValueOrDefault("format", "json").ToString();
        
        // Execute query
        var result = await ExecuteQueryAsync(query, database, timeout);
        
        // Format result
        return FormatResult(result, format);
    })
    .Build();

service.WithFunction(function);
```

### Async Functions

Support for asynchronous operations:

```csharp
// Async function with single parameter
service.WithFunctionAsync(
    "fetch_url",
    "Fetches content from a URL",
    ("url", "URL to fetch", true),
    async (string url) =>
    {
        using var client = new HttpClient();
        return await client.GetStringAsync(url);
    }
);

// Async function with multiple parameters
service.WithFunctionAsync(
    "send_email",
    "Sends an email",
    ("to", "Recipient email", true),
    ("subject", "Email subject", true),
    ("body", "Email body", true),
    async (string to, string subject, string body) =>
    {
        await EmailService.SendAsync(to, subject, body);
        return $"Email sent to {to}";
    }
);

// Async function with timeout
service.WithFunctionAsync(
    "long_operation",
    "Performs a long-running operation",
    ("data", "Input data", true),
    async (string data) =>
    {
        var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
        try
        {
            var result = await LongRunningTaskAsync(data, cts.Token);
            return $"Operation completed: {result}";
        }
        catch (OperationCanceledException)
        {
            return "Operation timed out after 30 seconds";
        }
    }
);
```

### Function Execution Flow

Understanding how functions are called and processed:

```csharp
// Enable logging to see execution flow
service.DefaultPolicy = new FunctionCallingPolicy
{
    EnableLogging = true
};

// Example conversation
var response = await service.GetCompletionAsync(
    "Get the weather in Tokyo, calculate 15% tip on $85, and send an email to john@example.com"
);

// Execution flow:
// [Round 1/20]
//   AI recognizes multiple function calls needed
//   Executing function: get_weather
//   Arguments: { "city": "Tokyo" }
//   Result: "Tokyo: 18°C, Partly cloudy"
// 
// [Round 2/20]
//   Executing function: calculate_tip
//   Arguments: { "amount": 85, "percentage": 15 }
//   Result: "Tip: $12.75, Total: $97.75"
//
// [Round 3/20]
//   Executing function: send_email
//   Arguments: { "to": "john@example.com", "subject": "Weather Update", "body": "..." }
//   Result: "Email sent"
//
// [Round 4/20]
//   AI formulates final response using all function results
```

## Policy System

The Policy System controls how function calling behaves, including timeouts, retry logic, and execution limits.

### Pre-defined Policies

```csharp
// Fast - for simple, quick operations
service.DefaultPolicy = FunctionCallingPolicy.Fast;
// - MaxRounds: 10
// - TimeoutSeconds: 30
// - MaxConcurrency: 10

// Default - balanced for most use cases
service.DefaultPolicy = FunctionCallingPolicy.Default;
// - MaxRounds: 20
// - TimeoutSeconds: 100
// - MaxConcurrency: 5

// Complex - for operations requiring many steps
service.DefaultPolicy = FunctionCallingPolicy.Complex;
// - MaxRounds: 50
// - TimeoutSeconds: 300
// - MaxConcurrency: 3

// Vision - optimized for image analysis
service.DefaultPolicy = FunctionCallingPolicy.Vision;
// - MaxRounds: 20
// - TimeoutSeconds: 200
// - MaxConcurrency: 3

// Unlimited - use with caution
service.DefaultPolicy = FunctionCallingPolicy.Unlimited;
// - MaxRounds: 100
// - TimeoutSeconds: null (no timeout)
// - MaxConcurrency: 20
```

### Custom Policies

```csharp
// Create custom policy for specific needs
var customPolicy = new FunctionCallingPolicy
{
    MaxRounds = 15,          // Maximum function call iterations
    TimeoutSeconds = 60,     // Total execution timeout
    MaxConcurrency = 8,      // Parallel function execution limit
    EnableLogging = true     // Debug output
};

service.DefaultPolicy = customPolicy;

// Clone and modify existing policy
var modifiedPolicy = FunctionCallingPolicy.Default.Clone();
modifiedPolicy.TimeoutSeconds = 45;
modifiedPolicy.EnableLogging = true;
```

### Per-Request Overrides

Override policies for specific requests without changing defaults:

```csharp
// Method 1: Using WithPolicy
var response = await service
    .WithPolicy(FunctionCallingPolicy.Fast)
    .GetCompletionAsync("Quick calculation");

// Method 2: Using specific overrides
var response = await service
    .WithTimeout(45)
    .WithMaxRounds(5)
    .GetCompletionAsync("Limited operation");

// Method 3: Using MessageBuilder
var response = await service
    .BeginMessage()
    .AddText("Complex analysis")
    .WithPolicy(FunctionCallingPolicy.Complex)
    .SendAsync();

// Method 4: Inline custom policy
var response = await service
    .WithPolicy(new FunctionCallingPolicy 
    { 
        MaxRounds = 3,
        TimeoutSeconds = 10,
        EnableLogging = true 
    })
    .GetCompletionAsync("Restricted operation");
```

## Enhanced Streaming

v3.0.0 introduces structured streaming with metadata support and function execution visibility.

### StreamingContent Structure

```csharp
public class StreamingContent
{
    public string? Content { get; set; }           // Text content
    public StreamingContentType Type { get; set; } // Content type
    public Dictionary<string, object>? Metadata { get; set; } // Additional data
}

public enum StreamingContentType
{
    Text,           // Regular text chunk
    FunctionCall,   // Function is being called
    FunctionResult, // Function execution result
    Status,         // Status update
    Error,          // Error occurred
    Completion      // Stream completed
}
```

### Stream Options

Control what information you receive during streaming:

```csharp
// Pre-defined options
var textOnly = StreamOptions.TextOnlyOptions;     // Fastest, minimal overhead
var withFunctions = StreamOptions.WithFunctions;   // Include function calls
var full = StreamOptions.FullOptions;             // All metadata
var minimal = StreamOptions.Minimal;              // Bare minimum

// Custom options
var customOptions = new StreamOptions()
    .WithMetadata(true)        // Include metadata
    .WithFunctionCalls(true)   // Show function execution
    .WithTokenInfo(true)       // Include token counts
    .AsTextOnly(false);        // Full content types

// Using options
await foreach (var content in service.StreamAsync(message, customOptions))
{
    switch (content.Type)
    {
        case StreamingContentType.Text:
            Console.Write(content.Content);
            break;
            
        case StreamingContentType.FunctionCall:
            Console.WriteLine($"\n[Calling: {content.Metadata["function_name"]}]");
            break;
            
        case StreamingContentType.FunctionResult:
            Console.WriteLine($"[Result: {content.Metadata["status"]}]");
            break;
            
        case StreamingContentType.Completion:
            Console.WriteLine($"\n[Done. Total: {content.Metadata["total_length"]} chars]");
            break;
            
        case StreamingContentType.Error:
            Console.WriteLine($"[Error: {content.Metadata["error"]}]");
            break;
    }
}
```

### Function Streaming

Watch function execution in real-time during streaming:

```csharp
var service = new ChatGptService(apiKey, httpClient)
    .WithFunction("calculate", "Performs calculations",
        ("expression", "Math expression", true),
        (string expr) => $"Result: {Evaluate(expr)}")
    .WithFunction("get_data", "Fetches data",
        ("key", "Data key", true),
        async (string key) => await FetchDataAsync(key));

// Stream with function visibility
var options = StreamOptions.WithFunctions;

await foreach (var content in service.StreamAsync(
    "Calculate 15*23 and get data for user_123", options))
{
    if (content.Type == StreamingContentType.Text)
    {
        // Regular text from AI
        Console.Write(content.Content);
    }
    else if (content.Type == StreamingContentType.FunctionCall)
    {
        // Function being called
        var funcName = content.Metadata["function_name"];
        Console.WriteLine($"\n🔧 Calling function: {funcName}");
    }
    else if (content.Type == StreamingContentType.FunctionResult)
    {
        // Function completed
        var status = content.Metadata["status"];
        var result = content.Metadata.GetValueOrDefault("result", "");
        Console.WriteLine($"✅ Function completed: {status}");
        if (result != null)
            Console.WriteLine($"   Result: {result}");
    }
}
```

## Advanced Patterns

### Multi-Step Data Processing Pipeline

```csharp
public class DataProcessor
{
    private readonly ChatGptService _service;
    
    public DataProcessor(string apiKey)
    {
        _service = new ChatGptService(apiKey, new HttpClient())
            .WithFunction("load_data", "Loads data from source",
                ("source", "Data source", true),
                LoadData)
            .WithFunction("transform_data", "Transforms data",
                ("data", "Input data", true),
                ("format", "Output format", true),
                TransformData)
            .WithFunction("validate_data", "Validates data",
                ("data", "Data to validate", true),
                ValidateData)
            .WithFunction("save_data", "Saves processed data",
                ("data", "Data to save", true),
                ("destination", "Save location", true),
                SaveData);
        
        // Use complex policy for multi-step operations
        _service.DefaultPolicy = FunctionCallingPolicy.Complex;
    }
    
    public async Task<string> ProcessAsync(string instruction)
    {
        // The AI will orchestrate the entire pipeline
        return await _service.GetCompletionAsync(instruction);
    }
    
    // Example usage:
    // "Load data from database, transform to JSON, validate, and save to file"
    // AI will call: load_data -> transform_data -> validate_data -> save_data
}
```

### Conditional Function Execution

```csharp
var service = new ChatGptService(apiKey, httpClient)
    .WithFunction("check_permission", "Checks user permission",
        ("user", "Username", true),
        ("action", "Action to perform", true),
        (string user, string action) => 
        {
            var hasPermission = CheckUserPermission(user, action);
            return hasPermission ? "granted" : "denied";
        })
    .WithFunction("perform_action", "Performs the action",
        ("action", "Action to perform", true),
        (string action) =>
        {
            // This will only be called if permission was granted
            PerformAction(action);
            return $"Action '{action}' completed";
        });

// The AI understands conditional logic
var response = await service.GetCompletionAsync(
    "Check if user 'john' can 'delete_file', and if yes, perform the action"
);
```

### Error Recovery with Functions

```csharp
var service = new ChatGptService(apiKey, httpClient)
    .WithFunction("risky_operation", "Performs risky operation",
        ("input", "Input data", true),
        (string input) =>
        {
            try
            {
                var result = PerformRiskyOperation(input);
                return $"Success: {result}";
            }
            catch (Exception ex)
            {
                return $"Error: {ex.Message}. Please try alternative approach.";
            }
        })
    .WithFunction("safe_alternative", "Safe alternative operation",
        ("input", "Input data", true),
        (string input) => PerformSafeOperation(input));

// AI will automatically use safe_alternative if risky_operation fails
var response = await service.GetCompletionAsync("Process this data safely");
```

### Dynamic Function Registration

```csharp
public class DynamicFunctionService
{
    private readonly ChatGptService _service;
    private readonly Dictionary<string, Delegate> _dynamicFunctions;
    
    public void RegisterFunction(string name, string description, Delegate handler)
    {
        _dynamicFunctions[name] = handler;
        
        var function = FunctionBuilder.Create(name)
            .WithDescription(description)
            .WithHandler(async (args) =>
            {
                var result = _dynamicFunctions[name].DynamicInvoke(
                    args.Values.ToArray()
                );
                
                if (result is Task<string> taskResult)
                    return await taskResult;
                    
                return result?.ToString() ?? "Done";
            })
            .Build();
            
        _service.WithFunction(function);
    }
}
```

## Performance Optimization

### Function Caching

```csharp
public class CachedWeatherService
{
    private readonly MemoryCache _cache = new MemoryCache(new MemoryCacheOptions());
    
    [AiFunction("get_weather_cached", "Gets weather with caching")]
    public async Task<string> GetWeatherCached(
        [AiParameter("City name")] string city)
    {
        var cacheKey = $"weather_{city}";
        
        if (_cache.TryGetValue<string>(cacheKey, out var cached))
            return cached;
        
        var weather = await FetchWeatherAsync(city);
        _cache.Set(cacheKey, weather, TimeSpan.FromMinutes(15));
        
        return weather;
    }
}
```

### Batch Processing

```csharp
var service = new ChatGptService(apiKey, httpClient)
    .WithFunction("batch_process", "Processes multiple items",
        ("items", "Items to process", true),
        async (string itemsJson) =>
        {
            var items = JsonSerializer.Deserialize<List<string>>(itemsJson);
            var results = await Task.WhenAll(
                items.Select(item => ProcessItemAsync(item))
            );
            return JsonSerializer.Serialize(results);
        });

// Set higher concurrency for batch operations
service.DefaultPolicy = new FunctionCallingPolicy
{
    MaxConcurrency = 10,
    TimeoutSeconds = 120
};
```

### Streaming with Buffering

```csharp
// Buffer streamed content for processing
var buffer = new List<string>();
var bufferSize = 10;

await foreach (var content in service.StreamAsync(message))
{
    if (content.Type == StreamingContentType.Text)
    {
        buffer.Add(content.Content);
        
        if (buffer.Count >= bufferSize)
        {
            await ProcessBufferAsync(buffer);
            buffer.Clear();
        }
    }
}

// Process remaining
if (buffer.Count > 0)
    await ProcessBufferAsync(buffer);
```

## Debugging and Monitoring

### Detailed Logging

```csharp
// Enable comprehensive logging
var service = new ChatGptService(apiKey, httpClient)
{
    DefaultPolicy = new FunctionCallingPolicy
    {
        EnableLogging = true
    }
};

// Custom logging implementation
service.WithFunction("logged_function", "Function with custom logging",
    ("input", "Input data", true),
    (string input) =>
    {
        var stopwatch = Stopwatch.StartNew();
        Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] Starting function with: {input}");
        
        try
        {
            var result = ProcessInput(input);
            Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] Completed in {stopwatch.ElapsedMilliseconds}ms");
            return result;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] Error: {ex.Message}");
            throw;
        }
    });
```

### Function Call Metrics

```csharp
public class MetricsCollector
{
    private readonly Dictionary<string, FunctionMetrics> _metrics = new();
    
    public class FunctionMetrics
    {
        public int CallCount { get; set; }
        public long TotalMilliseconds { get; set; }
        public int ErrorCount { get; set; }
        public double AverageMs => CallCount > 0 ? TotalMilliseconds / CallCount : 0;
    }
    
    public Func<string, string> WrapFunction(string name, Func<string, string> function)
    {
        return (input) =>
        {
            var sw = Stopwatch.StartNew();
            try
            {
                var result = function(input);
                RecordSuccess(name, sw.ElapsedMilliseconds);
                return result;
            }
            catch
            {
                RecordError(name, sw.ElapsedMilliseconds);
                throw;
            }
        };
    }
    
    private void RecordSuccess(string name, long ms)
    {
        if (!_metrics.ContainsKey(name))
            _metrics[name] = new FunctionMetrics();
            
        _metrics[name].CallCount++;
        _metrics[name].TotalMilliseconds += ms;
    }
    
    private void RecordError(string name, long ms)
    {
        if (!_metrics.ContainsKey(name))
            _metrics[name] = new FunctionMetrics();
            
        _metrics[name].ErrorCount++;
        _metrics[name].TotalMilliseconds += ms;
    }
    
    public void PrintMetrics()
    {
        foreach (var kvp in _metrics)
        {
            var m = kvp.Value;
            Console.WriteLine($"{kvp.Key}:");
            Console.WriteLine($"  Calls: {m.CallCount}");
            Console.WriteLine($"  Errors: {m.ErrorCount}");
            Console.WriteLine($"  Avg Time: {m.AverageMs:F2}ms");
        }
    }
}
```

### Testing Function Calls

```csharp
[TestClass]
public class FunctionCallingTests
{
    private ChatGptService _service;
    
    [TestInitialize]
    public void Setup()
    {
        _service = new ChatGptService(TestApiKey, new HttpClient())
            .WithFunction("test_function", "Test function",
                ("input", "Test input", true),
                (string input) => $"Processed: {input}");
    }
    
    [TestMethod]
    public async Task TestFunctionIsCalled()
    {
        var response = await _service.GetCompletionAsync(
            "Use test_function with input 'hello'"
        );
        
        Assert.IsTrue(response.Contains("Processed: hello"));
    }
    
    [TestMethod]
    public async Task TestMultipleFunctionCalls()
    {
        _service.WithFunction("add", "Add numbers",
            ("a", "First", true),
            ("b", "Second", true),
            (int a, int b) => $"{a + b}");
            
        var response = await _service.GetCompletionAsync(
            "Calculate 5+3 and 10+7"
        );
        
        Assert.IsTrue(response.Contains("8"));
        Assert.IsTrue(response.Contains("17"));
    }
    
    [TestMethod]
    public async Task TestFunctionTimeout()
    {
        _service.DefaultPolicy = new FunctionCallingPolicy
        {
            TimeoutSeconds = 1
        };
        
        _service.WithFunction("slow_function", "Slow function",
            () => 
            {
                Thread.Sleep(2000);
                return "Done";
            });
            
        await Assert.ThrowsExceptionAsync<AIServiceException>(
            () => _service.GetCompletionAsync("Call slow_function")
        );
    }
}
```

## Tips and Best Practices

### Function Design
1. **Single Responsibility**: Each function should do one thing well
2. **Clear Naming**: Use descriptive names that indicate what the function does
3. **Error Messages**: Return helpful error messages the AI can understand
4. **Idempotency**: Design functions to be safely called multiple times
5. **Validation**: Validate inputs and provide clear feedback on invalid data

### Performance
1. **Use Appropriate Policies**: Fast for simple ops, Complex for multi-step
2. **Cache Results**: Cache expensive operations when possible
3. **Async Operations**: Use async for I/O bound operations
4. **Batch Processing**: Process multiple items together when feasible
5. **Monitor Metrics**: Track function execution times and success rates

### Security
1. **Input Validation**: Always validate and sanitize function inputs
2. **Permission Checks**: Implement authorization for sensitive operations
3. **Rate Limiting**: Prevent abuse with rate limits
4. **Audit Logging**: Log all function executions for security audit
5. **Sandboxing**: Run untrusted code in isolated environments

### Debugging
1. **Enable Logging**: Use `EnableLogging = true` during development
2. **Test Incrementally**: Test functions individually before combining
3. **Mock External Services**: Use mocks for testing external dependencies
4. **Handle Errors Gracefully**: Provide fallback behavior for failures
5. **Monitor Production**: Track function usage and errors in production

## Next Steps

- Review [[Basic Usage](https://claude.ai/chat/Basic-Usage.md)](./Basic-Usage.md) for fundamental features
- Explore [[Complete Examples](https://claude.ai/chat/Examples.md)](./Examples.md) for real-world scenarios
- Check [[API Reference](https://claude.ai/chat/API-Reference.md)](./API-Reference.md) for detailed documentation
- Join our [[Community](https://github.com/AJ-comp/Mythosia)](https://github.com/AJ-comp/Mythosia) for support