---
name: analyze-image
description: Use when asked to analyze, describe, or understand the content of an image or PDF file. Handles both HTTP/HTTPS URLs and local files (jpg, png, pdf). Invokes Gemini vision model via configurable API gateway. Requires env vars analyze_image_gemini_base_url and analyze_image_gemini_key.
---

# Analyze Image with Gemini

## Overview

Call the Gemini vision model to analyze an image or PDF and return a description based on an optional prompt. Supports both remote URLs and local files via base64 encoding.

## Prerequisites

Set the following environment variables (add to `~/.zshrc`):

```bash
export analyze_image_gemini_base_url="https://your-gateway/gemini/v1beta"
export analyze_image_gemini_key="your-api-key"
```

## When to Use

- User provides an image/PDF URL and wants it described or analyzed
- User asks "what's in this image?", "describe this image", "analyze this picture"
- User provides a local image or PDF file path for analysis
- Any vision/image/document understanding task

## Implementation

**Case 1: HTTP/HTTPS URL**

```bash
IMAGE_URL="https://example.com/image.jpg"
MIME="image/jpeg"
PROMPT="请详细描述这张图片的内容"

curl -s --max-time 15 \
  "${analyze_image_gemini_base_url}/models/gemini.gemini-3.1-flash-image-preview:generateContent?key=${analyze_image_gemini_key}" \
  -H "Content-Type: application/json" \
  -d "{\"contents\":[{\"parts\":[{\"fileData\":{\"mimeType\":\"$MIME\",\"fileUri\":\"$IMAGE_URL\"}},{\"text\":\"$PROMPT\"}]}]}" \
  | python3 -c "import json,sys; r=json.load(sys.stdin); print(r['candidates'][0]['content']['parts'][0]['text'])"
```

**Case 2: Local File (base64)**

```bash
FILE="/path/to/local/file.pdf"
PROMPT="提取关键信息"
B64=$(base64 -i "$FILE")
MIME="application/pdf"  # or image/jpeg, image/png

curl -s --max-time 30 \
  "${analyze_image_gemini_base_url}/models/gemini.gemini-3.1-flash-image-preview:generateContent?key=${analyze_image_gemini_key}" \
  -H "Content-Type: application/json" \
  -d "{\"contents\":[{\"parts\":[{\"inline_data\":{\"mime_type\":\"$MIME\",\"data\":\"$B64\"}},{\"text\":\"$PROMPT\"}]}]}" \
  | python3 -c "import json,sys; r=json.load(sys.stdin); print(r['candidates'][0]['content']['parts'][0]['text'])"
```

## Quick Reference

| Field | Value |
|-------|-------|
| Endpoint | env var `analyze_image_gemini_base_url` |
| Model | `gemini.gemini-3.1-flash-image-preview` |
| API Key | env var `analyze_image_gemini_key` |
| Method | `POST /models/{model}:generateContent?key={key}` |
| Remote input | `fileData.fileUri` |
| Local input | `inline_data` + base64 |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Env vars not set | Confirm both vars are exported before running |
| Local file with `fileData.fileUri` | Local files must use `inline_data` + base64 |
| Wrong `mimeType` | Images: `image/jpeg` / `image/png`; PDF: `application/pdf` |
| Missing `?key=` in URL | API key must be a query param, not a header |

## Output

Present the model's text response directly to the user as the image/document description.
