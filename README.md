# Voice-Assistant

A lightweight Python desktop voice assistant inspired by Google Voice Assistant, combining speech recognition, text-to-speech, quick browser/music actions, news lookup, and OpenAI-backed responses.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-2ea043?style=flat-square)

---

## Features

- Voice command recognition via `SpeechRecognition`
- Text-to-speech output using `gTTS` + `pygame` (and `pyttsx3`)
- Quick music launcher (`musicLibrary.py`) and web shortcuts
- Conversational fallback powered by OpenAI (`gpt-3.5-turbo`)
- News API integration via environment variables

## Setup

1. Install dependencies:
   ```bash
   pip install SpeechRecognition pyttsx3 requests openai gTTS pygame python-dotenv
   ```

2. Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your_openai_api_key
   NEWS_API_KEY=your_news_api_key
   ```

3. Run the assistant:
   ```bash
   python main.py
   ```

## License

Licensed under the [MIT License](LICENSE).
