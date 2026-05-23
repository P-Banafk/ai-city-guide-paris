# AI City Guide - Paris

A conversational AI travel assistant that helps users explore Paris using the OpenAI API. It answers questions about landmarks, distances, and must-visit attractions in a concise and helpful way.

## ✨ Features

- AI-powered responses using OpenAI API
- Maintains conversation context (chat memory)
- Answers tourist questions about Paris
- Concise, travel-guide style responses

## 🧠 Example Questions

- How far is the Louvre from the Eiffel Tower (driving distance)?
- Where is the Arc de Triomphe?
- What are the must-see artworks at the Louvre Museum?

## ⚙️ Tech Stack

- Python
- OpenAI API
- Chat Completions API

## 🚀 How It Works

1. A system prompt sets the assistant as a Paris travel guide  
2. User questions are added to a conversation history  
3. The model generates responses using `gpt-4o-mini`  
4. Responses are stored back into memory for context  

## 📦 Setup

### Install dependencies
```bash
pip install openai
