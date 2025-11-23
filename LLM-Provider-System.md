# LLM Provider System

The AI Tutor Platform features a flexible LLM (Large Language Model) provider system that supports multiple AI backends with automatic fallback and provider switching.

## Overview

The LLM Provider System abstracts away the complexity of working with different AI providers, allowing seamless switching between:
- **OpenAI API** (GPT-3.5, GPT-4)
- **Ollama** (local models like Phi-3, Gemma, Llama)
- **Future providers** (easy to add)

## Architecture

```
User Request
     ↓
LLM Provider Manager
     ↓
┌────────────────────────────┐
│  Provider Selection Logic  │
│  - Default provider        │
│  - Resource check          │
│  - Fallback logic          │
└────────────────────────────┘
     ↓
┌──────────┬──────────┐
│  OpenAI  │  Ollama  │
│ Provider │ Provider │
└──────────┴──────────┘
     ↓
AI Response
```

## Provider Manager

### Core Functionality

**Location**: `src/lib/modules/llm/LLMProviderManager.js`

```javascript
class LLMProviderManager {
  constructor() {
    this.providers = {
      openai: new OpenAIProvider(),
      ollama: new OllamaProvider()
    };
    this.defaultProvider = config.DEFAULT_LLM_PROVIDER;
  }

  async chat(message, options = {}) {
    const provider = this.selectProvider(options);
    
    try {
      return await provider.chat(message, options);
    } catch (error) {
      if (this.shouldFallback(error)) {
        return await this.fallbackProvider.chat(message, options);
      }
      throw error;
    }
  }

  selectProvider(options) {
    // Provider selection logic
    if (options.provider) {
      return this.providers[options.provider];
    }
    
    if (this.shouldUseLocal()) {
      return this.providers.ollama;
    }
    
    return this.providers.openai;
  }
}
```

### Provider Selection Logic

The system selects providers based on:

1. **Explicit Request**: User or system specifies provider
2. **Resource Availability**: Check if local resources available
3. **Default Configuration**: Use configured default
4. **Fallback**: Switch to backup provider on failure

```javascript
function selectProvider(options) {
  // 1. Explicit provider request
  if (options.provider) {
    return getProvider(options.provider);
  }

  // 2. Check resource availability
  if (config.ENABLE_LOCAL_LLM && isLocalAvailable()) {
    return getProvider('ollama');
  }

  // 3. Use default
  return getProvider(config.DEFAULT_LLM_PROVIDER);
}
```

## OpenAI Provider

### Configuration

```bash
# .env
VITE_OPENAI_API_KEY=sk-your-api-key
VITE_OPENAI_MODEL=gpt-3.5-turbo
VITE_OPENAI_MAX_TOKENS=1500
VITE_OPENAI_TEMPERATURE=0.7
VITE_OPENAI_MAX_RETRIES=3
VITE_OPENAI_TIMEOUT=30000
```

### Implementation

```javascript
class OpenAIProvider {
  constructor() {
    this.apiKey = config.OPENAI_API_KEY;
    this.baseURL = 'https://api.openai.com/v1';
  }

  async chat(message, options = {}) {
    const response = await fetch(`${this.baseURL}/chat/completions`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.apiKey}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: options.model || config.OPENAI_MODEL,
        messages: this.formatMessages(message, options.history),
        max_tokens: options.maxTokens || config.OPENAI_MAX_TOKENS,
        temperature: options.temperature || config.OPENAI_TEMPERATURE,
        stream: options.stream || false
      })
    });

    if (!response.ok) {
      throw new Error(`OpenAI API error: ${response.statusText}`);
    }

    const data = await response.json();
    return this.formatResponse(data);
  }

  formatMessages(message, history = []) {
    const messages = [
      { role: 'system', content: this.getSystemPrompt() }
    ];

    // Add conversation history
    history.forEach(msg => {
      messages.push({
        role: msg.type === 'user' ? 'user' : 'assistant',
        content: msg.content
      });
    });

    // Add current message
    messages.push({ role: 'user', content: message });

    return messages;
  }
}
```

### Streaming Support

```javascript
async chatStream(message, options = {}) {
  const response = await fetch(`${this.baseURL}/chat/completions`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${this.apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: options.model || config.OPENAI_MODEL,
      messages: this.formatMessages(message, options.history),
      stream: true
    })
  });

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  return {
    async *[Symbol.asyncIterator]() {
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        const chunk = decoder.decode(value);
        const lines = chunk.split('\n').filter(line => line.trim());

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const data = line.slice(6);
            if (data === '[DONE]') return;

            try {
              const parsed = JSON.parse(data);
              const content = parsed.choices[0]?.delta?.content;
              if (content) yield content;
            } catch (e) {
              console.error('Parse error:', e);
            }
          }
        }
      }
    }
  };
}
```

## Ollama Provider

### Configuration

```bash
# .env
VITE_OLLAMA_API_URL=http://127.0.0.1:11434
VITE_OLLAMA_MODELS=phi3:mini,gemma2:2b
VITE_OLLAMA_MAX_TOKENS=1024
VITE_OLLAMA_TEMPERATURE=0.3
VITE_OLLAMA_NUM_CTX=4096
```

### Implementation

```javascript
class OllamaProvider {
  constructor() {
    this.baseURL = config.OLLAMA_API_URL;
    this.models = config.OLLAMA_MODELS.split(',');
  }

  async chat(message, options = {}) {
    const model = options.model || this.models[0];

    const response = await fetch(`${this.baseURL}/api/chat`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model,
        messages: this.formatMessages(message, options.history),
        options: {
          num_predict: options.maxTokens || config.OLLAMA_MAX_TOKENS,
          temperature: options.temperature || config.OLLAMA_TEMPERATURE,
          num_ctx: config.OLLAMA_NUM_CTX,
          repeat_penalty: config.OLLAMA_REPEAT_PENALTY,
          top_p: config.OLLAMA_TOP_P,
          top_k: config.OLLAMA_TOP_K
        },
        stream: false
      })
    });

    if (!response.ok) {
      throw new Error(`Ollama API error: ${response.statusText}`);
    }

    const data = await response.json();
    return this.formatResponse(data);
  }

  async checkAvailability() {
    try {
      const response = await fetch(`${this.baseURL}/api/tags`, {
        method: 'GET',
        signal: AbortSignal.timeout(5000)
      });
      return response.ok;
    } catch {
      return false;
    }
  }
}
```

### Model Management

```javascript
async listModels() {
  const response = await fetch(`${this.baseURL}/api/tags`);
  const data = await response.json();
  return data.models.map(m => m.name);
}

async pullModel(modelName) {
  const response = await fetch(`${this.baseURL}/api/pull`, {
    method: 'POST',
    body: JSON.stringify({ name: modelName }),
    headers: { 'Content-Type': 'application/json' }
  });

  // Stream progress
  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    const progress = JSON.parse(decoder.decode(value));
    console.log(`Pulling ${modelName}: ${progress.status}`);
  }
}
```

## Automatic Fallback

### Fallback Logic

```javascript
class LLMProviderManager {
  async chatWithFallback(message, options = {}) {
    const primaryProvider = this.selectProvider(options);
    
    try {
      return await this.executeWithTimeout(
        primaryProvider.chat(message, options),
        config.LLM_FALLBACK_TIMEOUT
      );
    } catch (error) {
      console.warn(`Primary provider failed: ${error.message}`);
      
      if (!config.ENABLE_LLM_FALLBACK) {
        throw error;
      }

      // Try fallback provider
      const fallbackProvider = this.getFallbackProvider(primaryProvider);
      console.log(`Falling back to ${fallbackProvider.name}`);
      
      return await fallbackProvider.chat(message, options);
    }
  }

  getFallbackProvider(primaryProvider) {
    if (primaryProvider instanceof OllamaProvider) {
      return this.providers.openai;
    }
    return this.providers.ollama;
  }

  async executeWithTimeout(promise, timeout) {
    return Promise.race([
      promise,
      new Promise((_, reject) =>
        setTimeout(() => reject(new Error('Timeout')), timeout)
      )
    ]);
  }
}
```

### Resource Monitoring

```javascript
class ResourceMonitor {
  async checkResources() {
    const memory = await this.getMemoryUsage();
    const cpu = await this.getCPUUsage();

    return {
      memory: {
        used: memory.used,
        available: memory.available,
        percentage: memory.used / memory.total
      },
      cpu: {
        usage: cpu.usage,
        threshold: config.LLM_CPU_THRESHOLD
      },
      shouldUseLocal: this.shouldUseLocal(memory, cpu)
    };
  }

  shouldUseLocal(memory, cpu) {
    return (
      memory.available > config.LLM_MEMORY_THRESHOLD &&
      cpu.usage < config.LLM_CPU_THRESHOLD
    );
  }
}
```

## Provider Switching

### Runtime Switching

```javascript
// Allow users to switch providers in development
if (config.ENABLE_PROVIDER_SWITCHING) {
  providerStore.subscribe(provider => {
    llmManager.setDefaultProvider(provider);
  });
}
```

### UI Component

```svelte
<!-- ProviderSelector.svelte -->
<script>
  import { providerStore } from '$lib/stores/providerStore';
  
  const providers = [
    { id: 'openai', name: 'OpenAI', icon: '🤖' },
    { id: 'ollama', name: 'Ollama (Local)', icon: '🏠' }
  ];

  function selectProvider(providerId) {
    providerStore.set(providerId);
  }
</script>

<div class="provider-selector">
  {#each providers as provider}
    <button
      class:active={$providerStore === provider.id}
      on:click={() => selectProvider(provider.id)}
    >
      <span>{provider.icon}</span>
      <span>{provider.name}</span>
    </button>
  {/each}
</div>
```

## Cost Tracking

### OpenAI Cost Calculation

```javascript
class CostTracker {
  constructor() {
    this.costs = {
      'gpt-3.5-turbo': {
        prompt: 0.0005,  // per 1K tokens
        completion: 0.0015
      },
      'gpt-4': {
        prompt: 0.03,
        completion: 0.06
      }
    };
  }

  calculateCost(model, promptTokens, completionTokens) {
    const rates = this.costs[model];
    if (!rates) return 0;

    const promptCost = (promptTokens / 1000) * rates.prompt;
    const completionCost = (completionTokens / 1000) * rates.completion;

    return promptCost + completionCost;
  }

  trackUsage(model, promptTokens, completionTokens) {
    const cost = this.calculateCost(model, promptTokens, completionTokens);
    
    // Store in database or analytics
    this.recordUsage({
      model,
      promptTokens,
      completionTokens,
      cost,
      timestamp: new Date()
    });

    return cost;
  }
}
```

## Error Handling

### Retry Logic

```javascript
class RetryHandler {
  async executeWithRetry(fn, maxRetries = 3) {
    let lastError;

    for (let attempt = 0; attempt < maxRetries; attempt++) {
      try {
        return await fn();
      } catch (error) {
        lastError = error;
        
        if (!this.isRetryable(error)) {
          throw error;
        }

        const delay = this.getBackoffDelay(attempt);
        console.log(`Retry attempt ${attempt + 1} after ${delay}ms`);
        await this.sleep(delay);
      }
    }

    throw lastError;
  }

  isRetryable(error) {
    // Retry on network errors and rate limits
    return (
      error.message.includes('network') ||
      error.message.includes('timeout') ||
      error.status === 429 ||
      error.status === 503
    );
  }

  getBackoffDelay(attempt) {
    // Exponential backoff: 1s, 2s, 4s
    return Math.pow(2, attempt) * 1000;
  }

  sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

## Adding New Providers

### Provider Interface

```javascript
class LLMProviderInterface {
  async chat(message, options) {
    throw new Error('Not implemented');
  }

  async chatStream(message, options) {
    throw new Error('Not implemented');
  }

  formatMessages(message, history) {
    throw new Error('Not implemented');
  }

  formatResponse(data) {
    throw new Error('Not implemented');
  }

  async checkAvailability() {
    throw new Error('Not implemented');
  }
}
```

### Example: Adding Anthropic Claude

```javascript
class AnthropicProvider extends LLMProviderInterface {
  constructor() {
    super();
    this.apiKey = config.ANTHROPIC_API_KEY;
    this.baseURL = 'https://api.anthropic.com/v1';
  }

  async chat(message, options = {}) {
    const response = await fetch(`${this.baseURL}/messages`, {
      method: 'POST',
      headers: {
        'x-api-key': this.apiKey,
        'anthropic-version': '2023-06-01',
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: options.model || 'claude-3-sonnet-20240229',
        max_tokens: options.maxTokens || 1024,
        messages: this.formatMessages(message, options.history)
      })
    });

    const data = await response.json();
    return this.formatResponse(data);
  }

  formatMessages(message, history = []) {
    const messages = [];

    history.forEach(msg => {
      messages.push({
        role: msg.type === 'user' ? 'user' : 'assistant',
        content: msg.content
      });
    });

    messages.push({ role: 'user', content: message });
    return messages;
  }

  formatResponse(data) {
    return {
      success: true,
      response: data.content[0].text,
      provider: 'anthropic',
      model: data.model,
      tokensUsed: data.usage.input_tokens + data.usage.output_tokens
    };
  }
}

// Register provider
llmManager.registerProvider('anthropic', new AnthropicProvider());
```

## Best Practices

### Provider Selection

- Use local models for development
- Use cloud models for production
- Enable fallback for reliability
- Monitor resource usage

### Cost Optimization

- Use cheaper models when possible
- Implement caching for common queries
- Set appropriate token limits
- Track and monitor usage

### Error Handling

- Implement retry logic
- Provide fallback options
- Log errors for debugging
- Show user-friendly messages

### Performance

- Use streaming for long responses
- Implement request timeouts
- Cache provider availability checks
- Monitor response times

---

**Related Documentation**:
- [Architecture Overview](Architecture-Overview)
- [Configuration Guide](Configuration-Guide)
- [API Reference](API-Reference)
