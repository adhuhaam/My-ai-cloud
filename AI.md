# AI Stack & Architecture

## Core Architecture

```txt
YOU
 ↓
OpenClaw (Agent / Automation Layer)
 ↓
Ollama (Model Runtime)
 ↓
Models (Qwen / Phi / DeepSeek / Llama)
 ↓
macOS + Browser + OCR + Files
```

## Mental Model

- OpenClaw = hands/operator
- Models = brain/intelligence
- Ollama = runtime/model manager

---

# Recommended Stack For Current Hardware

Device:
- MacBook Pro 2016
- macOS Sonoma
- Intel-based

Goals:
- Fast local AI
- Browser automation
- Day-to-day assistant
- OCR/passport extraction
- Development assistance
- AI workstation

---

# Recommended Models

## Main Assistant

### Qwen2.5 3B

```bash
ollama run qwen2.5:3b
```

Purpose:
- Best balance of speed + intelligence
- Excellent for OpenClaw
- Good reasoning
- Good automation support
- Stable on older Macs

---

## Fast Lightweight Assistant

### Phi3 Mini

```bash
ollama run phi3:mini
```

Purpose:
- Extremely fast
- Lightweight
- Quick tasks
- Fast replies

---

## Optional Conversational Model

### Llama 3.2 3B

```bash
ollama run llama3.2:3b
```

Purpose:
- More natural conversations
- Better conversational reasoning
- Agent interactions

---

## Coding Model

### DeepSeek Coder

```bash
ollama run deepseek-coder:1.3b
```

Purpose:
- Coding
- Refactoring
- API generation
- Debugging
- React Native assistance

---

# OpenClaw Configuration

```env
OPENAI_BASE_URL=http://localhost:11434/v1
OPENAI_API_KEY=ollama
```

This gives:
- Free local AI
- No token billing
- Offline support
- Local privacy

---

# OCR Stack

## Tesseract OCR

```bash
brew install tesseract
```

## PaddleOCR

```bash
pip install paddleocr paddlepaddle
```

---

# Vision Models

## Llava

```bash
ollama run llava
```

Purpose:
- Screenshot understanding
- Image reasoning
- Vision + text workflows

---

# Remote Access

## Tailscale

Purpose:
- Remote AI workstation access
- Access OpenClaw remotely
- Secure networking
- Remote browser control

---

# Recommended Workflow

```txt
User Request
 ↓
OpenClaw
 ↓
Qwen/Phi
 ↓
OCR or Browser
 ↓
Automation
 ↓
Result
```

---

# Future Additions

- Open WebUI
- Vector database
- Whisper voice input
- Piper voice output
- RAG memory
- GitHub integrations
- Self-improving workflows

---

# Final Recommended Stack

```txt
OpenClaw
 ↓
Ollama
 ↓
Qwen2.5 3B
 ↓
Tesseract OCR
 ↓
Browser Automation
 ↓
Memory Systems
 ↓
Tailscale Remote Access
```
