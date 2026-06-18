# Speech to Image Generator

> Speak your imagination — watch it come to life. Record your voice, and Stable Diffusion generates a stunning AI image from your words. No API keys required.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)
![Stable Diffusion](https://img.shields.io/badge/Stable_Diffusion-Local-7B2FBE?logo=ai&logoColor=white)
![Speech Recognition](https://img.shields.io/badge/Speech-Recognition-00B4D8?logo=google&logoColor=white)
![No API Key](https://img.shields.io/badge/API_Key-Not_Required-22C55E?logoColor=white)
![CPU Support](https://img.shields.io/badge/Runs_on-CPU_%26_GPU-F97316?logo=nvidia&logoColor=white)

---

## Demo

### Step 1 — Speak your prompt
<img width="1252" height="953" alt="Screenshot 2025-11-22 122022" src="https://github.com/user-attachments/assets/05ead2f7-0f68-4b46-bc36-79d5cc348a1b" />


> Say "image of Spider-Man" — the app listens, recognizes your speech and enhances it to "image of Spider-Man, 4k, high resolution"

---

### Step 2 — AI generates your image
<img width="1415" height="952" alt="Screenshot 2025-11-22 121948" src="https://github.com/user-attachments/assets/266b9024-1f16-4c18-a905-e93deba9cab8" />


> Stable Diffusion runs locally on your machine and generates a photorealistic image from your voice prompt — completely offline, no API key needed.

---

## How It Works

```
You speak
    │
    │  microphone input
    ▼
Speech Recognition
    │
    │  converts voice to text
    ▼
Prompt Enhancement
    │
    │  adds "4k, high resolution" automatically
    ▼
Stable Diffusion (local)
    │
    │  generates image on CPU / GPU
    ▼
Streamlit UI displays result
```

---

## Features

- **Voice input** — just speak your prompt, no typing needed
- **Real-time status** — listening → recognizing → recognized feedback
- **Auto prompt enhancement** — adds quality modifiers like `4k, high resolution` automatically
- **100% local** — Stable Diffusion runs on your own machine, no API keys, no internet required for generation
- **CPU + GPU support** — works on any machine, GPU makes it faster
- **Text input fallback** — type your prompt manually if preferred
- **Clean Streamlit UI** — dark themed, simple and fast

---

## Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| UI | Streamlit | Web interface |
| Speech Input | SpeechRecognition + PyAudio | Voice to text |
| Image Generation | Stable Diffusion (diffusers) | Text to image |
| ML Framework | PyTorch | Model inference |
| Language | Python 3.10+ | Core logic |

---

## Project Structure

```
Speech-to-Image-main/
├── app.py                  # Main Streamlit application
├── requirements.txt        # Python dependencies
├── docs/
│   ├── screenshot-speech.png    # UI screenshot
│   └── screenshot-result.png   # Generated image screenshot
└── README.md
```

---

## Getting Started

### Prerequisites

```bash
python --version    # 3.10 or higher
pip --version       # any
```

### 1. Clone the repository

```bash
git clone https://github.com/mohithshuka/Speech-to-Image-main.git
cd Speech-to-Image-main
```

### 2. Create virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Key dependencies:
```
streamlit
torch
diffusers
transformers
SpeechRecognition
pyaudio
Pillow
```

### 4. Run the app

```bash
streamlit run app.py
```

Open in browser: `http://localhost:8501`

---

## How to Use

1. Open the app at `http://localhost:8501`
2. Click **"Recognize Speech"** button
3. Speak your image prompt clearly into the microphone
4. Wait for "Recognized: your prompt" to appear in green
5. The app automatically enhances your prompt and starts generating
6. Wait for Stable Diffusion to generate the image (30-120 seconds on CPU)
7. Your AI image appears on screen

**Example prompts to try:**
- "a futuristic city at night"
- "a dragon flying over mountains"
- "astronaut on the moon"
- "image of Spider-Man"

---

## Performance Notes

| Hardware | Generation Time |
|----------|----------------|
| CPU only | 2-5 minutes |
| GPU (NVIDIA) | 10-30 seconds |

The app displays `Using device: CPU` or `Using device: CUDA` so you always know what's running.

---

## No API Key Required

Unlike DALL-E or Midjourney, this app runs **Stable Diffusion locally** on your machine:

- No OpenAI account needed
- No Hugging Face token needed (for base model)
- No internet connection needed during generation
- Completely private — your prompts never leave your machine

---

## Roadmap

- [ ] Add image style selector (photorealistic, anime, oil painting)
- [ ] Save generated images to local folder
- [ ] Add negative prompt support
- [ ] Adjust inference steps slider for speed vs quality
- [ ] Add prompt history
- [ ] Support multiple image generation at once

---

## Key Learnings

- Stable Diffusion can run fully offline using the `diffusers` library
- `SpeechRecognition` library supports Google Web Speech API for accurate voice input
- Streamlit's `st.status()` component gives clean real-time feedback
- Auto-appending quality modifiers like `4k, high resolution` significantly improves output quality
- PyTorch device detection (`cuda` vs `cpu`) makes the app hardware-agnostic

---

## Author

**Mohith Shuka**
GitHub: [@mohithshuka](https://github.com/mohithshuka)

---

## License

MIT

---

> If you found this project useful, consider giving it a star!
