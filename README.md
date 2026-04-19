# Neko PyIDE - AI-Powered Python Learning Sandbox 🐾

**Neko PyIDE** is a lightweight, single-file Python environment that runs entirely in your browser. It features **Neko**, a smart cat companion designed to guide students and beginners through Python programming with context-aware debugging, step-by-step task explanations, and interactive chat.

![Neko Avatar](assets/neko-avatar.png)

![Python](https://img.shields.io/badge/python-3.11%20(Pyodide)-yellow)
![Status](https://img.shields.io/badge/status-active-success)

## 🐾 Meet Neko: Your AI Tutor

Unlike generic AI assistants, Neko is built for education. She knows exactly what code you are writing and what's happening in your console.

### How Neko Helps (The Progress System)
Neko uses a **Rung Level** system for specialized actions to ensure you learn without getting the answer handed to you immediately:

- **[i] Explain Task**: Breaks down your complex assignments into digestible steps.
- **[💡] Show Example**: Provides code snippets similar to what you're trying to achieve.
- **[⚠️] Explain Error**: Analyzes your latest console error and guides you toward a fix.
- **[⌨️] Explain Code**: Deep-dives into your current script to explain how it works.

### Context-Aware Intelligence (IQ Boost)
Neko is smart enough to know when to reset her help levels:
- **Resets Error Help**: Whenever you **Run** your code again.
- **Resets Code Help**: Automatically as you **type** and change your script.
- **Resets Task Help**: When a **new task** is saved or generated.

## 🚀 Key Features

*   **100% Serverless**: Runs Python 3.x entirely in the browser using WebAssembly (**Pyodide**).
*   **Persistent Sessions**: Your code and tasks are automatically saved. If you reload within **15 minutes**, you can pick up exactly where you left off.
*   **Rich Chat Visuals**: AI-generated code snippets are beautifully highlighted using the **Atom One Dark** theme for maximum readability.
*   **Data Science Support**: Built-in support for **Matplotlib** plotting (renders directly in the console).
*   **Interactive Input**: Supports Python's `input()` function via Service Worker integration.
*   **Customizable AI**: Connect Neko to OpenAI, Azure, or local LLMs (LM Studio, Ollama) via any OpenAI-compatible endpoint.

## 🛠️ How to Run

Because this project uses a Service Worker to enable advanced features like `SharedArrayBuffer` for `input()`, it **requires a web server** to function. 

### Option 1: Node.js (Recommended)
```bash
npx http-server . -p 8000
```

### Option 2: Python
```bash
python -m http.server 8000
```

*Note: Accessing `index.html` via `file://` will cause the AI and interactive input to fail due to browser security restrictions.*

## ⚙️ Configuring Neko

1.  Click the **Neko AI** button in the top right.
2.  Open the **Settings** (gear icon) in the side panel.
3.  Enter your **API Key** and **Model Name**.
4.  Optionally point the **Endpoint** to a local server (e.g., `http://localhost:1234/v1/chat/completions` for LM Studio).

## 🧰 Tech Stack

*   **Python Engine**: [Pyodide](https://pyodide.org/)
*   **Interface**: Vanilla HTML5/CSS3/JS, [Phosphor Icons](https://phosphoricons.com/)
*   **Editor**: [CodeMirror 5](https://codemirror.net/5/)
*   **Markdown**: [Marked.js](https://marked.js.org/) + [Highlight.js](https://highlightjs.org/)
*   **Isolation**: [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)

## 📄 License

This project is open-source and intended for educational use. Feel free to modify and adapt it for your own classroom or personal projects!
