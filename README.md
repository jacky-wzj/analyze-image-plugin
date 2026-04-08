# analyze-image-plugin

A Claude Code plugin that adds an `analyze-image` skill for analyzing images and PDFs using the Gemini vision model.

## Features

- Analyze images from HTTP/HTTPS URLs
- Analyze local image files (jpg, png) and PDFs via base64
- Configurable API gateway endpoint
- Works with Gemini `gemini-3.1-flash-image-preview` model

## Installation

```bash
claude plugin install https://github.com/xmly/analyze-image-plugin
```

## Setup

Add to your `~/.zshrc`:

```bash
export analyze_image_gemini_base_url="https://your-gateway/gemini/v1beta"
export analyze_image_gemini_key="your-api-key"
```

## Usage

Once installed, ask Claude to analyze an image:

- "Analyze this image: https://example.com/photo.jpg"
- "描述一下这个PDF文件: /path/to/file.pdf"
- "What's in this screenshot?"

## License

MIT
