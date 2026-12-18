<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-voiceprompt.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Modalities: Voice Prompts

Most programs talk to us through a keyboard and a screen. A voice interface changes what the user can see, what they can say and when they know it is their turn.

**By the end of today you can:**

- Name modalities other than keyboard and screen
- Run a program that listens and speaks
- Say which signifiers and affordances a voice program has, and which it lacks

Work in teams. Answer each question on your own first, then compare, and choose one person to report back.

Adapted from Dr. Alvin Grissom's 2020 HCI course.

## Version 1: Listen in a Loop

This program records from the microphone, turns speech into text, and speaks the text back. The setup commands are in the comments at the top.

```python
# hw1 voiceui (link no longer available)
# recognize_speech.py (link no longer available)
# on linux: sudo apt install portaudio19-dev libespeak-dev libespeak1
# on mac: brew install portaudio
# on linux/windows: pip3 install git+https://github.com/BillJr99/pyttsx3.git
# on mac: pip3 install py3-tts (pip3 install pyobjc followed by pyttsx3 might also work)
# pip3 install pyaudio speechrecognition disutils setuptools
# alternatively: pip3 install pipwin pypiwin32 && python -m pipwin install pyaudio
# Install Visual C++ Tools on Windows https://visualstudio.microsoft.com/downloads/

import speech_recognition as sr
import pyttsx3
import sys
import time

tts = pyttsx3.init() # pass 'dummy' to this constructor if this call fails due to a lack of voice drivers (but will disable speech)

def speak(tts, text):
    tts.say(text)
    tts.runAndWait()

def main():
    # get audio from the microphone                                                                       
    listener = sr.Recognizer()                                                                                   
    with sr.Microphone() as source:
        listener.adjust_for_ambient_noise(source) # used to detect silence to stop listening after a phrase is spoken
        while True:
            print("Listening.")
            speak(tts, "listening") # how do we prevent this from being spoken every time an exception is thrown?
            time.sleep(1) # used to prevent hearing any spoken text; what else could we do?
            user_input = None
            sys.stdout.write(">")
            #record audio
            listener.pause_threshold = 0.5 # how long, in seconds, to observe silence before processing what was heard
            audio = listener.listen(source, timeout=5) #, timeout = N throws an OSError after N seconds if nothing is heard.  can also call listen_in_background(source, callback) and specify a function callback that accepts the recognizer and the audio when data is heard via a thread
            try:
                #convert audio to text
                #user_input = listener.recognize_sphinx(audio) #requires PocketSphinx installation
                user_input = listener.recognize_google(audio, show_all = False) # set show_all to True to get a dictionary of all possible translations

                print(user_input)
                speak(tts, user_input)
            except sr.UnknownValueError:
                print("Could not understand audio")
            except sr.RequestError as e:
                print("Could not request results; {0}".format(e))
            except OSError:
                print("No speech detected")

            sys.stdout.write("\n")

if __name__ == "__main__":
    main()
```

**Discuss:** What does `time.sleep(1)` protect against? What else could we do instead?

**Do:** Find the line that decides how long silence must last before the program stops listening. What happens if you make it much shorter?

<details><summary>Speaker notes</summary>

Walk through the loop: listen, convert audio to text, speak it. Let teams find the questions in the code comments.

</details>

## Version 2: Listen in the Background

This version hands the audio to a function (a callback) whenever someone speaks, so the program is free to do other work.

```python
# hw1 voiceui (link no longer available)
# recognize_speech.py (link no longer available)
# on linux: sudo apt install portaudio19-dev libespeak-dev libespeak1
# on mac: brew install portaudio
# on linux/windows: pip3 install git+https://github.com/BillJr99/pyttsx3.git
# on mac: pip3 install py3-tts (pip3 install pyobjc followed by pyttsx3 might also work)
# pip3 install pyaudio speechrecognition disutils setuptools
# alternatively: pip3 install pipwin pypiwin32 && python -m pipwin install pyaudio
# Install Visual C++ Tools on Windows https://visualstudio.microsoft.com/downloads/

import speech_recognition as sr
import pyttsx3
import sys
import time

tts = pyttsx3.init() # pass 'dummy' to this constructor if this call fails due to a lack of voice drivers (but will disable speech)

def process_speech(listener, audio):  
    try:
        #convert audio to text
        #user_input = listener.recognize_sphinx(audio) #requires PocketSphinx installation
        user_input = listener.recognize_google(audio, show_all = False) # set show_all to True to get a dictionary of all possible translations

        print(user_input)
        speak(tts, user_input)

        sys.stdout.write("\n")
        sys.stdout.write(">")        
    except sr.UnknownValueError:
        print("Could not understand audio")
    except sr.RequestError as e:
        print("Could not request results; {0}".format(e))
    except OSError:
        print("No speech detected")

def speak(tts, text):
    tts.say(text)
    tts.runAndWait()

def main():
    # get audio from the microphone                                                                       
    listener = sr.Recognizer()
    with sr.Microphone() as source:
        listener.adjust_for_ambient_noise(source) # used to detect silence to stop listening after a phrase is spoken

    speak(tts, "listening") 
    print("Listening.")
    time.sleep(1) # used to prevent hearing any spoken text; what else could we do?

    sys.stdout.write("\n")
    sys.stdout.write(">")

    #record audio
    stop_listening = listener.listen_in_background(source, process_speech)

    # sleep and stop
    time.sleep(60)
    stop_listening(wait_for_stop=False)

if __name__ == "__main__":
    main()
```

**Discuss:** What is the difference between the two versions of this program?

## Adapting the Code

**Discuss:** How might you adapt this code for use in a text-based program you've written in the past?

**Discuss:** How might you indicate to a user that it is time to input a certain value, and indicate what kinds of values are permissible?

<details><summary>Speaker notes</summary>

Ask what a user would hear if they had no screen to look at.

</details>

## Challenges and Other Modalities

**Discuss:** What challenges might you anticipate when using a voice approach, particularly with respect to accessibility, and how might you address them?

**Discuss:** How do you enable the user to provide input and to understand output at the right time?

**Discuss:** What other modalities can you think of?

<details><summary>Speaker notes</summary>

Voice helps some users and shuts out others. Listen for both.

</details>

## Try It: How Machines "Hear"

Before a voice assistant can recognize words, it must decide whether anyone is speaking at all. This notebook builds a tiny voice activity detector on synthetic audio, so you need no microphone. You compute short-time energy and zero-crossing rate, pick thresholds and read a spectrogram. It connects to the `pause_threshold` and timeout choices in the code above.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/voice_audio_features.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-4) [cell 5](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-5) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/voice_audio_features.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and change one threshold. Write down what changed.

## Explore Further

- [Amazon - Alexa Design Guide](https://developer.amazon.com/en-US/docs/alexa/alexa-design/get-started.html) - a style guide for voice design. Skim the prompt and error-handling sections and notice how many rules exist to make up for missing visual signifiers.
- [Nielsen Norman Group - Voice First: Designing Conversations](https://www.nngroup.com/articles/voice-first/) - how usability heuristics carry over to voice-only interfaces, and where they fail.
