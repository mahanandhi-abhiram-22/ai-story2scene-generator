# Story2Scene – AI Story to Video Generator 🎬🤖

Story2Scene is an **AI-powered video generation system** that converts a simple text prompt into a complete narrated video.  
It automatically generates a **story**, **scene-wise images**, **audio narration**, and **synchronizes everything into a final video**.

---

## 🚀 Project Overview

Story2Scene follows an end-to-end AI media generation pipeline:

1. **Story Generation** – Uses OpenAI GPT models to generate a structured, scene-based story.
2. **Image Generation** – Creates AI-generated images for each scene (DALL·E).
3. **Audio Generation** – Converts scene text into natural-sounding narration using TTS.
4. **Video Synchronization** – Combines images and audio into a final video using MoviePy.
5. **Web Interface** – Flask-based UI to generate, preview, and download videos.

---

## ✨ Features

- AI-powered story creation from text prompts  
- Scene-wise image generation  
- AI-based audio narration (TTS)  
- Automatic video creation  
- Flask web interface  
- Video preview and download  

---

## 🛠️ Tech Stack

- **Backend:** Python, Flask  
- **AI Services:** OpenAI (GPT, DALL·E, TTS)  
- **Video Processing:** MoviePy, FFmpeg  
- **Frontend:** HTML, CSS  
- **Utilities:** Pillow, Requests, python-dotenv  

---

## 📋 Prerequisites

Ensure the following are installed:

- Python **3.9+**
- pip
- FFmpeg

### FFmpeg Installation

**Windows**
- Download from https://ffmpeg.org/download.html
- Add FFmpeg to system PATH

**macOS**
```bash
brew install ffmpeg


Linux (Ubuntu/Debian)

sudo apt-get install ffmpeg

⚙️ Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/mahanandhi-abhiram-22/ai-story2scene-generator.git
cd ai-story2scene-generator

2️⃣ Create Virtual Environment
python -m venv venv


Activate it:

Windows

venv\Scripts\activate


macOS / Linux

source venv/bin/activate

3️⃣ Install Dependencies
pip install -r requirements.txt

🔐 API Key Configuration

This project requires an OpenAI API key.

Create a .env file in the project root

Add:

OPENAI_API_KEY=your_openai_api_key_here

⚠️ Important Notes

OpenAI uses usage-based billing

Error 429: quota exceeded means no remaining credits

Check billing: https://platform.openai.com/account/billing

Never commit .env to GitHub

▶️ Running the Project
python app.py


Application runs at:

http://127.0.0.1:5000/

🧪 How to Use

Open the web application

Enter a story prompt

Choose number of scenes and story style

(Optional) Upload base image

Click Generate Video

Preview and download the final video

📁 Project Structure
Story2Scene/
│
├── app.py                     # Flask app & orchestration
├── story_generation.py        # GPT-based story generation
├── image_generation.py        # AI image creation
├── audio_generation.py        # Text-to-Speech logic
├── video_synchronization.py   # Video assembly using MoviePy
├── requirements.txt           # Python dependencies
├── .env                       # Environment variables (ignored)
│
├── templates/
│   └── index.html             # Frontend UI
│
├── static/
│   └── styles.css             # Styling
│
├── generated_videos/
│   └── project_timestamp/
│       ├── scene_1.jpg
│       ├── scene_1.mp3
│       └── final_video.mp4
│
└── README.md

⚠️ Troubleshooting
OpenAI Quota Error (429)

Add billing or reduce usage

Video Not Generated

Verify FFmpeg installation

Check MoviePy errors in terminal

Missing Images or Audio

Validate API key

Check generated_videos/ directory

🔮 Future Enhancements

Background music support

Subtitle generation

Multi-language narration

Cloud deployment (AWS/GCP)

User authentication

🤝 Contributing

Contributions are welcome via issues and pull requests.
