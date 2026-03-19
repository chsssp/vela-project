# VELA — Voice Enhanced Language Assistant

A real-time multimodal voice assistant built as a single-file web app. Streams responses token-by-token, speaks the first sentence before the full reply is done, and tracks every millisecond of the end-to-end latency pipeline in a live dashboard.

![Status](https://img.shields.io/badge/status-active-00f0a0?style=flat-square)
![Stack](https://img.shields.io/badge/stack-vanilla%20JS%20%2B%20Web%20APIs-0099ff?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-a78bfa?style=flat-square)

---

## Demo

Open `voice-assistant.html` directly in any Chromium-based browser. No build step, no dependencies, no server. Works in text-only demo mode without an API key.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **UI / Rendering** | Vanilla HTML/CSS/JS — zero frameworks |
| **Speech Input** | Web Speech API (`SpeechRecognition`) |
| **Audio Visualization** | Web Audio API (`AudioContext`, `AnalyserNode`, `getUserMedia`) |
| **LLM** | Anthropic Claude via `/v1/messages` REST API |
| **Streaming** | Server-Sent Events (SSE) with `ReadableStream` + `getReader()` |
| **Speech Output** | Web Speech Synthesis API (`SpeechSynthesisUtterance`) |
| **Cancellation** | `AbortController` for hard timeout cuts |
| **Fonts** | Syne (Google Fonts) + JetBrains Mono |

Everything runs in the browser. No Node, no bundler, no backend.

---

## Architecture

The pipeline has 6 independently timed stages, each with its own timeout guard:

```
Mic Input
    │
    ▼
① VAD  ─────────── WebAudio AnalyserNode, energy threshold, ~20ms
    │
    ▼
② STT  ─────────── Web Speech API, interim results, timeout: 8s
    │
    ▼
③ Context Assembly ─ Prepend history + system prompt, ~5ms (sync)
    │
    ▼
④ LLM TTFB ──────── Anthropic SSE stream, timeout: 10s, retry: 2×
    │
    ▼
⑤ Token Streaming ── Incremental render, sentence boundary detection
    │
    ▼
⑥ TTS ────────────── SpeechSynthesis fires on first sentence, ~150ms
```

**Target first-audio latency: ~1.7 seconds end-to-end.**

The key optimization: TTS fires at the first sentence boundary *while* the LLM is still streaming, not after the full response completes.

---

## Latency Budget

| Stage | Target | Mechanism |
|---|---|---|
| VAD onset | < 30ms | 60fps `AnalyserNode` energy check |
| STT (avg utterance) | < 800ms | `SpeechRecognition` final result |
| Context assembly | < 10ms | Synchronous array prepend |
| LLM TTFB | < 600ms | Streaming SSE, Anthropic API |
| First sentence stream | < 400ms | Incremental token render |
| TTS onset | < 200ms | `SpeechSynthesisUtterance.onstart` |
| **Total to first audio** | **~1.7s** | |

---

## Graceful Degradation

The system degrades through defined levels rather than crashing:

| Failure | Behavior |
|---|---|
| No microphone permission | Silently falls back to text-only mode, full feature parity |
| `SpeechRecognition` unsupported | Mic button disabled, text input promoted |
| STT timeout (8s) | Stops recognition, surfaces partial transcript, prompts retry |
| LLM TTFB timeout (10s) | Aborts fetch, retries with exponential backoff (1s → 2s) |
| All retries exhausted | Surfaces error inline, conversation history preserved |
| No API key | Demo mode with pre-written responses, full UI still functional |
| TTS unsupported | Silently skips synthesis, text response fully visible |

---

## Timeout Configuration

```
STT max silence:    3s
STT total:          8s
LLM TTFB:          10s   ← most critical, hard-cut via AbortController
LLM stream total:  30s
TTS render:         5s
Retry budget:       2× exponential backoff
```

---

## Usage

**No API key (demo mode)**
```
1. Open voice-assistant.html in Chrome, Edge, or any Chromium browser
2. Click the mic button or type in the text field
3. The full pipeline UI is functional — latency panel, event timeline, waveform
```

**With Anthropic API key (full mode)**
```
1. Get a key at console.anthropic.com
2. Paste it into the API KEY field at the bottom
3. All responses come from Claude via streaming SSE
```

> Safari has limited `SpeechRecognition` support. Firefox does not support it at all. Text input works everywhere.

---

## Project Structure

```
voice-assistant.html    ← entire application, single file
README.md
LICENSE
```

Everything — HTML, CSS, JavaScript, and all pipeline logic — lives in one file. No build output, no `node_modules`, no config files.

---

## Real-Time Systems Concepts

Things this project demonstrates:

- **Streaming SSE** with early exit — TTS fires mid-stream at sentence boundaries
- **Hard timeout cuts** using `AbortController.abort()` without leaving zombie promises
- **Independent stage guards** — failure in STT doesn't prevent TTS from working
- **Retry budget** with exponential backoff and a session-level counter
- **Live latency telemetry** — TTFB, tokens/sec, and E2E tracked with `performance.now()`
- **Capability detection** at startup with silent graceful degradation per feature

---

## License

MIT
