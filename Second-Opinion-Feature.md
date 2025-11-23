# Second Opinion Feature

Get multiple AI perspectives on the same question to enhance learning and critical thinking.

## Overview

The Second Opinion feature allows students to:
- Request alternative explanations from different AI providers
- Compare different approaches to solving problems
- Identify areas of agreement and disagreement
- Develop critical thinking skills
- Choose the explanation that works best for them

## How It Works

### 1. Primary Response

Student asks a question and receives initial AI response:

```
User: "Explain photosynthesis"
Primary AI (OpenAI): "Photosynthesis is the process by which plants..."
```

### 2. Request Second Opinion

Click "Get Second Opinion" button to request alternative response:

```
Second Opinion AI (Ollama): "Photosynthesis can be understood as..."
```

### 3. Compare Responses

Both responses are displayed side-by-side for comparison.

### 4. Provide Feedback

Rate which response was more helpful.

## AI Providers

### OpenAI (GPT Models)

**Strengths**:
- Comprehensive explanations
- High accuracy
- Good at complex topics
- Consistent quality

**Best For**:
- Detailed explanations
- Complex problems
- Research topics
- Technical subjects

### Ollama (Local Models)

**Strengths**:
- Different perspective
- Fast responses
- Privacy-focused
- No API costs

**Best For**:
- Quick answers
- Alternative viewpoints
- Practice problems
- General questions

## Use Cases

### 1. Math Problems

**Scenario**: Different solution approaches

```
Primary: "Let's solve using substitution method..."
Second Opinion: "I'll use the elimination method instead..."

Result: Student learns multiple solution strategies
```

### 2. Concept Explanations

**Scenario**: Different explanation styles

```
Primary: "Technically speaking, photosynthesis involves..."
Second Opinion: "Think of photosynthesis like a factory..."

Result: Student gets both technical and analogical explanations
```

### 3. Essay Feedback

**Scenario**: Different perspectives on writing

```
Primary: "Your thesis is strong, but consider..."
Second Opinion: "The structure is good, however..."

Result: Student gets comprehensive feedback
```

### 4. Problem-Solving

**Scenario**: Multiple approaches

```
Primary: "Break this down into steps: 1, 2, 3..."
Second Opinion: "Let's approach this differently..."

Result: Student learns flexible problem-solving
```

## Divergence Analysis

The system analyzes differences between responses:

### Divergence Levels

**Low Divergence** (Similar responses):
- Both AIs agree on main points
- Minor differences in wording
- Consistent conclusions

**Medium Divergence** (Some differences):
- Different emphasis or approach
- Same conclusion, different path
- Complementary information

**High Divergence** (Significant differences):
- Different interpretations
- Conflicting information
- Alternative conclusions

### Divergence Data

```javascript
{
  divergenceLevel: "medium",
  divergenceData: {
    keyDifferences: [
      "Primary emphasized X, opinion emphasized Y",
      "Different approach to solving problem"
    ],
    similarityScore: 0.75,
    conflictingPoints: ["point1", "point2"]
  }
}
```

## Implementation

### Request Second Opinion

```javascript
POST /api/chat/second-opinion

Request:
{
  messageId: "msg_123",
  sessionId: "session_456",
  alternativeProvider: "ollama"
}

Response:
{
  success: true,
  data: {
    opinion: "Alternative perspective...",
    provider: "ollama",
    model: "phi3:mini",
    divergenceLevel: "medium",
    divergenceData: {...}
  }
}
```

### Database Schema

```sql
CREATE TABLE second_opinions (
  id TEXT PRIMARY KEY,
  primary_message_id TEXT REFERENCES messages(id),
  opinion_message_id TEXT REFERENCES messages(id),
  session_id TEXT REFERENCES sessions(id),
  user_id TEXT REFERENCES users(id),
  primary_provider TEXT,
  opinion_provider TEXT,
  divergence_level TEXT,
  divergence_data JSONB,
  created_at TIMESTAMP
);
```

### Feedback System

```javascript
POST /api/second-opinions/:id/feedback

Request:
{
  helpful: true,
  comment: "The second opinion helped me understand better"
}
```

## User Interface

### Second Opinion Button

```svelte
<button on:click={requestSecondOpinion}>
  <RefreshIcon />
  Get Second Opinion
</button>
```

### Comparison View

```svelte
<div class="comparison">
  <div class="primary-response">
    <h3>Primary Response (OpenAI)</h3>
    <p>{primaryResponse}</p>
  </div>
  
  <div class="second-opinion">
    <h3>Second Opinion (Ollama)</h3>
    <p>{secondOpinion}</p>
    <DivergenceBadge level={divergenceLevel} />
  </div>
</div>
```

### Divergence Indicator

```svelte
<div class="divergence-badge {divergenceLevel}">
  {#if divergenceLevel === 'low'}
    <CheckIcon /> Similar responses
  {:else if divergenceLevel === 'medium'}
    <InfoIcon /> Some differences
  {:else}
    <AlertIcon /> Significant differences
  {/if}
</div>
```

## Configuration

### Provider Selection

```javascript
// Automatic provider selection
const alternativeProvider = primaryProvider === 'openai' 
  ? 'ollama' 
  : 'openai';
```

### Request Settings

```javascript
const secondOpinionConfig = {
  useAlternativeProvider: true,
  includeDivergenceAnalysis: true,
  maxRetries: 2,
  timeout: 30000
};
```

## Benefits for Learning

### 1. Critical Thinking

Students learn to:
- Evaluate different explanations
- Identify key concepts
- Compare approaches
- Form their own understanding

### 2. Deeper Understanding

Multiple perspectives provide:
- Comprehensive coverage
- Different angles
- Complementary information
- Reinforced concepts

### 3. Confidence Building

Students gain confidence by:
- Seeing consistent information
- Understanding multiple approaches
- Choosing what works for them
- Verifying their understanding

### 4. Metacognition

Students develop:
- Awareness of learning strategies
- Ability to evaluate explanations
- Preference for certain approaches
- Self-directed learning skills

## Best Practices

### When to Use Second Opinion

**Good Use Cases**:
- Complex topics
- Conflicting information
- Multiple solution methods
- Important decisions
- Exam preparation

**Less Useful For**:
- Simple factual questions
- Definitions
- Basic calculations
- Time-sensitive queries

### Interpreting Differences

**If Responses Agree**:
- Information is likely accurate
- Concept is well-established
- Proceed with confidence

**If Responses Differ**:
- Research further
- Ask clarifying questions
- Consult additional sources
- Discuss with instructor

## Analytics

### Tracking Usage

```javascript
// Track second opinion requests
{
  totalRequests: 1234,
  byProvider: {
    openai: 567,
    ollama: 667
  },
  averageDivergence: 0.45,
  helpfulnessRate: 0.82
}
```

### Divergence Statistics

```javascript
// Analyze divergence patterns
{
  lowDivergence: 45%,
  mediumDivergence: 40%,
  highDivergence: 15%
}
```

## Limitations

### Provider Availability

- Requires both providers configured
- Ollama must be running for local opinions
- API rate limits apply

### Response Time

- Second opinion takes additional time
- May be slower than primary response
- Consider timeout settings

### Cost Considerations

- Each second opinion uses API credits
- Monitor usage for cost control
- Consider using local models

## Future Enhancements

Planned improvements:
- [ ] Three-way comparisons
- [ ] Expert human opinions
- [ ] Peer student opinions
- [ ] Historical comparison
- [ ] Confidence scores
- [ ] Automatic fact-checking

## Troubleshooting

### Second Opinion Not Available

**Check**:
- Alternative provider configured
- Provider is running (Ollama)
- API keys valid
- Network connection

### Slow Response

**Solutions**:
- Use faster models
- Increase timeout
- Check provider status
- Optimize prompts

### High Divergence

**Actions**:
- Research topic further
- Ask clarifying questions
- Consult additional sources
- Flag for review

## Configuration

### Environment Variables

```bash
# Enable second opinion feature
VITE_ENABLE_SECOND_OPINION=true

# Default alternative provider
VITE_SECOND_OPINION_PROVIDER=ollama

# Divergence analysis
VITE_ENABLE_DIVERGENCE_ANALYSIS=true
```

### Provider Settings

```javascript
const secondOpinionProviders = {
  openai: {
    model: 'gpt-3.5-turbo',
    temperature: 0.7
  },
  ollama: {
    model: 'phi3:mini',
    temperature: 0.5
  }
};
```

---

**Related Documentation**:
- [LLM Provider System](LLM-Provider-System)
- [API Reference](API-Reference)
- [Configuration Guide](Configuration-Guide)
