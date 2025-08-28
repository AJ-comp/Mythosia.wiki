<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Basic Usage Guide</h1>
<p>This guide covers the fundamental features of Mythosia.AI library for working with various AI providers.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#installation">Installation</a></li>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#quick-start">Quick Start</a></li>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#text-completions">Text Completions</a></li>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#streaming-responses">Streaming Responses</a></li>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#multimodal-vision">Multimodal (Vision)</a></li>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#conversation-management">Conversation Management</a></li>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#provider-specific-features">Provider-Specific Features</a></li>
</ul>
<h2>Installation</h2>
<pre><code class="language-bash">dotnet add package Mythosia.AI
</code></pre>
<p>For advanced LINQ operations with streams:</p>
<pre><code class="language-bash">dotnet add package System.Linq.Async
</code></pre>
<h3>Required Using Statements</h3>
<pre><code class="language-csharp">// Core functionality
using Mythosia.AI;
using Mythosia.AI.Services;

// For MessageBuilder
using Mythosia.AI.Builders;

// For extension methods (IMPORTANT!)
using Mythosia.AI.Extensions;

// For models and enums
using Mythosia.AI.Models.Enums;
</code></pre>
<h2>Quick Start</h2>
<h3>Creating a Service Instance</h3>
<pre><code class="language-csharp">using var httpClient = new HttpClient();

// OpenAI
var gptService = new ChatGptService("your-api-key", httpClient);

// Anthropic Claude
var claudeService = new ClaudeService("your-api-key", httpClient);

// Google Gemini
var geminiService = new GeminiService("your-api-key", httpClient);

// DeepSeek
var deepSeekService = new DeepSeekService("your-api-key", httpClient);

// Perplexity Sonar
var sonarService = new SonarService("your-api-key", httpClient);
</code></pre>
<h2>Text Completions</h2>
<h3>Simple Completion</h3>
<pre><code class="language-csharp">// Basic question-answer
string response = await aiService.GetCompletionAsync("What is artificial intelligence?");
Console.WriteLine(response);
</code></pre>
<h3>Conversation with Context</h3>
<pre><code class="language-csharp">// First message
await aiService.GetCompletionAsync("My name is John");

// Second message - AI remembers context
await aiService.GetCompletionAsync("What's my name?");
// Response: "Your name is John"
</code></pre>
<h3>One-off Queries (No History)</h3>
<pre><code class="language-csharp">// These methods don't affect conversation history
string answer = await aiService.AskOnceAsync("What's 2+2?");

// Or using extension method
string response = await aiService
    .WithStatelessMode()
    .GetCompletionAsync("Quick question");
</code></pre>
<h2>Streaming Responses</h2>
<h3>Basic Streaming</h3>
<pre><code class="language-csharp">// Modern IAsyncEnumerable approach
await foreach (var chunk in aiService.StreamAsync("Explain quantum computing"))
{
    Console.Write(chunk);
}
</code></pre>
<h3>Streaming with Cancellation</h3>
<pre><code class="language-csharp">var cts = new CancellationTokenSource();

await foreach (var chunk in aiService.StreamAsync("Long explanation", cts.Token))
{
    Console.Write(chunk);
    
    // Cancel if certain condition is met
    if (chunk.Contains("enough"))
    {
        cts.Cancel();
        break;
    }
}
</code></pre>
<h3>Callback-based Streaming (Legacy)</h3>
<pre><code class="language-csharp">// Still supported for backward compatibility
await aiService.StreamCompletionAsync("Explain AI", 
    chunk =&gt; Console.Write(chunk));

// With async callback
await aiService.StreamCompletionAsync("Explain ML",
    async chunk =&gt; 
    {
        await ProcessChunkAsync(chunk);
    });
</code></pre>
<h3>One-off Streaming</h3>
<pre><code class="language-csharp">// Stream without saving to history
await foreach (var chunk in aiService.StreamOnceAsync("Quick streaming question"))
{
    Console.Write(chunk);
}
</code></pre>
<h3>Advanced Streaming with LINQ</h3>
<pre><code class="language-csharp">// Requires: System.Linq.Async package

// Take first 100 chunks
var limited = await aiService
    .StreamAsync("Tell a story")
    .Take(100)
    .ToListAsync();

// Filter non-empty chunks
await foreach (var chunk in aiService
    .StreamAsync("Explain")
    .Where(c =&gt; !string.IsNullOrWhiteSpace(c)))
{
    ProcessChunk(chunk);
}

// Collect complete response
var fullResponse = await aiService
    .StreamAsync("Explain AI")
    .ToListAsync()
    .ContinueWith(t =&gt; string.Concat(t.Result));
</code></pre>
<h2>Multimodal (Vision)</h2>
<h3>Image Analysis</h3>
<pre><code class="language-csharp">// Analyze image from file
var description = await aiService.GetCompletionWithImageAsync(
    "What's in this image?",
    "photo.jpg"
);

// Analyze from URL
var analysis = await aiService.GetCompletionWithImageUrlAsync(
    "Describe this painting",
    "https://example.com/image.jpg"
);
</code></pre>
<h3>Using MessageBuilder for Complex Messages</h3>
<pre><code class="language-csharp">// Single image with text
var response = await aiService
    .BeginMessage()
    .AddText("What are the main objects in this image?")
    .AddImage("photo.jpg")
    .SendAsync();

// Multiple images
var comparison = await aiService
    .BeginMessage()
    .AddText("Compare these two images:")
    .AddImage("before.jpg")
    .AddImage("after.jpg")
    .SendAsync();

// With high detail mode
var detailed = await aiService
    .BeginMessage()
    .AddText("Analyze this technical diagram")
    .AddImage("diagram.png")
    .WithHighDetail()
    .SendAsync();
</code></pre>
<h3>Streaming with Images</h3>
<pre><code class="language-csharp">await foreach (var chunk in aiService
    .BeginMessage()
    .AddText("Describe this artwork in detail")
    .AddImage("painting.jpg")
    .StreamAsync())
{
    Console.Write(chunk);
}
</code></pre>
<h2>Conversation Management</h2>
<h3>Managing Chat History</h3>
<pre><code class="language-csharp">// Start new conversation (clear history)
aiService.StartNewConversation();

// Start with different model
aiService.StartNewConversation(AIModel.Claude3_5Sonnet241022);

// Switch model mid-conversation
aiService.SwitchModel(AIModel.Gpt4o241120);

// Get last assistant response
string lastResponse = aiService.GetLastAssistantResponse();

// Get conversation summary
string summary = aiService.GetConversationSummary();

// Remove last message
aiService.ActivateChat.RemoveLastMessage();

// Clear all messages
aiService.ActivateChat.ClearMessages();
</code></pre>
<h3>Retry Mechanism</h3>
<pre><code class="language-csharp">// Send initial message
await aiService.GetCompletionAsync("Explain quantum entanglement");

// If response is not satisfactory, retry
var betterResponse = await aiService.RetryLastMessageAsync();
</code></pre>
<h3>Managing Multiple Chats</h3>
<pre><code class="language-csharp">// Create new chat
var newChat = new ChatBlock(AIModel.Gpt4oLatest)
{
    SystemMessage = "You are a coding assistant",
    Temperature = 0.3f
};
aiService.AddNewChat(newChat);

// Switch between chats
aiService.SetActivateChat(chatBlockId);

// Access all chats
var allChats = aiService.ChatRequests;
</code></pre>
<h2>Configuration</h2>
<h3>System Messages</h3>
<pre><code class="language-csharp">// Set system message for behavior
aiService.WithSystemMessage("You are a helpful coding assistant that explains concepts clearly");

// Or directly
aiService.ActivateChat.SystemMessage = "You are a professional translator";
</code></pre>
<h3>Temperature and Creativity</h3>
<pre><code class="language-csharp">// Temperature controls randomness (0.0 = deterministic, 2.0 = very creative)
aiService.WithTemperature(0.7f);

// Or use Claude's presets
if (aiService is ClaudeService claude)
{
    claude.WithTemperaturePreset(TemperaturePreset.Creative);
    // Options: Deterministic, Analytical, Factual, Balanced, Creative, VeryCreative
}
</code></pre>
<h3>Token Limits</h3>
<pre><code class="language-csharp">// Set maximum tokens for response
aiService.WithMaxTokens(2000);

// Check current token count
uint tokens = await aiService.GetInputTokenCountAsync();
Console.WriteLine($"Current conversation uses {tokens} tokens");

// Check tokens for specific prompt
uint promptTokens = await aiService.GetInputTokenCountAsync("Long prompt text...");
</code></pre>
<h3>Other Parameters</h3>
<pre><code class="language-csharp">// Configure all parameters
aiService.ActivateChat.Temperature = 0.7f;
aiService.ActivateChat.TopP = 0.9f;
aiService.ActivateChat.MaxTokens = 4096;
aiService.ActivateChat.FrequencyPenalty = 0.5f;
aiService.ActivateChat.PresencePenalty = 0.5f;
aiService.ActivateChat.MaxMessageCount = 20; // Keep last 20 messages

// Method chaining
aiService
    .WithSystemMessage("You are helpful")
    .WithTemperature(0.8f)
    .WithMaxTokens(1000)
    .WithStatelessMode(false);
</code></pre>
<h2>Provider-Specific Features</h2>
<h3>OpenAI GPT</h3>
<pre><code class="language-csharp">var gptService = new ChatGptService(apiKey, httpClient);

// Image Generation
byte[] imageData = await gptService.GenerateImageAsync(
    "A futuristic city at sunset",
    "1024x1024"
);
File.WriteAllBytes("generated.png", imageData);

// Image URL Generation
string imageUrl = await gptService.GenerateImageUrlAsync(
    "A serene mountain landscape",
    "1792x1024"
);

// Text-to-Speech
byte[] audioData = await gptService.GetSpeechAsync(
    "Hello, this is a test.", 
    voice: "alloy",  // Options: alloy, echo, fable, onyx, nova, shimmer
    model: "tts-1"   // Or "tts-1-hd" for higher quality
);
File.WriteAllBytes("speech.mp3", audioData);

// Speech-to-Text (Whisper)
byte[] audioFile = File.ReadAllBytes("recording.mp3");
string transcription = await gptService.TranscribeAudioAsync(
    audioFile,
    "recording.mp3",
    language: "en"
);
</code></pre>
<h3>Anthropic Claude</h3>
<pre><code class="language-csharp">var claudeService = new ClaudeService(apiKey, httpClient);

// Claude-specific parameters
claudeService.WithTemperaturePreset(TemperaturePreset.Analytical);

// Download and analyze image (Claude requires base64)
var message = await claudeService.CreateMessageWithImageUrl(
    "Analyze this chart",
    "https://example.com/chart.png"
);
var response = await claudeService.GetCompletionAsync(message);
</code></pre>
<h3>Google Gemini</h3>
<pre><code class="language-csharp">var geminiService = new GeminiService(apiKey, httpClient);

// Safety settings
geminiService.WithSafetyThreshold("BLOCK_ONLY_HIGH");

// Vision models
geminiService.ActivateChat.ChangeModel(AIModel.GeminiProVision);
</code></pre>
<h3>DeepSeek</h3>
<pre><code class="language-csharp">var deepSeekService = new DeepSeekService(apiKey, httpClient);

// Use Reasoner model for complex tasks
deepSeekService.UseReasonerModel();

// Code generation mode
deepSeekService.WithCodeGenerationMode("python");

// Math mode with Chain of Thought
deepSeekService.WithMathMode();
var solution = await deepSeekService.GetCompletionWithCoTAsync(
    "Solve: 2x^2 + 5x - 3 = 0"
);
</code></pre>
<h3>Perplexity Sonar</h3>
<pre><code class="language-csharp">var sonarService = new SonarService(apiKey, httpClient);

// Web search with citations
var searchResult = await sonarService.GetCompletionWithSearchAsync(
    "Latest developments in quantum computing",
    domainFilter: new[] { "arxiv.org", "nature.com" },
    recencyFilter: "month"
);

// Access citations
foreach (var citation in searchResult.Citations)
{
    Console.WriteLine($"- {citation.Title}: {citation.Url}");
    Console.WriteLine($"  {citation.Snippet}");
}

// Use enhanced models
sonarService.UseSonarPro();        // Better quality
sonarService.UseSonarReasoning();  // Complex reasoning
</code></pre>
<h2>Stateless Mode</h2>
<pre><code class="language-csharp">// Enable stateless mode globally
aiService.StatelessMode = true;

// Now each request is independent
await aiService.GetCompletionAsync("First query");  // No history saved
await aiService.GetCompletionAsync("Second query"); // Doesn't know about first

// Disable for normal conversation
aiService.StatelessMode = false;
</code></pre>
<h2>Error Handling</h2>
<pre><code class="language-csharp">try
{
    var response = await aiService.GetCompletionAsync(message);
}
catch (MultimodalNotSupportedException ex)
{
    Console.WriteLine($"Service {ex.ServiceName} doesn't support {ex.RequestedFeature}");
}
catch (TokenLimitExceededException ex)
{
    Console.WriteLine($"Token limit exceeded: {ex.RequestedTokens} &gt; {ex.MaxTokens}");
    // Reduce message history
    aiService.ActivateChat.MaxMessageCount = 10;
}
catch (RateLimitExceededException ex)
{
    Console.WriteLine($"Rate limit hit. Retry after: {ex.RetryAfter}");
    await Task.Delay(ex.RetryAfter ?? TimeSpan.FromSeconds(60));
}
catch (AuthenticationException ex)
{
    Console.WriteLine($"Authentication failed for {ex.ServiceName}");
}
catch (AIServiceException ex)
{
    Console.WriteLine($"API Error: {ex.Message}");
    Console.WriteLine($"Details: {ex.ErrorDetails}");
}
</code></pre>
<h2>Model Support Matrix</h2>

Feature | GPT-4o | GPT-5 | Claude 3/4 | Gemini | DeepSeek | Sonar
-- | -- | -- | -- | -- | -- | --
Text | ✅ | ✅ | ✅ | ✅ | ✅ | ✅
Vision | ✅ | ✅ | ✅ | ✅ | ❌ | ❌
Audio | ✅ | ✅ | ❌ | ❌ | ❌ | ❌
Image Gen | ✅ | ✅ | ❌ | ❌ | ❌ | ❌
Web Search | ❌ | ❌ | ❌ | ❌ | ❌ | ✅
Streaming | ✅ | ⚠️* | ✅ | ✅ | ✅ | ✅


<p>*GPT-5 streaming is limited in current implementation</p>
<h2>Available Models</h2>
<h3>OpenAI</h3>
<ul>
<li>GPT-5 Series: <code>Gpt5</code>, <code>Gpt5Mini</code>, <code>Gpt5Nano</code>, <code>Gpt5ChatLatest</code></li>
<li>GPT-4.1 Series: <code>Gpt4_1</code>, <code>Gpt4_1Mini</code>, <code>Gpt4_1Nano</code></li>
<li>GPT-4o Series: <code>Gpt4oLatest</code>, <code>Gpt4o</code>, <code>Gpt4o241120</code>, <code>Gpt4o240806</code>, <code>Gpt4oMini</code></li>
<li>o3 Series: <code>o3_pro</code>, <code>o3</code>, <code>o3_mini</code></li>
</ul>
<h3>Anthropic</h3>
<ul>
<li>Claude 4: <code>ClaudeOpus4_1_250805</code>, <code>ClaudeOpus4_250514</code>, <code>ClaudeSonnet4_250514</code></li>
<li>Claude 3.7: <code>Claude3_7SonnetLatest</code></li>
<li>Claude 3.5: <code>Claude3_5Sonnet241022</code>, <code>Claude3_5Haiku241022</code></li>
<li>Claude 3: <code>Claude3Opus240229</code>, <code>Claude3Haiku240307</code></li>
</ul>
<h3>Google</h3>
<ul>
<li>Gemini 2.5: <code>Gemini2_5Pro</code>, <code>Gemini2_5Flash</code>, <code>Gemini2_5FlashLite</code></li>
<li>Gemini 2.0: <code>Gemini2_0Flash</code></li>
<li>Gemini 1.5: <code>Gemini1_5Pro</code>, <code>Gemini1_5Flash</code></li>
<li>Legacy: <code>GeminiPro</code>, <code>GeminiProVision</code></li>
</ul>
<h3>DeepSeek</h3>
<ul>
<li><code>DeepSeekChat</code>, <code>DeepSeekReasoner</code></li>
</ul>
<h3>Perplexity</h3>
<ul>
<li><code>PerplexitySonar</code>, <code>PerplexitySonarPro</code>, <code>PerplexitySonarReasoning</code></li>
</ul>
<h2>Static Helper Methods</h2>
<pre><code class="language-csharp">// Quick one-off queries without managing service instances
var answer = await AIService.QuickAskAsync(
    apiKey, 
    "What's the capital of France?",
    AIModel.Gpt4oMini
);

// Quick image analysis
var description = await AIService.QuickAskWithImageAsync(
    apiKey,
    "Describe this image",
    "image.jpg",
    AIModel.Gpt4o240806
);
</code></pre>
<h2>Tips and Best Practices</h2>
<ol>
<li><strong>Reuse HttpClient</strong>: Always reuse HttpClient instances for better performance</li>
<li><strong>Monitor Tokens</strong>: Keep track of token usage to manage costs</li>
<li><strong>Use Streaming</strong>: For long responses, streaming provides better user experience</li>
<li><strong>Handle Errors</strong>: Always wrap API calls in try-catch blocks</li>
<li><strong>Choose Right Model</strong>: Use smaller models for simple tasks, larger for complex ones</li>
<li><strong>Stateless for Independent Queries</strong>: Use stateless mode for queries that don't need context</li>
<li><strong>System Messages</strong>: Use clear system messages to guide AI behavior</li>
<li><strong>Temperature Settings</strong>: Lower for factual tasks, higher for creative ones</li>
</ol>
<h2>Common Patterns</h2>
<h3>Q&amp;A Bot</h3>
<pre><code class="language-csharp">var bot = new ChatGptService(apiKey, httpClient)
    .WithSystemMessage("You are a helpful Q&amp;A bot. Provide concise, accurate answers.")
    .WithTemperature(0.3f)
    .WithMaxTokens(500);

while (true)
{
    Console.Write("You: ");
    var question = Console.ReadLine();
    if (question == "exit") break;
    
    var answer = await bot.GetCompletionAsync(question);
    Console.WriteLine($"Bot: {answer}\n");
}
</code></pre>
<h3>Document Analyzer</h3>
<pre><code class="language-csharp">var analyzer = new ClaudeService(apiKey, httpClient)
    .WithSystemMessage("You are a document analyst. Extract key information and summarize.");

// Analyze multiple images
var analysis = await analyzer
    .BeginMessage()
    .AddText("Analyze these document pages and extract key points:")
    .AddImage("page1.jpg")
    .AddImage("page2.jpg")
    .AddImage("page3.jpg")
    .SendAsync();
</code></pre>
<h3>Translation Service</h3>
<pre><code class="language-csharp">var translator = new GeminiService(apiKey, httpClient)
    .WithSystemMessage("You are a professional translator. Preserve tone and context.")
    .WithTemperature(0.3f);

async Task&lt;string&gt; TranslateAsync(string text, string targetLanguage)
{
    return await translator.AskOnceAsync(
        $"Translate to {targetLanguage}: {text}"
    );
}
</code></pre>
<h2>Next Steps</h2>
<ul>
<li>Learn about <a href="https://claude.ai/chat/Function-Calling.md">Function Calling</a> (v3.0.0 feature)</li>
<li>Explore <a href="https://claude.ai/chat/Advanced-Streaming.md">Advanced Streaming</a></li>
<li>Understand <a href="https://claude.ai/chat/Policy-System.md">Policy System</a></li>
<li>See <a href="https://claude.ai/chat/Examples.md">Complete Examples</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Basic Usage Guide

This guide covers the fundamental features of Mythosia.AI library for working with various AI providers.

## Table of Contents
- [[Installation](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#installation)](#installation)
- [[Quick Start](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#quick-start)](#quick-start)
- [[Text Completions](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#text-completions)](#text-completions)
- [[Streaming Responses](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#streaming-responses)](#streaming-responses)
- [[Multimodal (Vision)](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#multimodal-vision)](#multimodal-vision)
- [[Conversation Management](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#conversation-management)](#conversation-management)
- [[Configuration](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#configuration)](#configuration)
- [[Provider-Specific Features](https://claude.ai/chat/c6181eed-09cb-4672-afb4-6ae9db3da441#provider-specific-features)](#provider-specific-features)

## Installation

```bash
dotnet add package Mythosia.AI
```

For advanced LINQ operations with streams:
```bash
dotnet add package System.Linq.Async
```

### Required Using Statements

```csharp
// Core functionality
using Mythosia.AI;
using Mythosia.AI.Services;

// For MessageBuilder
using Mythosia.AI.Builders;

// For extension methods (IMPORTANT!)
using Mythosia.AI.Extensions;

// For models and enums
using Mythosia.AI.Models.Enums;
```

## Quick Start

### Creating a Service Instance

```csharp
using var httpClient = new HttpClient();

// OpenAI
var gptService = new ChatGptService("your-api-key", httpClient);

// Anthropic Claude
var claudeService = new ClaudeService("your-api-key", httpClient);

// Google Gemini
var geminiService = new GeminiService("your-api-key", httpClient);

// DeepSeek
var deepSeekService = new DeepSeekService("your-api-key", httpClient);

// Perplexity Sonar
var sonarService = new SonarService("your-api-key", httpClient);
```

## Text Completions

### Simple Completion

```csharp
// Basic question-answer
string response = await aiService.GetCompletionAsync("What is artificial intelligence?");
Console.WriteLine(response);
```

### Conversation with Context

```csharp
// First message
await aiService.GetCompletionAsync("My name is John");

// Second message - AI remembers context
await aiService.GetCompletionAsync("What's my name?");
// Response: "Your name is John"
```

### One-off Queries (No History)

```csharp
// These methods don't affect conversation history
string answer = await aiService.AskOnceAsync("What's 2+2?");

// Or using extension method
string response = await aiService
    .WithStatelessMode()
    .GetCompletionAsync("Quick question");
```

## Streaming Responses

### Basic Streaming

```csharp
// Modern IAsyncEnumerable approach
await foreach (var chunk in aiService.StreamAsync("Explain quantum computing"))
{
    Console.Write(chunk);
}
```

### Streaming with Cancellation

```csharp
var cts = new CancellationTokenSource();

await foreach (var chunk in aiService.StreamAsync("Long explanation", cts.Token))
{
    Console.Write(chunk);
    
    // Cancel if certain condition is met
    if (chunk.Contains("enough"))
    {
        cts.Cancel();
        break;
    }
}
```

### Callback-based Streaming (Legacy)

```csharp
// Still supported for backward compatibility
await aiService.StreamCompletionAsync("Explain AI", 
    chunk => Console.Write(chunk));

// With async callback
await aiService.StreamCompletionAsync("Explain ML",
    async chunk => 
    {
        await ProcessChunkAsync(chunk);
    });
```

### One-off Streaming

```csharp
// Stream without saving to history
await foreach (var chunk in aiService.StreamOnceAsync("Quick streaming question"))
{
    Console.Write(chunk);
}
```

### Advanced Streaming with LINQ

```csharp
// Requires: System.Linq.Async package

// Take first 100 chunks
var limited = await aiService
    .StreamAsync("Tell a story")
    .Take(100)
    .ToListAsync();

// Filter non-empty chunks
await foreach (var chunk in aiService
    .StreamAsync("Explain")
    .Where(c => !string.IsNullOrWhiteSpace(c)))
{
    ProcessChunk(chunk);
}

// Collect complete response
var fullResponse = await aiService
    .StreamAsync("Explain AI")
    .ToListAsync()
    .ContinueWith(t => string.Concat(t.Result));
```

## Multimodal (Vision)

### Image Analysis

```csharp
// Analyze image from file
var description = await aiService.GetCompletionWithImageAsync(
    "What's in this image?",
    "photo.jpg"
);

// Analyze from URL
var analysis = await aiService.GetCompletionWithImageUrlAsync(
    "Describe this painting",
    "https://example.com/image.jpg"
);
```

### Using MessageBuilder for Complex Messages

```csharp
// Single image with text
var response = await aiService
    .BeginMessage()
    .AddText("What are the main objects in this image?")
    .AddImage("photo.jpg")
    .SendAsync();

// Multiple images
var comparison = await aiService
    .BeginMessage()
    .AddText("Compare these two images:")
    .AddImage("before.jpg")
    .AddImage("after.jpg")
    .SendAsync();

// With high detail mode
var detailed = await aiService
    .BeginMessage()
    .AddText("Analyze this technical diagram")
    .AddImage("diagram.png")
    .WithHighDetail()
    .SendAsync();
```

### Streaming with Images

```csharp
await foreach (var chunk in aiService
    .BeginMessage()
    .AddText("Describe this artwork in detail")
    .AddImage("painting.jpg")
    .StreamAsync())
{
    Console.Write(chunk);
}
```

## Conversation Management

### Managing Chat History

```csharp
// Start new conversation (clear history)
aiService.StartNewConversation();

// Start with different model
aiService.StartNewConversation(AIModel.Claude3_5Sonnet241022);

// Switch model mid-conversation
aiService.SwitchModel(AIModel.Gpt4o241120);

// Get last assistant response
string lastResponse = aiService.GetLastAssistantResponse();

// Get conversation summary
string summary = aiService.GetConversationSummary();

// Remove last message
aiService.ActivateChat.RemoveLastMessage();

// Clear all messages
aiService.ActivateChat.ClearMessages();
```

### Retry Mechanism

```csharp
// Send initial message
await aiService.GetCompletionAsync("Explain quantum entanglement");

// If response is not satisfactory, retry
var betterResponse = await aiService.RetryLastMessageAsync();
```

### Managing Multiple Chats

```csharp
// Create new chat
var newChat = new ChatBlock(AIModel.Gpt4oLatest)
{
    SystemMessage = "You are a coding assistant",
    Temperature = 0.3f
};
aiService.AddNewChat(newChat);

// Switch between chats
aiService.SetActivateChat(chatBlockId);

// Access all chats
var allChats = aiService.ChatRequests;
```

## Configuration

### System Messages

```csharp
// Set system message for behavior
aiService.WithSystemMessage("You are a helpful coding assistant that explains concepts clearly");

// Or directly
aiService.ActivateChat.SystemMessage = "You are a professional translator";
```

### Temperature and Creativity

```csharp
// Temperature controls randomness (0.0 = deterministic, 2.0 = very creative)
aiService.WithTemperature(0.7f);

// Or use Claude's presets
if (aiService is ClaudeService claude)
{
    claude.WithTemperaturePreset(TemperaturePreset.Creative);
    // Options: Deterministic, Analytical, Factual, Balanced, Creative, VeryCreative
}
```

### Token Limits

```csharp
// Set maximum tokens for response
aiService.WithMaxTokens(2000);

// Check current token count
uint tokens = await aiService.GetInputTokenCountAsync();
Console.WriteLine($"Current conversation uses {tokens} tokens");

// Check tokens for specific prompt
uint promptTokens = await aiService.GetInputTokenCountAsync("Long prompt text...");
```

### Other Parameters

```csharp
// Configure all parameters
aiService.ActivateChat.Temperature = 0.7f;
aiService.ActivateChat.TopP = 0.9f;
aiService.ActivateChat.MaxTokens = 4096;
aiService.ActivateChat.FrequencyPenalty = 0.5f;
aiService.ActivateChat.PresencePenalty = 0.5f;
aiService.ActivateChat.MaxMessageCount = 20; // Keep last 20 messages

// Method chaining
aiService
    .WithSystemMessage("You are helpful")
    .WithTemperature(0.8f)
    .WithMaxTokens(1000)
    .WithStatelessMode(false);
```

## Provider-Specific Features

### OpenAI GPT

```csharp
var gptService = new ChatGptService(apiKey, httpClient);

// Image Generation
byte[] imageData = await gptService.GenerateImageAsync(
    "A futuristic city at sunset",
    "1024x1024"
);
File.WriteAllBytes("generated.png", imageData);

// Image URL Generation
string imageUrl = await gptService.GenerateImageUrlAsync(
    "A serene mountain landscape",
    "1792x1024"
);

// Text-to-Speech
byte[] audioData = await gptService.GetSpeechAsync(
    "Hello, this is a test.", 
    voice: "alloy",  // Options: alloy, echo, fable, onyx, nova, shimmer
    model: "tts-1"   // Or "tts-1-hd" for higher quality
);
File.WriteAllBytes("speech.mp3", audioData);

// Speech-to-Text (Whisper)
byte[] audioFile = File.ReadAllBytes("recording.mp3");
string transcription = await gptService.TranscribeAudioAsync(
    audioFile,
    "recording.mp3",
    language: "en"
);
```

### Anthropic Claude

```csharp
var claudeService = new ClaudeService(apiKey, httpClient);

// Claude-specific parameters
claudeService.WithTemperaturePreset(TemperaturePreset.Analytical);

// Download and analyze image (Claude requires base64)
var message = await claudeService.CreateMessageWithImageUrl(
    "Analyze this chart",
    "https://example.com/chart.png"
);
var response = await claudeService.GetCompletionAsync(message);
```

### Google Gemini

```csharp
var geminiService = new GeminiService(apiKey, httpClient);

// Safety settings
geminiService.WithSafetyThreshold("BLOCK_ONLY_HIGH");

// Vision models
geminiService.ActivateChat.ChangeModel(AIModel.GeminiProVision);
```

### DeepSeek

```csharp
var deepSeekService = new DeepSeekService(apiKey, httpClient);

// Use Reasoner model for complex tasks
deepSeekService.UseReasonerModel();

// Code generation mode
deepSeekService.WithCodeGenerationMode("python");

// Math mode with Chain of Thought
deepSeekService.WithMathMode();
var solution = await deepSeekService.GetCompletionWithCoTAsync(
    "Solve: 2x^2 + 5x - 3 = 0"
);
```

### Perplexity Sonar

```csharp
var sonarService = new SonarService(apiKey, httpClient);

// Web search with citations
var searchResult = await sonarService.GetCompletionWithSearchAsync(
    "Latest developments in quantum computing",
    domainFilter: new[] { "arxiv.org", "nature.com" },
    recencyFilter: "month"
);

// Access citations
foreach (var citation in searchResult.Citations)
{
    Console.WriteLine($"- {citation.Title}: {citation.Url}");
    Console.WriteLine($"  {citation.Snippet}");
}

// Use enhanced models
sonarService.UseSonarPro();        // Better quality
sonarService.UseSonarReasoning();  // Complex reasoning
```

## Stateless Mode

```csharp
// Enable stateless mode globally
aiService.StatelessMode = true;

// Now each request is independent
await aiService.GetCompletionAsync("First query");  // No history saved
await aiService.GetCompletionAsync("Second query"); // Doesn't know about first

// Disable for normal conversation
aiService.StatelessMode = false;
```

## Error Handling

```csharp
try
{
    var response = await aiService.GetCompletionAsync(message);
}
catch (MultimodalNotSupportedException ex)
{
    Console.WriteLine($"Service {ex.ServiceName} doesn't support {ex.RequestedFeature}");
}
catch (TokenLimitExceededException ex)
{
    Console.WriteLine($"Token limit exceeded: {ex.RequestedTokens} > {ex.MaxTokens}");
    // Reduce message history
    aiService.ActivateChat.MaxMessageCount = 10;
}
catch (RateLimitExceededException ex)
{
    Console.WriteLine($"Rate limit hit. Retry after: {ex.RetryAfter}");
    await Task.Delay(ex.RetryAfter ?? TimeSpan.FromSeconds(60));
}
catch (AuthenticationException ex)
{
    Console.WriteLine($"Authentication failed for {ex.ServiceName}");
}
catch (AIServiceException ex)
{
    Console.WriteLine($"API Error: {ex.Message}");
    Console.WriteLine($"Details: {ex.ErrorDetails}");
}
```

## Model Support Matrix

| Feature | GPT-4o | GPT-5 | Claude 3/4 | Gemini | DeepSeek | Sonar |
|---------|--------|-------|------------|--------|----------|-------|
| Text | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Vision | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Audio | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Image Gen | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Web Search | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Streaming | ✅ | ⚠️* | ✅ | ✅ | ✅ | ✅ |

*GPT-5 streaming is limited in current implementation

## Available Models

### OpenAI
- GPT-5 Series: `Gpt5`, `Gpt5Mini`, `Gpt5Nano`, `Gpt5ChatLatest`
- GPT-4.1 Series: `Gpt4_1`, `Gpt4_1Mini`, `Gpt4_1Nano`
- GPT-4o Series: `Gpt4oLatest`, `Gpt4o`, `Gpt4o241120`, `Gpt4o240806`, `Gpt4oMini`
- o3 Series: `o3_pro`, `o3`, `o3_mini`

### Anthropic
- Claude 4: `ClaudeOpus4_1_250805`, `ClaudeOpus4_250514`, `ClaudeSonnet4_250514`
- Claude 3.7: `Claude3_7SonnetLatest`
- Claude 3.5: `Claude3_5Sonnet241022`, `Claude3_5Haiku241022`
- Claude 3: `Claude3Opus240229`, `Claude3Haiku240307`

### Google
- Gemini 2.5: `Gemini2_5Pro`, `Gemini2_5Flash`, `Gemini2_5FlashLite`
- Gemini 2.0: `Gemini2_0Flash`
- Gemini 1.5: `Gemini1_5Pro`, `Gemini1_5Flash`
- Legacy: `GeminiPro`, `GeminiProVision`

### DeepSeek
- `DeepSeekChat`, `DeepSeekReasoner`

### Perplexity
- `PerplexitySonar`, `PerplexitySonarPro`, `PerplexitySonarReasoning`

## Static Helper Methods

```csharp
// Quick one-off queries without managing service instances
var answer = await AIService.QuickAskAsync(
    apiKey, 
    "What's the capital of France?",
    AIModel.Gpt4oMini
);

// Quick image analysis
var description = await AIService.QuickAskWithImageAsync(
    apiKey,
    "Describe this image",
    "image.jpg",
    AIModel.Gpt4o240806
);
```

## Tips and Best Practices

1. **Reuse HttpClient**: Always reuse HttpClient instances for better performance
2. **Monitor Tokens**: Keep track of token usage to manage costs
3. **Use Streaming**: For long responses, streaming provides better user experience
4. **Handle Errors**: Always wrap API calls in try-catch blocks
5. **Choose Right Model**: Use smaller models for simple tasks, larger for complex ones
6. **Stateless for Independent Queries**: Use stateless mode for queries that don't need context
7. **System Messages**: Use clear system messages to guide AI behavior
8. **Temperature Settings**: Lower for factual tasks, higher for creative ones

## Common Patterns

### Q&A Bot
```csharp
var bot = new ChatGptService(apiKey, httpClient)
    .WithSystemMessage("You are a helpful Q&A bot. Provide concise, accurate answers.")
    .WithTemperature(0.3f)
    .WithMaxTokens(500);

while (true)
{
    Console.Write("You: ");
    var question = Console.ReadLine();
    if (question == "exit") break;
    
    var answer = await bot.GetCompletionAsync(question);
    Console.WriteLine($"Bot: {answer}\n");
}
```

### Document Analyzer
```csharp
var analyzer = new ClaudeService(apiKey, httpClient)
    .WithSystemMessage("You are a document analyst. Extract key information and summarize.");

// Analyze multiple images
var analysis = await analyzer
    .BeginMessage()
    .AddText("Analyze these document pages and extract key points:")
    .AddImage("page1.jpg")
    .AddImage("page2.jpg")
    .AddImage("page3.jpg")
    .SendAsync();
```

### Translation Service
```csharp
var translator = new GeminiService(apiKey, httpClient)
    .WithSystemMessage("You are a professional translator. Preserve tone and context.")
    .WithTemperature(0.3f);

async Task<string> TranslateAsync(string text, string targetLanguage)
{
    return await translator.AskOnceAsync(
        $"Translate to {targetLanguage}: {text}"
    );
}
```

## Next Steps

- Learn about [[Function Calling](https://claude.ai/chat/Function-Calling.md)](./Function-Calling.md) (v3.0.0 feature)
- Explore [[Advanced Streaming](https://claude.ai/chat/Advanced-Streaming.md)](./Advanced-Streaming.md)
- Understand [[Policy System](https://claude.ai/chat/Policy-System.md)](./Policy-System.md)
- See [[Complete Examples](https://claude.ai/chat/Examples.md)](./Examples.md)