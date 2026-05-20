## POST /stream

Streams AI-generated bullets.

### Request

```
{
  "input": "Built internal automation tools",
  "bullet_count": 5,
  "tone": "professional",
  "role": "Software Engineer",
  "model": "qwen2.5:1.5b"
}
```

### Response

Streaming text response.

## POST /ping

Generates single bullet rewrites.