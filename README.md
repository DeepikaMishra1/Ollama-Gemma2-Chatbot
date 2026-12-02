# Ollama Gemma2 Chatbot

An AI-powered chatbot built using Python, Streamlit, LangChain, and Ollama, integrated with the Gemma2:2b large language model to generate responses to user queries.

## Project Overview

This project demonstrates the development of a simple AI chatbot that allows users to interact with a locally running language model through a web-based interface.

The application uses LangChain to manage the prompt and response flow, Ollama to run the Gemma2:2b model locally, and Streamlit to provide an interactive user interface.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| LangChain | Prompt management and AI workflow |
| Ollama | Local AI model integration |
| Gemma2:2b | Language model |

## Key Features

- Interactive chatbot interface using Streamlit.
- AI-generated responses to user questions.
- Integration with the Gemma2:2b language model.
- Local model execution using Ollama.
- Prompt handling and response processing using LangChain.

## Project Workflow

1. User enters a question through the Streamlit interface.
2. LangChain processes the input using a prompt template.
3. Ollama sends the prompt to the Gemma2:2b model.
4. The model generates a response.
5. LangChain output parser processes the response and displays it to the user.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/DeepikaMishra1/Ollama-Gemma2-Chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd Ollama-Gemma2-Chatbot
```

### 3. Create and Activate Virtual Environment

```bash
python -m venv myenv
```

Windows:

```bash
myenv\Scripts\activate
```

### 4. Install Dependencies

```bash
