## Streaming System

ResumeBoost AI uses streamed responses from Ollama.

This allows bullets to appear live while generating.

## Flow

```
Browser
   ↓
Axum Backend
   ↓
Ollama API
   ↓
Streaming Tokens
   ↓
Frontend Renderer
```

## Endpoint

```
POST /stream
```

## Benefits

* Faster perceived response time
* Live feedback
* Better UX
* Reduced waiting