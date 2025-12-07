# AI-Powered Sentiment Analysis

## 🔥 Overview
An intelligent sentiment analysis application powered by DeepSeek-R1 (via Ollama) that classifies text sentiment as positive, negative, or neutral, and identifies key words contributing to the sentiment. Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for social media monitoring, customer feedback analysis, brand reputation management, and market research.

The application demonstrates advanced NLP capabilities for sentiment classification, making it ideal for businesses analyzing customer opinions, researchers studying public sentiment, and developers building sentiment-aware applications.

## 🎯 Key Features
- **Multi-class Sentiment Classification**: Classifies text as Positive, Negative, or Neutral
- **Sentiment Word Highlighting**: Identifies and highlights words contributing to sentiment
- **Detailed Analysis**: Provides sentiment scores and explanations
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate sentiment analysis

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication

## 🏗️ Architecture / Flow
- User inputs text for sentiment analysis via Gradio UI or POST request
- Application sends text to local Ollama instance running DeepSeek-R1 model
- LLM analyzes the text, determines sentiment, and identifies contributing words
- Sentiment classification and analysis are returned to the user
- Error handling ensures graceful degradation if the LLM service is unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama

### 2️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 3️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-sentiment-analysis.git
cd ai-sentiment-analysis
```

### 4️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 5️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python sentiment_analysis.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 6️⃣ Usage Examples

**Gradio Interface:**
1. Launch `sentiment_analysis.py`
2. Enter text for sentiment analysis
3. Click submit to get sentiment classification and word highlights

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── sentiment_analysis.py  # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **Sentiment Classes**: Positive, Negative, Neutral

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

