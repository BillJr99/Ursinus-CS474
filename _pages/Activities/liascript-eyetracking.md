<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-eyetracking.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Modalities: Eye Tracking

An eye tracker tells a program where a person is looking. Today we see how that works, how to turn a stream of gaze points into something useful, and who it can help.

**By the end of today you can:**

- Name applications that benefit from eye tracking
- Explain a threshold-based detector and its calibration problem
- Turn gaze points into fixations and a heatmap
- Say which signifiers and affordances an eye-controlled application has

<details><summary>Speaker notes</summary>

Last class we used voice. Eye tracking has the same shape of problem: the user has no keyboard or mouse, so everything depends on what the program does with a noisy signal. The programming assignment builds on this.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Set up | Choose a tracking approach and install it |
| Applications | List who benefits, with disabled users in mind |
| Thresholds | Decide how a detector should calibrate and adapt |
| Try It | Detect fixations in a notebook and draw a heatmap |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Same routine as before: think alone, then compare. The Presenter reports where the team disagreed.

</details>

## Set Up an Eye Tracker

On Windows, install the [Visual Studio installer](https://visualstudio.microsoft.com/downloads/) and add the "Desktop Development for C++" module. Then run:

```bash
pip install cmake wheel dlib opencv-python face_recognition numpy
```

If that fails, build dlib from source:

```bash
git clone https://github.com/davisking/dlib.git && cd dlib && python setup.py install --user --no DLIB_GIF_SUPPORT
```

Two example programs are linked here:

- [Real-time eye tracking with OpenCV and dlib (gist)](https://gist.github.com/vardanagarwal/6e0d62f244d9d3280379689499bf990c)
- [Eye-Tracker track.py (No_GUI branch)](https://github.com/stepacool/Eye-Tracker/blob/No_GUI/track.py)

**Do:** Install one of them, or read its code, and find the line that decides whether an eye is open or looking in a direction.

<details><summary>Speaker notes</summary>

Installing dlib is the hard part, especially on Windows, so budget time for it. If a team cannot install it, reading the code is enough for today.

</details>

## Who Benefits?

**Discuss:** What kinds of applications can you think of that would benefit from eye tracking?

**Discuss:** How might eye tracking enhance the user experience in applications that might not traditionally incorporate it? In particular, how might eye tracking applications assist disabled persons using software?

**Do:** Write down one application and one user it would serve.

<details><summary>Speaker notes</summary>

Push teams past games and advertising. The reading from last week on eye control for people with disabilities is a good place to start.

</details>

## Thresholds and Calibration

**Discuss:** What are the pros and cons of using a threshold-based detection strategy? How might you automatically calibrate such a system, and how might you allow it to adapt to changing conditions over time?

**Do:** Sketch a short procedure that sets the threshold when a new user sits down.

<details><summary>Speaker notes</summary>

Light changes, glasses, and a tired user all move the signal. Ask teams what the program should do when conditions change halfway through a session.

</details>

## Try It: Analyzing Eye Tracking (Gaze) Data

Eye trackers produce a stream of `(x, y)` gaze positions. The useful part is turning that stream into *fixations*, *scanpaths* and *heatmaps* that show where a user's attention went. This notebook walks through a classic fixation-detection algorithm (I-DT) and both standard visualizations on synthetic gaze data, so you can experiment without eye tracking hardware. It previews the threshold-calibration question above.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/eyetracking_gaze_analysis.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-eyetracking-gaze-analysis-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-eyetracking-gaze-analysis-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-eyetracking-gaze-analysis-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-eyetracking-gaze-analysis-4) [cell 5](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-eyetracking-gaze-analysis-5) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/eyetracking_gaze_analysis.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook, then change the I-DT thresholds and watch how the fixations change.

<details><summary>Speaker notes</summary>

A fixation is where the eye rests long enough to take something in. The threshold decides how long and how still. Change it and the fixations split or merge.

</details>

## Explore Further

- [WebGazer.js](https://webgazer.cs.brown.edu/) - real-time eye tracking with an ordinary webcam, in the browser. Try the live demo and notice how much calibration quality affects accuracy.
- [Salvucci and Goldberg - Identifying Fixations and Saccades in Eye-Tracking Protocols (ETRA 2000)](https://dl.acm.org/doi/10.1145/355017.355028) - the short paper that defines the I-DT algorithm and compares it to velocity-based methods.
- [Nielsen Norman Group - F-Shaped Pattern of Reading on the Web](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) - an eye tracking finding, with heatmaps like the one you build.

Supplemental reading for the assignment:

- [How to Use Eye Control on a PC Running Windows 10](https://www.youtube.com/watch?v=4Bqs9JkMcCA) (video)

- [Filonov, S. - Tracking your eyes with Python](https://medium.com/@stepanfilonov/tracking-your-eyes-with-python-3952e66194a6)
- [Argawal, V. - Real-time eye tracking using OpenCV and Dlib](https://towardsdatascience.com/real-time-eye-tracking-using-opencv-and-dlib-b504ca724ac6)
- [Haar Cascade training data](https://github.com/opencv/opencv/tree/master/data/haarcascades)
- [dlib shape68 training files](http://dlib.net/files/)
- [CMake download](https://cmake.org/download/)

<details><summary>Speaker notes</summary>

Everything here is optional. WebGazer is the quickest way to feel the calibration problem for yourself.

</details>
