# AI Meeting Assistant (RAG-Powered)

A fully local/free alternative to Otter.ai or Fireflies — built in Python. Point it at a YouTube URL or an audio/video file and it will transcribe, summarize, extract action items, and let you **chat with the meeting transcript** using Retrieval-Augmented Generation (RAG).

---

## ✨ Features

- 🎥 **Flexible input** — accepts any YouTube URL or a local audio/video file
- 🗣️ **Transcription**
  - English meetings via local **OpenAI Whisper** (free, runs on-device)
  - Hindi & Hinglish meetings via **Sarvam AI**
- 📝 **Summarization** — bullet-point summary of the full meeting
- ✅ **Action item extraction** — with owner and deadline where mentioned
- 📌 **Key decision extraction**
- ❓ **Open questions & follow-ups extraction**
- 💬 **Chat with your meeting** — RAG pipeline (LangChain LCEL + ChromaDB) lets you ask natural-language questions grounded in the transcript
- 📄 **Export** — download the full report as PDF or TXT
- 🖥️ **Streamlit UI** — simple web interface, no frontend code needed

---

## 🛠️ Tech Stack

| Purpose | Tool |
|---|---|
| Language | Python |
| Transcription (English) | OpenAI Whisper (local) |
| Transcription (Hindi/Hinglish) | Sarvam AI |
| LLM orchestration | LangChain (LCEL) |
| LLM | Mistral AI (free API) |
| Vector database | ChromaDB |
| Embeddings | HuggingFace (local) |
| UI | Streamlit |

---

## 📂 Project Structure

```
.
├── core/
│   ├── summarise.py       # Structured summarization via LangChain + Mistral
│   ├── extractor.py       # Extracts action items, decisions & questions
│   ├── vector_store.py    # Builds embeddings & stores vectors in ChromaDB
│   └── rag_engine.py      # RAG chain: retriever + prompt + LLM
├── utils/
│   ├── audio_processor.py # Extracts & optimizes audio from video/YouTube
│   ├── transcriber.py     # Speech-to-text (Whisper / Sarvam AI)
│   └── translator.py      # Translates Hindi/English transcript to clean English
├── app.py                 # Streamlit UI
├── main.py                # Orchestrates the pipeline (title, summary, decisions, Q&A)
├── test.py                # Test script
├── Requirements.txt       # Python dependencies
└── .gitignore
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/tejaa20/AI-Meeting-Assistant.git
cd AI-Meeting-Assistant
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate     # macOS/Linux
venv\Scripts\activate        # Windows
```

### 3. Install dependencies

```bash
pip install -r Requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project root with your free API keys:

```
MISTRAL_API_KEY=your_mistral_api_key
SARVAM_API_KEY=your_sarvam_api_key
```

Get your keys here:
- Mistral AI → https://console.mistral.ai
- Sarvam AI → https://dashboard.sarvam.ai

### 5. Run the app

```bash
streamlit run app.py
```

---

## 🧭 How It Works (Pipeline)

1. **Input** — a YouTube URL or uploaded audio/video file is passed in
2. **Audio extraction** — `audio_processor.py` extracts and optimizes the audio track
3. **Transcription** — `transcriber.py` converts speech to text (Whisper for English, Sarvam AI for Hindi/Hinglish)
4. **Translation/cleanup** — `translator.py` normalizes the transcript into clean English via Mistral + LangChain
5. **Summarization** — `summarise.py` produces a structured, bullet-point summary
6. **Extraction** — `extractor.py` pulls out action items, key decisions, and open questions
7. **Vectorization** — `vector_store.py` chunks and embeds the transcript into ChromaDB
8. **RAG chat** — `rag_engine.py` retrieves relevant transcript chunks and answers user questions via Mistral
9. **UI** — `app.py` ties everything together in a Streamlit interface, with PDF/TXT export

---

## 📋 Requirements

- Python 3.9+
- Free API keys for Mistral AI and Sarvam AI
- ffmpeg (for audio/video processing)

---

## 🗺️ Roadmap Ideas

- [ ] Support additional languages beyond English/Hindi/Hinglish
- [ ] Speaker diarization (who said what)
- [ ] Slack/Notion export integrations
- [ ] Dockerized deployment
