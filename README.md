# Multi-Agent Research Automation System

## Overview
A scalable, modular multi-agent system using LangChain and Streamlit to automate research tasks across thousands of online sources. Each agent specializes in a function—data collection, parsing, classification, summarization—and works collaboratively to transform unstructured web data into structured, actionable insights.

## Features
- Automated large-scale research workflows
- Modular agents: crawler, parser, classifier, summarizer
- LangChain-powered LLM integration
- Real-time data pipeline
- NLP engine (spaCy, Transformers) for NER, topic modeling, summarization
- Streamlit dashboard for visualization
- SQLite database for storage

## Getting Started
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```
2. Run the pipeline to collect and process data.
3. Launch the dashboard:
   ```bash
   streamlit run dashboard/app.py
   ```

## Folder Structure
- `agents/`: Agent modules
- `pipeline/`: Data pipeline logic
- `nlp/`: NLP engine
- `dashboard/`: Streamlit dashboard
- `data/`: SQLite database

## Technologies
- Python
- LangChain
- Streamlit
- BeautifulSoup
- spaCy
- Transformers
- SQLite

## License
MIT