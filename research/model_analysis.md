# Model Selection & Analysis

## Decision: Mistral 7B (via Ollama)

### Model Comparison Matrix

| Model | Params | Quantized Size | Inference Speed (Pi 5) | Task Planning | Reasoning | Voice Commands | Notes |
|-------|--------|-----------------|----------------------|---------------|-----------|-----------------|-------|
| **Mistral 7B** | 7B | 2.8GB (4-bit) | ~5 tok/s | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | **RECOMMENDED** |
| Llama 2 7B | 7B | 2.8GB (4-bit) | ~3-4 tok/s | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | Good but slower |
| Phi 2.7B | 2.7B | 1.4GB (4-bit) | ~8 tok/s | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | Too small for planning |
| Qwen 7B | 7B | 2.8GB (4-bit) | ~4 tok/s | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ (multilingual) | Overkill, supports 32k context |
| Neural Chat 7B | 7B | 2.8GB (4-bit) | ~5 tok/s | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Specialized for chat, less planning |
| Dolphin 2.5 7B | 7B | 2.8GB (4-bit) | ~5 tok/s | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Good but less popular support |

### Why Mistral 7B?

**Strengths**:
1. **Planning & Task Decomposition**: Excels at breaking down complex reminders into actionable steps
2. **Instruction Following**: Designed specifically for chat/instruction, not just text completion
3. **Speed**: ~5 tokens/sec on Pi 5 — acceptable for voice-based interaction
4. **Context Window**: 32k tokens (supports long conversation history)
5. **Community**: Widely adopted, extensive quantization support via Ollama
6. **Memory Efficiency**: 4-bit quantization shrinks from 14GB → 2.8GB

**Performance Profile**:
- Voice transcription (Whisper): ~1-2 sec per 10 seconds of audio
- Model inference (Mistral): ~2-3 sec for typical reminder ("remind me to water plants at 3pm")
- Total latency: ~3-5 sec — acceptable for voice interface

### Ollama: The Magic Wrapper

**Ollama** handles:
- Automatic quantization (GGUF format, 4-bit/8-bit/fp16)
- Model downloads and caching
- Simple REST API (`http://localhost:11434`)
- Resource management (offloading to GPU if available, CPU only on Pi)
- Version management

**Why Ollama > Raw LLaMA.cpp?**
- No manual model conversion needed
- One command: `ollama run mistral` → ready
- Built-in optimization for ARM64 (Pi)
- Community-maintained model library

### Alternative Considered: Quantization Trade-offs

| Quantization | Model Size | Speed (Pi 5) | Quality Loss |
|--------------|-----------|-------------|--------------|
| 4-bit (Q4_0) | 2.8GB | ~5 tok/s | ~5-10% (acceptable) |
| 8-bit (Q8_0) | 5.6GB | ~3-4 tok/s | ~1% (minimal) |
| fp16 (full) | 14GB | ~1-2 tok/s | None (not feasible) |

**Decision**: 4-bit quantization
- 5% quality loss is negligible for reminder/planning tasks
- 2× speedup critical for voice interface responsiveness
- 3GB saved for other system processes

### Fallback Model: Phi 2.7B

If 7B proves too slow for real-time voice:
- Phi 2.7B achieves 8 tok/s on Pi 5
- Trade-off: weaker planning, more hallucination
- Still viable for simple reminders ("set alarm", "add to calendar")

---

## LLM Integration Pattern

```
Voice Input (audio)
    ↓
Whisper (speech-to-text) — local, ~1-2 sec
    ↓
Mistral 7B (Ollama, via REST API)
    ↓
Task Scheduler / Local DB
    ↓
pyttsx3 (text-to-speech) — local
    ↓
Voice Output
```

All components run locally on the Pi. No cloud calls for core functionality.
