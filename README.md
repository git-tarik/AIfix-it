# AIfix-it

AIfix-it is a Chrome extension for rewriting selected text in place with OpenAI or Google Gemini. Highlight a passage in a draft, right-click, and choose a writing style. The extension replaces the selection with the model’s rewrite.

The extension asks the model to preserve what the writer is trying to do. For example, choosing **Professional** for “write to the principal asking for two days leave” might produce “Write to the principal to request two days of leave.” The result is still a request to write a letter. If you select an existing letter, the model edits that passage instead.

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

| Style | When to use it |
| --- | --- |
| Detailed | Expand a terse passage using ideas already present. |
| Concise | Cut repetition while keeping essential details. |
| Professional | Refine grammar, structure, and tone for a formal audience. |
| Human | Make stiff wording sound more natural and conversational. |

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

After editing the extension, click **Reload** on its card at `chrome://extensions`. To check a model update, open the popup and options page, confirm the model appears in both, then save it and rewrite a short selection. To check a prompt change, try a question and a draft email. The rewritten question should still ask for information, and the email should retain its recipient and facts.

## Contributing and support

Fork the repository, create a branch, and open a pull request describing the change and how you tested it. For editor or provider issues, include the browser version, operating system, selected model, and steps to reproduce. Remove API keys from any console output you share.

- [Project repository](https://github.com/git-tarik/AIfix-it)
- [Report an issue](https://github.com/git-tarik/AIfix-it/issues)
- [mdtarikanvar.cuj@gmail.com](mailto:mdtarikanvar.cuj@gmail.com)

## Roadmap

Planned work includes a Chrome Web Store release, additional writing styles and providers, and broader editor and language support. Other areas of development include the settings interface, custom rewrite templates, user-defined prompts, and performance.

## License

Copyright (c) 2025 Rohit Mahali. AIfix-it is distributed under the [MIT License](LICENSE).
