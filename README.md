# Offline ChatBot

A private chat app that runs **entirely on your own computer**. It talks to a local large language model (Mistral, Llama 3, or any model you have) through [Ollama](https://ollama.com), so nothing you type is sent to the internet.

It's a single HTML file with no build step, no server code and no dependencies.

## Features

- **Fully offline:** the model runs locally through Ollama.
- **Remembers the conversation:** the whole chat history is sent with each message, so follow-up questions work.
- **Streaming replies:** text appears word by word as the model writes it.
- **Model picker:** lists every model installed in Ollama (prefers Mistral if present).
- **Safe rendering:** model output is shown as plain text, never as HTML.
- Clear error messages when Ollama isn't running or no model is installed.
- **New chat** button, Enter to send, Shift+Enter for a new line.

## Quick start

1. Install Ollama from <https://ollama.com/download> and pull a model:
   ```bash
   ollama pull mistral
   ```
2. Make sure Ollama is running (the desktop app starts it, or run `ollama serve`).
3. Serve this folder and open the page:
   ```bash
   git clone https://github.com/PraveenRoy04/OfflineChatBot.git
   cd OfflineChatBot
   python -m http.server 8000
   ```
   Then open <http://localhost:8000> in your browser.

Opening `index.html` directly as a file also works in most browsers. Serving it from `localhost` is the most reliable, because Ollama accepts requests from `localhost` pages by default.

## Configuration

At the top of the `<script>` in `index.html`:

| Setting | Default | Meaning |
|---|---|---|
| `OLLAMA_URL` | `http://localhost:11434` | Where Ollama is running |
| `SYSTEM_PROMPT` | "You are a helpful, concise assistant." | Instructions given to the model |

If you serve the page from another host, allow it in Ollama with the `OLLAMA_ORIGINS` environment variable.

## How it works

```
browser (index.html) ──POST /api/chat (stream)──► Ollama on localhost:11434 ──► local model
        ▲                                                   │
        └────────── one JSON chunk per line ◄───────────────┘
```

The page keeps the conversation in memory and sends it with each request to Ollama's [chat API](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-chat-completion). It reads the streamed reply line by line and updates the message as text arrives.

## Tech stack

HTML · CSS · vanilla JavaScript (Fetch + Streams API) · Ollama

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Free to use, study and modify for learning and other non-commercial purposes. Commercial use is not allowed without permission.

Made by [Praveen Roy](https://github.com/PraveenRoy04).
