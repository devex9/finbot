# 🪟 Windows Setup Guide

Complete guide for running FinBot on Windows.

## Prerequisites

1. **Python 3.9+** - Download from https://www.python.org/downloads/
   - ✅ Check "Add Python to PATH" during installation
   - Verify: Open Command Prompt and type `python --version`

2. **Node.js 16+** - Download from https://nodejs.org/
   - Verify: Open Command Prompt and type `node --version` and `npm --version`

3. **Ollama** (Optional, for free unlimited requests)
   - Download from https://ollama.ai
   - Run the installer

## Step-by-Step Installation

### Step 1: Navigate to Project

Open **Command Prompt** or **PowerShell**:

```cmd
cd "C:\Users\YourName\Downloads\Anchal Project\finbot-project"
```

### Step 2: Backend Setup

#### Option A: Gemini API Backend

```cmd
cd finbot-backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Install dependencies
pip install flask flask-cors google-generativeai requests

# Set API key (PowerShell)
$env:GEMINI_API_KEY="YOUR_API_KEY_HERE"

# OR (Command Prompt)
set GEMINI_API_KEY=YOUR_API_KEY_HERE
```

#### Option B: Ollama Backend (FREE) ⭐ Recommended

```cmd
# 1. Install Ollama from https://ollama.ai (if not already installed)

# 2. Start Ollama (keep this terminal open)
ollama serve

# 3. In a NEW terminal, download model
ollama pull llama3.2

# 4. Setup Python backend
cd finbot-backend
python -m venv venv
venv\Scripts\activate
pip install flask flask-cors requests
```

### Step 3: Frontend Setup

```cmd
cd finbot-frontend

# Install dependencies
npm install
```

### Step 4: Run the Project

#### Method 1: Run Both Together (Easiest)

```cmd
cd finbot-frontend

# For Gemini
npm run dev

# OR for Ollama
npm run dev:ollama
```

#### Method 2: Run Separately

**Terminal 1 - Backend:**

```cmd
cd finbot-backend
venv\Scripts\activate

# For Gemini (set API key first)
python app.py

# OR for Ollama
python app_ollama.py
```

**Terminal 2 - Frontend:**

```cmd
cd finbot-frontend
npm run dev
```

### Step 5: Open Browser

Go to: **http://localhost:5173**

## Windows-Specific Commands

### Virtual Environment

```cmd
# Create
python -m venv venv

# Activate (Command Prompt)
venv\Scripts\activate.bat

# Activate (PowerShell)
venv\Scripts\Activate.ps1

# Deactivate
deactivate
```

### Environment Variables

**PowerShell:**
```powershell
$env:GEMINI_API_KEY="your-key-here"
```

**Command Prompt:**
```cmd
set GEMINI_API_KEY=your-key-here
```

**Permanent (System):**
1. Search "Environment Variables" in Windows
2. Click "Edit the system environment variables"
3. Click "Environment Variables"
4. Add new variable under "User variables"

## Troubleshooting

### "python is not recognized"

**Solution:**
- Reinstall Python and check "Add Python to PATH"
- OR use `py` instead: `py -m venv venv`

### "npm is not recognized"

**Solution:**
- Install Node.js from https://nodejs.org
- Restart terminal after installation

### "Execution Policy" Error (PowerShell)

**Solution:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### "Cannot activate virtual environment"

**Solution:**
- Use full path: `.\venv\Scripts\activate`
- OR use: `venv\Scripts\python.exe` directly

### "Port already in use"

**Solution:**
```cmd
# Find process using port 5000
netstat -ano | findstr :5000

# Kill process (replace PID with actual number)
taskkill /PID <PID> /F
```

### Ollama Issues

**"Ollama not found"**
- Make sure Ollama is installed and in PATH
- Restart terminal after installation
- Check: `ollama --version`

**"Cannot connect to Ollama"**
- Make sure `ollama serve` is running
- Check: Open browser to http://localhost:11434

## Quick Reference

| Task | Command |
|------|---------|
| Create venv | `python -m venv venv` |
| Activate venv | `venv\Scripts\activate` |
| Install deps | `pip install flask flask-cors google-generativeai requests` |
| Set API key (PS) | `$env:GEMINI_API_KEY="key"` |
| Set API key (CMD) | `set GEMINI_API_KEY=key` |
| Run backend | `python app.py` or `python app_ollama.py` |
| Run frontend | `npm run dev` |

## Notes

- Windows uses `venv` (not `venv_mac`)
- Use backslashes `\` in paths (not forward slashes `/`)
- PowerShell and Command Prompt have different syntax for environment variables
- The project automatically detects Windows and uses correct paths

---

For more details, see [README.md](README.md)

