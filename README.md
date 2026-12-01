# LOKAL

**A Japanese LLM chat that runs entirely in your browser. No server, no API keys, no data leaving your machine.**

LOKAL is a small web app that runs [LFM2.5-1.2B-JP](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-ONNX) by LiquidAI, a 1.2 billion parameter Japanese language model, locally using [Transformers.js](https://huggingface.co/docs/transformers.js) and ONNX Runtime Web. Inference is accelerated through WebGPU, and responses stream back in real time.


---

## Features

- **Fully local inference**: the model is downloaded once and runs in your browser via WebGPU.
- **Streaming responses**: tokens appear as they are generated, with a stop button to cancel mid-generation.
- **Model load progress**: a progress bar shows download and initialization status.
- **Rich message rendering**: Markdown (Marked), sanitized HTML (DOMPurify), and math typesetting (MathJax).
- **Non-blocking UI**: generation runs in a Web Worker, so the interface stays responsive.

## Requirements

- **Node.js** 18 or newer
- A browser with **WebGPU** support (recent Chrome or Edge)
- Enough free RAM/VRAM to load a ~1.2B parameter model

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/Priyankshu-07/LOKAL.git

# 2. Enter the project directory
cd LOKAL

# 3. Install dependencies
npm install

# 4. Start the dev server
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser. The first load downloads the model, so expect a wait; later loads use the browser cache.

## Architecture

The UI thread never touches the model. `App.jsx` sends commands to a Web Worker, and the worker loads the model through Transformers.js, runs generation on WebGPU, and posts status and output back.

```mermaid
flowchart TD

subgraph group_interface["Chat Interface"]
  node_entry["React Entry<br/>[main.jsx]"]
  node_app["Chat App<br/>[App.jsx]"]
  node_progress["Load Progress<br/>[Progress.jsx]"]
  node_send_icon["Send Icon<br/>[ArrowRightIcon.jsx]"]
  node_stop_icon["Stop Icon<br/>[StopIcon.jsx]"]
end

subgraph group_runtime["Local Generation"]
  node_worker["Generation Worker<br/>[worker.js]"]
  node_transformers["Transformers.js"]
  node_model[("LFM2.5 Model")]
  node_webgpu["Browser WebGPU"]
end

subgraph group_rendering["Message Rendering"]
  node_chat["Chat View<br/>[Chat.jsx]"]
  node_markdown["Markdown Parser"]
  node_sanitizer["HTML Sanitizer"]
  node_mathjax["MathJax"]
  node_bot_icon["Bot Icon<br/>[BotIcon.jsx]"]
  node_user_icon["User Icon<br/>[UserIcon.jsx]"]
end

node_user(("User"))

node_entry -->|"renders"| node_app
node_user -->|"submits prompts"| node_app
node_app -->|"posts commands"| node_worker
node_worker -->|"posts status and output"| node_app
node_app -->|"renders messages"| node_chat
node_app -->|"renders loading progress"| node_progress
node_app -->|"renders"| node_send_icon
node_app -->|"renders"| node_stop_icon
node_worker -->|"loads and generates with"| node_transformers
node_worker -->|"loads model"| node_model
node_worker -->|"checks and targets"| node_webgpu
node_chat -->|"parses responses"| node_markdown
node_chat -->|"sanitizes HTML"| node_sanitizer
node_chat -->|"typesets messages"| node_mathjax
node_chat -->|"renders"| node_bot_icon
node_chat -->|"renders"| node_user_icon

classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
class node_entry,node_app,node_progress,node_send_icon,node_stop_icon,node_user toneBlue
class node_worker,node_transformers,node_model,node_webgpu toneAmber
class node_chat,node_markdown,node_sanitizer,node_mathjax,node_bot_icon,node_user_icon toneMint
```

*Diagram generated with [GitDiagram](https://gitdiagram.com/priyankshu-07/lokal).*

## Project Structure

```text
LOKAL/
├── public/                  # Static assets (images, icons, fonts)
├── src/
│   ├── components/
│   │   ├── icons/
│   │   │   ├── ArrowRightIcon.jsx
│   │   │   ├── BotIcon.jsx
│   │   │   ├── StopIcon.jsx
│   │   │   └── UserIcon.jsx
│   │   ├── Chat.jsx         # Renders chat messages
│   │   └── Progress.jsx     # Model loading progress bar
│   ├── styles/
│   │   ├── index.css        # Global styles
│   │   └── Chat.css         # Chat interface styles
│   ├── App.jsx              # Main React component
│   ├── main.jsx             # Application entry point
│   └── worker.js            # Web Worker running the model via Transformers.js
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
├── LICENSE
└── README.md
```

## Tech Stack

| Layer | Tools |
| --- | --- |
| UI | React, Tailwind CSS, Vite |
| Inference | Transformers.js, ONNX Runtime Web, WebGPU |
| Model | LiquidAI LFM2.5-1.2B-JP (ONNX) |
| Rendering | Marked, DOMPurify, MathJax |

## Contributing

Contributions are welcome. Please open an issue to discuss the change first, and once it's agreed, submit a pull request.

## License

Released under the [MIT License](LICENSE).

## Acknowledgements

- [LiquidAI](https://huggingface.co/LiquidAI) for the LFM2.5 model
- [Hugging Face](https://huggingface.co/docs/transformers.js) for Transformers.js

## Contact

Questions or suggestions? Reach out via my [GitHub profile](https://github.com/Priyankshu-07).
