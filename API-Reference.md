<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Reference</h1>
<p>Complete reference documentation for all AI Math Tutor API endpoints.</p>
<hr>
<h2>Overview</h2>

Base URL | http://localhost:5000/api
-- | --
Protocol | HTTP (HTTPS in production)
Format | JSON
Auth | API Key in header


<p>Exceeding these limits will result in 429 (Too Many Requests) errors.</p>
<hr>
<h2>Examples</h2>
<h3>cURL Examples</h3>
<p><strong>Solve a problem:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:5000/api/solve \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"problem": "Find the derivative of f(x) = x^3"}'
</code></pre>
<p><strong>Generate a quiz:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:5000/api/quiz/generate \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"topic": "calculus", "num_questions": 5, "difficulty": "hard"}'
</code></pre>
<p><strong>Start study session:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:5000/api/study/start \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"problem": "Solve: x^2 - 5x + 6 = 0"}'
</code></pre>
<hr>
<p><em><a href="https://claude.ai/chat/Home">← Back to Home</a></em></p></body></html><!--EndFragment-->
</body>
</html># API Reference

Complete reference documentation for all AI Math Tutor API endpoints.

---

## Overview

| Base URL | `http://localhost:5000/api` |
|----------|------------------------------|
| Protocol | HTTP (HTTPS in production) |
| Format | JSON |
| Auth | API Key in header |

### Authentication

Most endpoints require a Gemini API key passed in the request header:

```http
X-API-Key: your_gemini_api_key_here
```

### Response Format

All successful responses return JSON with relevant data. Error responses include:

```json
{
  "error": "Error message description",
  "code": "ERROR_CODE"
}
```

---

## Core Endpoints

### GET /api/health

Health check endpoint to verify server status.

**Authentication:** None required

**Response:**
```json
{
  "status": "healthy",
  "message": "AI Math Tutor server is running",
  "model": "Google Gemini 2.0 Flash",
  "auth": "Google Sign-In with user-provided API keys",
  "features": {
    "file_upload": true,
    "study_mode": true,
    "supported_formats": ["png", "jpg", "jpeg", "gif", "webp", "bmp", "pdf", "docx", "doc"],
    "pymupdf_available": true,
    "pdf2image_available": true,
    "docx_available": true
  }
}
```

---

### GET /api/config

Get frontend configuration including Google OAuth settings.

**Authentication:** None required

**Response:**
```json
{
  "google_client_id": "your_google_client_id",
  "use_google_auth": true,
  "supported_file_types": {
    "images": ["png", "jpg", "jpeg", "gif", "webp", "bmp"],
    "documents": ["pdf", "docx", "doc"]
  },
  "max_file_size_mb": 16
}
```

---

### POST /api/verify-key

Verify that a Gemini API key is valid.

**Authentication:** Required (key to verify)

**Headers:**
```http
Content-Type: application/json
X-API-Key: key_to_verify
```

**Success Response (200):**
```json
{
  "valid": true,
  "message": "API key is valid!"
}
```

**Error Response (401):**
```json
{
  "valid": false,
  "error": "Invalid API key. Please check your key and try again."
}
```

---

## Problem Solving Endpoints

### POST /api/solve

Solve a math problem with step-by-step explanations.

**Authentication:** Required

**Request Body:**
```json
{
  "problem": "Solve for x: 2x + 5 = 13"
}
```

**Success Response (200):**
```json
{
  "problem_type": "Linear Equation",
  "concepts": ["Subtraction", "Division", "Equation Solving"],
  "steps": [
    {
      "step_number": 1,
      "action": "Subtract 5 from both sides",
      "explanation": "To isolate the term with $x$, we need to eliminate the constant term on the left side.",
      "result": "$2x = 8$"
    },
    {
      "step_number": 2,
      "action": "Divide both sides by 2",
      "explanation": "To solve for $x$, we divide both sides by the coefficient of $x$.",
      "result": "$x = 4$"
    }
  ],
  "final_answer": "$x = 4$",
  "verification": "Substitute $x = 4$ back into the original equation: $2(4) + 5 = 8 + 5 = 13$ ✓"
}
```

**Error Responses:**

| Status | Condition | Response |
|--------|-----------|----------|
| 400 | Missing problem | `{"error": "Missing 'problem' in request body"}` |
| 400 | Empty problem | `{"error": "Problem cannot be empty"}` |
| 401 | No API key | `{"error": "API key is required...", "code": "NO_API_KEY"}` |
| 401 | Invalid API key | `{"error": "Invalid API key...", "code": "INVALID_API_KEY"}` |

---

### POST /api/solve/file

Solve a math problem from an uploaded file.

**Authentication:** Required

**Content-Type:** `multipart/form-data`

**Form Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| file | File | Yes | The uploaded file (image, PDF, or DOCX) |
| additional_context | String | No | Additional context or questions about the problem |

**Example Request (cURL):**
```bash
curl -X POST http://localhost:5000/api/solve/file \
  -H "X-API-Key: your_api_key" \
  -F "file=@math_problem.png" \
  -F "additional_context=Find the value of x"
```

**Success Response (200):**
```json
{
  "problem_detected": "Solve for $x$: $3x + 7 = 22$",
  "problem_type": "Linear Equation",
  "concepts": ["Subtraction", "Division"],
  "steps": [
    {
      "step_number": 1,
      "action": "Subtract 7 from both sides",
      "explanation": "Isolate the term with $x$",
      "result": "$3x = 15$"
    },
    {
      "step_number": 2,
      "action": "Divide by 3",
      "explanation": "Solve for $x$",
      "result": "$x = 5$"
    }
  ],
  "final_answer": "$x = 5$",
  "verification": "Check: $3(5) + 7 = 15 + 7 = 22$ ✓",
  "source_file": {
    "filename": "math_problem.png",
    "type": "png",
    "size_bytes": 45632
  }
}
```

**Error Responses:**

| Status | Condition | Response |
|--------|-----------|----------|
| 400 | No file | `{"error": "No file uploaded."}` |
| 415 | Unsupported type | `{"error": "Unsupported file type: .xyz"}` |

---

## Quiz Endpoints

### POST /api/quiz/generate

Generate quiz questions for a specified topic.

**Authentication:** Required

**Request Body:**
```json
{
  "topic": "algebra",
  "num_questions": 3,
  "difficulty": "medium"
}
```

**Parameters:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| topic | String | Yes | - | Math topic (algebra, geometry, calculus, etc.) |
| num_questions | Integer | No | 3 | Number of questions (1-10) |
| difficulty | String | No | "mixed" | Difficulty level (easy, medium, hard, mixed) |

**Success Response (200):**
```json
{
  "quiz_topic": "Algebra",
  "questions": [
    {
      "question_number": 1,
      "question": "Solve for $x$: $4x - 8 = 12$",
      "difficulty": "medium",
      "hint": "First, add 8 to both sides to isolate the term with $x$",
      "correct_answer": "$x = 5$",
      "solution_steps": [
        "Add 8 to both sides: $4x = 20$",
        "Divide by 4: $x = 5$"
      ]
    },
    {
      "question_number": 2,
      "question": "Simplify: $3(x + 2) - 2x$",
      "difficulty": "medium",
      "hint": "Use the distributive property first",
      "correct_answer": "$x + 6$",
      "solution_steps": [
        "Distribute: $3x + 6 - 2x$",
        "Combine like terms: $x + 6$"
      ]
    }
  ]
}
```

---

### POST /api/quiz/evaluate

Evaluate a student's answer to a quiz question.

**Authentication:** Required

**Request Body:**
```json
{
  "question": "Solve for x: 2x = 8",
  "correct_answer": "$x = 4$",
  "student_answer": "4"
}
```

**Success Response (200):**
```json
{
  "is_correct": true,
  "feedback": "Excellent! You correctly solved for x by dividing both sides by 2.",
  "explanation": ""
}
```

**Incorrect Answer Response:**
```json
{
  "is_correct": false,
  "feedback": "Not quite right. Remember to divide both sides by the coefficient.",
  "explanation": "To solve $2x = 8$, divide both sides by 2: $x = 4$"
}
```

---

## Study Mode Endpoints

### POST /api/study/start

Start a new study session for a math problem.

**Authentication:** Required

**Request Body:**
```json
{
  "problem": "Solve for x: 3x - 7 = 14"
}
```

**Success Response (200):**
```json
{
  "problem": "Solve for $x$: $3x - 7 = 14$",
  "problem_type": "Linear Equation",
  "concepts_needed": ["Addition", "Division", "Equation Solving"],
  "total_steps": 2,
  "steps": [
    {
      "step_number": 1,
      "objective": "Isolate the term with $x$",
      "instruction": "Add 7 to both sides of the equation",
      "skill_required": "Addition Property of Equality",
      "expected_format": "an equation like $3x = ...$"
    },
    {
      "step_number": 2,
      "objective": "Solve for $x$",
      "instruction": "Divide both sides by the coefficient of $x$",
      "skill_required": "Division Property of Equality",
      "expected_format": "a value like $x = ...$"
    }
  ],
  "encouragement": "Let's work through this step by step! You've got this!"
}
```

---

### POST /api/study/hint

Get a progressive hint for a specific step.

**Authentication:** Required

**Request Body:**
```json
{
  "problem": "Solve for x: 3x - 7 = 14",
  "step_number": 1,
  "step_objective": "Add 7 to both sides",
  "hint_level": 1,
  "student_attempt": ""
}
```

**Parameters:**

| Field | Type | Description |
|-------|------|-------------|
| problem | String | The original problem |
| step_number | Integer | Current step number |
| step_objective | String | What the step aims to accomplish |
| hint_level | Integer | 1 = gentle, 2 = moderate, 3 = strong |
| student_attempt | String | What the student has tried (optional) |

**Success Response (200):**
```json
{
  "hint": "What operation would cancel out the -7 on the left side?",
  "hint_level": 1,
  "concept_reminder": "When we add the same value to both sides of an equation, the equation remains balanced.",
  "encouragement": "Think about inverse operations!",
  "next_hint_available": true
}
```

---

### POST /api/study/check

Check a student's answer for a specific step.

**Authentication:** Required

**Request Body:**
```json
{
  "problem": "Solve for x: 3x - 7 = 14",
  "step_number": 1,
  "step_objective": "Add 7 to both sides",
  "student_answer": "3x = 21",
  "expected_format": "an equation"
}
```

**Success Response (200) - Correct:**
```json
{
  "is_correct": true,
  "feedback": "Perfect! You correctly added 7 to both sides to get $3x = 21$.",
  "encouragement": "Excellent work! Ready for the next step!",
  "tip": "Always perform the same operation on both sides to keep the equation balanced."
}
```

**Success Response (200) - Incorrect:**
```json
{
  "is_correct": false,
  "feedback": "Not quite. Remember to add 7 to both sides, not just one.",
  "correct_answer": "$3x = 21$",
  "error_type": "calculation error",
  "encouragement": "You're on the right track! Try again.",
  "tip": "When you add to both sides: $-7 + 7 = 0$ and $14 + 7 = 21$"
}
```

---

### POST /api/study/solution

Get the full solution for a specific step (when student gives up).

**Authentication:** Required

**Request Body:**
```json
{
  "problem": "Solve for x: 3x - 7 = 14",
  "step_number": 1,
  "step_objective": "Add 7 to both sides"
}
```

**Success Response (200):**
```json
{
  "step_solution": "$3x = 21$",
  "explanation": "We add 7 to both sides of the equation: $3x - 7 + 7 = 14 + 7$, which simplifies to $3x = 21$.",
  "key_concept": "Addition Property of Equality",
  "tip": "To eliminate a subtracted term, add its opposite to both sides."
}
```

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| NO_API_KEY | 401 | API key header is missing |
| INVALID_API_KEY | 401 | API key is invalid or expired |
| API_KEY_ERROR | 401 | General API key error |

---

## Rate Limits

The Gemini API free tier has the following limits:

| Metric | Limit |
|--------|-------|
| Requests per minute | 60 |
| Requests per day | 1,500 |
| Tokens per minute | 32,000 |

Exceeding these limits will result in 429 (Too Many Requests) errors.

---

## Examples

### cURL Examples

**Solve a problem:**
```bash
curl -X POST http://localhost:5000/api/solve \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"problem": "Find the derivative of f(x) = x^3"}'
```

**Generate a quiz:**
```bash
curl -X POST http://localhost:5000/api/quiz/generate \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"topic": "calculus", "num_questions": 5, "difficulty": "hard"}'
```

**Start study session:**
```bash
curl -X POST http://localhost:5000/api/study/start \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"problem": "Solve: x^2 - 5x + 6 = 0"}'
```

---

*[[← Back to Home](https://claude.ai/chat/Home)](Home)*