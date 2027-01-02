---
layout: assignment
permalink: /Assignments/Programming/EyeTracking
title: "CS474: Human Computer Interaction - Eye Tracking"


info:
  coursenum: CS474
  points: 100
  purpose: "Eye tracking is noisy and sensitive to calibration, and that makes it a good teacher. You will design feedback loops, so the user can tell the system sees their gaze. You will choose and tune thresholds. And you will test your design on real people and write down what you learn, as in every assignment this term. Gaze interfaces are also real assistive technology, so this is accessibility engineering, not a demo."
  goals:
    - To write a program that uses eye tracking for engagement
    - To consider the affordances and signifiers necessary to implement a voice system
    - To consider and mitigate the accessibility challenges when integrating eye tracking for accessibility   
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan: screen layout and flowchart"
        one: "No layout or flowchart yet."
        two: "A layout or flowchart with gaps: it does not show the feedback to the user."
        three: "A sketched screen layout and flowchart showing each prompt, gaze action and feedback, and the problem you chose."
      - description: "Working start: gaze detection"
        one: "The class example does not run on your machine."
        two: "The example runs and shows eye contours, but you have not logged gaze readings."
        three: "The example runs, gaze readings are logged while you look in each direction, and you can show regions being detected."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question is asked, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
      - description: "Documentation and submission logistics"
        one: "No README or notes, or the draft is not where the directions say to put it."
        two: "Notes are included but do not say how to run what exists so far, or one link or file does not open."
        three: "A README or note says how to run what exists so far; the draft is submitted once, in the right place, and opens."
      - description: "Files, organization and naming"
        one: "Files are missing or unlabeled, or the folder holds build output, caches or secrets."
        two: "Files are present but some are extra, hard to find, or named so that no one can tell what they hold."
        three: "Only the needed files are included, with each part in its own folder or file, and with the names the assignment specifies or otherwise one convention of your choosing."
  rubric:
    - weight: 7
      description: "Eye-only operation"
      preemerging: "The program needs the keyboard or mouse, or it does not run."
      beginning: "Most of the program uses gaze, but the keyboard or mouse is needed at one or more steps."
      progressing: "The task is finished by gaze alone, except for starting or quitting the program."
      proficient: "The full task is finished by eye movement alone: no keyboard or mouse is used after the program starts."
    - weight: 9
      description: "Gaze regions and tuned thresholds"
      preemerging: "The gaze position is not mapped to anything on screen."
      beginning: "Gaze is mapped to regions, but readings jitter so much that the region changes without a real gaze shift."
      progressing: "Gaze is mapped to a small set of regions (for example 2x2) and mostly works for you, with thresholds that are not explained."
      proficient: "Gaze measurements map reliably to screen regions, thresholds are chosen from logged readings of real versus jitter movement, and the detected region is displayed on screen."
    - weight: 7
      description: "Dwell-time selection with visible cue"
      preemerging: "A selection triggers on any glance, or cannot be triggered."
      beginning: "A selection requires a sustained gaze, but the user gets no sign that it is registering."
      progressing: "A dwell time prevents stray selections and a cue is shown, but the cue is unclear or the dwell time is poorly tuned."
      proficient: "A selection requires a sustained gaze of about 1 to 2 seconds, a visible progress cue shows it registering, and it triggers on purpose and only on purpose in testing."
    - weight: 6
      description: "Ready cues and feedback on correctness"
      preemerging: "The user cannot tell when to look or whether the program registered them."
      beginning: "Some prompts exist but the user is not told whether a selection was right or wrong."
      progressing: "Prompts say where to look, and correctness is shown for most selections."
      proficient: "Every step shows where and when to look, and each selection is confirmed as correct or incorrect on screen or by speech."
    - weight: 12
      description: "Application logic: chosen problem"
      preemerging: "The dictation program or color game fails on the test inputs, or does not run."
      beginning: "The chosen problem works for part of the task but fails on one or more minor cases."
      progressing: "The chosen problem works on the given test inputs but would fail in a general case."
      proficient: "Dictation: words are selected by gaze, a dictionary offers likely next words, and a punctuation mark ends the sentence and reads it aloud. Color game: each word is shown in a different color except one match, and points fall as the time to fixate on the match grows."
    - weight: 4
      description: "Exploration of gaze detection approaches"
      preemerging: "No gaze approach is explained."
      beginning: "One approach is used with no discussion of how well it works."
      progressing: "Eye center movement or contour brightness is used, with limited discussion of what was tried."
      proficient: "The report compares what you tried (eye center movement, contour brightness, or your own) and records what worked and what did not."
    - weight: 3
      description: "Interaction flowchart"
      preemerging: "No flowchart is included."
      beginning: "A flowchart is included, but it omits prompts or feedback steps."
      progressing: "A flowchart shows the prompts and responses, but not the misdetection paths."
      proficient: "A flowchart in the report shows what the user sees and does at each step, including what happens on a misdetection."
    - weight: 4
      description: "Design report: initial design and rationale"
      preemerging: "No design report is included."
      beginning: "A design report exists but describes the program only, with no reasons for the design choices."
      progressing: "The report describes the initial design and gives a reason for most choices, but is not in academic journal format or is missing the flowchart or figures."
      proficient: "A LaTeX report in academic journal format describes the initial design and the rationale for each major choice, with the flowchart or figures the assignment calls for."
    - weight: 4
      description: "Design report: stakeholder evaluation"
      preemerging: "No stakeholder testing is reported."
      beginning: "One tester is mentioned, but what they did and said is not recorded."
      progressing: "At least one outside tester's session is documented, including what they did, where they struggled and what they said."
      proficient: "Sessions with two or more stakeholders are documented, including what each did, where they struggled, what they said afterward, and what you concluded."
    - weight: 3
      description: "Design report: revisions from feedback"
      preemerging: "No revisions are described."
      beginning: "A change is mentioned but is not tied to any tester feedback."
      progressing: "At least one revision is described and tied to a specific observation or comment from a tester."
      proficient: "Each revision is tied to a specific observation or comment, with before and after descriptions and what you would still change."
    - weight: 6
      description: "Code quality and style guide"
      preemerging: "Code structure is absent or departs widely from the style guide, with no functions or one long block."
      beginning: "Code is split into a few functions, but it departs from the style guide in places or repeats code."
      progressing: "Code is split into functions whose names say what they do, and it mostly follows the style guide, with a few lapses."
      proficient: "Code is organized into small functions with one job each, no repeated code, and follows the style guide throughout."
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing was submitted in the place the directions give, or the link or upload does not open."
      beginning: "Submitted in the right place, but a problem forced extra work: a broken link, a second copy, the wrong file type, or the wrong folder."
      progressing: "Submitted once in the right place and format, with one small slip, such as one link that asks for a login or one file in the wrong format."
      proficient: "Submitted once, in the place and format the directions give (the course repository or Canvas upload), with the code, README and report PDF together. Every link opens (for the repository, check that I am a collaborator, so I can open it), and the work names its author (or every team member)."
    - weight: 5
      description: "Documented"
      preemerging: "No README and few or no comments in the code."
      beginning: "A README or write-up exists but leaves out how to install and run the work, or the comments only restate the code."
      progressing: "The documentation covers the problem you chose, how to install the dependencies, the exact command to run the program, and answers to every question the assignment asks with one gap, and comments or explanations explain most non-obvious points."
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
      beginning: "Three or more unneeded items: compiled files, cache folders, IDE or operating system files, or duplicate and old versions."
      progressing: "One or two stray items, such as a .DS_Store file, a __pycache__ folder, or a leftover test file."
      proficient: "Only the required items are included: no compiled files, caches, IDE or operating system files, virtual environments, large data, old copies, or secrets such as API keys."
    - weight: 3
      description: "Well organized"
      preemerging: "All files are in one folder, and the grader cannot tell which file is which part of the work."
      beginning: "Folders exist, but source code, data, report and README are mixed together, or formatting differs from file to file."
      progressing: "Each part has its own place, with one or two slips in folder structure or formatting."
      proficient: "source code, data, report and README each have their own folder or file, the README says where each one is, and formatting is the same throughout."
    - weight: 3
      description: "Properly named"
      preemerging: "Names do not say what they hold, and the names the assignment specifies are ignored."
      beginning: "Some names follow the assignment, but many others do not say what they hold, or a reader cannot see any convention."
      progressing: "You use the names the assignment specifies; other names follow one convention of your choosing, with a few lapses."
      proficient: "You use the names the assignment specifies exactly; every other name follows one convention of your choosing, applied the same way throughout, and says what the item is."
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  readings:
    - rtitle: "Modalities - Eye Tracking Activity"
      rlink: "../../Activities/EyeTracking"
    - rlink: "https://medium.com/@stepanfilonov/tracking-your-eyes-with-python-3952e66194a6"
      rtitle: "Filonov, S. - Tracking your eyes with Python"
    - rlink: "https://web.archive.org/web/20230618225803/https://towardsdatascience.com/real-time-eye-tracking-using-opencv-and-dlib-b504ca724ac6"
      rtitle: "Argawal, V. - Real-time eye tracking using OpenCV and Dlib"
    - rtitle: "What is eye tracking"
      rlink: "https://us.tobiidynavox.com/pages/what-is-eye-tracking"
tags:
  - modalities
  - eyetracking
  
---
## What to Do

Pick one of the two problems below and build it in Python with the OpenCV and dlib eye tracking example from the class activity. It runs on eye movement alone, with no keyboard or mouse, and comes with a LaTeX design report on your design and your stakeholder testing.

Start from [the Eye Tracking]({{ site.baseurl }}/Activities/EyeTracking) program we explored in class. Then solve one of these:

- **Message dictation.** Show words on the screen and let the user pick one by looking at it for a moment. From the word they pick, use a dictionary to choose words that could follow it. When they look at a punctuation mark, such as a period, the sentence ends and is read aloud.
- **A color-word game.** Show words that name colors, each printed in a different color than its text (the word RED in blue, for example), with one exception where they match. Award points inversely to how long the user took to fixate on the matching word.

Your solution runs on eye tracking alone. Do not use the keyboard or mouse, but you may show information on the screen.

Draw a flowchart before you write code. It should show what, how, and when you get feedback from the user at each step. The goal is a smooth experience with no keyboard or mouse. Keep these questions in mind and answer them in your report:

- How do you tell the user you are ready for a response? What clear, short prompts will you give at each point?
- How do you show that a choice was right or wrong? How do you confirm their action?

Run the program with classmates before you polish it. Watch how they use it. When they stumble, do not rescue them: the stumble is often an ambiguity in your design, and it is the best feedback you will get. Ask what they thought at the end, and fold it into your revisions.

Your LaTeX report goes in academic journal format; [Overleaf](https://www.overleaf.com/) is fine for writing it. Cover your initial design and why you made each choice, what your stakeholders did and said, and what you revised afterward.

## Analyzing Eye Movements

There are a few possible approaches to detecting eye movements using the example we considered in class (reproduced below from [https://gist.githubusercontent.com/vardanagarwal/6e0d62f244d9d3280379689499bf990c/raw/7505fedc8cfaefbc8f26d8b6f506e2c66e2873ec/eye_tracking.py](https://gist.githubusercontent.com/vardanagarwal/6e0d62f244d9d3280379689499bf990c/raw/7505fedc8cfaefbc8f26d8b6f506e2c66e2873ec/eye_tracking.py)):

The example needs a webcam and the `shape_68.dat` landmark model. Download [shape_predictor_68_face_landmarks.dat.bz2](http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2), decompress it, and save it as `shape_68.dat`. [dlib's model page](https://github.com/davisking/dlib-models) says it was trained on the iBUG 300-W photos, whose license excludes commercial use, so keep it to course work.

```python
import cv2
import dlib
import numpy as np

def shape_to_np(shape, dtype="int"):
	# initialize the list of (x, y)-coordinates
	coords = np.zeros((68, 2), dtype=dtype)
	# loop over the 68 facial landmarks and convert them
	# to a 2-tuple of (x, y)-coordinates
	for i in range(0, 68):
		coords[i] = (shape.part(i).x, shape.part(i).y)
	# return the list of (x, y)-coordinates
	return coords

def eye_on_mask(mask, side):
    points = [shape[i] for i in side]
    points = np.array(points, dtype=np.int32)
    mask = cv2.fillConvexPoly(mask, points, 255)
    return mask

def contouring(thresh, mid, img, right=False):
    cnts, _ = cv2.findContours(thresh, cv2.RETR_EXTERNAL,cv2.CHAIN_APPROX_NONE)
    try:
        cnt = max(cnts, key = cv2.contourArea)
        M = cv2.moments(cnt)
        cx = int(M['m10']/M['m00'])
        cy = int(M['m01']/M['m00'])
        if right:
            cx += mid
        cv2.circle(img, (cx, cy), 4, (0, 0, 255), 2)
    except:
        pass

detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor('shape_68.dat')

left = [36, 37, 38, 39, 40, 41]
right = [42, 43, 44, 45, 46, 47]

cap = cv2.VideoCapture(0)
ret, img = cap.read()
thresh = img.copy()

cv2.namedWindow('image')
kernel = np.ones((9, 9), np.uint8)

def nothing(x):
    pass
cv2.createTrackbar('threshold', 'image', 0, 255, nothing)

while(True):
    ret, img = cap.read()
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    rects = detector(gray, 1)
    for rect in rects:
        shape = predictor(gray, rect)
        shape = shape_to_np(shape)
        mask = np.zeros(img.shape[:2], dtype=np.uint8)
        mask = eye_on_mask(mask, left)
        mask = eye_on_mask(mask, right)
        mask = cv2.dilate(mask, kernel, 5)
        eyes = cv2.bitwise_and(img, img, mask=mask)
        mask = (eyes == [0, 0, 0]).all(axis=2)
        eyes[mask] = [255, 255, 255]
        mid = (shape[42][0] + shape[39][0]) // 2
        eyes_gray = cv2.cvtColor(eyes, cv2.COLOR_BGR2GRAY)
        threshold = cv2.getTrackbarPos('threshold', 'image')
        _, thresh = cv2.threshold(eyes_gray, threshold, 255, cv2.THRESH_BINARY)
        thresh = cv2.erode(thresh, None, iterations=2) #1
        thresh = cv2.dilate(thresh, None, iterations=4) #2
        thresh = cv2.medianBlur(thresh, 3) #3
        thresh = cv2.bitwise_not(thresh)
        contouring(thresh[:, 0:mid], mid, img)
        contouring(thresh[:, mid:], mid, img, True)
        # for (x, y) in shape[36:48]:
        #     cv2.circle(img, (x, y), 2, (255, 0, 0), -1)
    # show the image with the face detections + facial landmarks
    cv2.imshow('eyes', img)
    cv2.imshow("image", thresh)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
    
cap.release()
cv2.destroyAllWindows()
```

### Tracing Eye Center Movement over Time

You can call the function below (an excerpt) from your processing loop, which will return an array of numbers representing the x and y coordinate of the detected center of the eye gaze.  This gaze is defined as the mean of the predicted left and right eye positions.

You could store this value in each iteration, and compare it to the value you observed in the prior iteration.  If the x or y coordinate has increased or decreased, you can infer that the eye gaze has moved up or down the screen.  You might play with the thresholds by which these values have changed: for example, you wouldn't want to decide that the eye has moved up the screen if the pixel value changed by 1 or 2.  You can experiment with a threshold value for this purpose.

Your predictions won't be perfect, so don't expect perfection!  Rather, experiment with different possibilities and document what you find.

```python
def get_eye_center(shape, left, right):
    # Calculate the center of the left eye
    left_eye_center = np.mean(shape[left], axis=0).astype(int)
    # Calculate the center of the right eye
    right_eye_center = np.mean(shape[right], axis=0).astype(int)
    # Calculate the midpoint between the two eyes
    eye_center = ((left_eye_center[0] + right_eye_center[0]) // 2, 
                  (left_eye_center[1] + right_eye_center[1]) // 2)
    return eye_center # [0] is x coordinate, [1] is y coordinate
```    

### Measuring Relative Eye Contour Brightness

Another approach is to compare the detected eye brightness on the left side of the eye versus the right side (and the top versus the bottom).  The briger portion of the eye indicates that more of that part of the eye was detected and visible, and thus you are looking in the opposite direction.  Here is a function (an excerpt) you can call from your loop to do this:

```python
def analyze_gaze_direction(eye_region):
    # Split the eye region into left and right for horizontal analysis
    h, w = eye_region.shape[:2]
    left_side = eye_region[:, 0:w//2]
    right_side = eye_region[:, w//2:]
    
    # Split the eye region into upper and lower for vertical analysis
    upper_side = eye_region[0:h//2, :]
    lower_side = eye_region[h//2:, :]
    
    # Calculate the average brightness of each section
    left_brightness = np.mean(left_side)
    right_brightness = np.mean(right_side)
    upper_brightness = np.mean(upper_side)
    lower_brightness = np.mean(lower_side)
    
    # Determine the horizontal direction based on brightness
    horizontal_direction = "left" if left_brightness > right_brightness else "right"
    
    # Determine the vertical direction based on brightness
    vertical_direction = "up" if upper_brightness > lower_brightness else "down"
    
    print(f"Looking {vertical_direction} and {horizontal_direction}")

    return vertical_direction, horizontal_direction
```

You can pass `eyes` or `eyes_grey` to this function for the color or greyscale contours, respectively..  You could use either or both of these in tandem, or something else entirely!  Experimentation is the important thing here.

## Mirroring your Webcam

If (and only if) you need to mirror your webcam horizontally using OpenCV, you can add this line (an excerpt):

```python
img = cv2.flip(img, 1) # 1 = flip horizontally
```

after:

```python
ret, img = cap.read()
```

The second parameter to `flip` indicates how to flip:

- 0: Flips around the x-axis (vertical flip).
- positive: Flips around the y-axis (horizontal flip).
- negative: Flips around both axes.

## Printing Words to the Screen

You can display words on the screen using OpenCV with the following code (an excerpt).  You can make this into a function and call it from your processing loop (perhaps before you check the eye position):

```python
#texts = ["BLUE", "RED"]
#colors = [(255, 0, 0), (0, 0, 255)] - green, blue, red
#positions = [(x,y), (x,y)]
#img is the canvas you want to draw on, or omit for a new window
def draw_word(texts, colors, positions, img=None):
    if not (img is None):  
        canvas = img
    else:
        # Create a blank canvas (image) of size 800x600 with 3 channels (RGB), filled with black (0)
        canvas = np.zeros((600, 800, 3), dtype="uint8")
 
    # Text properties
    font = cv2.FONT_HERSHEY_SIMPLEX  # Font type
    font_scale = 1.5  # Font scale (size)
    thickness = 3  # Thickness of the text
 
    # Color and location
    ##text = "Hello world"
    ##color = (0, 255, 0)  # Text color in BGR (green)
    ##position = (50, 300)  # Bottom-left corner of the text in the canvas
 
    for i in range(len(texts)):
        # Draw
        cv2.putText(canvas, texts[i], positions[i], font, font_scale, colors[i], thickness)
 
    # Show
    if img is None:
        cv2.imshow("Canvas with Text", canvas)
```

If you are timing eye movements to a certain location, you can use `time.time()` after importing the `time` package to take the time before displaying the window to the time your processing loop detects the presence of the eyes in that quadrant, or you can time this manually.

## Getting Started

Eye tracking has more moving parts than the voice assignment, so stage your work deliberately:

1. **Run the class example unmodified.**  Confirm the webcam opens, the 68-point face landmarks are found, and the eye contours render.  You will need the `shape_68.dat` model file (download [shape_predictor_68_face_landmarks.dat.bz2](http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2), decompress it and save it as `shape_68.dat`) and a working `dlib` install (see the activity page for build prerequisites) - solve this before writing any code of your own.
2. **Log before you interpret.**  Print `get_eye_center(...)` values (or the brightness readings from `analyze_gaze_direction`) to the console while you deliberately look left, right, up, and down.  Watch the numbers: how noisy are they?  How big is a *real* gaze shift compared to jitter?  This tells you your thresholds.
3. **Classify screen regions, not pixels.**  Divide the screen into a small number of regions (2x2 is plenty to start).  Write a function that maps your gaze measurements to a region, and display the currently-detected region on screen so you can see what the system thinks in real time - this display is also the beginning of your user feedback design.
4. **Add dwell-time selection.**  A selection should require the gaze to stay in a region for a sustained period (say 1-2 seconds), with a visible progress cue, or you will trigger on every stray glance (the "Midas touch" problem).
5. **Only then build the application** (dictation or the color-match game) on top of your working region-selection layer.

## Milestones

- **Checkpoint 1 (end of the first few days): detection works.**  The unmodified example runs; you can see eye contours and log gaze measurements while looking around.  You have chosen your problem and sketched the screen layout and interaction flowchart.
- **Checkpoint 2 (roughly halfway): region selection works.**  The system reliably distinguishes gaze among your screen regions with your tuned thresholds, shows the user which region it currently detects, and dwell-based selection triggers on purpose - and only on purpose - in your own testing.
- **Checkpoint 3 (several days before the deadline): the application works end-to-end.**  A full round of your game or a full dictated sentence can be completed by eyes alone.  You have run at least one classmate through it (expect their calibration to differ from yours!), documented what you observed, made at least one revision, and drafted the design report.

## What to Turn In

- Naming: name files clearly and use the same convention throughout.
- Your program's source code (`.py` files), with comments that explain why, not just what.
- Any small data file your program needs, such as the word list for the dictation problem. Do not include the large `shape_68.dat` landmark model: say in the README that you downloaded `shape_predictor_68_face_landmarks.dat.bz2` from dlib, decompressed it and saved it as `shape_68.dat`.
- `README.md`: the problem you chose, how to install the dependencies (including `dlib`), the exact command to run the program, and your answers to the questions on this page (how you signal readiness for a response and how you indicate correctness).
- Your design report as a PDF and its LaTeX source (`.tex` and any figures): your initial design and flowchart, rationale, stakeholder evaluation (including your tester's session), and revisions.
- Do not include: compiled files or `__pycache__` folders, virtual environments, IDE or operating system files (such as `.idea`, `.vscode` or `.DS_Store`), large downloaded data, old copies of your work, or API keys and other secrets. For a repository submission, add a `.gitignore` file that excludes these.
- Where to submit: submit through Canvas, as a link to your GitHub repository (check that I am a collaborator, so I can open it) or as one zip file. Submit once, and put your name at the top of the README and the report. This is an individual assignment unless your instructor tells you otherwise.

## How It Is Graded

The rubric at the bottom of this page lists every item. Each row has four levels, and the Proficient column describes full credit. The first-draft rubric, if there is one, scores the draft on its own. Read the Proficient column before you start, and again before you submit.

## Self-Check

Before you submit, check that:

- The program works with your eyes alone, with each gaze region and threshold tuned on more than one person.
- A dwell time selects an item, and a visible cue shows the progress.
- The user is told when to respond and whether the choice was right.
- The design report has your flowchart, your stakeholder results and what you changed.
- The files are named by one convention, and nothing extra (build files, secrets) is in the submission.
