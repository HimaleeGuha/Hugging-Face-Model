# AI Model Hub

A Hugging Face-inspired AI Model Hub built with React + Node.js. Browse, search, and run inference on real AI models through the Hugging Face Inference API.

## Features

- **Model Dashboard** — Browse models grouped by category (Text, Image, Audio)
- **Search & Filter** — Search by name/description, filter by category
- **Live Inference** — Run real AI models directly from the browser
  - Chat with LLMs (Llama 3.1, Qwen 2.5, DeepSeek R1)
  - Generate images (Stable Diffusion XL, FLUX.1)
  - Summarize text (BART)
  - Transcribe audio (Whisper)
- **Prompt Playground** — Experiment with text models side by side
- **Responsive UI** — Tailwind CSS with accessible design

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, React Router
- **Backend:** Express.js, @huggingface/inference SDK
- **API:** Hugging Face Inference Providers

## Getting Started

### Prerequisites
- Node.js 18+
- A [Hugging Face account](https://huggingface.co/join) and API token

### Setup

1. Clone the repo
```bash
git clone <your-repo-url>
cd ai-model-hub
```

2. Install dependencies
```bash
npm run install:all
```

3. Create `.env` from the example
```bash
cp .env.example .env
```

4. Add your Hugging Face token to `.env`
```
HF_API_TOKEN=hf_your_token_here
```

5. Start the dev server
```bash
npm run dev
```

The app runs at **http://localhost:3000** (frontend) and **http://localhost:5000** (API).

## Project Structure

```
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Route pages
│   │   ├── App.jsx         # Router setup
│   │   └── main.jsx        # Entry point
│   ├── index.html
│   ├── vite.config.js
│   └── tailwind.config.js
├── server/                 # Express backend
│   ├── data/models.json    # Model catalog
│   └── server.js           # API routes + inference
├── .env.example
├── package.json            # Root scripts
└── README.md
```

## Available Models

| Model | Category | Task |
|-------|----------|------|
| Llama 3.1 8B Instruct | Text | Chat |
| Qwen 2.5 72B Instruct | Text | Chat |
| DeepSeek R1 Distill 32B | Text | Chat |
| BART Large CNN | Text | Summarization |
| Stable Diffusion XL | Image | Text-to-Image |
| FLUX.1 Schnell | Image | Text-to-Image |
| Whisper Large V3 | Audio | Speech Recognition |

## License

MIT
