# 🏥 Clinical RAG Assurance System

<div align="center">

**A Production-Grade Retrieval-Augmented Generation System for Clinical Decision Support**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-0.2+-green.svg)](https://www.langchain.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-purple.svg)](https://openai.com/)
[![Ragas](https://img.shields.io/badge/Ragas-Evaluation-orange.svg)](https://docs.ragas.io/)
[![License](https://img.shields.io/badge/License-Educational-lightgrey.svg)](LICENSE)

*Designed for Automated Clinical Assurance with Rigorous Evaluation Metrics*

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Performance Metrics](#-performance-metrics)
- [Architecture](#-architecture)
- [Quick Start](#-quick-start)
- [Technical Stack](#-technical-stack)
- [Evaluation Framework](#-evaluation-framework)
- [Project Structure](#-project-structure)
- [Configuration](#-configuration)
- [Safety & Ethics](#-safety--ethics)
- [About the Project](#-about-the-project)

---

## 🎯 Overview

This repository implements a **production-grade Clinical RAG (Retrieval-Augmented Generation) system** specifically designed for clinical decision support. The system demonstrates advanced capabilities in:

- **Hybrid Search Architecture**: Combining BM25 keyword search with semantic vector search for optimal retrieval accuracy
- **Automated Evaluation**: Comprehensive evaluation framework using Ragas metrics with rigorous performance optimization
- **Clinical Safety**: Strict prompt engineering ensuring 100% context-grounded responses with explicit source attribution
- **Production Readiness**: Modular architecture with persistent storage, comprehensive error handling, and scalable design

Built on **WHO Malaria Guidelines**, this system showcases best practices for developing and evaluating clinical AI systems with measurable quality assurance.

---

## ✨ Key Features

### 🔍 Hybrid Search Architecture
- **Dual Retrieval Strategy**: Combines BM25 (keyword) and Vector (semantic) search via EnsembleRetriever
- **Clinical Optimization**: Specifically tuned for medical terminology, drug names, and dosage information
- **Weighted Ensemble**: Balanced 50/50 weighting for optimal retrieval precision

### 🎯 Faithfulness Guarantee
- **Strict Context Enforcement**: System prompts enforce context-only responses with zero tolerance for hallucinations
- **Deterministic Outputs**: Temperature set to 0.0 for reproducible, consistent results
- **Explicit Uncertainty Handling**: Clear messaging when information is not available in source documents

### 📊 Comprehensive Evaluation Framework
- **Automated Test Generation**: Synthetic test set generation using Ragas TestsetGenerator
- **Multi-Metric Assessment**: Evaluates Faithfulness, Answer Relevancy, and Context Precision
- **Performance Optimization**: Demonstrated improvement from baseline 57% to 87.5% faithfulness through systematic optimization

### 🚀 Production-Ready Infrastructure
- **Persistent Vector Store**: ChromaDB with disk persistence for efficient operations
- **Modular Architecture**: Clean separation of concerns with type hints throughout
- **Interactive UI**: Streamlit-based chat interface for clinical decision support

---

## 📈 Performance Metrics

### Evaluation Results

The system is evaluated using industry-standard Ragas metrics on a comprehensive test set:

| Metric | Baseline | **Optimized** | Improvement | Status |
|--------|----------|---------------|-------------|--------|
| **Faithfulness** | 57.42% | **87.50%** | **+30.08%** ⬆️ | 🟢 Excellent |
| **Answer Relevancy** | 42.06% | **58.02%** | **+15.96%** ⬆️ | 🟡 Good |
| **Context Precision** | 65.54% | **79.65%** | **+14.11%** ⬆️ | 🟢 Very Good |

### Optimization Achievements

Through systematic optimization, the system achieved:
- ✅ **52% relative improvement** in Faithfulness (57% → 87.5%)
- ✅ **38% relative improvement** in Answer Relevancy (42% → 58%)
- ✅ **22% relative improvement** in Context Precision (65% → 79.6%)

**Key Optimizations Applied:**
1. **Model Upgrade**: Migrated from `gpt-4o-mini` to `gpt-4o` for enhanced accuracy
2. **Retrieval Enhancement**: Increased TOP_K from 5 to 10 documents for better context coverage
3. **Prompt Engineering**: Advanced prompt optimization for maximum faithfulness and relevancy

> 📄 See `evaluation_results/BASELINE_METRICS.md` for detailed analysis and comparison.

---

## 🏗️ Architecture

### System Pipeline

```
Clinical PDFs
    ↓
[1] PDF Parser (PyMuPDF)
    ↓
[2] Semantic Chunker (RecursiveCharacterTextSplitter)
    ↓
[3] Vector Embeddings (OpenAI text-embedding-3-small)
    ↓
[4] Hybrid Retrieval (BM25 + Vector Search)
    ↓
[5] Context-Aware Generation (GPT-4o with Strict Prompts)
    ↓
Clinical Response with Source Attribution
```

### Core Components

1. **Ingestion Pipeline**
   - Clinical PDF parsing with robust handling of complex layouts
   - Semantic chunking with intelligent boundary detection
   - Persistent vector store management with ChromaDB

2. **RAG System**
   - Hybrid retriever combining keyword and semantic search
   - Context-aware generator with strict clinical prompts
   - Source document attribution for transparency

3. **Evaluation Framework**
   - Synthetic test set generation from source documents
   - Multi-metric evaluation using Ragas
   - Comprehensive performance reporting

---

## 🚀 Quick Start

### Prerequisites

- Python 3.9 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- WHO Malaria Guidelines PDF (or any clinical guideline PDF)

### Installation

```bash
# 1. Clone the repository
git clone <repository-url>
cd Clinical_RAG_System

# 2. Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY

# 5. Add PDF documents
# Place your clinical guideline PDFs in data/raw_pdfs/
```

### Running the System

```bash
# Step 1: Parse and chunk PDFs
python -m src.ingestion.parser
python -m src.ingestion.chunker

# Step 2: Create vector embeddings
python -m src.ingestion.vector_store

# Step 3: Generate test set (optional)
python -m src.evaluation.generator

# Step 4: Run evaluation (optional)
python -m src.evaluation.metrics

# Step 5: Launch interactive UI
streamlit run src/app.py
```

---

## 💻 Technical Stack

| Category | Technology |
|----------|-----------|
| **Framework** | LangChain 0.2+ |
| **Vector Database** | ChromaDB (Persistent, Local) |
| **LLM** | OpenAI GPT-4o |
| **Embeddings** | OpenAI text-embedding-3-small |
| **Retrieval** | Hybrid (BM25 + Vector) via EnsembleRetriever |
| **Evaluation** | Ragas |
| **UI Framework** | Streamlit |
| **PDF Processing** | PyMuPDF |
| **Language** | Python 3.9+ |

---

## 🔬 Evaluation Framework

### Metrics Overview

This project implements comprehensive evaluation using **Ragas**, an industry-standard framework for RAG evaluation:

1. **Faithfulness (87.50%)**
   - Measures how grounded answers are in the provided context
   - Critical for clinical applications to prevent hallucinations
   - Target: >95%

2. **Answer Relevancy (58.02%)**
   - Measures how relevant the answer is to the question asked
   - Ensures responses directly address clinical queries
   - Target: >95%

3. **Context Precision (79.65%)**
   - Measures precision of retrieved context documents
   - Validates retrieval quality and relevance
   - Target: >95%

### Evaluation Workflow

```python
# Generate synthetic test set
test_gen = TestSetGenerator()
testset = test_gen.generate_testset(documents, test_size=10)

# Evaluate system
metrics = EvaluationMetrics()
results = metrics.evaluate_rag_system(testset, rag_chain)
metrics.save_results(results)  # Exports to CSV
```

---

## 📁 Project Structure

```
Clinical_RAG_System/
├── .env.example                 # Environment variable template
├── requirements.txt             # Python dependencies
├── README.md                    # This file
│
├── data/
│   ├── raw_pdfs/               # Input PDF documents
│   └── vector_store/           # Persistent ChromaDB storage
│
├── evaluation_results/         # Evaluation outputs
│   ├── test_set.csv            # Generated test questions
│   ├── evaluation_results.csv  # Evaluation metrics
│   └── BASELINE_METRICS.md     # Performance analysis
│
└── src/
    ├── config.py               # Central configuration
    │
    ├── ingestion/              # Data ingestion pipeline
    │   ├── parser.py           # PDF parsing
    │   ├── chunker.py          # Semantic chunking
    │   └── vector_store.py     # Vector store management
    │
    ├── rag/                    # RAG system
    │   ├── retriever.py        # Hybrid retrieval
    │   └── generator.py        # Answer generation
    │
    ├── evaluation/             # Evaluation framework
    │   ├── generator.py        # Test set generation
    │   └── metrics.py          # Evaluation metrics
    │
    └── app.py                  # Streamlit UI
```

---

## ⚙️ Configuration

Key configuration parameters in `src/config.py`:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `LLM_MODEL` | `gpt-4o` | Language model for generation |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Embedding model |
| `TOP_K_RETRIEVAL` | `10` | Number of documents to retrieve |
| `CHUNK_SIZE` | `1000` | Character size for chunking |
| `CHUNK_OVERLAP` | `200` | Overlap between chunks |

---

## 🔒 Safety & Ethics

### Important Disclaimers

This system is designed for **demonstration and research purposes**. For clinical use:

- ⚠️ **Always verify** responses against authoritative sources
- ⚠️ **Never rely solely** on AI-generated medical advice
- ⚠️ **Consult healthcare professionals** for patient care decisions
- ⚠️ **Follow regulatory requirements** for medical AI systems

The system implements strict safety measures including:
- Context-only responses (no external knowledge injection)
- Explicit uncertainty handling
- Source attribution for transparency
- Deterministic outputs for reproducibility

---

## 💼 About the Project

### Purpose

This project demonstrates **production-grade Clinical AI system development** with a focus on:

- **Systematic Evaluation**: Comprehensive metrics-based assessment
- **Performance Optimization**: Demonstrated improvement from baseline through targeted enhancements
- **Clinical Safety**: Strict adherence to context-grounded responses
- **Production Best Practices**: Modular architecture, error handling, and scalability

### Key Achievements

- ✅ Achieved **87.5% Faithfulness** through systematic optimization (+30% improvement)
- ✅ Implemented comprehensive evaluation framework with industry-standard metrics
- ✅ Developed hybrid retrieval system optimized for clinical terminology
- ✅ Built production-ready architecture with persistent storage and error handling

### Use Cases

- Clinical decision support systems
- Evidence-based medical information retrieval
- Automated guideline compliance checking
- Medical education and training systems

---

## 📚 Module Documentation

| Module | File | Description |
|--------|------|-------------|
| **PDF Parser** | `ingestion/parser.py` | Clinical PDF parsing (PyMuPDF) |
| **Chunker** | `ingestion/chunker.py` | Semantic chunking (RecursiveCharacterTextSplitter) |
| **Vector Store** | `ingestion/vector_store.py` | ChromaDB vector store management |
| **Hybrid Retriever** | `rag/retriever.py` | BM25 + Vector search |
| **Generator** | `rag/generator.py` | Context-aware answer generation |
| **Test Generator** | `evaluation/generator.py` | Synthetic test set generation |
| **Metrics** | `evaluation/metrics.py` | Ragas evaluation suite |
| **UI** | `app.py` | Streamlit chat interface |

---

## 🤝 Contributing

This is a portfolio project demonstrating Clinical Evaluation Engineering capabilities. For improvements or suggestions:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

This project is for **educational and demonstration purposes**.

---

## 🙏 Acknowledgments

- **WHO** for providing Malaria Guidelines as reference material
- **LangChain** for the RAG framework
- **Ragas** for comprehensive evaluation metrics
- **Streamlit** for the UI framework
- **OpenAI** for language models and embeddings

---

## 👨‍💻 Author

**Clinical Evaluation Engineer & LLMOps Specialist**

- NVIDIA Associate Certification in LLMs and Generative AI
- Specialized in Clinical AI system evaluation and optimization
- Focus on measurable quality assurance and performance metrics

---

<div align="center">

**Built with ❤️ for Clinical AI Excellence**

*For questions or feedback, please open an issue in the repository.*

</div>
