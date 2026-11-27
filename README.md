
<div align="center">

# AI Meeting Assistant

### From Conversations to Searchable Intelligence

An intelligent meeting analysis system combining multilingual
speech recognition, Retrieval-Augmented Generation (RAG),
semantic search and automated meeting intelligence.

Transform unstructured conversations into structured summaries,
actionable insights and interactive question answering.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Whisper](https://img.shields.io/badge/OpenAI-Whisper-000000?style=for-the-badge&logo=openai)
![LangChain](https://img.shields.io/badge/LangChain-LCEL-1C3C3C?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/Vector_DB-ChromaDB-FF6F00?style=for-the-badge)
![Mistral](https://img.shields.io/badge/Mistral-AI-FA520F?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![RAG](https://img.shields.io/badge/Architecture-RAG-8B5CF6?style=for-the-badge)

**Multilingual Speech Recognition · Semantic Retrieval ·
LLM Orchestration · Meeting Intelligence**

[Overview](#overview) •
[Architecture](#system-architecture) •
[RAG Pipeline](#retrieval-augmented-generation) •
[Installation](#getting-started)

</div>

---

## Overview

Important decisions, responsibilities and valuable information
are often buried inside lengthy meetings, lectures and discussions.

Manually reviewing recordings is time-consuming, while conventional
transcripts provide limited opportunities for intelligent
information retrieval.

AI Meeting Assistant addresses this challenge through a modular
pipeline that combines speech-to-text models, large language
models and semantic vector search.

The system converts audio and video inputs into searchable
meeting knowledge, generates structured summaries, extracts
important information and enables transcript-grounded
question answering.

It follows a hybrid local/cloud architecture, performing
selected machine learning operations locally while using
external APIs for language generation and Hinglish transcription.

---

## Key Features

| Feature | Capability |
| :--- | :--- |
| Flexible Input | YouTube URLs and local audio/video files |
| Speech Recognition | Local Whisper transcription |
| Multilingual Processing | Hindi/Hinglish speech-to-English via Sarvam AI |
| Meeting Summarization | Multi-stage map-reduce summarization |
| Automatic Titles | Concise meeting title generation |
| Action Items | Tasks, owners and deadlines |
| Decision Extraction | Identification of key meeting decisions |
| Follow-Up Analysis | Unresolved questions and discussion points |
| Semantic Search | Vector-based transcript retrieval |
| Interactive Q&A | Transcript-grounded RAG |
| User Interface | Streamlit application and CLI |

---

## System Architecture

```mermaid
flowchart TD
    A[YouTube URL or Local Media] --> B[Audio Processing]
    B --> C[Audio Chunking]
    C --> D{Language Selection}

    D -->|English| E[Local Whisper]
    D -->|Hinglish| F[Sarvam AI]

    E --> G[Unified Transcript]
    F --> G

    G --> H[Map-Reduce Summarization]
    G --> I[Information Extraction]
    G --> J[Text Chunking]

    H --> K[Meeting Summary]
    I --> L[Actions and Decisions]

    J --> M[MiniLM Embeddings]
    M --> N[ChromaDB Vector Store]

    O[User Question] --> P[Similarity Retrieval]
    N --> P

    P --> Q[Retrieved Context]
    Q --> R[Mistral LLM]
    O --> R

    R --> S[Grounded Answer]

    K --> T[Streamlit Interface]
    L --> T
    S --> T
```

The architecture separates audio processing, transcription,
language generation and information retrieval into
independent modules.

This separation makes the system easier to understand,
extend and evaluate.

---

## End-to-End Pipeline

### 1. Audio Processing

The application supports audio and video inputs from:

- YouTube URLs.
- Local audio files.
- Local video files.

The audio processing module uses yt-dlp, FFmpeg and Pydub.

Local media conversion standardizes audio into:

| Configuration | Value |
| :--- | :--- |
| Audio format | WAV |
| Sample rate | 16 kHz |
| Channels | Mono |
| Default audio chunk duration | 10 minutes |

Chunking allows longer recordings to be processed in
smaller segments.

YouTube audio is downloaded and converted using the
FFmpeg postprocessor.

---

## Multilingual Speech Recognition

The transcription module routes audio according to the
selected language mode.

### English — OpenAI Whisper

Whisper is an automatic speech recognition model used
to convert spoken language into text.

The application runs Whisper locally and caches the
loaded model to avoid repeated initialization.

| Configuration | Value |
| :--- | :--- |
| Default model | Whisper Small |
| Task | Transcription |
| Execution | Local |
| Model selection | Configurable via environment variable |

### Hindi and Hinglish — Sarvam AI

Hindi/Hinglish processing uses Sarvam AI's
speech-to-text translation endpoint.

The default configured model is:

`saaras:v2.5`

Audio is divided into 25-second segments to accommodate
the synchronous API's duration constraint.

The resulting English text is combined into a unified
meeting transcript.

This approach allows downstream language processing
to operate on a common textual representation.

---

## Intelligent Meeting Summarization

Long meetings may exceed the practical input limits
of language models.

The summarization module addresses this using a
map-reduce-inspired workflow.

```mermaid
flowchart TD
    A[Full Meeting Transcript] --> B[Overlapping Text Chunks]

    B --> C[Chunk 1]
    B --> D[Chunk 2]
    B --> E[Chunk N]

    C --> F[Partial Summary 1]
    D --> G[Partial Summary 2]
    E --> H[Partial Summary N]

    F --> I[Combine Partial Summaries]
    G --> I
    H --> I

    I --> J[Final LLM Summarization]
    J --> K[Structured Meeting Summary]
```

### Map Stage

Each transcript chunk is summarized independently.

### Reduce Stage

The partial summaries are combined and passed to
the language model to produce a final structured summary.

### Summarization Configuration

| Parameter | Value |
| :--- | :--- |
| Text chunk size | 3,000 characters |
| Chunk overlap | 200 characters |
| Language model | mistral-small-latest |
| Temperature | 0.3 |

This design reduces the need to submit an entire long
transcript in a single summarization request.

---

## Automated Information Extraction

The system provides dedicated LLM chains for extracting
different types of meeting information.

### Action Items

Each action item is prompted to include:

- Task description.
- Responsible person.
- Deadline, when specified.

### Key Decisions

Identifies important decisions recorded in the conversation.

### Open Questions

Identifies unresolved questions and topics requiring
additional discussion.

### Meeting Title

Generates a short title using the initial portion
of the transcript.

These extraction features transform conversational
information into more actionable meeting documentation.

The extracted outputs are natural-language text rather
than schema-validated structured records.

---

## Retrieval-Augmented Generation

RAG combines information retrieval with language generation.

Instead of relying exclusively on the knowledge contained
in a pretrained language model, the application retrieves
relevant information from the meeting transcript and provides
that information as context for answering questions.

### RAG Architecture

```mermaid
flowchart LR
    A[Transcript] --> B[Text Splitter]
    B --> C[Embedding Model]
    C --> D[(ChromaDB)]

    E[User Question] --> F[Query Embedding]
    F --> G[Similarity Search]
    D --> G

    G --> H[Top 4 Chunks]
    H --> I[Context-Aware Prompt]
    E --> I

    I --> J[Mistral LLM]
    J --> K[Answer]
```

### 1. Document Chunking

The transcript is divided into overlapping text segments
using RecursiveCharacterTextSplitter.

| Parameter | Value |
| :--- | :--- |
| Chunk size | 500 characters |
| Chunk overlap | 50 characters |

The overlap helps preserve context across chunk boundaries.

### 2. Semantic Embeddings

The system uses:

`all-MiniLM-L6-v2`

This embedding model converts text into numerical
representations suitable for semantic similarity search.

Embeddings are generated locally on the CPU.

### 3. Vector Database

ChromaDB stores the transcript embeddings and associated
document metadata.

| Configuration | Value |
| :--- | :--- |
| Vector database | ChromaDB |
| Collection | meeting_transcript |
| Persistence directory | vector_db |
| Metadata | Chunk index |

### 4. Semantic Retrieval

When a question is submitted, the retriever selects
the four most relevant transcript chunks.

| Retrieval Parameter | Value |
| :--- | :--- |
| Search type | Similarity |
| Top-k | 4 |

### 5. Context-Grounded Generation

Retrieved transcript segments are combined with the
user's question in a structured prompt.

Mistral generates an answer using the supplied context.

The prompt explicitly instructs the model to acknowledge
when the requested information is unavailable.

This is intended to reduce unsupported responses,
although prompt-based grounding alone cannot guarantee
that hallucinations are eliminated.

---

## LangChain Expression Language

The application uses LangChain Expression Language
(LCEL) to compose retrieval and generation components.

Conceptually, the question-answering workflow is:

```text
Question
   |
   v
Retriever + Context Formatter
   |
   v
Prompt Template
   |
   v
Mistral Language Model
   |
   v
String Output Parser
   |
   v
Final Answer
```

The implementation combines runnable components to create
a reusable question-answering pipeline.

This modular approach separates retrieval, prompt construction,
model inference and output processing.

---

## Example Use Case

Consider a meeting discussing a software product release.

Illustrative transcript:

```text
Priya: We need to finish the backend API by Friday.

Arjun: I will handle the authentication module.

Priya: Let's schedule testing for Monday.

Arjun: We still need confirmation on the deployment budget.
```

Illustrative expected output:

### Meeting Summary

- Backend development is scheduled for completion by Friday.
- Authentication development is assigned to Arjun.
- Testing is planned for Monday.
- Deployment budget confirmation remains pending.

### Action Items

| Task | Owner | Deadline |
| :--- | :--- | :--- |
| Complete authentication module | Arjun | Not specified |
| Complete backend API | Not specified | Friday |

### Open Question

- What is the approved deployment budget?

### Interactive Q&A

**Question:** Who is responsible for authentication?

**Expected answer:** Arjun is responsible for the
authentication module.

These examples illustrate the intended behaviour and
are not recorded benchmark outputs.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| Programming Language | Python |
| Speech Recognition | OpenAI Whisper |
| Multilingual Transcription | Sarvam AI |
| Language Model | Mistral AI |
| LLM Orchestration | LangChain LCEL |
| Embeddings | Hugging Face / MiniLM |
| Vector Database | ChromaDB |
| Audio Processing | FFmpeg, Pydub |
| Media Acquisition | yt-dlp |
| User Interface | Streamlit |
| API Communication | Requests |
| Environment Configuration | python-dotenv |

---

## Project Structure

```text
AI-Meeting-Assistant/
│
├── core/
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarizer.py
│   ├── transcriber.py
│   └── vector_store.py
│
├── utils/
│   └── audio_processor.py
│
├── vector_db/
│
├── app.py
├── main.py
├── test.py
├── requirements.txt
├── packages.txt
├── .gitignore
└── README.md
```

### Module Responsibilities

| Module | Responsibility |
| :--- | :--- |
| app.py | Streamlit interface |
| main.py | Pipeline orchestration and CLI |
| audio_processor.py | Audio extraction, conversion and chunking |
| transcriber.py | Speech-to-text routing |
| summarizer.py | Title generation and map-reduce summarization |
| extractor.py | Actions, decisions and open questions |
| vector_store.py | Embeddings and ChromaDB integration |
| rag_engine.py | Retrieval and question answering |
| test.py | Experimental test script |

---

## Getting Started

### Prerequisites

- Compatible Python environment.
- FFmpeg installed.
- Mistral API credentials.
- Sarvam API credentials for Hinglish mode.
- Internet access for model downloads and external APIs.

### 1. Download the Repository

```bash
git clone https://github.com/Raja-bibla/AI-Meeting-Assistant.git
cd AI-Meeting-Assistant
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

For Windows:

```bash
.venv\Scripts\activate
```

### 3. Install FFmpeg

macOS:

```bash
brew install ffmpeg
```

Ubuntu:

```bash
sudo apt install ffmpeg
```

### 4. Install Python Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root.

```env
MISTRAL_API_KEY=your_mistral_api_key
SARVAM_API_KEY=your_sarvam_api_key

WHISPER_MODEL=small
SARVAM_STT_MODEL=saaras:v2.5
```

Obtain API credentials from the respective providers:

- [Mistral AI](https://console.mistral.ai)
- [Sarvam AI](https://dashboard.sarvam.ai)

Never commit the `.env` file or expose API credentials.

API availability, model identifiers and pricing may change.

---

## Running the Application

### Streamlit Interface

```bash
streamlit run app.py
```

Open the local URL displayed by Streamlit, select a language
and provide a supported media source.

### Command-Line Interface

```bash
python main.py
```

Enter the media source and language when prompted.

The CLI processes the meeting, prints the extracted information
and provides an interactive question-answering loop.

---

## Design Decisions

### Why Hybrid Local/Cloud Processing?

Local Whisper and embedding inference reduce dependency
on hosted transcription and embedding services.

External APIs provide language generation and
Hinglish speech-to-English processing.

### Why Map-Reduce Summarization?

It allows longer transcripts to be processed in smaller
segments before generating a consolidated summary.

### Why Semantic Retrieval?

Semantic embeddings can retrieve conceptually relevant
text even when a question uses different wording from
the original conversation.

### Why ChromaDB?

A persistent vector store provides a straightforward
way to index and retrieve transcript segments.

### Why LangChain LCEL?

Runnable composition provides a modular mechanism
for connecting prompts, retrieval, language models
and output parsers.

---

## Evaluation Strategy

A comprehensive evaluation should examine each stage
of the AI pipeline independently.

| Component | Suggested Evaluation Metric |
| :--- | :--- |
| Speech Recognition | Word Error Rate |
| Character Recognition | Character Error Rate |
| Summarization | ROUGE, BERTScore |
| Retrieval | Recall@K, MRR |
| Question Answering | Answer correctness, faithfulness |
| Information Extraction | Precision, Recall, F1 |
| System Performance | Latency and memory consumption |

These are proposed evaluation metrics.

No independently validated accuracy, latency or
retrieval benchmark is currently claimed.

---

## Privacy and Security

Meeting recordings may contain sensitive organizational
or personal information.

Important considerations include:

- Obtain permission before processing recordings.
- Never expose API credentials.
- Do not commit private recordings or transcripts.
- Exclude generated vector databases from Git.
- Review external API data-handling policies.
- Isolate vector collections between different meetings.
- Treat transcript content as untrusted input.
- Review extracted decisions and action items before use.

Although selected components execute locally, meeting text
is sent to Mistral and Hinglish audio is sent to Sarvam.

The application should not be considered fully offline
or appropriate for confidential recordings without
additional security controls.

---

## Current Limitations

- External APIs are required for language generation.
- Transcription errors may propagate into summaries.
- Speaker diarization is not enabled.
- Extraction outputs are not schema-validated.
- Interactive questions are retrieved independently;
  conversational memory is not part of the RAG chain.
- A shared persistent vector collection may mix
  information from different meetings.
- Retrieval quality depends on chunking and embeddings.
- Prompt-based grounding cannot guarantee factual accuracy.
- Long transcripts may exceed extraction model context limits.
- Independent performance benchmarks are needed.

---

## Future Roadmap

### Retrieval and Generation

- [ ] Add hybrid keyword and semantic retrieval.
- [ ] Introduce cross-encoder reranking.
- [ ] Implement timestamp-based source citations.
- [ ] Add conversational RAG memory.
- [ ] Evaluate retrieval and answer faithfulness.
- [ ] Explore GraphRAG for meeting knowledge representation.

### Speech Intelligence

- [ ] Add speaker diarization.
- [ ] Introduce word-level timestamps.
- [ ] Support additional Indian languages.
- [ ] Compare Whisper and Faster-Whisper.
- [ ] Explore real-time streaming transcription.

### Production Engineering

- [ ] Isolate meeting-specific vector collections.
- [ ] Introduce structured JSON extraction.
- [ ] Add secure authentication and authorization.
- [ ] Implement automated tests.
- [ ] Containerize using Docker.
- [ ] Add experiment tracking and observability.

---

## Potential Applications

- Corporate meeting analysis.
- Lecture summarization.
- Research discussion documentation.
- Multilingual educational assistants.
- Interview transcript analysis.
- Searchable conversational knowledge bases.

---

## References

- [OpenAI Whisper](https://github.com/openai/whisper)
- [LangChain](https://github.com/langchain-ai/langchain)
- [ChromaDB](https://github.com/chroma-core/chroma)
- [MiniLM Embedding Model](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [Mistral AI](https://mistral.ai)
- [Sarvam AI](https://www.sarvam.ai)
- [Retrieval-Augmented Generation Paper](https://arxiv.org/abs/2005.11401)

---

## Acknowledgements and Attribution

This repository contains an imported implementation
of the AI Meeting Assistant project.

Original implementation:

[tejaa20/AI-Meeting-Assistant](https://github.com/tejaa20/AI-Meeting-Assistant)

Credit for the original implementation belongs to
its respective developers.

Reuse and redistribution are subject to the original
copyright holders' permissions and applicable licenses.

---

<div align="center">

### Every Conversation Contains Knowledge. Make It Accessible.

**Generative AI · RAG · Speech Processing · NLP · Semantic Search**

</div>
