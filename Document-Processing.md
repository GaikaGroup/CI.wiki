# Document Processing

The AI Tutor Platform includes powerful document processing capabilities that enable students to upload course materials and get AI-powered assistance based on document content.

## Overview

The document processing system combines:
- **OCR (Optical Character Recognition)** - Extract text from images and PDFs
- **Vision API** - Understand visual content with GPT-4 Vision
- **GraphRAG Integration** - Build knowledge graphs from documents
- **Multi-format Support** - Handle PDFs, images, and text files

## Supported Formats

### Images
- **JPEG/JPG** - Photos and scanned documents
- **PNG** - Screenshots and diagrams
- **WebP** - Modern image format
- **Max Size**: 10MB per file

### Documents
- **PDF** - Multi-page documents
- **Text Files** - Plain text content
- **Max Size**: 10MB per file

## Processing Pipeline

### 1. Upload

```javascript
// Upload document via API
POST /api/documents/upload
Content-Type: multipart/form-data

{
  file: <file blob>,
  courseId: "course_123",
  materialId: "material_456"
}
```

### 2. Format Detection

The system automatically detects file type:
- PDF → PDF.js extraction
- Image → Tesseract.js OCR + GPT-4 Vision
- Text → Direct processing

### 3. Text Extraction

**For PDFs**:
```javascript
import { PdfJSEngine } from '$lib/modules/document/engines/PdfJSEngine';

const engine = new PdfJSEngine();
const result = await engine.extractText(pdfBuffer);
// Returns: { text, pageCount, metadata }
```

**For Images**:
```javascript
import { TesseractEngine } from '$lib/modules/document/engines/TesseractEngine';

const engine = new TesseractEngine();
const result = await engine.recognizeText(imageBuffer);
// Returns: { text, confidence, language }
```

### 4. Vision API Processing

When images are uploaded, GPT-4 Vision automatically analyzes:
- Text content (handwritten and printed)
- Diagrams and charts
- Mathematical formulas
- Measurement instruments
- Visual context

```javascript
// Automatic vision API activation
if (file.type.startsWith('image/')) {
  const visionResult = await processWithVision(imageBuffer);
  // Combines OCR + visual understanding
}
```

### 5. Knowledge Graph Creation

Extracted text is processed through GraphRAG:

```javascript
// Create knowledge graph nodes
const nodes = await graphRAGService.processDocument({
  courseId,
  materialId,
  content: extractedText,
  metadata: {
    fileName,
    pageCount,
    uploadDate
  }
});
```

## OCR Engines

### Tesseract.js (Local)

**Advantages**:
- ✅ Free and open source
- ✅ Runs in browser
- ✅ No API costs
- ✅ Privacy (data stays local)

**Limitations**:
- ⚠️ Lower accuracy than Vision API
- ⚠️ Struggles with handwriting
- ⚠️ Slower processing

**Configuration**:
```javascript
const tesseractConfig = {
  lang: 'eng+rus+spa',  // Multi-language support
  tessedit_char_whitelist: '',  // No restrictions
  preserve_interword_spaces: '1'
};
```

### GPT-4 Vision API

**Advantages**:
- ✅ Highest accuracy
- ✅ Understands context
- ✅ Handles handwriting
- ✅ Recognizes diagrams
- ✅ Fast processing

**Limitations**:
- ⚠️ Costs money ($0.01 per image)
- ⚠️ Requires internet
- ⚠️ API rate limits

**Use Cases**:
- Handwritten notes
- Complex diagrams
- Mathematical formulas
- Measurement readings
- Mixed content (text + images)

## Vision API Features

### Automatic Activation

The system automatically uses Vision API when:
1. Image file is uploaded
2. User asks about visual content
3. OCR confidence is low

```javascript
// Automatic model selection
const model = hasImages ? 'gpt-4o' : 'gpt-3.5-turbo';
```

### Visual Understanding

**What Vision API Can Recognize**:

**Text Content**:
- Printed text (99%+ accuracy)
- Handwritten text (80%+ accuracy)
- Multiple languages
- Mixed fonts and sizes

**Visual Elements**:
- Charts and graphs
- Diagrams and flowcharts
- Mathematical equations
- Chemical formulas
- Musical notation

**Measurements**:
- Thermometers
- Rulers and scales
- Gauges and meters
- Clocks and timers

**Example Query**:
```
User uploads thermometer image
User: "What's the temperature reading?"
AI: "The thermometer shows 37.5°C (99.5°F)"
```

## Document Context in Chat

### Session-Level Context

All uploaded documents are available throughout the session:

```javascript
// Documents persist in session
const sessionDocuments = get(selectedImages);
// Available to all messages in session
```

### OCR Context Building

```javascript
function buildOCRContextForChat() {
  const documents = get(selectedImages);
  const ocrResults = get(ocrResultsStore);
  
  let context = '';
  documents.forEach(doc => {
    const result = ocrResults[doc.id];
    if (result?.text) {
      context += `\n\nDocument: ${doc.name}\n${result.text}`;
    }
  });
  
  return context;
}
```

### AI Integration

```javascript
// Enhanced message with document context
const enhancedMessage = {
  role: 'user',
  content: userMessage + buildOCRContextForChat()
};

// AI can reference document content
const response = await chatAPI(enhancedMessage);
```

## Use Cases

### 1. Homework Help

**Scenario**: Student uploads homework problem image

```
User: [uploads math problem image]
User: "How do I solve this?"

AI: "Looking at the equation in your image: 2x + 5 = 15
     Let me walk you through the solution..."
```

### 2. Textbook Questions

**Scenario**: Student uploads textbook page

```
User: [uploads textbook PDF page]
User: "Explain the concept on this page"

AI: "Based on the textbook page, this section covers photosynthesis.
     The key points are..."
```

### 3. Lab Reports

**Scenario**: Student uploads lab measurement

```
User: [uploads thermometer photo]
User: "What's the temperature?"

AI: "The thermometer shows 23.5°C. This is room temperature,
     which is typical for this type of experiment..."
```

### 4. Diagram Analysis

**Scenario**: Student uploads biology diagram

```
User: [uploads cell diagram]
User: "Label the parts of this cell"

AI: "Looking at your diagram, I can identify:
     1. Nucleus (center)
     2. Mitochondria (oval shapes)
     3. Cell membrane (outer boundary)..."
```

## Performance Optimization

### Caching

```javascript
// Cache OCR results
const ocrCache = new Map();

function getCachedOCR(fileHash) {
  return ocrCache.get(fileHash);
}

function cacheOCR(fileHash, result) {
  ocrCache.set(fileHash, result);
}
```

### Parallel Processing

```javascript
// Process multiple documents in parallel
const results = await Promise.all(
  files.map(file => processDocument(file))
);
```

### Progressive Loading

```javascript
// Show progress during processing
onProgress: (progress) => {
  console.log(`Processing: ${progress}%`);
  updateUI(progress);
}
```

## Error Handling

### OCR Failures

```javascript
try {
  const result = await ocrEngine.process(image);
} catch (error) {
  // Fallback to Vision API
  const visionResult = await visionAPI.process(image);
}
```

### Low Confidence

```javascript
if (ocrResult.confidence < 0.7) {
  // Warn user about low accuracy
  showWarning('OCR confidence is low. Results may be inaccurate.');
  
  // Suggest Vision API
  suggestVisionAPI();
}
```

### File Size Limits

```javascript
if (file.size > 10 * 1024 * 1024) {
  throw new Error('File size exceeds 10MB limit');
}
```

## Configuration

### Environment Variables

```bash
# Vision API
VITE_OPENAI_VISION_MODEL=gpt-4o
VITE_ENABLE_AUTO_VISION=true

# OCR Settings
VITE_OCR_LANGUAGE=eng+rus+spa
VITE_OCR_CONFIDENCE_THRESHOLD=0.7

# File Upload
VITE_MAX_FILE_SIZE=10485760  # 10MB
VITE_ALLOWED_FORMATS=pdf,jpg,jpeg,png,webp
```

### OCR Engine Selection

```javascript
// Choose OCR engine
const engine = config.useVisionAPI 
  ? new VisionAPIEngine()
  : new TesseractEngine();
```

## API Reference

### Upload Document

```javascript
POST /api/documents/upload

Request:
  Content-Type: multipart/form-data
  file: <file blob>
  courseId: string
  materialId: string

Response:
  {
    success: true,
    data: {
      documentId: string,
      extractedText: string,
      pageCount: number,
      processingTime: number,
      knowledgeGraphNodes: number
    }
  }
```

### Process with OCR

```javascript
POST /api/documents/ocr

Request:
  Content-Type: multipart/form-data
  image: <image blob>
  language: string (optional)

Response:
  {
    success: true,
    data: {
      text: string,
      confidence: number,
      processingTime: number
    }
  }
```

## Best Practices

### For Users

1. **Image Quality**: Use high-resolution images (300+ DPI)
2. **Lighting**: Ensure good lighting, avoid shadows
3. **Orientation**: Keep text horizontal
4. **Format**: Use PDF for multi-page documents
5. **Size**: Compress large files before upload

### For Developers

1. **Validate Files**: Check format and size before processing
2. **Cache Results**: Store OCR results to avoid reprocessing
3. **Handle Errors**: Provide fallback options
4. **Show Progress**: Keep users informed during processing
5. **Optimize Images**: Resize/compress before OCR

## Troubleshooting

### Poor OCR Accuracy

**Solutions**:
- Use higher resolution images
- Improve lighting and contrast
- Try Vision API instead
- Manually correct extracted text

### Slow Processing

**Solutions**:
- Reduce image size
- Use parallel processing
- Enable caching
- Optimize OCR settings

### Vision API Errors

**Solutions**:
- Check API key and credits
- Verify image format
- Reduce image size
- Check rate limits

## Future Enhancements

Planned improvements:
- [ ] Batch document processing
- [ ] Document comparison
- [ ] Automatic summarization
- [ ] Multi-language translation
- [ ] Handwriting recognition improvement
- [ ] Audio transcription
- [ ] Video processing

---

**Related Documentation**:
- [GraphRAG Knowledge System](GraphRAG-Knowledge-System)
- [Voice Chat System](Voice-Chat-System)
- [API Reference](API-Reference)
