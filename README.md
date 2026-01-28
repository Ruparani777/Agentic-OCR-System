# 🚀 Agentic OCR System

AI-powered document processing with multi-agent architecture, VLM OCR, and intelligent error correction.

## Features

- 🤖 Multi-agent architecture (Classification → OCR → Error Correction → Validation)
- 👁️ Vision Language Model OCR (Claude Vision API + PaddleOCR)
- ✨ Intelligent error correction (Rule-based + Context-aware + AI-powered)
- 📊 Document-type-specific validation
- 🎯 Structured data extraction
- ⚡ Real-time processing with confidence scoring

## Quick Start

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
uvicorn main:app --reload
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

Visit http://localhost:3000

## Architecture

```
User Upload → Classification Agent → OCR Agent → Error Correction Agent → Validation Agent → Results
```

## Tech Stack

**Backend:**
- FastAPI (Python)
- PaddleOCR
- Claude API (Anthropic)
- OpenCV, Pillow

**Frontend:**
- React
- TailwindCSS (via CDN)
- Lucide Icons

## API Endpoints

- `GET /` - Health check
- `POST /ocr/process` - Process single document
- `POST /ocr/batch` - Batch processing

## License

MIT
