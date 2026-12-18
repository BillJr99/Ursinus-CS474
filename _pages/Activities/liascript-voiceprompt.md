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

Adapted from Dr. Alvin Grissom's 2020 HCI course.

<details><summary>Speaker notes</summary>

Today is our first look at one modality. Eye tracking comes next class, and the programming assignment asks you to build one of these. Keep one question in mind all day: when you cannot see the interface, how do you know what you are allowed to say?

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Read the code | Compare two versions of a listen-and-speak program |
| Adapt it | Decide how the code would fit a text program you wrote before |
| Accessibility | List what could go wrong and how to fix it |
| Try It | Build a voice activity detector in a notebook |

**Do:** Sit with your team and choose a Presenter who will report out to the class. Everyone answers each question alone first, then compares.

<details><summary>Speaker notes</summary>

Think on your own for a minute before you talk. Then compare, and let the Presenter carry the group's answer, including where you disagreed. Disagreements are the interesting part.

</details>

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

Walk through the loop with them: listen, convert audio to text, speak it. The comments in the code ask some of the same questions I do, so let teams find them before we discuss.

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

**Do:** Write one sentence about which version you would use if the program also had to draw a screen.

<details><summary>Speaker notes</summary>

Let teams find the difference on their own. If they are stuck, ask who is in charge of the waiting in each version.

</details>

## Adapting the Code

**Discuss:** How might you adapt this code for use in a text-based program you've written in the past?

**Discuss:** How might you indicate to a user that it is time to input a certain value, and indicate what kinds of values are permissible?

**Do:** Pick one program you wrote earlier. Write the prompt your program would speak for its first input.

<details><summary>Speaker notes</summary>

Here is where signifiers come back. On a screen, a text box shows where to type. A voice program has only what it says out loud, so the prompt itself has to tell the user it is their turn and what is allowed.

</details>

## Challenges and Other Modalities

**Discuss:** What challenges might you anticipate when using a voice approach, particularly with respect to accessibility, and how might you address them?

**Discuss:** How do you enable the user to provide input and to understand output at the right time?

**Discuss:** What other modalities can you think of?

**Do:** On a sheet of paper, list three modalities and one user each might include or leave out.

<details><summary>Speaker notes</summary>

Voice helps some users and shuts out others, so push the teams to name both. Collect modalities on the board. We will pick up eye tracking next.

</details>

## Try It: How Machines "Hear"

Before a voice assistant can recognize words, it must decide whether anyone is speaking at all. This notebook builds a tiny voice activity detector on synthetic audio, so you need no microphone. You compute short-time energy and zero-crossing rate, pick thresholds and read a spectrogram. It connects to the `pause_threshold` and timeout choices in the code above.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/voice_audio_features.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-4) [cell 5](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-voice-audio-features-5) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/voice_audio_features.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and change one threshold. Write down what changed.

<details><summary>Speaker notes</summary>

A threshold is a guess about what counts as speech. Too low and the program hears the room. Too high and it misses a quiet voice. You will face this exact trade-off in the assignment.

</details>

## Explore Further

- [Amazon - Alexa Design Guide](https://developer.amazon.com/en-US/docs/alexa/alexa-design/get-started.html) - a style guide for voice design. Skim the prompt and error-handling sections and notice how many rules exist to make up for missing visual signifiers.
- [Nielsen Norman Group - Voice First: Designing Conversations](https://www.nngroup.com/articles/voice-first/) - how usability heuristics carry over to voice-only interfaces, and where they fail.

<details><summary>Speaker notes</summary>

Both are optional. If you read one, read the Alexa guide's error-handling section, because it is the most concrete.

</details>
