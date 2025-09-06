## Release Notes - v3.0.3

### 🚨 Critical Bug Fixes

#### Claude Function Calling Fix
- **Fixed "non-empty content" error** - Resolved critical issue where Claude API would reject messages with empty content during function calling sequences
- **Claude API compatibility** - Added proper handling for tool_use responses that don't include text content, ensuring all assistant messages have valid content
- **Message cloning fix** - Fixed `Message.Clone()` not properly copying metadata, which could cause function call information to be lost during conversation transfers

### ✨ Improvements

#### Enhanced CopyFrom Method
- **Automatic model preservation** - `CopyFrom` now automatically preserves the target service's model, eliminating the need to call `SwitchModel` afterwards
- **Simplified usage** - Model switching is now handled internally, making cross-provider transfers more intuitive

#### Before (v3.0.2):
```csharp
gptService.CopyFrom(claudeService);
gptService.SwitchModel("gpt-4o");  // Required extra step
After (v3.0.3):
csharpgptService.CopyFrom(claudeService);  // Model automatically preserved
🔧 Technical Details

Added content validation in ExtractFunctionCallWithMetadata to ensure Claude assistant messages always have non-empty content
Enhanced Message.Clone() to properly copy all message metadata including function call information
Improved CopyFrom to maintain target service model configuration automatically

📋 Known Limitations

Array parameters in function definitions have limited support - full array parameter support with proper items schema planned for next release

✅ Compatibility

Fully backward compatible with v3.0.x
Recommended immediate upgrade from v3.0.2 to resolve Claude function calling issues
No breaking changes


This hotfix release addresses critical issues with Claude function calling and improves the developer experience for cross-model conversation transfers. We strongly recommend all v3.0.2 users upgrade immediately.


## Release Notes - v3.0.2

### 🐛 Bug Fixes
#### Function Calling Improvements
- **Fixed Claude API function calling errors** - "unexpected tool_use_id" errors when switching to Claude models after function calls from other providers (OpenAI, etc.)
- **Unified ID system** - Implemented internal unified ID management for seamless function calling across different providers
- **Cross-provider compatibility** - Function call history now persists correctly when switching between OpenAI and Claude models

### ✨ New Features
#### Cross-Model Conversation Transfer
- **Added `CopyFrom` method** - Transfer entire conversation history between different AI service instances
- **Cross-provider migration** - Seamlessly migrate conversations from one AI provider to another (e.g., Claude to GPT, Gemini to DeepSeek)
- **Context preservation** - Maintains full chat history, system messages, and settings when switching between different AI models

#### Usage Example
```csharp
// Transfer conversation from Claude to GPT
var claudeService = new ClaudeService(apiKey1, httpClient);
// ... have conversation with Claude ...

var gptService = new ChatGptService(apiKey2, httpClient);
gptService.CopyFrom(claudeService);  // Transfer entire conversation
// Model switching is required after CopyFrom
gptService.SwitchModel("gpt-4o");

// Continue conversation with GPT using Claude's history
```

### 🔧 Technical Changes
- Added `MessageMetadataKeys` for standardized metadata handling
- Function messages no longer removed when switching models
- Improved provider-specific ID mapping (`call_id` for OpenAI, `tool_use_id` for Claude)
- Enhanced `ChatBlock.Clone()` method for deep copying conversation state

### ✅ Compatibility
- Fully backward compatible with v3.0.0 and v3.0.1
- No breaking changes

---
*This release focuses on stability improvements for function calling features introduced in v3.0.0 and adds powerful cross-model conversation transfer capabilities*