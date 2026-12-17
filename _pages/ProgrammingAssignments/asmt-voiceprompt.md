---
layout: assignment
permalink: /Assignments/Programming/VoicePrompt
title: "CS474: Human Computer Interaction - Voice Prompts"


info:
  coursenum: CS474
  points: 100
  goals:
    - To write a program that uses voice prompts for engagement
    - To consider the affordances and signifiers necessary to implement a voice system
    - To consider and mitigate the accessibility challenges when combining voice and text interaction    
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan: conversation flowchart"
        one: "No flowchart or plan yet."
        two: "A flowchart with prompts but without the error paths, or a plan with no tests described."
        three: "A flowchart with every prompt, expected answer and recovery path, and the problem you chose."
      - description: "Working start: pipeline"
        one: "The class example does not run on your machine."
        two: "The class example runs, or your logic runs with the keyboard stub, but not both."
        three: "The unmodified class example hears and repeats you, and your core logic runs on a simple case."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question is asked, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted after the draft deadline closed, or not submitted."
        two: "Submitted 1 or more days late, so the late penalty applies."
        three: "Submitted on or before the due date and time."
      - description: "Documentation and submission logistics"
        one: "No README or notes, or the draft is not where the directions say to put it."
        two: "Notes are included but do not say how to run what exists so far, or one link or file does not open."
        three: "A README or note says how to run what exists so far; the draft is submitted once, in the right place, and opens."
      - description: "Files, organization and naming"
        one: "Files are missing or unlabeled, or the folder holds build output, caches or secrets."
        two: "Files are present but some are extra, hard to find, or named so that no one can tell what they hold."
        three: "Only the needed files are included, in a clear layout, with names the assignment specifies and otherwise a consistent convention of your choosing."
  rubric:
    - weight: 6
      description: "Voice-only interaction"
      preemerging: "The program requires the keyboard, mouse or screen to operate, or it does not run."
      beginning: "The program mostly works by voice, but the user must read the screen or type at one or more steps."
      progressing: "The task can be finished by voice, but the user is helped by on-screen text at one step."
      proficient: "The full task is finished by speech alone: no text on screen is needed to operate the program, and the finished program does not use the keyboard stub."
    - weight: 6
      description: "Ready cues and concise prompts"
      preemerging: "The user cannot tell when to speak or what to say."
      beginning: "Some prompts exist, but they are long, unclear, or do not say when the program is listening."
      progressing: "Most prompts say when to speak and what kind of answer is expected; one or two are unclear."
      proficient: "Every prompt is short, says what kind of answer is expected, and a clear cue tells the user when the program is ready for a response."
    - weight: 7
      description: "Recognition errors and confirmation"
      preemerging: "A recognition failure crashes the program or is silently ignored."
      beginning: "Some of the three recognition exceptions are caught, but the program does not re-prompt or confirm."
      progressing: "Unrecognized speech is caught and re-prompted; confirmation of what was heard is missing at one or more steps."
      proficient: "Unknown speech, request errors and silence are each caught and re-prompted, and the program confirms what it heard (especially at low confidence) before acting."
    - weight: 5
      description: "Self-prompt pickup and listening delays"
      preemerging: "The program hears its own prompts as user input and no listening settings are chosen."
      beginning: "A delay or setting is used, but it is not explained and the program still misfires on its own speech."
      progressing: "The program avoids hearing its own prompts and sets listening thresholds, with limited explanation of the chosen values."
      proficient: "The program does not respond to its own prompts, the pause threshold and timeout fit the expected answer length, and the report explains how you chose them."
    - weight: 14
      description: "Algorithm implementation: chosen problem"
      preemerging: "The common-time finder or the room maze fails on the test inputs, or the program does not run."
      beginning: "The chosen problem works for some test inputs but fails on one or more minor cases (for example, no common time, a dead-end room)."
      progressing: "The chosen problem is solved on the given test inputs, but would fail in a general case (for example, a larger group or a longer maze)."
      proficient: "The scheduling solution reads the availabilities file and finds a common time (or reports that none exists), or the maze uses a dictionary of connected rooms with conflicts and treasure, and it works on the test inputs and general cases."
    - weight: 4
      description: "Reusable ask and confirm helpers"
      preemerging: "The recognizer is called directly throughout the application logic."
      beginning: "A helper exists, but some parts of the program still call the recognizer directly."
      progressing: "An ask helper wraps speaking, listening and error handling; confirmation is repeated by hand in places."
      proficient: "Application logic calls only an ask helper and a confirm helper, which wrap speaking, listening, error handling and re-prompting."
    - weight: 4
      description: "Conversation flowchart"
      preemerging: "No flowchart is included."
      beginning: "A flowchart is included, but it lacks the prompts or the misrecognition paths."
      progressing: "A flowchart shows the prompts and expected answers, but not what happens on a misrecognition at each step."
      proficient: "A flowchart in the report shows every prompt, each expected response class and what happens on a misrecognition at each step."
    - weight: 5
      description: "Design report: initial design and rationale"
      preemerging: "No design report is included."
      beginning: "A design report exists but describes the program only, with no reasons for the design choices."
      progressing: "The report describes the initial design and gives a reason for most choices, but is not in academic journal format or is missing the flowchart or figures."
      proficient: "A LaTeX report in academic journal format describes the initial design and the rationale for each major choice, with the flowchart or figures the assignment calls for."
    - weight: 5
      description: "Design report: stakeholder evaluation"
      preemerging: "No stakeholder testing is reported."
      beginning: "One tester is mentioned, but what they did and said is not recorded."
      progressing: "At least one outside tester's session is documented, including what they did, where they struggled and what they said."
      proficient: "Sessions with several stakeholders are documented, with what each did, where they struggled, what they said afterward, and what you concluded."
    - weight: 4
      description: "Design report: revisions from feedback"
      preemerging: "No revisions are described."
      beginning: "A change is mentioned but is not tied to any tester feedback."
      progressing: "At least one revision is described and tied to a specific observation or comment from a tester."
      proficient: "Each revision is tied to a specific observation or comment, with before and after descriptions and what you would still change."
    - weight: 6
      description: "Code quality and style guide"
      preemerging: "Code structure is absent or departs significantly from the style guide, with no functions or one long block."
      beginning: "Code is split into some functions, but with minor departures from the style guide or repeated code that hurts readability."
      progressing: "Code is organized into well-named functions and mostly follows the style guide, with a few lapses."
      proficient: "Code is organized into small functions with one job each, no repeated code, and follows the style guide throughout."
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted 5 or more days late, or not accepted because the deadline closed 10 days after the due date."
      beginning: "Submitted 2 to 4 days late, so the 10% per day late penalty applies for each day."
      progressing: "Submitted 1 day late, so one 10% late penalty applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing was submitted in the place the directions give, or the link or upload does not open."
      beginning: "Submitted in the right place, but the grader had to work around a problem: a broken link, a second copy, the wrong file type, or the wrong folder."
      progressing: "Submitted once in the right place and format, with one small slip, such as one link that asks for a login or one file in the wrong format."
      proficient: "Submitted once, in the place and format the directions give (the course repository or Canvas upload), with the code, README and report PDF together; every link opens without a login request; the author (or every team member) is named."
    - weight: 5
      description: "Documentation"
      preemerging: "No README and few or no comments in the code."
      beginning: "A README or write-up exists but leaves out how to install and run the work, or the comments only restate the code."
      progressing: "The documentation covers the problem you chose, how to install the dependencies, the exact command to run the program, and answers to every question the assignment asks with one gap, and comments or explanations are present at most non-obvious points."
      proficient: "The documentation covers the problem you chose, how to install the dependencies, the exact command to run the program, and answers to every question the assignment asks; comments and explanations say why, not just what; a grader can run or follow the work from the documentation alone."
    - weight: 3
      description: "All required files included"
      preemerging: "Two or more required items are missing, or they cannot be opened."
      beginning: "One required item is missing, or an item opens but is empty or unfinished."
      progressing: "Every required item is present, but one is hard to find or needs extra steps to open."
      proficient: "Every required item is present and opens: the program source, the README, the LaTeX design report as a PDF with its source, and any data or model files the program needs."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission includes build output, caches or virtual environments, large downloaded data, API keys or other credentials, or several old copies."
      beginning: "Several unneeded items: compiled files, cache folders, IDE or operating system files, or duplicate and old versions."
      progressing: "One or two stray items, such as a .DS_Store file, a __pycache__ folder, or a leftover test file."
      proficient: "Only the required items are included: no compiled files, caches, IDE or operating system files, virtual environments, large data, old copies, or secrets such as API keys."
    - weight: 3
      description: "Organization"
      preemerging: "Everything is in one unlabeled pile, with no folder structure and no way to tell one part of the work from another."
      beginning: "Some structure, but source code, data, report and README are mixed together, or the layout and formatting change from file to file."
      progressing: "A clear layout with one or two inconsistencies in folder structure or formatting."
      proficient: "A clear layout (source code, data, report and README each in an obvious place), the parts appear in a logical order, and formatting is consistent."
    - weight: 3
      description: "Naming"
      preemerging: "Names do not say what they hold, and any names the assignment specifies are ignored."
      beginning: "Some names follow what the assignment specifies, but many others do not say what they hold, or no convention is visible."
      progressing: "Names the assignment specifies are used; all other names follow a reasonable convention, with a few lapses."
      proficient: "Names the assignment specifies are used exactly; all other names follow a reasonable convention of your choosing, applied consistently, and say what each item is."
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  readings:
    - rtitle: "Modalities - Voice Prompt Activity"
      rlink: "../../Activities/VoicePrompt"
    - rtitle: "ReadSpeaker Debuts Voice User Interface Platform for Nintendo Switch"
      rlink: "https://voicebot.ai/2021/11/16/readspeaker-debuts-voice-user-interface-platform-for-nintendo-switch/"
      
tags:
  - modalities
  - voiceprompt
  
---
## Purpose, Task, and Criteria

**Purpose.**  This assignment builds three skills you will reuse all semester: designing for a modality with *no visual signifiers* (every affordance must be communicated in sound and timing), handling the inevitable errors of a probabilistic input channel gracefully, and running and documenting stakeholder tests of your own design.  These are the same skills your final project's design report will be graded on.

**Task.**  Choose one of the two problems below and implement it as a voice-only application in Python, using the speech recognition and text-to-speech example from the class activity as your starting point.  Accompany the program with a LaTeX design report documenting your design rationale and stakeholder testing.

**Criteria.**  Your work is assessed with the rubric above.  Concretely, a strong submission is one where a classmate who has never seen your program can complete the task by voice alone, and your report shows how testing changed your design.  The milestones at the end of this page describe what should be working at each checkpoint along the way.


In this assignment [[^1]], you will incorporate the [Speech Recognition for Voice Prompts](../../Activities/VoicePrompt) program we explored in class into a user application.  **Be sure to use the first version of this program, which does not run a thread in the background, so that you can continue interacting with the user after processing one iteration of speech**.  Specifically, you will write a program to solve one of two problems:

- Find a common time to meet with a group of people, given a text file containing their weekly availabilities
- Play a role-playing game in which users explore a maze of connected rooms (use a dictionary or hash table structure to manage your collection of rooms), encounter conflicts, and obtain treasure

Your solution should utilize only a voice modality.  In other words, no text should be displayed to the screen (or, if it is, it should not be relied upon by the user to operate the program).  Careful consideration should be given to the workflow of the use case: I suggest creating a flowchart prior to implementing your solution that describes what, how, and when you will obtain feedback from the user at each step in your program.  The goal is to create a seamless experience for the user without requiring a keyboard, mouse, or visual cues.  Specifically, there are a few considerations that you should keep in mind and document:

- How will you indicate to the user that you are ready for some kind of response?  What clear, consise prompts would you give to the user at particular points in the program?
- How will you handle speech recognition errors?  The library we are using allows for probabilistic translation, which you should use to try to automatically resolve ambiguities, but it would be good to re-prompt the user and verify information at each step (especially if the translation has a low confidence).
- The speech recognition software might pick up its own prompts during recognition: how might you address this?
- How should you configure the speech recognition library with appropriate delays to pick up your user's responses, given your expectation of the duration of their input?

I strongly recommend running your program with your classmates to obtain feedback.  Pay particular attention to the way in which they use the program, and look for "mistakes" that they make along the way.  Don't tell them anything, but consider instead that these "mistakes" may be ambiguities in your program that you can address.  Obtain feedback from them at the end, and document and consider it in any revisions you might make.

In addition to your implementation, be sure to include a LaTeX design report in academic journal format (you can use [Overleaf](https://www.overleaf.com/) for this purpose) that describes your initial design, rationale, stakeholder evaluation, and any subsequent revisions you made from your stakeholder input.

## Scrutinizing the Code Example

The code example to get started is reproduced below; however, it features several protocol issues that you will want to experiment with (among others!).  For example, should certain code be executing where it is to set various thresholds?  Should you be more judicious about catching exceptions so that the program does not quit over a trivial error?  How can you use the return values (and potential return values) of these functions to help determine what the user said?  How might you create a generic function to prompt the user in a natural way, and confirm their response every time?  How will you handle small mistakes in what you hear?  The goal is not to aim for perfection, but rather to experiment with many different ideas, to observe their results, and to document the process.

```python
        # https://github.com/acgrissom/courses/blob/master/2020-hci/hw1_voiceui.md
        # https://github.com/acgrissom/courses/blob/master/2020-hci/code/recognize_speech.py
        # on linux: sudo apt install portaudio19-dev libespeak-dev libespeak1
        # on mac: brew install portaudio
        # on linux/windows: pip3 install git+https://github.com/BillJr99/pyttsx3.git
        # on mac: pip3 install py3-tts (pip3 install pyobjc followed by pyttsx3 might also work)
        # pip3 install pyaudio speechrecognition disutils setuptools
        # alternatively: pip3 install pipwin pypiwin32 && python -m pipwin install pyaudio
        # Install Visual C++ Tools on Windows https://visualstudio.microsoft.com/visual-cpp-build-tools/
          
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

[^1]: Adapted from Dr. Alvin Grissom's 2020 HCI course

## Getting Started

Don't start by writing your application - start by making the pipeline work, then grow it:

1. **Run the class example unmodified.**  Get the microphone, recognizer, and text-to-speech working on your machine first (the install commands are in the comments at the top of the example).  Debugging your environment and your design at the same time is miserable; separate them.
2. **Sketch the conversation.**  Draw the flowchart of your whole interaction *before* coding it: every prompt the system speaks, every response class you expect, and what happens on a misrecognition at each step.  This flowchart becomes a figure in your design report.
3. **Wrap the messy parts in one function.**  Write a helper like `ask(prompt_text) -> str` that speaks the prompt, listens, handles the three exception types, and re-prompts on failure.  Add a `confirm(value) -> bool` helper next.  Your application logic should never call the recognizer directly.
4. **Build the logic with a keyboard stub.**  Temporarily implement `ask` with `input()` so you can build and test your scheduling or maze logic quickly; swap the voice implementation back in once the logic works.  (The finished program must be voice-only - the stub is scaffolding, not the product.)
5. **Test with a human early.**  Even a two-minute hallway test after Checkpoint 2 will reveal prompts that made sense only to you.

## Milestones

Pace yourself against these checkpoints; each is an observable state of your program, not a promise:

- **Checkpoint 1 (end of the first few days): the pipeline works.**  The unmodified class example runs on your machine: it hears you, prints what you said, and speaks it back.  You have chosen your problem and drafted your conversation flowchart.
- **Checkpoint 2 (roughly halfway): the application works, the voice layer works - separately.**  Your core logic (finding a common meeting time, or navigating the room graph) runs correctly with the keyboard stub, and your `ask`/`confirm` helpers work reliably in isolation, including re-prompting after a deliberate mumble.
- **Checkpoint 3 (several days before the deadline): end-to-end by voice.**  The full task can be completed without keyboard, mouse, or screen.  You have run at least one classmate through it, recorded what confused them, made at least one revision, and drafted the design report.  The remaining days are for polish, not construction.

## What to Turn In

- Naming: name files clearly and use the same convention throughout.
- Your program's source code (`.py` files), with comments that explain why, not just what.
- Any data file your program needs, such as the weekly availabilities text file for the scheduling problem.
- `README.md`: the problem you chose, how to install the dependencies, the exact command to run the program, and your answers to the questions on this page (how you signal that you are ready for a response, and how you handle recognition errors).
- Your design report as a PDF and its LaTeX source (`.tex` and any figures): your initial design and conversation flowchart, rationale, stakeholder evaluation, and revisions.
- Do not include: compiled files or `__pycache__` folders, virtual environments, IDE or operating system files (such as `.idea`, `.vscode` or `.DS_Store`), large downloaded data, old copies of your work, or API keys and other secrets. For a repository submission, add a `.gitignore` file that excludes these.
- Where to submit: submit through Canvas, as a link to your GitHub repository (make sure the link opens without a login request) or as one zip file. Submit once, and put your name at the top of the README and the report. This is an individual assignment unless your instructor tells you otherwise.
