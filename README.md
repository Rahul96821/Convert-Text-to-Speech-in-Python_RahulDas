# 🗣️ Text-to-Speech Converter using Python (gTTS)

## 📖 Introduction

This project demonstrates a simple **Text-to-Speech (TTS)** system built using **Python** and the **gTTS (Google Text-to-Speech)** library. It allows users to enter any text, which is then converted into natural-sounding speech. The generated speech is saved as an MP3 file and played automatically.

This project highlights how Python can be used to create voice-based applications easily, which can be extended for use in **chatbots, accessibility tools, educational apps, and voice assistants**.

---

## 🚀 Features

✅ Converts user input text into speech
✅ Saves audio as an MP3 file
✅ Plays the generated speech automatically
✅ Simple and easy to use
✅ Uses Google’s powerful Text-to-Speech API

---

## 🧠 Technologies Used

* **Python 3.x**
* **gTTS (Google Text-to-Speech)**
* **IPython.display** (for audio playback in notebooks)

---

## 🛠️ Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/text-to-speech-python.git
   cd text-to-speech-python
   ```

2. **Install the required library**

   ```bash
   pip install gtts
   ```

3. **(Optional for Jupyter Notebook users)**

   ```bash
   pip install ipython
   ```

---

## 💻 Usage

1. Run the Python script:

   ```bash
   python tts.py
   ```

2. Enter any sentence when prompted.

3. The program will generate and play an audio file named **speak.mp3** containing the spoken version of your input.

---

## 🧩 Example Code

```python
from gtts import gTTS
from IPython.display import Audio, display

# Take input from user
text = input("Enter a sentence: ")

# Convert text to speech
tts = gTTS(text=text, lang='en')

# Save the audio file
tts.save("speak.mp3")

# Play the audio
display(Audio("speak.mp3", autoplay=True))
```

---

## 🎯 Conclusion

This project provides a simple yet powerful example of how **speech synthesis** can be achieved using Python. It can serve as a foundation for more advanced voice applications such as **AI chatbots, narration tools, or language learning platforms**. With minimal setup and code, you can bring your text to life using Google’s Text-to-Speech technology.

---

## 📂 Project Structure

```
text-to-speech-python/
│
├── tts.py               # Main Python script
├── speak.mp3            # Generated audio file (auto-created)
└── README.md            # Project documentation

