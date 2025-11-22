# Voice Chat System

The AI Tutor Platform features a revolutionary voice interaction system that provides natural, real-time conversations with an AI tutor. This system combines speech recognition, text-to-speech synthesis, and an animated avatar for an immersive learning experience.

## Overview

The voice chat system enables students to:
- Speak questions naturally instead of typing
- Hear responses in high-quality synthesized speech
- See an animated cat avatar that lip-syncs with the speech
- Experience natural conversation flow with intelligent waiting phrases
- Interact in multiple languages (English, Russian, Spanish)

## Key Features

### 🎤 Speech-to-Text (STT)
- **Provider**: OpenAI Whisper API
- **Accuracy**: Industry-leading transcription quality
- **Languages**: Automatic language detection
- **Speed**: 100-500ms transcription time

### 🔊 Text-to-Speech (TTS)
- **Provider**: OpenAI TTS API
- **Quality**: Professional, natural-sounding voices
- **Voices**: 6 different voice options (alloy, echo, fable, onyx, nova, shimmer)
- **Speed**: 200-500ms synthesis time
- **Streaming**: Real-time audio generation

### 😸 Animated Cat Avatar
- **Lip Sync**: Real-time mouth movement synchronized with audio
- **Emotions**: Dynamic facial expressions based on conversation context
- **States**: Idle, Listening, Thinking, Speaking
- **Technology**: TensorFlow.js for face detection and animation

### ⏳ Waiting Phrases
- **Purpose**: Eliminate awkward silence during AI processing
- **Variety**: 150+ unique phrases across 3 languages
- **Categories**: Standard and detailed response phrases
- **Intelligence**: Avoids repetition with history tracking

## Architecture

### System Components

```
User Speech → Whisper STT → Language Detection
                                    ↓
                          Message Handler
                                    ↓
                    ┌───────────────┴───────────────┐
                    ↓                               ↓
            Waiting Phrases                    OCR Service
                    ↓                               ↓
            TTS Synthesis                   Enhanced Services
                    ↓                               ↓
            Audio Buffer  ←─────────────────  Chat API
                    ↓                               ↓
            Cat Avatar                      Streaming Handler
                    ↓                               ↓
            User Hears Response            TTS Coordinator
```

### Core Services

#### 1. Voice Mode Manager
Central coordinator for voice mode lifecycle:
- Initializes all voice components
- Manages session state
- Coordinates cleanup
- Handles mode transitions

#### 2. Message Handler
Processes transcribed speech:
- Integrates with OCR for document context
- Updates session titles
- Routes to AI services
- Manages image attachments

#### 3. Streaming Response Handler
Intelligent real-time processing:
- Detects sentence boundaries
- Prevents duplicate chunks
- Supports multilingual punctuation
- Handles incomplete sentences

#### 4. Streaming TTS Coordinator
Parallel speech synthesis:
- Synthesizes up to 3 sentences simultaneously
- Manages synthesis queue
- Handles errors gracefully
- Tracks performance metrics

#### 5. Audio Buffer Manager
Professional audio management:
- Web Audio API for low latency
- Seamless segment transitions
- Automatic memory cleanup
- Interruption support

#### 6. Waiting Phrases Service
Natural conversation flow:
- 150+ phrases in 3 languages
- Category-based selection
- History tracking to avoid repetition
- Pre-caching for instant playback

## User Experience Flow

### Complete Voice Interaction

1. **User Speaks** (0-100ms)
   - Click microphone button
   - Speak question naturally
   - Visual feedback shows recording

2. **Transcription** (100-500ms)
   - Audio sent to Whisper API
   - Language automatically detected
   - Text displayed in chat

3. **Waiting Phrase** (200ms)
   - Instant playback begins
   - Avatar shows "thinking" state
   - Natural phrase in user's language
   - Example: "Hmm, let me organize this logically..."

4. **OCR Processing** (500-2000ms, if documents present)
   - Parallel with waiting phrase
   - Extracts text from PDFs/images
   - Adds context to AI request

5. **AI Response Generation** (1000ms+)
   - Streaming response from AI
   - Sentence-by-sentence processing
   - Parallel TTS synthesis

6. **Speech Synthesis** (200-500ms per sentence)
   - Up to 3 sentences synthesized in parallel
   - Audio buffered for smooth playback
   - Avatar lip-sync prepared

7. **Playback** (continuous)
   - Seamless transition from waiting phrase
   - Avatar lip-syncs with speech
   - Emotions change based on content
   - User hears complete response

### Performance Targets

- **Time to First Audio**: < 2 seconds
- **Inter-Sentence Delay**: < 100ms
- **Complete Interaction**: < 8 seconds
- **Avatar Frame Rate**: 60fps
- **Memory Usage**: < 50MB for audio buffers

## Multilingual Support

### Supported Languages

| Language | Code | Waiting Phrases | TTS Quality | STT Accuracy |
|----------|------|-----------------|-------------|--------------|
| English  | en   | 50+             | ⭐⭐⭐⭐⭐   | 98%+         |
| Russian  | ru   | 50+             | ⭐⭐⭐⭐⭐   | 97%+         |
| Spanish  | es   | 50+             | ⭐⭐⭐⭐⭐   | 97%+         |

### Language Detection

**From Speech** (Whisper API):
```javascript
const { transcription, detectedLanguage } = await transcribeAudio(audioBlob);
// Automatic language detection from audio
```

**From Text** (Heuristics):
```javascript
function detectLanguageFromText(text) {
  if (/[а-яё]/i.test(text)) return 'ru';  // Cyrillic
  if (/[ñáéíóúü¿¡]/i.test(text)) return 'es';  // Spanish chars
  return 'en';  // Default to English
}
```

### Language Consistency

The system maintains language consistency throughout a conversation:
- Waiting phrases match detected language
- TTS uses appropriate voice for language
- UI updates to match language
- Session language persists

## Cat Avatar Animation

### Animation States

**Idle State**:
- Gentle breathing animation
- Occasional blinks
- Neutral expression
- Waiting for interaction

**Listening State**:
- Attentive expression
- Ears perked up
- Eyes focused
- Microphone indicator active

**Thinking State**:
- Thoughtful expression
- Slight head tilt
- Waiting phrase playing
- Processing indicator

**Speaking State**:
- Mouth movements synchronized with audio
- 12 different mouth positions
- Emotion-based expressions
- Natural blinking

### Lip Sync Technology

The avatar uses real-time audio analysis for natural lip synchronization:

```javascript
// Analyze audio frequencies
const amplitude = analyzeAudioFrequencies(audioData);

// Map to mouth position (0-11)
const mouthPosition = getMouthPosition(amplitude);

// Update avatar
avatarStateManager.updateMouthPosition(mouthPosition);
```

### Emotion Detection

Emotions are detected from AI response content:

```javascript
const emotion = determineEmotion(responseText);
// Possible emotions: happy, sad, surprised, angry, neutral

avatarStateManager.transitionToState({ emotion });
```

## Waiting Phrases System

### Purpose

Waiting phrases eliminate awkward silence during AI processing, making conversations feel more natural and engaging.

### Phrase Categories

**Default Waiting Phrases** (Standard responses):
- "Hmm, let me think about that..."
- "Give me a moment to organize my thoughts..."
- "Let me check that for you..."
- "Interesting question! Let me consider..."

**Detailed Waiting Phrases** (Complex queries):
- "This requires careful analysis. Let me break it down..."
- "I'm gathering all the relevant information..."
- "Let me organize this logically for you..."
- "This is a complex topic. Give me a moment..."

### Phrase Selection Logic

```javascript
// Select appropriate phrase based on query type
const phraseType = isDetailedQuery(userMessage) 
  ? 'DetailedWaitingAnswer' 
  : 'DefaultWaitingAnswer';

// Get phrase in user's language
const phrase = await waitingPhrasesService.selectWaitingPhrase(
  language,
  phraseType
);

// Avoid recent phrases
const uniquePhrase = avoidRecentPhrases(phrase, phraseHistory);
```

### Performance

- **Selection Time**: < 100ms
- **Synthesis Time**: 200-500ms (or instant if pre-cached)
- **Playback**: Immediate
- **Memory**: Minimal (phrases are text until synthesized)

## Configuration

### Voice Settings

```bash
# .env configuration

# Enable voice features
VITE_VOICE_INTERRUPTION_ENABLED=true
VITE_AVATAR_EMOTIONS_ENABLED=true
VITE_VOICE_DIAGNOSTICS_ENABLED=false

# Waiting phrases
VITE_WAITING_PHRASES_DEFAULT=DefaultWaitingAnswer
VITE_WAITING_PHRASES_DETAILED=DetailedWaitingAnswer

# OpenAI TTS settings
VITE_OPENAI_TTS_VOICE=alloy  # alloy, echo, fable, onyx, nova, shimmer
VITE_OPENAI_TTS_SPEED=1.0    # 0.25 to 4.0
```

### Runtime Configuration

```javascript
const VOICE_CONFIG = {
  maxParallelSynthesis: 3,      // Parallel TTS requests
  audioBufferSize: 5,           // Max buffered segments
  transitionDelay: 75,          // ms between segments
  amplitudeThreshold: 0.02,     // Lip sync sensitivity
  sentenceMinLength: 3          // Min chars for sentence
};
```

## Using Voice Mode

### Activating Voice Mode

1. Click the microphone button in the chat interface
2. Grant microphone permissions if prompted
3. Wait for "Listening..." indicator
4. Speak your question clearly
5. Click stop or wait for automatic stop

### Best Practices

**For Best Results**:
- Speak clearly and at normal pace
- Use a quiet environment
- Position microphone 6-12 inches away
- Pause briefly between sentences
- Avoid background noise

**Question Types**:
- ✅ "Explain photosynthesis"
- ✅ "How do I solve this equation?"
- ✅ "What's in this document?" (with uploaded PDF)
- ✅ "Can you help me understand this concept?"

### Voice with Documents

Upload documents before or during voice interaction:

1. Click camera icon to upload PDF/image
2. Wait for OCR processing
3. Ask voice questions about the document
4. AI will reference document content in responses

Example:
```
User: [uploads resume PDF]
User: "Tell me about the work experience"
AI: "According to the document, the candidate has 5 years of experience in..."
```

## Troubleshooting

### Common Issues

**Microphone Not Working**:
- Check browser permissions
- Verify microphone is connected
- Try different browser
- Check system audio settings

**Poor Transcription Quality**:
- Reduce background noise
- Speak more clearly
- Check microphone quality
- Ensure good internet connection

**Avatar Not Animating**:
- Check TensorFlow.js loaded
- Verify WebGL support
- Clear browser cache
- Try different browser

**Audio Playback Issues**:
- Check speaker/headphone connection
- Verify browser audio permissions
- Test with different audio output
- Check volume settings

**Waiting Phrases Not Playing**:
- Verify TTS service connection
- Check audio permissions
- Review console for errors
- Test phrase configuration

### Debug Mode

Enable voice diagnostics:

```bash
# .env
VITE_VOICE_DIAGNOSTICS_ENABLED=true
```

This provides:
- Detailed timing logs
- Audio buffer status
- Synthesis queue state
- Performance metrics

### Performance Monitoring

```javascript
// Check voice performance
console.log('[Voice Performance]', {
  transcriptionTime: 450,  // ms
  synthesisTime: 320,      // ms
  totalLatency: 1200,      // ms
  bufferUsage: '15MB',
  queueLength: 2
});
```

## Advanced Features

### Voice Interruption

Users can interrupt AI responses:
- Click stop button during playback
- System gracefully stops current audio
- Clears synthesis queue
- Ready for new input

### Conversation Flow Management

Natural pacing with:
- Appropriate pauses between sentences
- Smooth transitions
- Context-aware timing
- Emotion-based delivery

### Voice Preferences Panel

Customize voice experience:
- Select TTS voice (6 options)
- Adjust speech speed
- Enable/disable avatar
- Configure waiting phrases
- Set language preference

## API Integration

### Whisper API (Speech-to-Text)

```javascript
POST https://api.openai.com/v1/audio/transcriptions

Headers:
  Authorization: Bearer YOUR_API_KEY
  Content-Type: multipart/form-data

Body:
  file: audio.webm
  model: whisper-1
  language: en (optional)
  response_format: json
```

### OpenAI TTS API (Text-to-Speech)

```javascript
POST https://api.openai.com/v1/audio/speech

Headers:
  Authorization: Bearer YOUR_API_KEY
  Content-Type: application/json

Body:
  {
    model: "tts-1",
    voice: "alloy",
    input: "Hello, how can I help you today?",
    speed: 1.0
  }
```

## Cost Considerations

### OpenAI Pricing (as of 2024)

**Whisper (STT)**:
- $0.006 per minute of audio
- Average question: ~5 seconds = $0.0005

**TTS**:
- $15 per 1M characters
- Average response: ~200 chars = $0.003

**Total per interaction**: ~$0.0035

### Cost Optimization

- Use local LLM (Ollama) for AI responses
- Cache common waiting phrases
- Batch TTS requests when possible
- Monitor usage with admin dashboard

## Future Enhancements

Planned improvements:
- [ ] Real-time streaming TTS (word-by-word)
- [ ] Voice cloning for personalized tutors
- [ ] Emotion recognition from voice tone
- [ ] Multi-speaker conversations
- [ ] Voice commands for navigation
- [ ] Offline voice mode with local models

---

*Last updated: November 22, 2025*  
*Platform Version: 1.1.0*

**Related Documentation**:
- [Voice Chat Architecture](https://github.com/GaikaGroup/CI/blob/main/VOICE_CHAT_ARCHITECTURE.md)
- [Cat Avatar Implementation](https://github.com/GaikaGroup/CI/blob/main/docs/cat-avatar-implementation.md)
- [Multilingual Support](Multilingual-Support)
- [API Reference](API-Reference)
