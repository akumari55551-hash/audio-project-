# A.U.D.I.O. — AI-Driven Uncertainty and Detection for Impersonation Overwatch

A.U.D.I.O. is an experimental web application for analysing audio recordings with a locally loaded, LFCC-based convolutional neural network (CNN). The model classifies an audio recording into one of two trained classes: **bona fide** or **spoof**.

> **Research prototype:** A classification is a model estimate, not proof of voice cloning, speaker identity, fraud, or malicious intent. Softmax scores are not calibrated real-world probabilities.

## Features

- Upload an audio file for backend analysis.
- Preview audio and inspect its waveform, duration, sample rate, SHA-256 digest, and compatibility with the configured preprocessing pipeline.
- Check backend and model availability.
- View analysis history stored by the backend.
- Use the optional project assistant endpoint (requires a Groq API key).
- Monitor microphone input in the browser with a visualization.

**Microphone limitation:** The current microphone page is a browser-side monitoring/visualization feature. It does not upload or save microphone recordings, and it does not provide spoof scores. File-based inference is the implemented model-analysis path.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite |
| UI | Tailwind CSS, Framer Motion, Lucide React |
| Backend | Python, FastAPI, Uvicorn |
| Audio processing | Librosa, SoundFile, SciPy |
| Feature extraction | 40 Linear Frequency Cepstral Coefficients (LFCC) |
| Classifier | PyTorch CNN (`LFCCCNNDetector`) |
| Database | SQLite |
| Optional assistant | Groq API |

## Architecture and workflow

```text
React + TypeScript + Vite
          |
          | HTTP requests
          v
Python + FastAPI
          |
          +--> Validate and decode uploaded audio
          +--> Convert to mono / resample to 16 kHz
          +--> 2-second windows, 0.5-second hop
          +--> Extract 40 LFCC coefficients
          +--> PyTorch LFCCCNNDetector
          +--> Return classification and model metadata
          +--> Store analysis history in SQLite
```

The configured preprocessing pipeline sanitizes non-finite samples and clips the waveform to [-1, 1] without per-file peak normalization. SciPy polyphase resampling is used when the source sampling rate differs from the target rate.

The checkpoint class mapping is:

| Class index | Label |
| --- | --- |
| 0 | `bona_fide` |
| 1 | `spoof` |

For recording-level analysis, model outputs from the audio windows are aggregated before final class scores are calculated. The frontend displays a classification only when the backend returns a valid, provenance-bearing inference response.

## Repository structure

```text
audio-project-/
├── backend/app/             # FastAPI application and API endpoints
├── frontend/                # React + TypeScript + Vite application
│   └── src/
│       ├── components/      # Shared UI components
│       ├── hooks/           # Browser microphone hook
│       ├── pages/           # Application pages
│       └── services/        # API, audio preflight, decoding and tests
├── configs/                 # Shared audio/LFCC and training configurations
├── data/                    # Local manifests and audio data placeholders
├── evaluation/              # Experimental evaluation outputs and plots
├── inference/               # Checkpoint loading and prediction code
├── models/                  # CNN and LFCC model definitions
├── training/                # Dataset, preprocessing, training and evaluation
├── tests/                   # Backend, preprocessing, model and pipeline tests
├── checkpoints/             # Local model checkpoints (not committed)
├── requirements.txt         # Development/training dependencies
├── requirements-deploy.txt  # CPU-oriented deployment dependencies
└── Procfile                 # ASGI server start command
```

## Prerequisites

- Python 3.12
- Node.js and npm
- FFmpeg installed and available on `PATH` for the backend audio-decoding workflow
- A compatible trained model checkpoint

The default checkpoint path is `checkpoints/best.pt`. Alternatively, set `SONARA_CHECKPOINT_PATH` to the location of a compatible checkpoint. The repository does not include model weights or private/raw audio datasets. The API can start without a checkpoint, but `/api/health` will report that the model is unavailable and inference cannot be performed.

## Run locally

Run the backend and frontend in separate terminals from the repository root.

### 1. Clone the repository

```bash
git clone https://github.com/akumari55551-hash/audio-project-.git
cd audio-project-
```

### 2. Set up the backend

Create and activate a Python 3.12 virtual environment.

**Windows PowerShell:**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install groq python-dotenv
```

The main `requirements.txt` pins a CUDA 12.8 PyTorch build for the configured Windows development/training environment. For a CPU-oriented deployment environment, use:

```bash
pip install -r requirements-deploy.txt
```

Install FFmpeg and verify that it is available:

```powershell
ffmpeg -version
```

For example, on Windows:

```powershell
winget install Gyan.FFmpeg
```

Configure the checkpoint path if it is not at the default location.

**Windows PowerShell:**

```powershell
$env:SONARA_CHECKPOINT_PATH="C:\path\to\best.pt"
$env:SONARA_DEVICE="auto"
```

Start FastAPI from the repository root:

```bash
uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend URLs:

- Health: http://127.0.0.1:8000/api/health
- Interactive API documentation: http://127.0.0.1:8000/docs

### 3. Set up the frontend

Open another terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env.local
```

The example environment file sets the backend URL:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start the Vite server on the configured local origin:

```bash
npm run dev -- --host 127.0.0.1 --port 5174 --strictPort
```

Open http://127.0.0.1:5174 in your browser.

### 4. Optional assistant configuration

The assistant endpoint requires a Groq API key. Set it in the backend terminal before starting FastAPI.

**Windows PowerShell:**

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

Never commit API keys or other secrets. Store them in local environment variables or an ignored local `.env` file.

## API endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/health` | API status, model availability, device and checkpoint information |
| POST | `/api/analyze` | Accepts an audio file in multipart field `file` and runs inference when a compatible checkpoint is available |
| GET | `/api/v1/analyses` | Returns saved analysis history |
| POST | `/api/v1/chat` | Sends a question to the optional Groq-powered project assistant |

The backend validates supported file extensions and MIME types. Supported audio families include M4A, WAV, FLAC, MP3, OGG and AIFF. The upload limit is 50 MB. FFmpeg is required for the configured decoding workflow.

## Development and tests

From the `frontend/` directory:

```bash
npm test
npm run lint
npm run build
```

From the repository root, with the Python development dependencies installed:

```bash
pytest
```

These commands check application code and software behaviour. Passing tests do not establish model accuracy or prove that the classifier generalizes to unseen speakers, datasets, or attack types.

## Dataset and evaluation notes

Dataset manifests, source permissions, label quality, and split integrity must be reviewed before interpreting experimental metrics. AI-generated reading speech is not necessarily voice-cloned speech. Evaluation outputs in the repository are experimental artifacts; inspect their metadata and evaluation protocol before quoting any metric.

Do not make speaker-independent or real-world performance claims unless supported by an appropriately labelled, independent, speaker-disjoint evaluation dataset and a documented protocol.

## Privacy and responsible use

- Obtain appropriate permission before collecting or analysing anyone's voice.
- Treat recordings and analysis history as potentially sensitive information.
- Do not use a model label as the sole basis for identifying, accusing, or making consequential decisions about a person.
- Browser microphone access requires user permission. The current monitoring page does not upload or persist the captured audio.
- Do not commit private recordings, datasets, database files, model checkpoints, API keys, or other sensitive material.

## Limitations

A.U.D.I.O. is an experimental research prototype. Its output is limited to the two classes represented by its training setup. Dataset size, provenance, label quality, speaker coverage, and evaluation design affect the conclusions that can be drawn. A `bona_fide` result does not establish speaker identity, and a `spoof` result does not independently establish voice cloning or fraud.

## License
No license file is currently specified in this repository. Reuse and redistribution permissions should be clarified by the project maintainers before redistribution.

No license file is currently specified in this repository. Reuse and redistribution permissions should be clarified by the project maintainers before redistribution.
