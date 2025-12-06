<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation Guide</h1>
<p>This guide provides detailed instructions for installing and setting up the AI Math Tutor application.</p>
<hr>
<h2>System Requirements</h2>
<h3>Minimum Requirements</h3>

Component | Requirement
-- | --
Operating System | Windows 10+, macOS 10.14+, or Linux (Ubuntu 18.04+)
Python | Version 3.8 or higher
RAM | 4 GB minimum
Storage | 500 MB free space
Browser | Chrome 90+, Firefox 88+, Safari 14+, or Edge 90+
Network | Stable internet connection


<h3>Optional System Dependencies</h3>
<p>For PDF processing with <code>pdf2image</code>, you may need:</p>
<p><strong>Ubuntu/Debian:</strong></p>
<pre><code class="language-bash">sudo apt-get install poppler-utils
</code></pre>
<p><strong>macOS:</strong></p>
<pre><code class="language-bash">brew install poppler
</code></pre>
<p><strong>Windows:</strong>
Download and install <a href="http://blog.alivate.com.au/poppler-windows/">Poppler for Windows</a></p>
<hr>
<h2>Configuration</h2>
<h3>Environment Variables (.env file)</h3>
<p>Create a <code>.env</code> file in the project root for optional configurations:</p>
<pre><code class="language-env"># Optional: Google OAuth Client ID for Google Sign-In
GOOGLE_CLIENT_ID=your_google_client_id_here

# Optional: Custom port (default is 5000)
FLASK_PORT=5000
</code></pre>
<h3>Getting a Google Client ID (Optional)</h3>
<ol>
<li>Go to <a href="https://console.cloud.google.com/">Google Cloud Console</a></li>
<li>Create a new project or select existing</li>
<li>Enable the "Google Identity Services" API</li>
<li>Go to Credentials → Create Credentials → OAuth Client ID</li>
<li>Select "Web application"</li>
<li>Add <code>http://localhost:5000</code> to authorized origins</li>
<li>Copy the Client ID to your <code>.env</code> file</li>
</ol>
<hr>
<h2>Getting a Gemini API Key</h2>
<p>The AI Math Tutor requires a Google Gemini API key:</p>
<ol>
<li>Visit <a href="https://aistudio.google.com/apikey">Google AI Studio</a></li>
<li>Sign in with your Google account</li>
<li>Click "Create API Key"</li>
<li>Copy the generated key</li>
<li>Enter the key when prompted in the application</li>
</ol>
<p><strong>Note:</strong> The free tier provides generous usage limits suitable for personal and educational use.</p>
<hr>
<h2>Verifying Installation</h2>
<h3>Check Server Status</h3>
<p>After starting the server, verify it's running:</p>
<pre><code class="language-bash">curl http://localhost:5000/api/health
</code></pre>
<p>Expected response:</p>
<pre><code class="language-json">{
  "status": "healthy",
  "message": "AI Math Tutor server is running",
  "model": "Google Gemini 2.0 Flash",
  "features": {
    "file_upload": true,
    "study_mode": true,
    "pymupdf_available": true,
    "pdf2image_available": true,
    "docx_available": true
  }
}
</code></pre>
<h3>Check Library Status</h3>
<p>The server startup shows library availability:</p>
<pre><code>Library Status:
     ✓  PyMuPDF (PDF processing)
     ✓  pdf2image (PDF to image)
     ✓  python-docx (Word documents)
</code></pre>
<p>If any show ✗, reinstall that specific package.</p>
<hr>
<h2>Troubleshooting Installation</h2>
<h3>"pip not found"</h3>
<p><strong>Solution:</strong> Install pip or use python -m pip:</p>
<pre><code class="language-bash">python -m pip install -r requirements.txt
</code></pre>
<h3>"Permission denied" errors</h3>
<p><strong>Solution:</strong> Use --user flag:</p>
<pre><code class="language-bash">pip install --user -r requirements.txt
</code></pre>
<h3>"Module not found" after installation</h3>
<p><strong>Solution:</strong> Ensure you're using the correct Python:</p>
<pre><code class="language-bash">python --version
which python  # or `where python` on Windows
</code></pre>
<h3>Port 5000 already in use</h3>
<p><strong>Solution:</strong> Change the port in server.py:</p>
<pre><code class="language-python">app.run(debug=True, host='0.0.0.0', port=5001)  # Use 5001 instead
</code></pre>
<h3>PyMuPDF installation fails</h3>
<p><strong>Solution:</strong> Try installing with specific version:</p>
<pre><code class="language-bash">pip install PyMuPDF==1.23.0
</code></pre>
<p>Or on some systems:</p>
<pre><code class="language-bash">pip install pymupdf
</code></pre>
<hr>
<h2>Updating</h2>
<p>To update to the latest version:</p>
<pre><code class="language-bash"># Pull latest changes (if using git)
git pull origin main

# Update dependencies
pip install -r requirements.txt --upgrade
</code></pre>
<hr>
<h2>Uninstalling</h2>
<p>To completely remove the application:</p>
<ol>
<li>Delete the project folder</li>
<li>If using a virtual environment, delete the <code>venv</code> folder</li>
<li>Optionally, remove installed packages:
<pre><code class="language-bash">pip uninstall flask flask-cors python-dotenv google-generativeai Pillow PyMuPDF pdf2image python-docx
</code></pre></li>
</ol>
<hr>
<p><em><a href="https://claude.ai/chat/Home">← Back to Home</a></em></p></body></html><!--EndFragment-->
</body>
</html># Installation Guide

This guide provides detailed instructions for installing and setting up the AI Math Tutor application.

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| Operating System | Windows 10+, macOS 10.14+, or Linux (Ubuntu 18.04+) |
| Python | Version 3.8 or higher |
| RAM | 4 GB minimum |
| Storage | 500 MB free space |
| Browser | Chrome 90+, Firefox 88+, Safari 14+, or Edge 90+ |
| Network | Stable internet connection |

### Recommended

| Component | Recommendation |
|-----------|----------------|
| Python | Version 3.10+ |
| RAM | 8 GB or more |
| Browser | Latest Chrome or Firefox |

---

## Installation Methods

### Method 1: Quick Install (Recommended)

#### Step 1: Download the Project

**Option A: Clone with Git**
```bash
git clone https://github.com/yourusername/ai-math-tutor.git
cd ai-math-tutor
```

**Option B: Download ZIP**
1. Go to the GitHub repository
2. Click "Code" → "Download ZIP"
3. Extract the ZIP file
4. Open a terminal in the extracted folder

#### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

#### Step 3: Run the Server

```bash
python server.py
```

#### Step 4: Open the Application

Navigate to `http://localhost:5000` in your browser.

---

### Method 2: Virtual Environment (Best Practice)

Using a virtual environment keeps dependencies isolated.

#### Windows

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the server
python server.py
```

#### macOS / Linux

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the server
python server.py
```

---

## Dependency Details

### Core Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| flask | ≥3.0.0 | Web framework |
| flask-cors | ≥4.0.0 | Cross-origin support |
| python-dotenv | ≥1.0.0 | Environment variables |
| google-generativeai | ≥0.3.0 | Gemini API SDK |

### File Processing Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| Pillow | ≥10.0.0 | Image processing |
| PyMuPDF | ≥1.23.0 | PDF text/image extraction |
| pdf2image | ≥1.16.0 | PDF to image conversion (fallback) |
| python-docx | ≥1.1.0 | Word document processing |

### Optional System Dependencies

For PDF processing with `pdf2image`, you may need:

**Ubuntu/Debian:**
```bash
sudo apt-get install poppler-utils
```

**macOS:**
```bash
brew install poppler
```

**Windows:**
Download and install [[Poppler for Windows](http://blog.alivate.com.au/poppler-windows/)](http://blog.alivate.com.au/poppler-windows/)

---

## Configuration

### Environment Variables (.env file)

Create a `.env` file in the project root for optional configurations:

```env
# Optional: Google OAuth Client ID for Google Sign-In
GOOGLE_CLIENT_ID=your_google_client_id_here

# Optional: Custom port (default is 5000)
FLASK_PORT=5000
```

### Getting a Google Client ID (Optional)

1. Go to [[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable the "Google Identity Services" API
4. Go to Credentials → Create Credentials → OAuth Client ID
5. Select "Web application"
6. Add `http://localhost:5000` to authorized origins
7. Copy the Client ID to your `.env` file

---

## Getting a Gemini API Key

The AI Math Tutor requires a Google Gemini API key:

1. Visit [[Google AI Studio](https://aistudio.google.com/apikey)](https://aistudio.google.com/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated key
5. Enter the key when prompted in the application

**Note:** The free tier provides generous usage limits suitable for personal and educational use.

---

## Verifying Installation

### Check Server Status

After starting the server, verify it's running:

```bash
curl http://localhost:5000/api/health
```

Expected response:
```json
{
  "status": "healthy",
  "message": "AI Math Tutor server is running",
  "model": "Google Gemini 2.0 Flash",
  "features": {
    "file_upload": true,
    "study_mode": true,
    "pymupdf_available": true,
    "pdf2image_available": true,
    "docx_available": true
  }
}
```

### Check Library Status

The server startup shows library availability:

```
Library Status:
     ✓  PyMuPDF (PDF processing)
     ✓  pdf2image (PDF to image)
     ✓  python-docx (Word documents)
```

If any show ✗, reinstall that specific package.

---

## Troubleshooting Installation

### "pip not found"

**Solution:** Install pip or use python -m pip:
```bash
python -m pip install -r requirements.txt
```

### "Permission denied" errors

**Solution:** Use --user flag:
```bash
pip install --user -r requirements.txt
```

### "Module not found" after installation

**Solution:** Ensure you're using the correct Python:
```bash
python --version
which python  # or `where python` on Windows
```

### Port 5000 already in use

**Solution:** Change the port in server.py:
```python
app.run(debug=True, host='0.0.0.0', port=5001)  # Use 5001 instead
```

### PyMuPDF installation fails

**Solution:** Try installing with specific version:
```bash
pip install PyMuPDF==1.23.0
```

Or on some systems:
```bash
pip install pymupdf
```

---

## Updating

To update to the latest version:

```bash
# Pull latest changes (if using git)
git pull origin main

# Update dependencies
pip install -r requirements.txt --upgrade
```

---

## Uninstalling

To completely remove the application:

1. Delete the project folder
2. If using a virtual environment, delete the `venv` folder
3. Optionally, remove installed packages:
   ```bash
   pip uninstall flask flask-cors python-dotenv google-generativeai Pillow PyMuPDF pdf2image python-docx
   ```

---

*[[← Back to Home](https://claude.ai/chat/Home)](Home)*