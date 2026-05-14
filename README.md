# AIfix-it

<div align="center">

### AI-powered browser extension for rewriting prompts and improving text instantly

Transform prompts, emails, messages, documentation, and everyday writing directly inside your browser using OpenAI GPT and Google Gemini.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.5.1-green.svg)](https://github.com/git-tarik/AIfix-it)
[![Chrome Extension](https://img.shields.io/badge/platform-Chrome%20Extension-blue?logo=googlechrome)](https://github.com/git-tarik/AIfix-it)
[![AI Powered](https://img.shields.io/badge/AI-OpenAI%20%2B%20Gemini-orange)](https://github.com/git-tarik/AIfix-it)

</div>

---

## Overview

**AIfix-it** is a lightweight Chrome extension that helps users instantly rewrite and enhance text anywhere on the web.

The extension integrates directly into webpages, editors, AI platforms, and form fields, allowing users to:

- Improve AI prompts
- Rewrite text professionally
- Expand or shorten content
- Refine communication instantly
- Switch between OpenAI and Gemini models
- Work directly inside modern editors and websites

Whether you are writing prompts for AI tools, drafting emails, creating content, or polishing technical text, AIfix-it helps generate cleaner and more effective writing with a single click.

---

# Features

## Smart AI-Powered Rewriting

Rewrite selected text using multiple writing styles:

| Style | Description |
|---|---|
| Elaborative | Expands ideas with more detail and clarity |
| Concise | Compresses text into shorter, cleaner wording |
| Professional | Improves tone, readability, and formality |

More writing modes and improvements are planned in future releases.

---

## Multi-Provider AI Support

AIfix-it supports multiple AI providers and models.

### OpenAI Models

- GPT-4.1
- GPT-4.1 Mini
- GPT-4.1 Nano

### Google Gemini Models

- Gemini 2.5 Pro
- Gemini 2.5 Flash
- Gemini 2.5 Flash-Lite
- Gemini 2.0 Flash
- Gemini 2.0 Flash-Lite

Users can switch providers instantly using keyboard shortcuts.

---

## Works Across the Web

The extension is designed to work with:

- ChatGPT
- Gemini AI Studio
- Claude
- Perplexity
- Grok
- Gmail
- Notion
- Google Docs
- Monaco-based editors
- Rich text editors
- Textareas and standard input fields
- Content-editable web applications

AIfix-it automatically detects supported editable elements and replaces the selected content directly.

---

## Monaco Editor Support

Special handling is implemented for Monaco-based editors such as:

- VS Code Web
- GitHub Codespaces
- CodePen
- StackBlitz
- Online IDEs

This allows seamless text replacement even in advanced code editor environments.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Shift + R` | Open extension popup |
| `Ctrl + M` | Switch AI provider |

---

## Security & Privacy

AIfix-it is designed with a privacy-first approach.

### Security Features

- Secure local API key storage
- Sanitized input handling
- Response validation and filtering
- XSS protection mechanisms
- Timeout handling for requests
- Minimal Chrome extension permissions

### Privacy Principles

- No analytics tracking
- No user data collection
- No cloud storage by the extension
- No logging of rewritten text
- Direct communication with AI providers only

Your API keys remain under your control.

---

# Installation

## Option 1 — Developer Installation

### 1. Clone the Repository

```bash
git clone https://github.com/git-tarik/AIfix-it.git
cd AIfix-it
```

### 2. Load the Extension in Chrome

1. Open Chrome
2. Navigate to:

```text
chrome://extensions/
```

3. Enable **Developer Mode**
4. Click **Load unpacked**
5. Select the cloned `AIfix-it` folder

### 3. Verify Installation

After installation:

- The extension icon should appear in the Chrome toolbar
- Right-clicking selected text should show AIfix-it options

---

## Option 2 — Chrome Web Store

Chrome Web Store release planned soon.

---

# Configuration

## OpenAI API Setup

1. Visit the OpenAI API dashboard:

```text
https://platform.openai.com/api-keys
```

2. Generate an API key
3. Copy the generated key

---

## Gemini API Setup

1. Visit Google AI Studio:

```text
https://aistudio.google.com/app/apikey
```

2. Create a Gemini API key
3. Copy the generated key

---

## Configure the Extension

1. Open the extension popup
2. Navigate to settings/options
3. Select your preferred provider
4. Paste API keys
5. Choose default models
6. Save configuration

---

# Usage

## Basic Workflow

1. Select any text on a webpage
2. Right-click the selected text
3. Choose:

```text
AIfix-it → Writing Style
```

4. Wait for the AI-generated rewrite
5. The selected text is replaced automatically

---

## Example

### Original

```text
The meeting was good and we discussed many things.
```

### Professional

```text
The meeting was productive, and several important topics were discussed.
```

### Concise

```text
Productive meeting with important discussions.
```

### Elaborative

```text
The meeting was highly productive, covering several important topics and generating meaningful discussion among participants.
```

---

# Architecture Overview

## Core Files

```text
AIfix-it/
│
├── manifest.json        # Chrome extension configuration
├── background.js        # Background service worker and AI request handling
├── content.js           # DOM interaction and text replacement logic
├── popup.html           # Popup interface
├── popup.js             # Popup functionality
├── options.html         # Settings interface
├── options.js           # Settings management
├── models.js            # AI model configuration and metadata
├── SECURITY_FIXES.md    # Security improvements documentation
├── README.md            # Project documentation
└── LICENSE              # MIT License
```

---

# Supported AI Models

## OpenAI

| Model | Best For |
|---|---|
| GPT-4.1 | High-quality rewriting and advanced prompts |
| GPT-4.1 Mini | Balanced speed and quality |
| GPT-4.1 Nano | Lightweight and fast responses |

### OpenAI Pricing Note

OpenAI APIs require a paid API key. Usage is billed directly through OpenAI.

---

## Google Gemini

| Model | Recommended Use |
|---|---|
| Gemini 2.5 Pro | Advanced rewriting and reasoning |
| Gemini 2.5 Flash | General purpose usage |
| Gemini 2.5 Flash-Lite | Lightweight fast rewriting |
| Gemini 2.0 Flash | Stable high-volume usage |
| Gemini 2.0 Flash-Lite | Basic low-cost rewriting |

### Recommended Free-Tier Model

For users using free Gemini quotas:

- **Gemini 2.5 Flash-Lite** is recommended for balanced performance
- **Gemini 2.0 Flash-Lite** is useful for higher request limits

---

# Technical Highlights

## Intelligent Text Injection

The extension intelligently detects editable elements and updates text while preserving:

- Cursor position
- Editor state
- Input events
- Website compatibility

---

## DOM Compatibility

Supports:

- Textareas
- Input fields
- Content-editable elements
- Rich text editors
- Shadow DOM environments
- Monaco editor instances

---

## Request Safety

Implemented protections include:

- API request timeout handling
- Invalid response filtering
- Prompt sanitization
- Safe DOM replacement
- Error handling and fallback logic

---

# Why Use AIfix-it?

## Better AI Prompts

Well-structured prompts usually produce better AI responses.

AIfix-it helps improve prompt quality instantly before submission.

---

## Faster Writing Workflow

Instead of manually rewriting content multiple times, users can generate improved alternatives immediately.

---

## Consistent Communication

Maintain a professional and polished writing style across:

- Emails
- Documentation
- AI prompts
- Reports
- Messages
- Content writing

---

## Learning Tool

Users can observe how AI rewrites text and gradually improve their own writing patterns.

---

# Contributing

Contributions are welcome.

## Contribution Steps

```bash
# Fork repository
# Create feature branch
git checkout -b feature/your-feature

# Commit changes
git commit -m "Add new feature"

# Push branch
git push origin feature/your-feature
```

Then create a Pull Request.

---

## Development Guidelines

- Follow existing coding conventions
- Keep code modular and readable
- Add comments for complex logic
- Maintain browser compatibility
- Test thoroughly before submitting changes
- Follow secure coding practices

---

# Reporting Issues

If you encounter bugs or compatibility problems:

- Open a GitHub issue
- Include browser version
- Include operating system details
- Provide reproduction steps
- Share console errors if available

GitHub Issues:

```text
https://github.com/git-tarik/AIfix-it/issues
```

---

# License

This project is licensed under the MIT License.

See the `LICENSE` file for details.

---

# Roadmap

Planned improvements include:

- Additional writing styles
- More AI provider integrations
- Better editor compatibility
- Improved UI/UX
- Multi-language rewriting
- Custom rewrite templates
- User-defined prompts
- Better performance optimizations

---

# Support

## Contact

- GitHub: https://github.com/git-tarik/AIfix-it
- Email: mdtarikanvar.cuj@gmail.com

---

# FAQ

## Is the extension free?

Yes. The extension itself is free.

Users provide their own AI API keys.

---

## Are API keys stored securely?

Yes. API keys are stored locally in the browser.

---

## Does the extension collect user data?

No. AIfix-it does not collect analytics or user text.

---

## Can I use both OpenAI and Gemini?

Yes. Both providers can be configured and switched dynamically.

---

## Does it work offline?

No. Internet access is required for AI API communication.

---

# System Requirements

- Chrome or Chromium-based browser
- Internet connection
- Valid OpenAI or Gemini API key

---

<div align="center">

### Built to improve prompts, communication, and writing productivity

If you found this project useful, consider starring the repository.

⭐ https://github.com/git-tarik/AIfix-it

</div>
