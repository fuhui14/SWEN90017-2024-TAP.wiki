# Transcription Aide Platform (TAP)

## 📘 Project Overview

### 🔹 Introduction

This project aims to develop a **transcription platform** that operates in a **local environment** using **OpenAI's Whisper** software. The platform is designed for a team working within a **secure local area network (LAN)**, allowing team members to upload audio files for transcription **without requiring user login**.

---

## 🧩 Key Components

### 1. Web Interface
- 🎧 **File Upload**: Simple drag-and-drop upload through a web interface.
- 🔐 **User Simplicity**: No account creation or login is required, streamlining the workflow for internal team members.
- ✉️ **Email Input**: Users can input email address to receive transcription results.
- 🕓 **History View & Expiry**: View past files and their expiry dates (WIP).

### 2. Local Machine Execution
- 🏗️ **Transcription Engine**: The local machine hosts and runs **OpenAI's Whisper** software to transcribe uploaded audio files.
- 🗣️ **Speaker Identification**: Supports diarisation to differentiate multiple speakers.

---

## ⚙️ Technical Overview

### 🧱 System Architecture

The platform is built with:
- **Frontend**: ReactJS (for user interactions)
- **Backend**: Django (REST API to handle upload and processing)
- **Speech Processing**: Whisper for transcription + diarisation module

---

## 🚀 Usage Flow

1. User accesses the platform on the local network.
2. User uploads an audio file (e.g., `.wav` or `.mp3`).
3. Optionally, the user enters an email address.
4. The backend receives the audio and sends it to Whisper for transcription.
5. Once complete:
   - The transcription result is saved locally.
   - If an email was provided, the result is sent via email.
6. The interface shows a **history** of previously uploaded and processed files.

---

## 🧪 Current Features (MVP Scope)

- ✅ Audio file upload
- ✅ Transcription using Whisper
- ✅ Optional email notification with result
- ✅ Basic UI (no login)
- 🕓 History view (partially implemented)
- ⌛ File expiry logic (to be developed)

---

## 🧠 Future Improvements

- 🔐 Role-based access or admin login
- 📜 Richer file history and filtering
- 📁 Support for more file formats and longer durations
- 📬 Enhanced email templates and result formatting
- 📊 Dashboard or analytics for uploaded content

---

## 👥 Target Users

- Internal transcription teams
- Environments where **data privacy** is essential
- Teams needing **quick turnaround** transcription without cloud dependencies

---

## 🔗 Related Links

- [Whisper GitHub Repository](https://github.com/openai/whisper)
- [React](https://react.dev/)
- [Django](https://www.djangoproject.com/)

For technical setup and deployment instructions, please see: **[Setup Guide](./Setup-Guide)**

