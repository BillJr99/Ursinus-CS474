<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-augmentedreality.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Augmented Reality

Augmented reality draws information on top of what a person already sees. Today we look at how a program does that with OpenCV, and how to show helpful information without getting in the way.

**By the end of today you can:**

- Present information on a graphical overlay using the `opencv` library
- Show information in someone's field of vision without getting in the way

<details><summary>Speaker notes</summary>

The next programming assignment is an AR program, so this is your preview. We spend the first half on the tutorial, and the second half on the math under it.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| The tutorial | Read how markers are detected and overlays drawn |
| Sensors | Decide what else a device could sense |
| Changing the program | Plan two modifications |
| Try It | Compute the transformation behind an overlay |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Think alone, then compare. The Presenter reports where the team disagreed.

</details>

## OpenCV Augmented Reality

Read the tutorial: [Rosebrock, A. - OpenCV Augmented Reality (AR)](https://www.pyimagesearch.com/2021/01/04/opencv-augmented-reality-ar/)

<iframe src="https://www.pyimagesearch.com/2021/01/04/opencv-augmented-reality-ar/" width="100%" height="800"></iframe>

**Discuss:** What sensors might you detect to display information about your surroundings, such as available wifi signals, or the location of a particular building on campus?

**Do:** Skim the tutorial and find the line that finds the marker in the camera frame.

<details><summary>Speaker notes</summary>

If the page will not load inside the slide, use the link above. Keep the focus on what the program sees and what it draws, in that order.

</details>

## Changing the Program

**Discuss:** How might you modify this to use a different detector marker?

**Discuss:** How might you modify this to display a dynamic image?

**Do:** Write which lines of the tutorial code you would change for each.

<details><summary>Speaker notes</summary>

Both are small changes if you know where to look. That is the skill the assignment checks.

</details>

## Manipulated Information

**Discuss:** What are some ways in which people's actions are influenced by the deliberate manipulation of information visualizations from your own experience?

**Do:** Find one chart or map that makes a choice look better than it is, and say how.

<details><summary>Speaker notes</summary>

This ties AR back to dark patterns. An overlay decides what you notice, so the person who designs it has power.

</details>

## Try It: The Math Behind AR Overlays

How does an AR app make a virtual card look "glued" to a real surface? The answer is a 3x3 matrix called a homography. This notebook computes one from four corner points using plain `numpy`, the same computation `cv2.findHomography` performs, and warps an overlay into a simulated camera frame. It shows what OpenCV will do for you in the programming assignment.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/ar_overlay_math.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ar-overlay-math-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ar-overlay-math-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ar-overlay-math-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ar-overlay-math-4) [cell 5](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ar-overlay-math-5) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/ar_overlay_math.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and move one corner point. Describe what happens to the overlay.

<details><summary>Speaker notes</summary>

You do not need to derive the matrix. You need to know that four points in and four points out determine it, and that the library does the solving.

</details>

## Explore Further

- [Apple Human Interface Guidelines - Augmented Reality](https://developer.apple.com/design/human-interface-guidelines/augmented-reality) - note how many rules are about not blocking the user's view.
- [Google - ARCore Design Guidelines](https://developers.google.com/ar/design) - how to onboard users into AR and give signifiers for interactions that have no physical affordance.

Readings behind today's discussion:

- [How Technology is Hijacking Your Mind - from a Magician and Google Design Ethicist](https://medium.com/thrive-global/how-technology-hijacks-peoples-minds-from-a-magician-and-google-s-design-ethicist-56d62ef5edf3)

<details><summary>Speaker notes</summary>

Skim the Apple guide for the "do not obstruct" rules. They are the reverse of the effect we want to build.

</details>
