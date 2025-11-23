# Multilingual Support

The AI Tutor Platform supports multiple languages throughout the entire user experience, from UI to voice interactions.

## Supported Languages

| Language | Code | UI | Voice | AI Responses |
|----------|------|----|----|--------------|
| English  | en   | ✅ | ✅ | ✅ |
| Russian  | ru   | ✅ | ✅ | ✅ |
| Spanish  | es   | ✅ | ✅ | ✅ |

## Features

### 1. User Interface Translation

All UI elements are translated:
- Navigation menus
- Buttons and labels
- Form fields
- Error messages
- Help text
- Notifications

### 2. Voice Interaction

Voice mode supports all languages:
- **Speech-to-Text**: Automatic language detection
- **Text-to-Speech**: Native pronunciation
- **Waiting Phrases**: 50+ phrases per language
- **Avatar Responses**: Language-appropriate expressions

### 3. AI Responses

AI tutors respond in the user's language:
- Automatic language detection
- Context-aware responses
- Cultural appropriateness
- Technical terminology

## Language Selection

### Automatic Detection

The platform automatically detects language from:

**Voice Input**:
```javascript
// Whisper API detects language
const { transcription, detectedLanguage } = await transcribeAudio(audioBlob);
```

**Text Input**:
```javascript
// Heuristic detection
function detectLanguage(text) {
  if (/[а-яё]/i.test(text)) return 'ru';  // Cyrillic
  if (/[ñáéíóúü¿¡]/i.test(text)) return 'es';  // Spanish chars
  return 'en';  // Default
}
```

### Manual Selection

Users can manually select language:
```svelte
<select bind:value={$selectedLanguage}>
  <option value="en">English</option>
  <option value="ru">Русский</option>
  <option value="es">Español</option>
</select>
```

## Translation System

### Translation Files

Translations are stored in structured JSON:

```javascript
// src/lib/modules/i18n/translations.js
export const translations = {
  en: {
    common: {
      welcome: "Welcome",
      login: "Log In",
      signup: "Sign Up"
    },
    chat: {
      placeholder: "Type your message...",
      send: "Send",
      voiceMode: "Voice Mode"
    }
  },
  ru: {
    common: {
      welcome: "Добро пожаловать",
      login: "Войти",
      signup: "Регистрация"
    },
    chat: {
      placeholder: "Введите сообщение...",
      send: "Отправить",
      voiceMode: "Голосовой режим"
    }
  },
  es: {
    common: {
      welcome: "Bienvenido",
      login: "Iniciar sesión",
      signup: "Registrarse"
    },
    chat: {
      placeholder: "Escribe tu mensaje...",
      send: "Enviar",
      voiceMode: "Modo de voz"
    }
  }
};
```

### Translation Helper

```javascript
// Get translation
import { t } from '$lib/modules/i18n';

const welcomeText = t('common.welcome');  // "Welcome" or "Добро пожаловать"
```

### Svelte Store

```javascript
// src/lib/modules/i18n/stores.js
import { writable } from 'svelte/store';

export const selectedLanguage = writable('en');
export const translations = writable({});
```

## Waiting Phrases

Each language has unique waiting phrases:

### English
```javascript
const englishPhrases = [
  "Hmm, let me think about that...",
  "Give me a moment to organize my thoughts...",
  "Let me check that for you...",
  "Interesting question! Let me consider..."
];
```

### Russian
```javascript
const russianPhrases = [
  "Хм, дай подумаю...",
  "Дай-ка организую мозги...",
  "Проверяю информацию...",
  "Интересный вопрос! Подумаю..."
];
```

### Spanish
```javascript
const spanishPhrases = [
  "Hmm, déjame pensar...",
  "Dame un momento para organizar mis ideas...",
  "Déjame verificar eso...",
  "¡Pregunta interesante! Déjame considerar..."
];
```

## Voice Configuration

### TTS Voices

OpenAI TTS supports all languages:

```javascript
const voiceConfig = {
  en: { voice: 'alloy', speed: 1.0 },
  ru: { voice: 'echo', speed: 0.95 },
  es: { voice: 'nova', speed: 1.0 }
};
```

### STT Configuration

Whisper API automatically detects language:

```javascript
const transcription = await openai.audio.transcriptions.create({
  file: audioFile,
  model: "whisper-1",
  language: undefined  // Auto-detect
});
```

## AI Response Language

### System Prompts

Language-specific system prompts:

```javascript
const systemPrompts = {
  en: "You are a helpful AI tutor. Provide clear, educational responses.",
  ru: "Вы полезный ИИ-репетитор. Давайте четкие образовательные ответы.",
  es: "Eres un tutor de IA útil. Proporciona respuestas educativas claras."
};
```

### Language Consistency

Maintain language throughout conversation:

```javascript
// Store session language
const sessionLanguage = get(selectedLanguage);

// Use in all AI requests
const response = await chatAPI({
  messages,
  language: sessionLanguage
});
```

## Adding New Languages

### 1. Add Translations

```javascript
// translations.js
export const translations = {
  // ... existing languages
  fr: {  // French
    common: {
      welcome: "Bienvenue",
      login: "Se connecter",
      signup: "S'inscrire"
    }
  }
};
```

### 2. Add Waiting Phrases

```javascript
// waitingPhrasesConfig.js
const WAITING_PHRASES = {
  // ... existing languages
  fr: {
    DefaultWaitingAnswer: [
      "Hmm, laissez-moi réfléchir...",
      "Un moment pour organiser mes idées..."
    ]
  }
};
```

### 3. Update Language Detector

```javascript
function detectLanguage(text) {
  if (/[а-яё]/i.test(text)) return 'ru';
  if (/[ñáéíóúü¿¡]/i.test(text)) return 'es';
  if (/[àâäéèêëïîôöùûüÿç]/i.test(text)) return 'fr';  // French
  return 'en';
}
```

### 4. Add to Language Selector

```svelte
<option value="fr">Français</option>
```

## Best Practices

### For Users

1. **Select Preferred Language**: Choose your language in settings
2. **Consistent Language**: Use same language throughout session
3. **Voice Mode**: Speak clearly in your chosen language
4. **Mixed Languages**: Avoid mixing languages in single message

### For Developers

1. **Use Translation Keys**: Never hardcode text
2. **Provide Context**: Add comments for translators
3. **Test All Languages**: Verify translations work
4. **Handle Missing**: Provide fallback to English
5. **RTL Support**: Consider right-to-left languages

## Translation Guidelines

### Writing Translations

1. **Be Concise**: Match original length when possible
2. **Be Natural**: Use native expressions
3. **Be Consistent**: Use same terms throughout
4. **Be Cultural**: Adapt to cultural context
5. **Be Technical**: Maintain technical accuracy

### Translation Keys

Use descriptive, hierarchical keys:

```javascript
// Good
"chat.voice.startRecording": "Start Recording"

// Bad
"btn1": "Start Recording"
```

## Language-Specific Features

### Date Formatting

```javascript
const formatDate = (date, language) => {
  return new Intl.DateTimeFormat(language).format(date);
};

// en: "11/23/2024"
// ru: "23.11.2024"
// es: "23/11/2024"
```

### Number Formatting

```javascript
const formatNumber = (number, language) => {
  return new Intl.NumberFormat(language).format(number);
};

// en: "1,234.56"
// ru: "1 234,56"
// es: "1.234,56"
```

### Currency

```javascript
const formatCurrency = (amount, language) => {
  const currencies = { en: 'USD', ru: 'RUB', es: 'EUR' };
  return new Intl.NumberFormat(language, {
    style: 'currency',
    currency: currencies[language]
  }).format(amount);
};
```

## Troubleshooting

### Wrong Language Detected

**Solution**: Manually select language in settings

### Missing Translations

**Solution**: Add translations or use fallback

### Voice Not Working

**Solution**: Check language is supported by TTS/STT

### Mixed Language Responses

**Solution**: Ensure consistent language throughout session

## Configuration

### Environment Variables

```bash
# Default language
VITE_DEFAULT_LANGUAGE=en

# Supported languages (comma-separated)
VITE_SUPPORTED_LANGUAGES=en,ru,es

# Fallback language
VITE_FALLBACK_LANGUAGE=en
```

### Runtime Configuration

```javascript
// src/lib/config/i18n.js
export const I18N_CONFIG = {
  defaultLanguage: 'en',
  supportedLanguages: ['en', 'ru', 'es'],
  fallbackLanguage: 'en',
  detectFromBrowser: true,
  persistSelection: true
};
```

## Future Enhancements

Planned language features:
- [ ] More languages (French, German, Chinese, etc.)
- [ ] Automatic translation of user messages
- [ ] Language learning mode
- [ ] Dialect support
- [ ] Regional variations
- [ ] Custom vocabulary per course

---

**Related Documentation**:
- [Voice Chat System](Voice-Chat-System)
- [Configuration Guide](Configuration-Guide)
- [Contributing Guide](Contributing-Guide)
