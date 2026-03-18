# ai-article-reader-automation
Automation built in Make that processes article URLs, summarizes content with AI, and delivers both text and audio via Telegram.

# AI Article Reader (Make Automation)

## Overview

This project is an automated article processing system built in Make that allows users to send a link via Telegram and receive both a high-quality AI-generated summary and an audio version of the content.

The automation combines web scraping, natural language processing, and text-to-speech to transform long-form articles into concise, accessible insights.

---

## How it works

1. User sends a message to a Telegram bot
2. The system extracts URLs from the message
3. If no link is provided → user gets a prompt to send one
4. If a link is detected:

   * The article content is fetched via HTTP request
   * HTML is converted into clean text
   * The text is processed by an AI model to generate a structured summary
   * The summary is converted into speech (MP3 audio)
5. The user receives:

   * 📄 Text summary
   * 🔊 Audio version of the summary

---

## Key Features

* Automatic URL detection from user messages
* Article content extraction and cleaning
* AI-powered summarization (analytical + journalistic style)
* Text-to-speech conversion
* Real-time interaction via Telegram bot
* Error handling (fallback when no link is provided)

---

## Technologies

* Make (Integromat)
* Telegram Bot API
* OpenAI (GPT for summarization + TTS for audio)
* HTTP module (web scraping)
* RegEx (URL extraction & HTML processing)

---

## Workflow

Telegram → URL extraction → Router
→ (No URL) → Error message
→ (URL found):
HTTP request → HTML to text → AI summary → Text-to-speech → Telegram response

---

## Use Cases

* Quickly understand long articles
* Convert written content into audio for on-the-go consumption
* Research support and content analysis
* Personal knowledge management

---

## Notes

* API keys and sensitive data are not included in this repository
* To run this scenario, you need to connect your own Telegram bot and OpenAI account

---

## Value

This automation reduces the time needed to process long-form content by transforming articles into digestible summaries and audio within seconds, making it especially useful for busy professionals and learners.
