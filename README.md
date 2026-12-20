# AIfix-it — Rewrite messages, emails, and AI prompts in your browser

Select text in a WhatsApp Web message you’re composing, a Gmail draft, an AI chat prompt, or another supported text field in your browser. Right-click and choose **Human**, **Professional**, **Concise**, or **Detailed**. AIfix-it uses your chosen OpenAI or Gemini model to rephrase the selection in place while keeping your meaning.

## Install and configure

You need Chrome or a compatible Chromium browser, an internet connection, and an API key for one provider. The extension is free. Model access, quotas, and any API charges depend on your provider account.

1. Clone the repository.

   ```bash
   git clone https://github.com/git-tarik/AIfix-it.git
   ```

2. Open `chrome://extensions`, enable **Developer mode**, and click **Load unpacked**.
3. Select the cloned `AIfix-it` folder containing `manifest.json`. Chrome loads the JavaScript files directly.
4. Open **aifixit** from Chrome’s extensions menu. Under **Default Provider**, choose **OpenAI** or **Gemini**.
5. In that provider’s section, select a model, paste your API key, and click **Save**. For a Gemini-only setup, choose **Gemini** and leave the OpenAI key blank.

You can create a key in the [OpenAI dashboard](https://platform.openai.com/api-keys) or [Google AI Studio](https://aistudio.google.com/app/apikey).

## Rewrite a selection

Select the text you want to edit and choose an **aifixit** style from the right-click menu. For a first rewrite, try a sentence in a text field or an editable draft. Compatibility with rich-text and Monaco-based editors depends on how the host page exposes the selection.

Suppose your draft says, “Can you look over the report and send me your comments by Friday?” Each style offers a different way to phrase the same request.

| Style | What changes | Example rewrite |
| --- | --- | --- |
| Human | Sounds natural and conversational | Could you take a look at the report and let me know what you think by Friday? |
| Professional | Uses a more formal tone | Would you please review the report and send me your feedback by Friday? |
| Concise | Uses fewer words | Please review the report and send feedback by Friday. |
| Detailed | Makes the steps more explicit | Could you review the report and then send me your comments on it? Please send them by Friday. |

The suggested shortcuts are `Ctrl+Shift+R` to open the popup and `Ctrl+M` to switch providers. Check or change the assignments at `chrome://extensions/shortcuts`. Switching providers uses the key and model saved for the newly selected provider.

## Model catalog

The popup and options page read the same list. The table shows each display name and the model ID sent to the API. When no model has been saved for a provider, the extension uses its first entry. [Model configuration](models.js)

| Provider | Model in settings | API model ID |
| --- | --- | --- |
| OpenAI | GPT-6.3 Astra | `gpt-6.3-astra` |
| OpenAI | GPT-6.2 Sol | `gpt-6.2-sol` |
| OpenAI | GPT-6.1 Terra | `gpt-6.1-terra` |
| OpenAI | GPT-6 Luna | `gpt-6-luna` |
| Google Gemini | Gemini Helium | `gemini-helium` |
| Google Gemini | Gemini Hydrogen | `gemini-4-hydrogen` |
| Google Gemini | Gemini 3.8 Flash | `gemini-3.8-flash` |
| Google Gemini | Gemini 3.6 Flash | `gemini-3.6-flash` |
| Google Gemini | Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` |
| Google Gemini | Gemini 3.1 Flash-Lite | `gemini-3.1-flash-lite` |
| Google Gemini | Gemini 3 Flash Preview | `gemini-3-flash-preview` |

## Data handling

When you choose a style, the extension sends the selected passage and rewrite instructions directly to the active provider using your key. The extension has no application server or analytics service.

API keys, provider choice, and model selections are stored in `chrome.storage.sync`. When extension syncing is enabled, Chrome can sync those values, including the keys, across browsers signed in to your account. [Chrome storage documentation](https://developer.chrome.com/docs/extensions/reference/api/storage)

## Architecture

This sequence follows a **Professional** rewrite with Gemini selected. The background service worker handles the API request while the user can continue interacting with the page.

```mermaid
sequenceDiagram
    participant User
    participant Chrome
    participant JS as JavaScript (background.js)
    participant Gemini as Gemini API

    User->>Chrome: Select text and choose Professional
    Chrome->>JS: Dispatch the context menu click
    JS->>Chrome: Read the selection and saved settings
    Chrome-->>JS: Return text, provider, model, and key
    JS->>JS: Call callGemini() and build rewrite instructions
    JS->>Gemini: POST generateContent with instructions and selected text
    Note over JS: callGemini() waits at await
    Note over Chrome: The browser remains responsive
    Gemini-->>JS: Return the model response
    JS->>JS: Parse JSON and extract the rewritten text
    JS->>Chrome: Insert the rewrite using executeScript()
    Chrome-->>User: Show the replacement in the page
```

## Development

AIfix-it uses plain JavaScript and Chrome Manifest V3. The unpacked extension declares version `0.5.0` in its manifest.

| File | Responsibility |
| --- | --- |
| [manifest.json](manifest.json) | Declares permissions, keyboard commands, the popup, and the background service worker. |
| [background.js](background.js) | Registers the style menu, reads the selection, calls the provider, and inserts the rewrite. Both providers use the same rewrite instructions. |
| [models.js](models.js) | Defines the model IDs, display names, and order for each provider. |
| [popup.html](popup.html) and [popup.js](popup.js) | Provide quick access to provider, model, and API key settings. |
| [options.html](options.html) and [options.js](options.js) | Expose the same preferences on the extension’s options page. |
| [content.js](content.js) | Defines the in-page notification listener. |

After editing the extension, click **Reload** on its card at `chrome://extensions`. To check rewrite behavior, try each style on a fresh copy of the report request above. Compare the tone, length, and level of detail. Every version should still ask for a review and for feedback by Friday. After a model update, also confirm the model appears in both the popup and the options page.

## Contributing and support

Fork the repository, create a branch, and open a pull request describing the change and how you tested it. For editor or provider issues, include the browser version, operating system, selected model, and steps to reproduce. Remove API keys from any console output you share.

- [Project repository](https://github.com/git-tarik/AIfix-it)
- [Report an issue](https://github.com/git-tarik/AIfix-it/issues)
- [mdtarikanvar.cuj@gmail.com](mailto:mdtarikanvar.cuj@gmail.com)

## Roadmap

Planned work includes a Chrome Web Store release, additional writing styles and providers, and broader editor and language support. Other areas of development include the settings interface, custom rewrite templates, user-defined prompts, and performance.

## License

Copyright (c) 2025 Rohit Mahali. AIfix-it is distributed under the [MIT License](LICENSE).
