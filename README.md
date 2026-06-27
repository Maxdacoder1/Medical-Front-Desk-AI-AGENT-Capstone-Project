# AI Medical Front Desk Agent

An AI-powered medical front-desk assistant that collects and organizes a patient's symptom information **before** they are seen by a healthcare provider. The agent runs a streaming chat in a Gradio UI, asks intelligent follow-up questions using a symptom-intake tool, screens for red-flag symptoms, and — when the patient is ready — produces a **provider-ready clinical note**, an **image infographic summary**, and a **spoken (voice) response**.

Everything — chat, image generation, and text-to-speech — is routed through a **single OpenRouter API key**.

> **Capstone Project** for the **5-Day AI Agents: Intensive Vibe Coding Course With Google**.

---

## Disclaimer

This application is for educational and demonstration purposes only. **It does not diagnose patients** and is **not** a substitute for professional medical judgment. It is designed only to help organize patient-reported information for a human provider to review. If symptoms appear serious, the agent advises the user to seek urgent or emergency care.

---

## Screenshots

### Secure login
The Gradio app is protected with simple username/password authentication.

![Login screen](images/login.png)

### Main application
A live, streaming chat on the left; an auto-generated medical-intake **infographic** on the top right; the assistant's **voice playback** waveform in the middle; and the full **provider-ready note** at the bottom.

![Main application UI](images/app.png)

---

## Features

- **Streaming chat** — assistant replies stream into the chat token-by-token for a responsive, real-time feel.
- **Voice responses (TTS)** — every reply is spoken aloud and auto-played, generated through OpenRouter's `/audio/speech` endpoint (Gemini TTS, 24 kHz PCM).
- **Symptom-intake tool** — a rule-based tool (`symptom_intake_tool`) analyzes reported symptoms (chest pain, cough, headache, abdominal, urinary, etc.), returns targeted follow-up questions, and flags red-flag symptoms for provider screening.
- **Smart conversation flow** — the agent detects greetings, decides when enough detail has been gathered, asks only the minimum necessary follow-ups, and avoids repeating questions already answered.
- **Provider-ready clinical note** — on request (e.g. *"create summary"* or *"I'm done"*), the agent generates a thorough, structured intake note: Symptom Summary, Follow-up Questions Addressed, Red Flags, Possible Concern Category, and a Provider-Ready Note.
- **Image summary infographic** — an image model renders a clean clinic-dashboard infographic of the intake for quick provider review.
- **Red-flag safety screening** — urgent symptom patterns are surfaced and the user is advised to seek appropriate care.
- **Secure UI** — Gradio app gated behind basic authentication.

---

## How it works

The app is a single Jupyter notebook, [`AI_Medical_Front_Desk_Agent.ipynb`](AI_Medical_Front_Desk_Agent.ipynb), organized into clear sections.

### Models (all via OpenRouter)

| Capability | Model | Endpoint |
| --- | --- | --- |
| Chat / reasoning | `google/gemini-2.5-flash` | `chat.completions` (streaming) |
| Image infographic | `google/gemini-2.5-flash-image` | `chat.completions` with `modalities: ["image", "text"]` |
| Text-to-speech | `google/gemini-3.1-flash-tts-preview` | `/audio/speech` (`response_format="pcm"`, 24 kHz) |

### Conversation pipeline

1. **Input** → the patient describes symptoms in the chat box.
2. **Routing** → `chat()` decides the appropriate response mode (greeting, follow-up questions, acknowledgement, or summary generation).
3. **Tool call** → `symptom_intake_tool()` analyzes the conversation and supplies follow-up questions and red flags to the model's system prompt.
4. **Streaming reply** → the model response streams into the chatbot, then the reply is converted to speech and auto-played.
5. **Summary** → when finished, the agent produces the provider note + an infographic image of the intake.

---

## Tech stack

- **Python 3.12**
- **OpenAI Python SDK** (pointed at the OpenRouter base URL)
- **OpenRouter** (unified gateway to Google Gemini chat, image, and TTS models)
- **Gradio** (web UI, streaming, audio playback)
- **NumPy** + **Pillow** (audio array + image handling)
- **python-dotenv** (environment configuration)

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Maxdacoder1/Medical-Front-Desk-AI-AGENT-Capstone-Project.git
cd Medical-Front-Desk-AI-AGENT-Capstone-Project
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure your API key

Create a `.env` file in the project root:

```env
OPENROUTER_API_KEY=sk-or-v1-your-key-here
```

You can get a key at [openrouter.ai](https://openrouter.ai/). Note that the Gemini chat, image, and TTS models are paid — make sure your OpenRouter account has credits.

### 4. Run the notebook

Open `AI_Medical_Front_Desk_Agent.ipynb` in Jupyter or VS Code and run all cells. The final cell launches the Gradio app and opens it in your browser.

**Default login credentials** (set in the launch cell — change these before any real deployment):

- Username: `Mannix`
- Password: `password`

---

## Project structure

```
Medical-Front-Desk-AI-AGENT-Capstone-Project/
├── AI_Medical_Front_Desk_Agent.ipynb   # the full application
├── README.md
├── requirements.txt
├── .gitignore
└── images/
    ├── login.png                       # login screen
    └── app.png                         # main application UI
```

---

## Acknowledgements

Built as the capstone project for the **5-Day AI Agents: Intensive Vibe Coding Course With Google**.
