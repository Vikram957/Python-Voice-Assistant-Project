# 🎙️ Python Voice Assistant

A Python-based Voice Assistant that can listen to voice commands, understand user requests, and perform different tasks through speech and text interaction.

This project uses **Speech Recognition, Text-to-Speech, and Tkinter GUI** to provide an interactive desktop assistant.

## 🚀 Features

- 🎤 **Speech Recognition:** Recognizes user voice commands using Google Speech Recognition.
- 🗣️ **Text-to-Speech:** Responds to users with voice output using pyttsx3.
- 🖥️ **Graphical User Interface:** Interactive desktop interface built with Tkinter.
- 👋 **Greetings:** Responds to greetings such as Hello and Good Morning.
- 🕒 **Time & Date:** Provides the current time and date.
- 🎵 **Music:** Opens Spotify.
- ▶️ **YouTube:** Opens YouTube.
- 💻 **System Commands:** Supports system operations such as shutdown.
- 💬 **Text Input:** Allows users to type commands instead of speaking.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Tkinter | Graphical User Interface |
| SpeechRecognition | Voice recognition |
| pyttsx3 | Text-to-Speech conversion |
| Pillow (PIL) | Image handling in GUI |
| Google Speech Recognition | Converts speech into text |
| VS Code | Development environment |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
voice_assistant_project/
│
├── gui.py
├── speech_to_text.py
├── text_to_speech.py
├── action.py
│
├── images/
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd voice_assistant_project
```

### 3. Install Required Libraries

```bash
pip install SpeechRecognition
pip install pyttsx3
pip install Pillow
pip install PyAudio
```

**Note:** PyAudio is required for microphone input. Its installation may depend on your Python version and operating system.

### 4. Run the Application

```bash
python gui.py
```

## 🎯 How It Works

1. Launch the application using `gui.py`.
2. Enter a command through the text input or use the microphone.
3. The Speech Recognition module converts voice into text.
4. The `action.py` module processes the command.
5. The assistant performs the requested action.
6. The `text_to_speech.py` module generates a voice response.

## 💡 Example Commands

| Voice / Text Command | Assistant Action |
|---|---|
| Hello | Greets the user |
| Good Morning | Gives a morning greeting |
| What is the time? | Tells the current time |
| What is the date? | Tells the current date |
| Open Spotify | Opens Spotify |
| Open YouTube | Opens YouTube |
| Shutdown | Initiates the configured shutdown action |
| Thank You | Responds politely |

## 📚 Learning Outcomes

Through this project, I learned:

- Python functions and modular programming.
- Working with external Python libraries.
- Speech Recognition implementation.
- Text-to-Speech conversion.
- GUI development using Tkinter.
- Handling user input and commands.
- Integrating multiple Python modules into one application.

## 🔮 Future Improvements

- Add AI-powered conversational capabilities.
- Improve voice quality and response speed.
- Add more system automation commands.
- Integrate weather and web search functionality.
- Improve GUI design and user experience.

## 👨‍💻 Developer

**Vikram Singh**

B.Tech Computer Science Student

Interested in Python, Data Science, Artificial Intelligence, and Machine Learning.

---

⭐ If you find this project interesting, consider giving it a star!

**Thank you for visiting my repository!**
