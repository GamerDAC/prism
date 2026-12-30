# Prism

![Prism GitHub Banner](assets/github-banner.png)

<p align="center">
  <strong>One chat. Every model.</strong><br />
  A local-first AI desktop workspace with built-in macOS maintenance tools.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.0-8b5cf6?style=flat-square" alt="Version 1.2.0" />
  <img src="https://img.shields.io/badge/platform-macOS-111827?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
  <img src="https://img.shields.io/badge/desktop-Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron" />
  <img src="https://img.shields.io/badge/license-not%20specified-lightgrey?style=flat-square" alt="License not specified" />
</p>

Prism brings multiple AI providers into one clean desktop interface. Connect your own API keys, switch between models, keep conversations on your device, and use the built-in **AI Cleaner** to inspect application caches and perform a limited set of macOS maintenance actions.

Prism is designed around a simple idea: your AI workspace should feel like a desktop app, keep your data local by default, and make system actions understandable and deliberate.

> **Important:** Prism is currently packaged as an Electron desktop application with macOS-specific Cleaner features. The AI chat interface can also be run in a regular browser, but the native Mac controls and cache maintenance require the desktop app on macOS.

[![Download](assets/Download-Button-Logo-Background-PNG-Image2.webp)](https://github.com/GamerDAC/prism/releases/latest)

---

## Contents

- [Highlights](#highlights)
- [What Prism can do](#what-prism-can-do)
- [AI providers](#ai-providers)
- [Getting started](#getting-started)
- [AI Cleaner](#ai-cleaner)
- [Mac control and safety](#mac-control-and-safety)
- [Privacy and data](#privacy-and-data)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Project structure](#project-structure)
- [Development](#development)
- [Building for macOS](#building-for-macos)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Highlights

- **Multiple AI providers:** connect supported hosted services, local Ollama, or a custom endpoint.
- **Streaming chat:** watch responses arrive as they are generated.
- **Local conversation history:** chats and provider settings are stored in local browser storage on the device.
- **Bring your own keys:** Prism does not bundle or provide AI API credits.
- **Custom appearance:** dark, light, or system theme, plus accent color customization.
- **Markdown support:** readable formatted responses, tables, lists, links, and code blocks.
- **Conversation tools:** search chats, regenerate answers, stop generation, copy content, and export conversations.
- **Built-in AI Cleaner:** view local system information and inspect eligible user application cache folders.
- **Guarded Mac actions:** open a small allow-list of macOS apps from Prism.
- **Desktop window controls:** custom frameless window with minimize, maximize/restore, and close controls.

## What Prism can do

### AI chat workspace

- Create and manage multiple conversations.
- Automatically title conversations from the first message.
- Search conversation history from the sidebar.
- Stream model responses and stop an active generation.
- Regenerate the most recent response.
- Copy a complete message or an individual code block.
- Export the current conversation as a Markdown file.
- Keep a partial response when generation is stopped.
- Display provider and model information with generated messages.
- Preserve a message when no provider is connected, so you can configure a provider and send it afterward.

### Appearance and interface

- Dark, light, and system appearance modes.
- Ten preset accent colors and a custom color picker.
- Responsive chat layout.
- Custom desktop title bar and window controls.
- Markdown rendering for headings, nested lists, task lists, tables, blockquotes, links, inline formatting, and fenced code blocks.

### Local-first design

Prism's app state is stored locally in the browser storage used by the desktop window. Network requests are made to the AI endpoint you configure. Prism does not operate an account service or a hosted conversation database.

---

## AI providers

Open **Settings → AI providers** to add a connection. Select a preset, enter your credentials and model details, then use **Test connection** before saving. You can save multiple connections and switch between them at any time.

| Provider preset | Default model | Default base URL | API key |
| --- | --- | --- | --- |
| OpenAI | `gpt-4o-mini` | `https://api.openai.com/v1` | Required |
| Anthropic | `claude-sonnet-4-5` | `https://api.anthropic.com/v1` | Required |
| Google Gemini | `gemini-2.5-flash` | `https://generativelanguage.googleapis.com/v1beta` | Required |
| OpenCode | `deepseek-v4.1-flash` | `https://opencode.ai/inference/openai/v1` | Required |
| Ollama | `llama3.2` | `http://localhost:11434/v1` | Optional |
| Custom endpoint | User-defined | User-defined | Optional, depending on endpoint |

Provider model names and availability can change. The defaults are editable, so enter a model currently supported by your provider if a preset default is unavailable.

### Supported API formats

| Format | Request pattern | Authentication | Response mode |
| --- | --- | --- | --- |
| OpenAI-compatible | `POST {base}/chat/completions` | Bearer token when provided | Server-sent events streaming |
| Anthropic | `POST {base}/messages` | `x-api-key` and Anthropic version headers | Server-sent events streaming |
| Google Gemini | `POST {base}/models/{model}:streamGenerateContent?alt=sse` | `x-goog-api-key` | Server-sent events streaming |
| Custom JSON | `POST` to the exact endpoint URL | Optional Bearer token | Non-streaming JSON response |

If a base URL already ends in `/chat/completions` or `/messages`, Prism uses that URL as supplied.

### Custom JSON endpoint

Choose **Custom endpoint**, then select **Custom JSON** as the API format. Configure the endpoint, optional model, request body template, and response text path.

The request template supports these placeholders:

| Placeholder | Meaning |
| --- | --- |
| `{{model}}` | Configured model name |
| `{{system}}` | System prompt |
| `{{messages}}` | Conversation history, with the system message included first when configured |
| `{{history}}` | Conversation history without the system message |
| `{{prompt}}` | Latest user message |

Example request body:

```json
{
  "model": "{{model}}",
  "system": "{{system}}",
  "messages": {{messages}}
}
```

Placeholders are JSON-encoded by Prism. The response text path tells Prism where to find the assistant's text in the returned JSON, for example `choices[0].message.content` or `reply.text`.

### Advanced provider settings

For supported provider formats, advanced settings include:

- **System prompt:** standing instructions included with requests.
- **Extra headers:** additional request headers supplied as JSON.
- **Extra request body:** additional JSON properties merged into the request body.

These settings can be useful with compatible gateways and custom provider configurations. Only use endpoints and credentials you trust.

---

## Getting started

### Requirements

- macOS for the native desktop app and AI Cleaner features.
- Node.js and npm for running from source.
- An API key for a hosted AI provider, or a running local Ollama service. Some custom endpoints may not require a key.

### Run the desktop app from source

1. Clone or download this repository.
2. Open a terminal in the project folder, where `package.json` is located.
3. Install the development dependencies.
4. Start Prism.

```bash
npm install
npm start
```

The Electron app starts the bundled local server on an available localhost port and opens the Prism desktop window. You do not need to start `server.js` separately when launching through Electron.

### Run the chat interface in a browser

The web interface can be served separately with Node.js:

```bash
node server.js
```

Then open:

```text
http://localhost:3000
```

The standalone server defaults to port `3000` and binds to `127.0.0.1`.

You can also open `index.html` directly, but some providers may reject direct browser requests because of their CORS policies. Using the local server is recommended.

### Local server configuration

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Port for the standalone local server |
| `HOST` | `127.0.0.1` | Network interface for the standalone local server |

The server provides:

- `GET /api/health` for a local health check.
- `POST /api/proxy` for a same-origin streaming relay to the configured provider endpoint.

The proxy accepts HTTP and HTTPS targets, forwards request headers to the target, streams the response, and supports cancellation when generation is stopped. The default localhost binding is intentional. Do not expose this proxy publicly without adding appropriate authentication and security controls.

---

## AI Cleaner

The **AI Cleaner** is a built-in macOS utility area in the Prism sidebar. It provides a small collection of local system tools rather than unrestricted access to the computer.

### System overview

When you scan the Mac, Prism can display locally read system information such as:

- macOS release version.
- CPU architecture and processor model.
- Processor count.
- Total and currently free memory.
- Disk capacity and available disk space, when the filesystem provides those statistics.

This system information is read locally by the desktop app. It is not automatically sent to an AI provider.

### Application cache scan

Prism scans eligible direct child folders inside:

```text
~/Library/Caches
```

The scan estimates the size of each eligible cache folder and displays the results so you can choose what to clean.

The scan is deliberately limited:

- It considers visible, direct application cache folders.
- It skips folders beginning with `com.apple.`.
- It skips hidden folders and symbolic links.
- It limits the number of candidates and entries inspected to keep scans bounded.
- A size may be marked as an estimate if the scan reaches its entry limit.

### Clean selected caches

1. Open **AI Cleaner** from the sidebar.
2. Select **Scan Mac** or **Rescan**.
3. Review the cache folders and their estimated sizes.
4. Select only the folders you want to clean.
5. Choose **Clean selected caches**.
6. Review the confirmation prompt before proceeding.

Prism removes the contents of the selected eligible cache folders and keeps the parent folders in place. It does not clean every cache on the Mac, and it does not promise a specific amount of recovered disk space. Applications may recreate cache files as they run.

**Recommended:** Quit the applications associated with selected cache folders before cleaning. Avoid cleaning caches while the related apps are actively working.

### Ask connected AI to review a scan

The Cleaner includes an optional action to ask the currently connected AI provider to review a scan. This is not automatic. When you click the action, Prism sends a summary containing the selected cache names and sizes for the model to review. Do not use this feature if you do not want that scan summary sent to the provider.

---

## Mac control and safety

Prism exposes a limited set of purpose-built desktop actions through Electron's preload bridge. The current approved app shortcuts are:

- Finder
- Safari
- Calculator
- Activity Monitor
- System Settings

The app also exposes the local system-status, cache-scan, and selected-cache-cleanup functions described above.

### What Prism intentionally does not do

Prism does **not** provide an unrestricted AI-to-Terminal bridge. It does not execute scripts written by an AI model, run arbitrary shell commands, change macOS security settings, or delete arbitrary files. The Cleaner does not silently clean caches in the background. You choose cache folders and confirm before cleanup.

The Electron configuration uses context isolation, disables Node integration in the renderer, and enables the renderer sandbox. Renderer code receives only the narrow functions exposed by the preload script.

These safeguards reduce the amount of system access available to the chat interface, but they are not a substitute for reviewing code before running software. Use trusted API providers and protect your API keys.

---

## Privacy and data

### Where data is stored

Prism stores conversations, provider connection settings, API keys, theme preferences, and accent settings in local storage on the device, under this key:

```text
prism.chat.v1
```

In the Electron app, this is the local storage belonging to the Prism desktop window. Prism does not currently include cloud sync or a hosted account system.

### Where data is sent

- Chat messages and conversation context are sent to the AI provider endpoint you configure when you send a request.
- When the local server is used, requests pass through the localhost proxy before being relayed to the configured provider.
- A scan summary is sent to the connected AI provider only if you explicitly click **Ask connected AI to review scan**.
- Local system status and ordinary cache scans are handled on the device.

Review the privacy and data-retention policies of the AI provider you connect. The provider may process or retain requests according to its own terms.

### API key storage

API keys are stored in local storage and are not encrypted by Prism. Anyone with access to the same local user profile or its application data may be able to access them. Use dedicated or limited-scope keys where possible, keep your Mac account secure, and delete connections you no longer use.

### Removing local data

Deleting a provider connection in **Settings → AI providers** removes that saved connection and its stored key. Clearing Prism's site data or local storage removes locally stored chats, provider connections, and preferences. Export important conversations before clearing local data.

---

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Enter` | Send message |
| `Shift` + `Enter` | Insert a new line |
| `⌘K` / `Ctrl K` | Start a new chat |
| `Esc` | Close an open popover, modal, or mobile sidebar, or stop generation |

---

## Project structure

```text
prism-macos-electron/
├── assets/
│   ├── github-banner.png  GitHub README banner
│   ├── icon.icns          macOS application icon
│   └── icon.png           Application icon image
├── electron/
│   ├── main.js            Electron main process and local server lifecycle
│   ├── preload.js         Narrow, context-isolated desktop API
│   └── mac-control.js     Local macOS status, cache, and approved app actions
├── app.js                 Chat, provider, storage, and interface logic
├── favicon.svg            Prism interface icon
├── index.html             Application interface and layout
├── package.json           Electron scripts and build configuration
├── README.md              Project documentation
├── server.js              Local static server and streaming proxy
└── styles.css             Themes, layout, and component styling
```

---

## Development

Install dependencies once:

```bash
npm install
```

Launch the Electron app:

```bash
npm start
```

The `dev` script is also available:

```bash
npm run dev
```

The renderer is built with the project's HTML, CSS, and JavaScript files. There is no separate frontend build step in the current setup.

### Main components

| File | Responsibility |
| --- | --- |
| `index.html` | App shell, sidebar, chat view, Cleaner view, settings, and controls |
| `styles.css` | Visual design, themes, layout, responsive behavior, and component styles |
| `app.js` | Chat state, provider requests, local storage, rendering, and Cleaner UI interactions |
| `server.js` | Local HTTP server and streaming proxy |
| `electron/main.js` | Creates the desktop window, starts the local server, and registers IPC handlers |
| `electron/preload.js` | Exposes the limited desktop API to the renderer |
| `electron/mac-control.js` | Implements the approved local macOS operations |

---

## Building for macOS

Prism uses `electron-builder` to package the desktop app.

### Build for the current Mac architecture

```bash
npm install
npm run dist:mac
```

### Build for Apple Silicon (ARM64)

```bash
npm run dist:mac:arm64
```

### Build for Intel Macs (x64)

```bash
npm run dist:mac:x64
```

Build output is written to:

```text
release/
```

The configured macOS targets are a DMG installer and a ZIP archive. The app is not configured with a Developer ID signing identity in this project. Depending on how the app is distributed, macOS Gatekeeper may show an unidentified developer or verification warning. For public distribution, configure Apple Developer signing and notarization before release.

---

## Troubleshooting

| Issue | Things to check |
| --- | --- |
| A provider request fails with a CORS error in a browser | Run the local server with `node server.js` and open `http://localhost:3000`, or use the Electron desktop app. |
| The provider says the API key is invalid | Check the key, provider account, billing or usage status, and whether the key is permitted to use the selected model. |
| The selected model is unavailable | Update the model field in provider settings to a model currently supported by that provider. |
| Ollama cannot be reached | Confirm Ollama is running and that the configured base URL is correct, usually `http://localhost:11434/v1`. |
| A custom endpoint returns no answer | Check the request body template and response text path against the endpoint's actual API format. |
| The Cleaner is unavailable | The native Mac actions require the Electron desktop app on macOS. They are not available in a regular browser session or on Windows/Linux. |
| A cache folder cannot be scanned | The folder may be inaccessible, removed during scanning, or excluded by the safety filters. Try scanning again. |
| A cache cleanup reports a failure | Quit the related app and rescan. macOS permissions or files in use may prevent some items from being removed. |
| The app does not launch after installing dependencies | Check that your Node.js/npm installation is working, then run `npm install` again and inspect terminal output. |

---

## Limitations

- Prism requires your own provider credentials for hosted AI services. Provider access, pricing, quotas, and model availability are controlled by the provider.
- API keys are stored locally but are not encrypted by Prism.
- The optional local HTTP proxy is intended for localhost use, not public hosting.
- The AI Cleaner currently focuses on selected user application cache folders under `~/Library/Caches`.
- Cache sizes are estimates and may be incomplete when scan limits are reached.
- Some applications may recreate cache data after cleanup.
- The approved app paths and Cleaner functions are macOS-specific.
- The project has not been represented as signed or notarized for public macOS distribution.

---

## Contributing

Contributions, bug reports, and ideas are welcome. Before opening a pull request:

1. Describe the problem or proposed change.
2. Keep desktop system access narrow and explicit.
3. Avoid adding unrestricted shell execution or automatic destructive actions.
4. Test changes in the environment they affect, especially macOS-specific functionality.
5. Update this README when behavior, setup, or security boundaries change.

For security-sensitive issues, avoid posting private API keys, personal data, or exploitable details in public issue threads.

---

## License

No license has been specified in this repository yet. Unless a license is added, standard copyright restrictions apply and reuse or redistribution is not automatically granted.

---

<p align="center">
  <strong>Prism</strong><br />
  <sub>One chat. Every model. Your workspace.</sub>
</p>
