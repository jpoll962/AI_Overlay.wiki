# AI Overlay Wiki

## Home

**AI Overlay** is a modern, always-on-top desktop chat overlay for local AI models (such as Ollama and Llama.cpp) with Coqui-TTS support. It features a sleek dark-mode design, draggable interface, an accordion-style minimize, and extensive customization. Key features include:

* **Modern Dark Theme:** Gradient backgrounds, glass-morphism effects, smooth animations, and professional typography.
* **Core Chat Overlay:** Always-on-top and draggable window; can collapse into a compact draggable bar (accordion minimize); supports multiple local AI backends (Ollama, Llama.cpp, Coqui-TTS); and includes in-app service start/stop controls and a link to the Claude web UI.
* **Enhanced Settings:** Advanced tabbed settings for all AI parameters (temperature, tokens, sampling, etc.), persistent configuration storage, real-time status display (current model, port, connection), smart UI (auto-resizing input and word count), and a frameless window (“windowless” mode) option.
* **Customization Options:** Adjustable font size (11–16px), compact mode toggle, auto-scroll and timestamp toggles, optional persistent chat history, and configurable working directories for each AI service.

These features make it easy to chat with local AI models directly from your desktop overlay.

## Installation

To install **AI Overlay**, clone or download the repository and install its dependencies:

1. **Run the setup script:** In a terminal, make the script executable and run it. For example:

   ```bash
   chmod +x setup.sh
   ./setup.sh
   ```

   This installs required system packages and Node.js dependencies.
2. **Start the app:** Once setup is complete, launch the application with:

   ```bash
   npm start
   ```

   The overlay window will appear on your desktop.

Additionally, the overlay works with local AI model servers. Before using the app, ensure your chosen AI services are installed and running. For example:

* **Ollama:** Install via the official script, pull a model (`ollama pull llama3.1:8b`), and start its server (`ollama serve`).
* **Llama.cpp:** Build the Llama.cpp server (see its repo), then run it with `./server -m /path/to/model.gguf --port 8080`.
* **Coqui-TTS:** Install with `pip install TTS` and run its server (`python -m TTS.server.server --port 5002`).

Once these services are available, **AI Overlay** can automatically detect and connect to them based on your working directory settings in the app.

## Usage

After installation, **AI Overlay** opens an always-on-top chat window. To use it:

* **Chatting:** Click the chat area to focus, type your query or prompt, and press **Enter** to send. The assistant’s response appears in the chat history above.
* **Service Management:** In the main window, you can start or stop each AI service directly with on-screen buttons. Status indicators show “Running” or “Stopped” in real time. You can also click the refresh (🔄) buttons to reload services.
* **Settings:** Click the ⚙️ **Settings** button to configure options. Under *Appearance*, you can change font size (11–16px), toggle compact mode, auto-scroll behavior, timestamps, and chat history persistence. Under *Window*, you can enable **Windowless Mode** (frameless window, toggled via **Ctrl+W**), control the always-on-top state, or start minimized. Each AI model tab lets you adjust its parameters (e.g. temperature, max tokens).
* **Keyboard Shortcuts:** The app supports many keyboard shortcuts for faster control:

  * **Ctrl+K:** Clear chat history
  * **Ctrl+E:** Export chat to JSON
  * **Ctrl+M:** Toggle accordion minimize/restore
  * **Ctrl+T:** Toggle always-on-top
  * **Ctrl+W:** Toggle windowless (frameless) mode
  * **Ctrl+, (comma):** Open preferences/settings
  * **Ctrl+R:** Reload the application
  * **F12:** Open developer tools (for debugging)
  * **Enter:** Send message (when typing)
  * **Shift+Enter:** Insert new line in the message box

Use these controls to navigate the overlay efficiently. The UI dynamically updates (smooth animations, copy-on-hover for messages, etc.) to provide a polished experience.

## Architecture

AI Overlay is built on **Electron**, combining a Node.js backend with a Chromium-based UI. Its architecture includes:

* **Main Process (`main.js`):** The Electron main process initializes the app, creates the overlay BrowserWindow, and manages the application lifecycle. It sets the window always-on-top and listens for menu and window events.
* **Preload Script (`preload.js`):** This script runs in a secure context before the renderer loads. It bridges communication between the renderer (web UI) and Node.js, exposing only necessary APIs for security.
* **Renderer (`index.html` + `renderer.js`):** The frontend UI is a web page (HTML/CSS) driven by `renderer.js`. It renders the chat interface, handles user input, and communicates with local AI services via HTTP or CLI calls.
* **Styles (`styles.css`):** Defines the dark theme and visual styling (gradients, blurred backgrounds, etc.) for the chat interface.
* **Supporting Scripts:** `setup.sh` bootstraps dependencies on Ubuntu, and `fix-security.sh` applies fixes (like disabling the Electron sandbox) for compatibility.

The file structure summarizes these components:

```
ai-chat-overlay/
├── package.json       # Node.js dependencies & scripts
├── main.js            # Electron main process (creates the window)
├── preload.js         # Preload script (secure bridge)
├── index.html         # HTML chat interface (renderer)
├── styles.css         # Dark theme styles
├── renderer.js        # Frontend logic (renderer process)
├── setup.sh           # Installation/initialization script
├── fix-security.sh    # Electron sandbox fix
└── README.md          # Project documentation
```

(These roles are drawn from the project’s README file structure.) The main process launches a Chromium window that loads `index.html`, and the renderer runs entirely locally, communicating with AI services on `localhost`. This multi-process model (main + renderer) is standard for Electron apps.

## FAQ

* **Q:** *The app won’t start and shows an Electron sandbox error (`setuid_sandbox_host` issue).*
  **A:** This is a known issue on some Linux systems. The app’s `package.json` already includes a `--no-sandbox` flag to automatically fix this issue. Ensure you’re running with that flag; it disables the Chromium sandbox and resolves the error.

* **Q:** *I see GPU/GL errors (e.g. `failed to create dri3 screen`) when launching the app.*
  **A:** For AMD/Intel GPUs on Linux, hardware acceleration can cause crashes. The overlay disables GPU acceleration by default in such cases. This is handled automatically (software rendering is enabled), so these errors can be safely ignored.

* **Q:** *AI models or services aren’t loading/responding.*
  **A:**

  * Check the service status indicators in the app – they should show “Running” if the backend is started.
  * Verify that your working directory paths are correct and that the service binaries are installed.
  * Click the refresh (🔄) buttons in the app to retry connections.
  * Look at any error logs in the chat output. Often simply restarting the service resolves issues.

* **Q:** *Connection or network errors when the overlay tries to reach the AI service.*
  **A:**

  * Ensure the AI service (e.g. Ollama) is actually running and listening on the correct port.
  * Check your firewall settings; the overlay communicates with `localhost`.
  * You can test a service endpoint manually. For example, for Ollama try:

    ```bash
    curl http://localhost:11434/api/tags
    ```

    If this hangs or fails, the service itself isn’t accessible.

* **Q:** *Always-on-top isn’t working (the overlay stays behind other windows).*
  **A:** Some Linux window managers (e.g. certain Ubuntu variants) have issues with always-on-top. The overlay works best on GNOME. Try toggling the pin/always-on-top button in the overlay window. In most environments it should keep the window above others.

* **Q:** *The accordion minimize/restore isn’t working.*
  **A:** Click the minimize (⌄) button on the header to collapse. If the bar remains visible and draggable, click it to restore. If it doesn’t toggle properly, try pressing **Ctrl+M** as a shortcut. These controls rely on the window frame – in windowless mode the behavior differs slightly.

## Contributing

Contributions are welcome! To contribute: fork the repository, create a feature branch, make your changes, and submit a pull request. When contributing, please follow these guidelines:

* **Areas to improve:** The project is designed to be easily hackable. Suggested enhancement areas include integrating additional AI backends, adding theme/customization options, improving conversation management, and building a plugin system.
* **Code style:** Use JavaScript/HTML/CSS consistent with the existing code. Run linting and tests if added.
* **Documentation:** Update this Wiki or README with any new features or instructions you add.
* **Issues & PRs:** Open issues to report bugs or request features. Ensure your PR has a clear description and relates to an open issue if possible.

By contributing, you agree that your work will be available under the project’s license (GPL-3.0). We appreciate all improvements, big or small!

## Road Map

Future plans for AI Overlay include continued enhancement of usability and capabilities. Possible upcoming features include:

* **New AI Integrations:** Support for additional local AI engines or cloud APIs beyond the current Ollama/Llama/Coqui setup.
* **UI/Theming:** More user-selectable themes or color schemes; custom CSS support.
* **Conversation Management:** Features like conversation threading, multiple chat tabs, or advanced chat history handling.
* **Plugin Architecture:** An extension system so that plugins or scripts can augment the overlay.
* **Cross-Platform Support:** While designed for Ubuntu, work toward full compatibility on other Linux distributions or even Windows/macOS builds.

These directions align with the project’s stated goals (see **Contributing** section), such as “Additional AI backend integrations” and “Theme customization options”. Check the repository’s Issues and Discussions for updates on what’s planned next!