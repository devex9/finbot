# Setup Ollama (Free Alternative - No Rate Limits!)

## Why Ollama?
- ✅ **Completely FREE** - No API keys needed
- ✅ **No rate limits** - Use as much as you want
- ✅ **Runs locally** - Fast and private
- ✅ **No internet required** after setup

## Installation Steps

### 1. Install Ollama
Visit: https://ollama.ai and download for macOS

Or use Homebrew:
```bash
brew install ollama
```

### 2. Start Ollama
```bash
ollama serve
```
(Keep this terminal open, or run it in the background)

### 3. Download a Model
Choose one (llama3.2 is recommended - small and fast):

```bash
# Recommended: Small and fast (2GB)
ollama pull llama3.2

# OR: Better quality but larger (4GB)
ollama pull llama3.1

# OR: Alternative option
ollama pull mistral
```

### 4. Test Ollama
```bash
ollama run llama3.2 "Hello, how are you?"
```

### 5. Use the Ollama Backend
Instead of running `app.py`, run:

```bash
cd "/Users/ajaykumar/Downloads/Anchal Project/finbot-project/finbot-backend"
source venv_mac/bin/activate
python app_ollama.py
```

That's it! No API keys, no rate limits! 🎉

## Model Recommendations

- **llama3.2** (2GB) - Fast, good for most tasks
- **llama3.1** (4GB) - Better quality, slower
- **mistral** (4GB) - Good alternative

## Troubleshooting

If you see "Ollama is not available":
1. Make sure `ollama serve` is running
2. Check: `curl http://localhost:11434/api/tags`
3. Make sure you've pulled a model: `ollama pull llama3.2`

