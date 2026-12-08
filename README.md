# AI Chatbot – Ollama & Google Gemini

A Python-based chatbot project with three Streamlit applications for interacting with **Ollama** (local models) and **Google Gemini** (cloud AI).

The repository contains:
- A combined chatbot where you can choose between Ollama and Google Gemini.
- A standalone Google Gemini chatbot.
- A standalone Ollama chatbot.

## Features

### Combined chatbot (`app_two.py`)
- Choose between **Ollama (local)** and **Google Gemini (cloud)**.
- Select an installed Ollama model from the models available on your computer.
- Stream generated responses in the chat interface.
- Keep conversation history during the Streamlit session.
- Set a custom system prompt.
- Adjust the response temperature.
- Clear the current conversation.

### Standalone applications
- `app_gemini.py`: send a question to Google Gemini and display the response.
- `app_ollama.py`: send a question to an Ollama model and display the response.

## Technologies

- Python
- Streamlit
- Ollama Python library
- Google Gen AI Python SDK (`google-genai`)

## Project files

```text
AI-CHATBOT_OLLAMA_Gemini/
├── app_two.py       # Combined Ollama + Gemini Streamlit chatbot
├── app_gemini.py    # Standalone Google Gemini chatbot
├── app_ollama.py    # Standalone Ollama chatbot
├── config.py        # Reads the Google API key from an environment variable
├── test.py          # Simple Ollama connection test
└── README.md        # Project documentation
```

## Requirements

- Python 3.9 or later is recommended.
- Internet access and a Google Gemini API key for the Gemini applications.
- Ollama installed and running for the Ollama applications.
- At least one Ollama model downloaded locally.

## Setup

### 1. Download or clone the repository

```bash
git clone https://github.com/sayansau496/AI-CHATBOT_OLLAMA_Gemini.git
cd AI-CHATBOT_OLLAMA_Gemini
```

If you downloaded the project as a ZIP file, extract it and open a terminal in the extracted project folder.

### 2. Install the Python packages

```bash
python -m pip install streamlit ollama google-genai
```

### 3. Configure the Google Gemini API key

The Gemini applications use the `GOOGLE_API_KEY` environment variable. Create an API key in [Google AI Studio](https://aistudio.google.com/apikey), then set the variable before starting the app.

**Windows Command Prompt (for the current terminal window):**

```cmd
set GOOGLE_API_KEY=your_api_key_here
```

**Windows PowerShell (for the current terminal session):**

```powershell
$env:GOOGLE_API_KEY="your_api_key_here"
```

**macOS / Linux (for the current terminal session):**

```bash
export GOOGLE_API_KEY="your_api_key_here"
```

Replace `your_api_key_here` with your actual key. Do not commit or upload your API key to GitHub.

> Note: `config.py` reads `GOOGLE_API_KEY` directly from the environment. This project does not currently load a `.env` file automatically.

### 4. Set up Ollama (for local AI)

1. Install Ollama from [ollama.com/download](https://ollama.com/download).
2. Start the Ollama application/service.
3. Download a model. For example:

```bash
ollama pull llama3.2
```

The combined application lists the Ollama models installed on your machine. The standalone Ollama scripts currently specify `gemma4` in their source code; make sure that model is available to Ollama before running those scripts, or update the model name in the code to a model you have installed.

## Run the applications

Run these commands from the project folder. Start only the application you want to use.

**Combined chatbot (Ollama or Gemini):**

```bash
streamlit run app_two.py
```

**Google Gemini chatbot:**

```bash
streamlit run app_gemini.py
```

**Ollama chatbot:**

```bash
streamlit run app_ollama.py
```

**Ollama connection test (terminal script):**

```bash
python test.py
```

When Streamlit starts successfully, it displays a local address (usually `http://localhost:8501`) that you can open in your browser.

## Using the combined chatbot

1. Start the app with `streamlit run app_two.py`.
2. In the sidebar, select **Ollama (local)** or **Google Gemini (cloud)**.
3. If you select Ollama, choose one of the locally installed models.
4. Enter or edit the system prompt.
5. Adjust the temperature if needed.
6. Type a message in the chat input and submit it.
7. Select **Clear chat** to remove the conversation history.

## Security

- Never publish your Google Gemini API key.
- Do not hard-code private API keys into Python files.
- If you accidentally expose a key, revoke it and generate a new one in Google AI Studio.
- Before uploading the project, check that no credentials or personal configuration files are included.

## Notes

- `app_two.py` uses the Gemini model name `gemini-3.5-flash` in the current source code.
- `app_gemini.py` also uses `gemini-3.5-flash`.
- The Ollama model name in `app_ollama.py` and `test.py` is `gemma4`.
- Model availability and API model names can change. If a model is unavailable, use a model name supported by your installed Ollama setup or Google Gen AI API and update the relevant Python file.

## Original project

This README documents the project files supplied in the original repository. Original repository and author credit:

## Author

**Sudipa Roy**

GitHub: https://github.com/Sudipa-roy

##  Repository

https://github.com/Sudipa-roy/AI-CHATBOT_OLLAMA_Gemini.git
