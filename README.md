📘 Researcher's Assistant – AI-Powered Text Analysis Tool
📌 Overview

Researcher's Assistant is a Generative AI-powered NLP application that helps users quickly analyze large text documents by extracting important keywords, generating concise summaries, and visualizing key themes through word clouds.

The application is built using Python, Streamlit, and Natural Language Processing (NLP) techniques based on the TextRank algorithm.

This tool is especially useful for researchers, students, journalists, content writers, and business analysts who need to understand lengthy documents efficiently.



https://github.com/user-attachments/assets/5e984208-6c95-4a4f-a54a-5925f184d3b6



🚀 Features
🔑 Keyword Extraction
Extracts important keywords and key phrases from text.
Uses the TextRank algorithm from the Summa NLP library.
Helps identify the main concepts of a document instantly.
📄 Automatic Text Summarization
Generates concise summaries from long text documents.
Extracts the most relevant sentences while preserving context.
Saves time when reviewing large reports or research papers.
☁️ Word Cloud Visualization
Creates an interactive word cloud based on word frequency.
Provides a visual representation of dominant themes and topics.
📤 Multiple Input Methods
Upload .txt files directly.
Paste text manually into the application.
📥 Download Results

Users can download:

Extracted Keywords
Generated Summaries
🏗️ System Architecture
User Input
     │
     ▼
Text Preprocessing
     │
     ▼
 ┌───────────────┐
 │ TextRank NLP  │
 └───────────────┘
     │
 ┌───┴───────────┐
 ▼               ▼
Keywords      Summary
     │
     ▼
Word Cloud Visualization
     │
     ▼
 Download Results
🛠️ Technologies Used
Technology	Purpose
Python	Core Programming Language
Streamlit	Web Interface
Summa NLP	Keyword Extraction & Summarization
WordCloud	Visualization
Matplotlib	Plot Rendering
📂 Project Structure
GenAI-main/
│
├── app.py                # Main Streamlit Application
├── requirements.txt      # Required Libraries
├── README.md             # Project Documentation
├── Purpose.txt           # Viva/Project Notes
├── Group13.pdf           # Project Report
└── GENAIPPT_Group13.pptx # Project Presentation
⚙️ Installation
Step 1: Clone Repository
git clone https://github.com/your-username/researchers-assistant.git
cd researchers-assistant
Step 2: Install Dependencies
pip install -r requirements.txt
▶️ Run the Application
python -m streamlit run app.py

Application opens at:

http://localhost:8501
🧠 Working Principle
Keyword Extraction
keywords.keywords(text)
Analyzes sentence relationships.
Ranks important words using TextRank.
Returns top keywords.
Text Summarization
summarizer.summarize(text)
Identifies important sentences.
Generates an extractive summary.
Word Cloud
WordCloud().generate(text)
Counts word frequencies.
Produces a visual representation of prominent terms.
🎯 Applications
📚 Education
Summarize study materials
Extract important concepts
🔬 Research
Analyze research papers
Identify major topics
📰 Journalism
Summarize reports and articles
📊 Business Analytics
Extract insights from documents
Generate executive summaries
✍️ Content Creation
Understand long-form content quickly
📸 Sample Output
Keywords
Artificial Intelligence
Machine Learning
Deep Learning
Neural Networks
Data Analytics
Summary
Artificial Intelligence is transforming industries by enabling machines to perform tasks that normally require human intelligence.
Visualization
Word Cloud displaying frequently occurring terms.
🌟 Future Enhancements
PDF Upload Support
DOCX File Support
Multi-language Summarization
Transformer/BERT-based Summaries
Named Entity Recognition (NER)
Topic Modeling (LDA/BERTopic)
FastAPI Deployment
User Authentication System
Cloud Deployment
👨‍💻 Team Members
M. Kalyani
B. Jahnavi
B. Ishwarya
D. Turvi
S. L. S. Sanjana
📈 Project Highlights

✅ User-Friendly Interface
✅ AI-Powered NLP Processing
✅ Automatic Keyword Extraction
✅ Intelligent Text Summarization
✅ Visual Word Cloud Analytics
✅ Downloadable Results
✅ Lightweight and Fast

📌 Conclusion

Researcher's Assistant simplifies document analysis by combining keyword extraction, text summarization, and visual analytics into a single platform. The system helps users save time, improve productivity, and quickly understand large volumes of textual information using AI-powered Natural Language Processing techniques.
