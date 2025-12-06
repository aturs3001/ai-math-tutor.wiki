<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📐 AI Math Tutor Wiki</h1>
<p>Welcome to the <strong>AI Math Tutor</strong> wiki! This comprehensive guide covers everything you need to know about setting up, using, and understanding the AI Math Tutor application.</p>
<hr>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#features">Features</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#user-guide">User Guide</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#api-documentation">API Documentation</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#architecture">Architecture</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#technology-stack">Technology Stack</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#faq">FAQ</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p><strong>AI Math Tutor</strong> is a web-based educational application designed to help students learn mathematics through AI-powered, personalized instruction. Built as a CSCI 250 Final Project, this application leverages Google's Gemini 2.0 Flash API to provide intelligent tutoring across multiple mathematical domains.</p>
<h3>Project Information</h3>

Field | Details
-- | --
Student | Aric Hurkman
Course | CSCI 250
Professor | Gheni Abla
AI Model | Google Gemini 2.0 Flash
License | Educational Use


<hr>
<h2>FAQ</h2>
<h3>General Questions</h3>
<p><strong>Q: Is the Gemini API free?</strong>
A: Yes! Google offers a free tier for the Gemini API that's sufficient for personal and educational use.</p>
<p><strong>Q: Is my API key secure?</strong>
A: Yes. Your API key is stored only in your browser's localStorage and is sent directly to Google's servers. It never passes through our backend for storage.</p>
<p><strong>Q: Can I use this offline?</strong>
A: No. The application requires an internet connection to communicate with the Gemini API.</p>
<p><strong>Q: What math topics are supported?</strong>
A: The AI can handle algebra, geometry, calculus, trigonometry, statistics, linear algebra, and more.</p>
<h3>Technical Questions</h3>
<p><strong>Q: Can I deploy this to a cloud server?</strong>
A: Yes! The application can be deployed to any cloud platform that supports Python/Flask (Heroku, Railway, AWS, GCP, etc.).</p>
<p><strong>Q: How do I enable Google Sign-In?</strong>
A: Create a Google Cloud project, enable the Identity API, create OAuth credentials, and add your Client ID to the <code>.env</code> file.</p>
<p><strong>Q: What's the maximum file size?</strong>
A: 16 MB for uploaded files.</p>
<p><strong>Q: Can I use a different LLM?</strong>
A: The architecture supports modification to use other LLM APIs (OpenAI, Claude, Mistral), but would require code changes to the API integration layer.</p>
<hr>
<h2>Project Files</h2>
<pre><code>ai-math-tutor/
├── server.py           # Flask backend with all API endpoints
├── index.html          # React frontend application
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
├── SECURITY.md         # Security policy
├── .env                # Environment configuration (optional)
└── .gitignore          # Git ignore rules
</code></pre>
<hr>
<h2>Contributing</h2>
<p>This project was created for educational purposes as part of CSCI 250 coursework. Contributions, suggestions, and feedback are welcome!</p>
<h3>Reporting Issues</h3>
<p>Please open an issue on GitHub with:</p>
<ul>
<li>Description of the problem</li>
<li>Steps to reproduce</li>
<li>Expected vs actual behavior</li>
<li>Browser and OS information</li>
</ul>
<hr>
<h2>Acknowledgments</h2>
<ul>
<li><strong>Professor Gheni Abla</strong> - Project guidance and course instruction</li>
<li><strong>Google</strong> - Gemini API with free tier and vision capabilities</li>
<li><strong>React, Flask, and Tailwind communities</strong> - Excellent documentation and tools</li>
</ul>
<hr>
<p><em>Last updated: December 2024</em></p>
<p><em>CSCI 250 Final Project - AI Math Tutor - Aric Hurkman</em></p></body></html><!--EndFragment-->
</body>
</html># 📐 AI Math Tutor Wiki

Welcome to the **AI Math Tutor** wiki! This comprehensive guide covers everything you need to know about setting up, using, and understanding the AI Math Tutor application.

---

## 📋 Table of Contents

- [[Overview](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#overview)](#overview)
- [[Features](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#features)](#features)
- [[Getting Started](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#getting-started)](#getting-started)
- [[User Guide](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#user-guide)](#user-guide)
- [[API Documentation](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#api-documentation)](#api-documentation)
- [[Architecture](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#architecture)](#architecture)
- [[Technology Stack](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#technology-stack)](#technology-stack)
- [[Troubleshooting](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#troubleshooting)](#troubleshooting)
- [[FAQ](https://claude.ai/chat/48e46b01-0314-4413-ad5f-071e53381227#faq)](#faq)

---

## Overview

**AI Math Tutor** is a web-based educational application designed to help students learn mathematics through AI-powered, personalized instruction. Built as a CSCI 250 Final Project, this application leverages Google's Gemini 2.0 Flash API to provide intelligent tutoring across multiple mathematical domains.

### Project Information

| Field | Details |
|-------|---------|
| **Student** | Aric Hurkman |
| **Course** | CSCI 250 |
| **Professor** | Gheni Abla |
| **AI Model** | Google Gemini 2.0 Flash |
| **License** | Educational Use |

### Problem Statement

Many students struggle with solving math problems and understanding fundamental concepts. This project aims to build an AI-powered tutor that provides step-by-step explanations to help students with high school or introductory college-level math problems.

---

## Features

### 🧮 Problem Solver Mode
Input math problems from various domains and receive detailed step-by-step solutions with explanations.

- **Text Input**: Type any math problem directly
- **File Upload**: Upload images (PNG, JPG, JPEG, GIF, WEBP), PDFs, or Word documents (DOCX)
- **Math Symbol Palette**: Interactive palette for inserting mathematical symbols
- **LaTeX Rendering**: Beautiful mathematical notation via KaTeX

### 📚 Study Mode
Interactive guided learning experience with progressive hints and step-by-step collaboration.

- **Guided Steps**: AI breaks problems into 3-6 manageable steps
- **Progressive Hints**: Up to 3 levels of hints per step (gentle → moderate → strong)
- **Immediate Feedback**: Check your answers and receive encouraging feedback
- **Concept Reinforcement**: Each step reinforces mathematical concepts

### 📝 Practice Quiz Mode
Generate topic-specific practice problems with immediate feedback and scoring.

- **Multiple Topics**: Algebra, Geometry, Calculus, Trigonometry, Statistics, Linear Algebra
- **Adjustable Difficulty**: Easy, Medium, Hard, or Mixed
- **Customizable Length**: 1-10 questions per quiz
- **Intelligent Evaluation**: Accepts equivalent answer forms (e.g., 0.5 = 1/2 = 50%)

### 🔐 Authentication & Security
- Google OAuth 2.0 integration (optional)
- Simple email/name login fallback
- User-provided Gemini API keys (stored locally, never sent to our servers)
- API key validation before use

---

## Getting Started

### Prerequisites

Before running the application, ensure you have:

1. **Python 3.8+** installed on your system
2. **A Google Gemini API key** (FREE) - [[Get one here](https://aistudio.google.com/apikey)](https://aistudio.google.com/apikey)
3. **A modern web browser** (Chrome, Firefox, Safari, or Edge)

### Installation

#### Step 1: Clone or Download the Project

```bash
git clone https://github.com/yourusername/ai-math-tutor.git
cd ai-math-tutor
```

#### Step 2: Install Python Dependencies

```bash
pip install -r requirements.txt
```

**Required packages:**
- Flask >= 3.0.0
- Flask-CORS >= 4.0.0
- python-dotenv >= 1.0.0
- google-generativeai >= 0.3.0
- Pillow >= 10.0.0
- PyMuPDF >= 1.23.0
- pdf2image >= 1.16.0
- python-docx >= 1.1.0

#### Step 3: (Optional) Configure Google OAuth

Create a `.env` file in the project root:

```env
GOOGLE_CLIENT_ID=your_google_client_id_here
```

#### Step 4: Start the Server

```bash
python server.py
```

#### Step 5: Access the Application

Open your browser and navigate to:

```
http://localhost:5000
```

---

## User Guide

### First-Time Setup

1. **Sign In**: Enter your name and email, or use Google Sign-In if configured
2. **Get API Key**: Visit [[Google AI Studio](https://aistudio.google.com/apikey)](https://aistudio.google.com/apikey) to get a FREE Gemini API key
3. **Enter API Key**: Paste your API key when prompted (it's stored locally and validated)
4. **Start Learning!**

### Using Problem Solver

#### Text Input Method
1. Click the **"Solver"** tab
2. Select **"Type Problem"** mode
3. Enter your math problem in the text area
4. Use the **Math Symbols** palette for special characters
5. Click **"Solve Problem"**
6. View the step-by-step solution

#### File Upload Method
1. Click the **"Solver"** tab
2. Select **"Upload File"** mode
3. Drag & drop or browse to select a file
4. Optionally add additional context
5. Click **"Analyze & Solve"**
6. View the detected problem and solution

**Supported File Types:**
| Category | Extensions |
|----------|------------|
| Images | .png, .jpg, .jpeg, .gif, .webp, .bmp |
| Documents | .pdf, .docx |

### Using Study Mode

1. Click the **"Study"** tab
2. Enter a math problem you want to learn
3. Click **"Start Learning"**
4. For each step:
   - Read the objective and instruction
   - Enter your answer
   - Click **"Check My Answer"**
   - Use **"Need a Hint?"** if stuck (up to 3 hints)
5. Progress through all steps
6. Review your performance summary

### Using Quiz Mode

1. Click the **"Quiz"** tab
2. Select a **topic** (Algebra, Geometry, Calculus, etc.)
3. Choose a **difficulty level**
4. Set the **number of questions** (1-10)
5. Click **"Start Quiz"**
6. Answer each question and submit
7. View your final score and review answers

---

## API Documentation

### Base URL
```
http://localhost:5000/api
```

### Authentication
All API endpoints (except `/health` and `/config`) require an API key header:
```
X-API-Key: your_gemini_api_key
```

### Endpoints

#### Health Check
```http
GET /api/health
```
Returns server status and available features.

**Response:**
```json
{
  "status": "healthy",
  "message": "AI Math Tutor server is running",
  "model": "Google Gemini 2.0 Flash",
  "features": {
    "file_upload": true,
    "study_mode": true,
    "supported_formats": ["png", "jpg", "pdf", "docx", ...]
  }
}
```

#### Configuration
```http
GET /api/config
```
Returns frontend configuration including Google Client ID.

#### Verify API Key
```http
POST /api/verify-key
```
Validates a Gemini API key.

**Headers:** `X-API-Key: your_key`

**Response:**
```json
{
  "valid": true,
  "message": "API key is valid!"
}
```

#### Solve Problem
```http
POST /api/solve
```
Solves a math problem with step-by-step explanations.

**Headers:** `X-API-Key: your_key`

**Body:**
```json
{
  "problem": "Solve for x: 2x + 5 = 13"
}
```

**Response:**
```json
{
  "problem_type": "Linear Equation",
  "concepts": ["Subtraction", "Division"],
  "steps": [
    {
      "step_number": 1,
      "action": "Subtract 5 from both sides",
      "explanation": "To isolate the term with $x$...",
      "result": "$2x = 8$"
    }
  ],
  "final_answer": "$x = 4$",
  "verification": "Substitute $x = 4$ back..."
}
```

#### Solve from File
```http
POST /api/solve/file
```
Solves a math problem from an uploaded file.

**Headers:** `X-API-Key: your_key`

**Body:** `multipart/form-data`
- `file`: The uploaded file
- `additional_context`: (optional) Additional context string

#### Generate Quiz
```http
POST /api/quiz/generate
```
Generates quiz questions for a topic.

**Body:**
```json
{
  "topic": "algebra",
  "num_questions": 3,
  "difficulty": "medium"
}
```

#### Evaluate Answer
```http
POST /api/quiz/evaluate
```
Evaluates a student's quiz answer.

**Body:**
```json
{
  "question": "Solve for x: 2x = 8",
  "correct_answer": "$x = 4$",
  "student_answer": "4"
}
```

#### Study Mode - Start Session
```http
POST /api/study/start
```
Starts a new study session with guided steps.

**Body:**
```json
{
  "problem": "Solve for x: 3x - 7 = 14"
}
```

#### Study Mode - Get Hint
```http
POST /api/study/hint
```
Gets a progressive hint for a step.

**Body:**
```json
{
  "problem": "Solve for x: 3x - 7 = 14",
  "step_number": 1,
  "step_objective": "Add 7 to both sides",
  "hint_level": 1,
  "student_attempt": ""
}
```

#### Study Mode - Check Answer
```http
POST /api/study/check
```
Checks a student's answer for a step.

**Body:**
```json
{
  "problem": "Solve for x: 3x - 7 = 14",
  "step_number": 1,
  "step_objective": "Add 7 to both sides",
  "student_answer": "3x = 21",
  "expected_format": "an equation"
}
```

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend (React)                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Solver    │  │   Study     │  │    Quiz     │          │
│  │    Mode     │  │    Mode     │  │    Mode     │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                           │                                   │
│              ┌────────────┴────────────┐                     │
│              │    API Service Layer    │                     │
│              └────────────┬────────────┘                     │
└───────────────────────────┼─────────────────────────────────┘
                            │ HTTP/REST
┌───────────────────────────┼─────────────────────────────────┐
│                      Flask Backend                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   /solve    │  │  /study/*   │  │  /quiz/*    │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                           │                                   │
│              ┌────────────┴────────────┐                     │
│              │   Gemini API Client     │                     │
│              └────────────┬────────────┘                     │
└───────────────────────────┼─────────────────────────────────┘
                            │ HTTPS
┌───────────────────────────┼─────────────────────────────────┐
│                  Google Gemini API                           │
│              (gemini-2.0-flash model)                        │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **User Input** → Frontend captures problem (text or file)
2. **API Request** → Request sent to Flask backend with API key header
3. **Prompt Engineering** → Backend constructs structured prompt
4. **AI Processing** → Gemini API generates response
5. **JSON Parsing** → Backend cleans and validates JSON response
6. **Rendering** → Frontend renders solution with KaTeX math formatting

### File Processing Pipeline

```
Upload → Extension Check → Read Bytes → Process by Type → Extract Content → Send to Gemini
                                │
                ┌───────────────┼───────────────┐
                ▼               ▼               ▼
            Images          PDFs           DOCX
            (Pillow)     (PyMuPDF)    (python-docx)
                │               │               │
                ▼               ▼               ▼
           Convert to      Extract        Extract
           RGB Image    Text + Images      Text
```

---

## Technology Stack

### Backend Technologies

| Technology | Purpose | Version |
|------------|---------|---------|
| Python | Programming Language | 3.8+ |
| Flask | Web Framework | 3.0+ |
| Flask-CORS | Cross-Origin Support | 4.0+ |
| google-generativeai | Gemini API SDK | 0.3+ |
| Pillow | Image Processing | 10.0+ |
| PyMuPDF | PDF Processing | 1.23+ |
| python-docx | Word Document Processing | 1.1+ |

### Frontend Technologies

| Technology | Purpose | Delivery |
|------------|---------|----------|
| React 18 | UI Framework | CDN |
| Tailwind CSS | Styling | CDN |
| Babel | JSX Transpilation | CDN |
| KaTeX | Math Rendering | CDN |
| Lucide | Icons | CDN |
| Google Identity Services | OAuth 2.0 | CDN |

### AI/LLM

| Component | Details |
|-----------|---------|
| Provider | Google |
| Model | gemini-2.0-flash |
| Features | Text generation, Vision (image analysis) |
| Cost | FREE tier available |

---

## Troubleshooting

### Common Issues

#### "Failed to verify API key"
- **Cause**: Invalid or expired Gemini API key
- **Solution**: 
  1. Visit [[Google AI Studio](https://aistudio.google.com/apikey)](https://aistudio.google.com/apikey)
  2. Generate a new API key
  3. Ensure no extra spaces when pasting

#### "Failed to solve problem from file"
- **Cause**: File format issues or unclear content
- **Solutions**:
  1. Ensure file is a supported format
  2. Check file size is under 16 MB
  3. For images, ensure math is clearly visible
  4. Try typing the problem manually

#### Quiz not generating
- **Cause**: Network issues or API limits
- **Solutions**:
  1. Check internet connection
  2. Try a different topic
  3. Reduce number of questions

#### Math symbols not rendering
- **Cause**: KaTeX loading failure
- **Solution**: Refresh the page to reload KaTeX library

#### Study mode hints not working
- **Cause**: Step context issues
- **Solution**: Start a new study session with the problem

### Server Errors

| Error Code | Meaning | Solution |
|------------|---------|----------|
| 401 | Invalid API key | Verify and re-enter API key |
| 400 | Bad request | Check request format |
| 415 | Unsupported file type | Use supported formats |
| 500 | Server error | Check server logs, restart server |

---

## FAQ

### General Questions

**Q: Is the Gemini API free?**
A: Yes! Google offers a free tier for the Gemini API that's sufficient for personal and educational use.

**Q: Is my API key secure?**
A: Yes. Your API key is stored only in your browser's localStorage and is sent directly to Google's servers. It never passes through our backend for storage.

**Q: Can I use this offline?**
A: No. The application requires an internet connection to communicate with the Gemini API.

**Q: What math topics are supported?**
A: The AI can handle algebra, geometry, calculus, trigonometry, statistics, linear algebra, and more.

### Technical Questions

**Q: Can I deploy this to a cloud server?**
A: Yes! The application can be deployed to any cloud platform that supports Python/Flask (Heroku, Railway, AWS, GCP, etc.).

**Q: How do I enable Google Sign-In?**
A: Create a Google Cloud project, enable the Identity API, create OAuth credentials, and add your Client ID to the `.env` file.

**Q: What's the maximum file size?**
A: 16 MB for uploaded files.

**Q: Can I use a different LLM?**
A: The architecture supports modification to use other LLM APIs (OpenAI, Claude, Mistral), but would require code changes to the API integration layer.

---

## Project Files

```
ai-math-tutor/
├── server.py           # Flask backend with all API endpoints
├── index.html          # React frontend application
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
├── SECURITY.md         # Security policy
├── .env                # Environment configuration (optional)
└── .gitignore          # Git ignore rules
```

---

## Contributing

This project was created for educational purposes as part of CSCI 250 coursework. Contributions, suggestions, and feedback are welcome!

### Reporting Issues

Please open an issue on GitHub with:
- Description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Browser and OS information

---

## Acknowledgments

- **Professor Gheni Abla** - Project guidance and course instruction
- **Google** - Gemini API with free tier and vision capabilities
- **React, Flask, and Tailwind communities** - Excellent documentation and tools

---

*Last updated: December 2025*

*CSCI 250 Final Project - AI Math Tutor - Aric Hurkman*