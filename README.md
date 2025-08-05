[README.md](https://github.com/user-attachments/files/21603247/README.md)
# FlexMessage Specification v1.0

**A flexible message formatting system with nested templating and localization support**

## Overview

FlexMessage is a JSON-based message formatting system designed for dynamic text generation with localization support. It enables complex nested formatting with depth-first search and backtracking algorithms to resolve recursive text templates.

### Key Features

- 🌐 **Localization Support**: Multiple localization sources (DynamicLocalTextTable, StringTable)
- 🔄 **Nested Formatting**: Recursive template processing with circular reference prevention
- 📦 **Multiple Formats**: Structured JSON and Base64 encoded variants
- 🛡️ **Safe Processing**: Maximum recursion depth limits and error handling
- 🚀 **Framework Agnostic**: Can be implemented in any programming language

## Message Types

FlexMessage supports three primary message types:

### 1. Structured Messages (`"type": "structured"`)

Used for dynamic text formatting with template arguments.

### 2. Encoded Messages (`"type": "encoded"`)

Used for simple text delivery with Base64 encoding.

### 3. Plain Messages (`"type": "plain"`)

Used for direct text delivery without encoding or formatting.

## Data Format Specification

### Core JSON Structure

```json
{
  "type": "structured" | "encoded" | "plain",
  "data": {
    // Type-specific data structure
  }
}
```

### Field Constants

| Field Name | Description | Required |
|------------|-------------|----------|
| `type` | Message format type | Yes |
| `data` | Type-specific payload | Yes |
| `stringKey` | Localization key (structured only) | Yes |
| `formatArgs` | Template arguments (structured only) | No |

### Type Constants

| Type | Description | Use Case |
|------|-------------|----------|
| `structured` | Dynamic formatting with templates | Complex messages with variables |
| `encoded` | Base64 encoded plain text | Binary-safe text delivery |
| `plain` | Direct plain text | Simple text without encoding |
| `format` | Nested formatting object | Recursive template arguments |

## Structured Messages

### Basic Structure

```json
{
  "type": "structured",
  "data": {
    "stringKey": "welcome_message",
    "formatArgs": {
      "userName": "JohnDoe",
      "level": "42"
    }
  }
}
```

### Nested Formatting

Supports recursive template processing with format objects:

```json
{
  "type": "structured",
  "data": {
    "stringKey": "complex_message",
    "formatArgs": {
      "user": {
        "type": "format",
        "stringKey": "user_display_name",
        "formatArgs": {
          "firstName": "John",
          "lastName": "Doe"
        }
      },
      "score": "1500"
    }
  }
}
```

### Array Arguments

Arrays are automatically joined with commas:

```json
{
  "type": "structured",
  "data": {
    "stringKey": "item_list",
    "formatArgs": {
      "items": ["Sword", "Shield", "Potion"],
      "count": "3"
    }
  }
}
```

## Encoded Messages

### Structure

```json
{
  "type": "encoded",
  "data": {
    "data": "SGVsbG8gV29ybGQh"  // Base64 encoded text
  }
}
```

### Usage

- Simple text delivery without localization
- Binary-safe text transmission
- Reduced JSON parsing overhead

## Plain Messages

### Structure

```json
{
  "type": "plain",
  "data": {
    "data": "Hello World!"  // Direct plain text
  }
}
```

### Usage

- Direct text delivery without encoding
- Minimal processing overhead
- UTF-8 text support
- No binary safety requirements

## Transport Layer Integration

### JSON-RPC 2.0 Notification Format

FlexMessage is typically transported via JSON-RPC 2.0 notifications:

```json
{
  "jsonrpc": "2.0",
  "method": "toast.show",
  "params": {
    "type": "structured",
    "data": {
      "stringKey": "notification_message",
      "formatArgs": {
        "title": "System Alert",
        "message": "Update available"
      }
    }
  }
}
```

### Base64 Encoded Transport

For maximum compatibility:

```json
{
  "jsonrpc": "2.0", 
  "method": "toast.show",
  "params": "eyJ0eXBlIjoic3RydWN0dXJlZCIsImRhdGEiOnsic3RyaW5nS2V5IjoibWVzc2FnZSJ9fQ=="
}
```

## Processing Algorithm

### 1. Message Validation

```pseudo
function validateFlexMessage(message):
    if not message.has("type"):
        return false
    if message.type not in ["structured", "encoded", "plain"]:
        return false
    if not message.has("data"):
        return false
    return true
```

### 2. Type-Specific Processing

#### Structured Processing

```pseudo
function processStructured(data, processingStack):
    if processingStack.size >= MAX_RECURSION_DEPTH:
        return error("Maximum recursion depth exceeded")
    
    stringKey = data.stringKey
    if processingStack.contains(stringKey):
        return error("Circular reference detected")
    
    processingStack.add(stringKey)
    
    localizedText = getLocalizedText(stringKey)
    
    if data.has("formatArgs"):
        arguments = {}
        for key, value in data.formatArgs:
            resolvedValue = resolveFormatArgument(key, value, processingStack)
            arguments[key] = resolvedValue
        
        localizedText = formatText(localizedText, arguments)
    
    processingStack.remove(stringKey)  // Backtracking
    return success(localizedText)
```

#### Encoded Processing

```pseudo
function processEncoded(data):
    encodedText = data.data
    decodedBytes = base64Decode(encodedText)
    plainText = bytesToString(decodedBytes)
    return success(plainText)
```

#### Plain Processing

```pseudo
function processPlain(data):
    plainText = data.data
    return success(plainText)
```

### 3. Recursive Argument Resolution

```pseudo
function resolveFormatArgument(key, value, processingStack):
    if value.type == "object":
        if value.has("type") and value.type == "format":
            // Recursive nested formatting
            return processNestedFormatting(value.stringKey, value.formatArgs, processingStack)
        else:
            return jsonToString(value)
    
    elif value.type == "array":
        resolvedItems = []
        for item in value:
            resolvedItem = resolveFormatArgument(key, item, processingStack)
            resolvedItems.add(resolvedItem)
        return join(resolvedItems, ", ")
    
    else:
        return toString(value)
```

## Localization Integration

### Priority Order

1. **DynamicLocalTextTable** - Runtime dynamic localization
2. **StringTable** - Static localization tables
3. **Fallback Text** - Provided fallback string
4. **StringKey** - Use key as final fallback

### Implementation Example

```pseudo
function getLocalizedText(stringKey, fallback = ""):
    // Try dynamic localization first
    if dynamicTable.hasKey(stringKey):
        return dynamicTable.getText(stringKey)
    
    // Try static string table
    if stringTable.hasKey(stringKey):
        return stringTable.getText(stringKey)
    
    // Use fallback if provided
    if fallback.isNotEmpty():
        return fallback
    
    // Final fallback: return the key itself
    return stringKey
```

## Error Handling

### Error Types

| Error | Description | Recovery |
|-------|-------------|----------|
| `Invalid JSON` | Malformed JSON data | Return error message |
| `Invalid FlexMessage format` | Missing required fields | Return error message |
| `Missing data field` | No data payload | Return error message |
| `Maximum recursion depth exceeded` | Recursion limit hit | Return error message |
| `Circular reference detected` | Infinite loop prevention | Return error message |
| `Failed to decode Base64` | Invalid encoding | Return error message |

### Error Response Format

```json
{
  "bSuccess": false,
  "errorMessage": "Circular reference detected in formatting: welcome_message",
  "processedText": "[ERROR: Circular reference in welcome_message]"
}
```

## Implementation Guidelines

### Constants Definition

```javascript
// Type constants
const TYPE_STRUCTURED = "structured";
const TYPE_ENCODED = "encoded";
const TYPE_PLAIN = "plain";
const TYPE_FORMAT = "format";

// Field constants
const FIELD_TYPE = "type";
const FIELD_DATA = "data";
const FIELD_STRING_KEY = "stringKey";
const FIELD_FORMAT_ARGS = "formatArgs";

// Limits
const MAX_RECURSION_DEPTH = 10;
```

### Safety Measures

1. **Recursion Limits**: Maximum depth of 10 levels
2. **Circular Reference Detection**: Track processing stack
3. **Memory Management**: Bounded processing stack
4. **Input Validation**: Strict JSON schema validation
5. **Error Containment**: Graceful error handling with fallbacks

## Performance Considerations

### Optimization Strategies

1. **Caching**: Cache localized text lookups
2. **Lazy Evaluation**: Process arguments only when needed
3. **String Pooling**: Reuse common string instances
4. **Batch Processing**: Process multiple messages together
5. **Memory Pre-allocation**: Pre-allocate processing structures

### Performance Targets

- **Processing Time**: < 1ms per message (typical)
- **Memory Usage**: < 1KB per message processing
- **Throughput**: > 1000 messages/second
- **Recursion Depth**: Maximum 10 levels

## Server-Side Message Builder

### Builder Pattern Implementation

Server-side applications should implement a builder pattern for creating FlexMessage objects efficiently and safely.

### JavaScript/Node.js Builder

```javascript
class FlexMessageBuilder {
    constructor() {
        this.reset();
    }

    reset() {
        this.message = {
            type: null,
            data: {}
        };
        return this;
    }

    // Structured message builder
    structured(stringKey, formatArgs = null) {
        this.message.type = "structured";
        this.message.data = {
            stringKey: stringKey
        };
        if (formatArgs) {
            this.message.data.formatArgs = formatArgs;
        }
        return this;
    }

    // Plain text message builder
    plain(text) {
        this.message.type = "plain";
        this.message.data = {
            data: text
        };
        return this;
    }

    // Encoded message builder
    encoded(text) {
        const encodedText = Buffer.from(text, 'utf8').toString('base64');
        this.message.type = "encoded";
        this.message.data = {
            data: encodedText
        };
        return this;
    }

    // Nested format argument helper
    static formatArg(stringKey, formatArgs = null) {
        const arg = {
            type: "format",
            stringKey: stringKey
        };
        if (formatArgs) {
            arg.formatArgs = formatArgs;
        }
        return arg;
    }

    // Build final message
    build() {
        if (!this.message.type) {
            throw new Error("Message type not specified");
        }
        return JSON.parse(JSON.stringify(this.message)); // Deep copy
    }

    // Build and wrap in JSON-RPC notification
    buildNotification(method = "toast.show") {
        return {
            jsonrpc: "2.0",
            method: method,
            params: this.build()
        };
    }
}

// Usage examples
const builder = new FlexMessageBuilder();

// Simple plain text
const plainMessage = builder
    .plain("Hello World!")
    .buildNotification();

// Structured message with arguments
const structuredMessage = builder
    .reset()
    .structured("welcome_message", {
        userName: "John",
        level: "42"
    })
    .buildNotification();

// Complex nested message
const nestedMessage = builder
    .reset()
    .structured("complex_welcome", {
        user: FlexMessageBuilder.formatArg("user_display", {
            firstName: "John",
            lastName: "Doe"
        }),
        score: "1500",
        items: ["Sword", "Shield", "Potion"]
    })
    .buildNotification();
```

### Python Builder

```python
import json
import base64
from typing import Dict, Any, Optional, Union

class FlexMessageBuilder:
    def __init__(self):
        self.reset()
    
    def reset(self):
        self.message = {
            "type": None,
            "data": {}
        }
        return self
    
    def structured(self, string_key: str, format_args: Optional[Dict[str, Any]] = None):
        self.message["type"] = "structured"
        self.message["data"] = {"stringKey": string_key}
        if format_args:
            self.message["data"]["formatArgs"] = format_args
        return self
    
    def plain(self, text: str):
        self.message["type"] = "plain"
        self.message["data"] = {"data": text}
        return self
    
    def encoded(self, text: str):
        encoded_text = base64.b64encode(text.encode('utf-8')).decode('ascii')
        self.message["type"] = "encoded"
        self.message["data"] = {"data": encoded_text}
        return self
    
    @staticmethod
    def format_arg(string_key: str, format_args: Optional[Dict[str, Any]] = None):
        arg = {
            "type": "format",
            "stringKey": string_key
        }
        if format_args:
            arg["formatArgs"] = format_args
        return arg
    
    def build(self) -> Dict[str, Any]:
        if not self.message["type"]:
            raise ValueError("Message type not specified")
        return json.loads(json.dumps(self.message))  # Deep copy
    
    def build_notification(self, method: str = "toast.show") -> Dict[str, Any]:
        return {
            "jsonrpc": "2.0",
            "method": method,
            "params": self.build()
        }

# Usage examples
builder = FlexMessageBuilder()

# Simple plain text
plain_message = builder.plain("Hello World!").build_notification()

# Structured message
structured_message = (builder
    .reset()
    .structured("welcome_message", {
        "userName": "John",
        "level": "42"
    })
    .build_notification())

# Complex nested message
nested_message = (builder
    .reset()
    .structured("complex_welcome", {
        "user": FlexMessageBuilder.format_arg("user_display", {
            "firstName": "John",
            "lastName": "Doe"
        }),
        "score": "1500"
    })
    .build_notification())
```

### C# Builder

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.Text.Json;

public class FlexMessageBuilder
{
    private Dictionary<string, object> message;

    public FlexMessageBuilder()
    {
        Reset();
    }

    public FlexMessageBuilder Reset()
    {
        message = new Dictionary<string, object>
        {
            ["type"] = null,
            ["data"] = new Dictionary<string, object>()
        };
        return this;
    }

    public FlexMessageBuilder Structured(string stringKey, Dictionary<string, object> formatArgs = null)
    {
        message["type"] = "structured";
        var data = new Dictionary<string, object> { ["stringKey"] = stringKey };
        if (formatArgs != null)
        {
            data["formatArgs"] = formatArgs;
        }
        message["data"] = data;
        return this;
    }

    public FlexMessageBuilder Plain(string text)
    {
        message["type"] = "plain";
        message["data"] = new Dictionary<string, object> { ["data"] = text };
        return this;
    }

    public FlexMessageBuilder Encoded(string text)
    {
        var encodedText = Convert.ToBase64String(Encoding.UTF8.GetBytes(text));
        message["type"] = "encoded";
        message["data"] = new Dictionary<string, object> { ["data"] = encodedText };
        return this;
    }

    public static Dictionary<string, object> FormatArg(string stringKey, Dictionary<string, object> formatArgs = null)
    {
        var arg = new Dictionary<string, object>
        {
            ["type"] = "format",
            ["stringKey"] = stringKey
        };
        if (formatArgs != null)
        {
            arg["formatArgs"] = formatArgs;
        }
        return arg;
    }

    public Dictionary<string, object> Build()
    {
        if (message["type"] == null)
        {
            throw new InvalidOperationException("Message type not specified");
        }
        return JsonSerializer.Deserialize<Dictionary<string, object>>(
            JsonSerializer.Serialize(message)); // Deep copy
    }

    public Dictionary<string, object> BuildNotification(string method = "toast.show")
    {
        return new Dictionary<string, object>
        {
            ["jsonrpc"] = "2.0",
            ["method"] = method,
            ["params"] = Build()
        };
    }
}
```

### Go Builder

```go
package flexmessage

import (
    "encoding/base64"
    "encoding/json"
    "fmt"
)

type FlexMessageBuilder struct {
    message map[string]interface{}
}

func NewFlexMessageBuilder() *FlexMessageBuilder {
    return &FlexMessageBuilder{}.Reset()
}

func (b *FlexMessageBuilder) Reset() *FlexMessageBuilder {
    b.message = map[string]interface{}{
        "type": nil,
        "data": map[string]interface{}{},
    }
    return b
}

func (b *FlexMessageBuilder) Structured(stringKey string, formatArgs map[string]interface{}) *FlexMessageBuilder {
    b.message["type"] = "structured"
    data := map[string]interface{}{
        "stringKey": stringKey,
    }
    if formatArgs != nil {
        data["formatArgs"] = formatArgs
    }
    b.message["data"] = data
    return b
}

func (b *FlexMessageBuilder) Plain(text string) *FlexMessageBuilder {
    b.message["type"] = "plain"
    b.message["data"] = map[string]interface{}{
        "data": text,
    }
    return b
}

func (b *FlexMessageBuilder) Encoded(text string) *FlexMessageBuilder {
    encodedText := base64.StdEncoding.EncodeToString([]byte(text))
    b.message["type"] = "encoded"
    b.message["data"] = map[string]interface{}{
        "data": encodedText,
    }
    return b
}

func FormatArg(stringKey string, formatArgs map[string]interface{}) map[string]interface{} {
    arg := map[string]interface{}{
        "type":      "format",
        "stringKey": stringKey,
    }
    if formatArgs != nil {
        arg["formatArgs"] = formatArgs
    }
    return arg
}

func (b *FlexMessageBuilder) Build() (map[string]interface{}, error) {
    if b.message["type"] == nil {
        return nil, fmt.Errorf("message type not specified")
    }
    
    // Deep copy
    jsonData, err := json.Marshal(b.message)
    if err != nil {
        return nil, err
    }
    
    var result map[string]interface{}
    err = json.Unmarshal(jsonData, &result)
    return result, err
}

func (b *FlexMessageBuilder) BuildNotification(method string) (map[string]interface{}, error) {
    if method == "" {
        method = "toast.show"
    }
    
    params, err := b.Build()
    if err != nil {
        return nil, err
    }
    
    return map[string]interface{}{
        "jsonrpc": "2.0",
        "method":  method,
        "params":  params,
    }, nil
}
```

### Server Integration Examples

#### Express.js (Node.js)

```javascript
const express = require('express');
const WebSocket = require('ws');

const app = express();
const wss = new WebSocket.Server({ port: 8080 });

// Send toast notification to all clients
function broadcastToast(message) {
    const notification = new FlexMessageBuilder()
        .structured("server_announcement", {
            message: message,
            timestamp: new Date().toISOString()
        })
        .buildNotification();
    
    wss.clients.forEach(client => {
        if (client.readyState === WebSocket.OPEN) {
            client.send(JSON.stringify(notification));
        }
    });
}

// API endpoint to send toast
app.post('/api/toast', express.json(), (req, res) => {
    const { message, type = 'plain' } = req.body;
    
    let builder = new FlexMessageBuilder();
    
    if (type === 'plain') {
        builder.plain(message);
    } else if (type === 'structured') {
        builder.structured(req.body.stringKey, req.body.formatArgs);
    }
    
    const notification = builder.buildNotification();
    
    // Broadcast to all connected clients
    wss.clients.forEach(client => {
        if (client.readyState === WebSocket.OPEN) {
            client.send(JSON.stringify(notification));
        }
    });
    
    res.json({ success: true });
});
```

#### Django (Python)

```python
import json
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync

@csrf_exempt
def send_toast(request):
    if request.method == 'POST':
        data = json.loads(request.body)
        message_type = data.get('type', 'plain')
        
        builder = FlexMessageBuilder()
        
        if message_type == 'plain':
            builder.plain(data['message'])
        elif message_type == 'structured':
            builder.structured(data['stringKey'], data.get('formatArgs'))
        
        notification = builder.build_notification()
        
        # Send via WebSocket
        channel_layer = get_channel_layer()
        async_to_sync(channel_layer.group_send)(
            "toast_group",
            {
                "type": "toast_message",
                "message": notification
            }
        )
        
        return JsonResponse({"success": True})
```

### Best Practices for Server Builders

1. **Input Validation**: Always validate input parameters
2. **Error Handling**: Provide clear error messages for invalid inputs
3. **Type Safety**: Use strongly-typed languages where possible
4. **Builder Reuse**: Support builder reset for reusing instances
5. **Deep Copy**: Ensure build() returns independent objects
6. **Encoding Safety**: Handle UTF-8 and special characters properly
7. **Size Limits**: Implement reasonable message size limits
8. **Caching**: Cache frequently used message templates

### Message Template Management

```javascript
// Template-based message generation
class FlexMessageTemplates {
    static welcomeUser(userName, level) {
        return new FlexMessageBuilder()
            .structured("welcome_template", {
                userName: userName,
                level: level.toString(),
                loginTime: new Date().toLocaleTimeString()
            })
            .build();
    }
    
    static systemAlert(alertType, message) {
        return new FlexMessageBuilder()
            .structured("system_alert", {
                type: alertType,
                message: message,
                timestamp: new Date().toISOString()
            })
            .build();
    }
    
    static simpleNotification(text) {
        return new FlexMessageBuilder()
            .plain(text)
            .build();
    }
}
```

## Multi-Language Implementation

### Reference Implementation (C++)

```cpp
class FlexMessage {
public:
    static constexpr const char* TYPE_STRUCTURED = "structured";
    static constexpr const char* TYPE_ENCODED = "encoded";
    static constexpr const char* TYPE_PLAIN = "plain";
    static constexpr const char* TYPE_FORMAT = "format";
    
    static constexpr const char* FIELD_TYPE = "type";
    static constexpr const char* FIELD_DATA = "data";
    static constexpr const char* FIELD_STRING_KEY = "stringKey";
    static constexpr const char* FIELD_FORMAT_ARGS = "formatArgs";
    
    static constexpr int MAX_RECURSION_DEPTH = 10;
    
    struct Result {
        bool success;
        std::string processedText;
        std::string errorMessage;
    };
    
    static Result processFlexMessage(const Json::Value& message);
};
```

### JavaScript Implementation Stub

```javascript
class FlexMessage {
    static TYPE_STRUCTURED = "structured";
    static TYPE_ENCODED = "encoded";
    static TYPE_PLAIN = "plain";
    static TYPE_FORMAT = "format";
    
    static FIELD_TYPE = "type";
    static FIELD_DATA = "data";
    static FIELD_STRING_KEY = "stringKey";
    static FIELD_FORMAT_ARGS = "formatArgs";
    
    static MAX_RECURSION_DEPTH = 10;
    
    static processFlexMessage(message) {
        // Implementation here
    }
}
```

### Python Implementation Stub

```python
class FlexMessage:
    TYPE_STRUCTURED = "structured"
    TYPE_ENCODED = "encoded"
    TYPE_PLAIN = "plain"
    TYPE_FORMAT = "format"
    
    FIELD_TYPE = "type"
    FIELD_DATA = "data"
    FIELD_STRING_KEY = "stringKey"
    FIELD_FORMAT_ARGS = "formatArgs"
    
    MAX_RECURSION_DEPTH = 10
    
    @staticmethod
    def process_flex_message(message):
        # Implementation here
        pass
```

## Testing Requirements

### Test Categories

1. **Basic Functionality**
   - Structured message processing
   - Encoded message processing
   - Base64 direct processing

2. **Nested Formatting**
   - Single-level nesting
   - Multi-level nesting
   - Complex argument resolution

3. **Error Handling**
   - Invalid JSON
   - Missing fields
   - Circular references
   - Recursion limits

4. **Performance**
   - Large message processing
   - Batch processing
   - Memory usage

5. **Edge Cases**
   - Empty messages
   - Unicode handling
   - Special characters
   - Array processing

### Test Data Examples

See the accompanying test file `FlexMessageTest.cpp` for comprehensive test cases.

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-XX | Initial specification |

## License

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

---

*This specification is designed to be implementation-agnostic and can be ported to any programming language or framework while maintaining compatibility.*
