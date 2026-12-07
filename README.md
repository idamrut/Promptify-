# Promptify-
A free, multilingual Voice-to-Prompt PWA that transforms spoken Marathi, Hindi, and English into polished, professional AI prompts using Web Speech API and Google Gemini.
# 🎙️ Promptify — AI Voice-to-Prompt Engine

**Promptify** is a lightweight, fast, and 100% free Progressive Web App (PWA) designed to convert natural spoken voice input in **Marathi**, **Hindi**, and **English** into clear, grammatically accurate, and structured **AI Prompts** with a single tap.

Built with a futuristic **Dark Slate, Purple Glassmorphism, and Metallic Silver** UI, Promptify eliminates repetitive typing and turns raw voice thoughts into ready-to-use prompts for ChatGPT, Gemini, Claude, and Midjourney.

---

## ✨ Key Features

* **🗣️ Multilingual Voice Recognition:** Supports native speech-to-text in **Marathi (`mr-IN`)**, **Hindi (`hi-IN`)**, and **English (`en-IN`)** via the browser's Web Speech API.
* **🤖 AI Prompt Polishing:** Powered by **Google Gemini (`gemini-2.5-flash`)** to remove filler words, fix grammar/spelling errors, and structure raw speech into professional prompts.
* **🌐 Flexible Output Modes:** Translate spoken Marathi/Hindi directly into professional English prompts, or keep the refined prompt in the same spoken language.
* **🎨 Futuristic Glassmorphism UI:** Custom dark theme with an animated splash screen, custom embedded branding, and an interactive floating-style mic controller.
* **🔒 Privacy-First Local Storage:** Your personal Gemini API key is stored locally on your device (`localStorage`) and never sent to any third-party server.
* **📋 One-Tap Copy & Share:** Automatically copies polished prompts to the clipboard or shares them directly to other AI apps on Android.
* **📱 Android APK Ready:** Packaged with a complete `manifest.json` and multi-size icons for seamless compilation into a native Android APK via **PWABuilder**.

---

## 🚀 Setup & Usage

1. **Deploy:** Host the files (`index.html`, `manifest.json`, `logo.png`, `logo-192.png`, `splash-logo.png`) on **GitHub Pages**.
2. **Configure API Key:** Open the app, tap the **⚙️ Settings** icon in the top-right corner, and enter your free **Google Gemini API Key** (from Google AI Studio).
3. **Speak & Generate:** Select your language (**मराठी / हिंदी / English**), tap the central **Promptify Logo** button, and speak naturally. Your refined prompt will be generated and copied automatically.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
* **Voice Engine:** Web Speech API (`SpeechRecognition`)
* **AI Model:** Google Gemini API (`gemini-2.5-flash`)
* **Packaging:** Progressive Web App (PWA) / PWABuilder for Android
