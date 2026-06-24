# 🩺 AI Doctor

An AI-powered virtual doctor assistant that combines **Generative AI, voice interaction, and medical assistance** to provide an interactive healthcare experience.

AI Doctor allows users to communicate with an AI medical assistant through text and voice, receive health-related guidance, and interact with an intelligent conversational system.

> ⚠️ **Disclaimer:** AI Doctor is created for educational and assistance purposes only. It does not replace professional medical consultation, diagnosis, or treatment.

---

# 🌟 Overview

AI Doctor is an experimental AI healthcare assistant built using Large Language Models and voice technologies.

The system acts like a virtual doctor by understanding patient queries, processing symptoms, and generating helpful responses through an AI-powered conversational workflow.

The project explores how AI can improve accessibility and interaction in healthcare applications.

---

# ✨ Features

## 🤖 AI Medical Brain

* Intelligent health-related conversations
* Symptom understanding
* AI-generated medical responses
* Context-aware interaction

---

## 🎙️ Voice-Based Doctor Assistant

* Patient voice input support
* AI-generated doctor responses
* Text-to-speech interaction
* Natural conversation experience

---

## 🗣️ Speech Processing

Includes:

* Patient voice processing
* Doctor voice generation
* Audio response playback

Supported audio workflows using:

* gTTS
* ElevenLabs voice generation

---

## 🖼️ Medical Image Support

The project includes image-based medical examples for experimentation, such as:

* Acne image analysis workflow
* Visual medical assistance exploration

---

# 🏗️ Architecture

```text
             Patient
                |
                |
        Voice / Text Input
                |
                ▼
        AI Doctor Brain
                |
        -----------------
        |               |
        ▼               ▼
  Medical Response   Voice Generation
        |               |
        ▼               ▼
     Text Output    Doctor Voice Output
```

---

# 📂 Project Structure

```text
AI-Doctor/
│
├── brain_of_the_doctor.py
│       └── AI reasoning and medical assistant logic
│
├── voice_of_the_patient.py
│       └── Patient voice processing
│
├── voice_of_the_doctor.py
│       └── Doctor voice generation
│
├── gradio_app.py
│       └── Interactive Gradio interface
│
├── acne.jpg
├── acne - Copy.jpg
│       └── Medical image examples
│
├── *.mp3 / *.wav
│       └── Voice testing files
│
├── Pipfile
└── Pipfile.lock
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/kumargauravtiwari/Ai-Doctor.git

cd Ai-Doctor
```

---

## Create Environment

Using Pipenv:

```bash
pip install pipenv

pipenv install
```

Activate environment:

```bash
pipenv shell
```

---

# 🔑 Environment Setup

Create a `.env` file and add required API keys:

```env
OPENAI_API_KEY=your_api_key
ELEVENLABS_API_KEY=your_api_key
```

---

# ▶️ Run Application

Start the Gradio interface:

```bash
python gradio_app.py
```

The application will launch a local Gradio web interface.

---

# 🛠️ Tech Stack

* Python
* Generative AI
* Large Language Models (LLMs)
* Gradio
* Speech Processing
* Text-to-Speech (TTS)
* ElevenLabs API
* gTTS
* AI Agent Workflow

---

# 🔮 Future Improvements

* Real-time voice conversation
* Medical report analysis
* Better symptom reasoning
* Multi-language support
* Patient history tracking
* Doctor appointment integration
* Medical image diagnosis improvements

---

# 🤝 Contributing

Contributions are welcome.

Steps:

1. Fork the repository

2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Add feature"
```

4. Push changes

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Author

** Kumar Gaurav Tiwari**

Built with ❤️ using Artificial Intelligence and Voice Technologies.

If you like this project, consider giving it a ⭐ on GitHub.

---

# 📄 License

This project is licensed under the MIT License.
