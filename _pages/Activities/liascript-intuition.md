<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-intuition.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Leveraging Habits for Intuition

An interface feels intuitive when the person already knows what to do. Today we design a system that teaches a habit slowly and builds on it.

**By the end of today you can:**

- Design a system for social benefit that uses human habits to build intuition
- Explain how a game teaches a rule without telling you
- Describe how practice makes an action automatic

<details><summary>Speaker notes</summary>

Until now we have looked at how habits are used to keep people engaged. Today we use the same tools for a good purpose.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Case study | Look at how World 1-1 teaches a player |
| Design | Plan a platform that introduces ideas one at a time |
| Try It | Fit a learning curve in a notebook |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Think alone, then compare. The Presenter reports where the team disagreed.

</details>

## Case Study: Building Intuitive Habits

<a title="Maplestrip, CC0, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:World_1-1_obstacle_schematic.PNG"><img width="256" alt="World 1-1 obstacle schematic" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/World_1-1_obstacle_schematic.PNG"></a>

**Discuss:** Design an intuitive platform to slowly introduce concepts to a user, and then build upon them for more complex tasks.

**Do:** Choose a skill for your platform. Write its first three steps, each one using only what the step before taught.

<details><summary>Speaker notes</summary>

We met this level earlier in the term as a signifier lesson. Now it is a habit lesson: each obstacle asks for one new action, and the next obstacle asks for it again.

</details>

## Try It: Learning Curves and the Power Law of Practice

Interfaces feel "intuitive" when practiced actions become automatic. That speedup follows a predictable pattern, the power law of practice. This notebook simulates a user practicing a UI task, fits the law to recover the learning rate and models what happens when a redesign breaks a learned habit (Gourville's "curse of innovation" in miniature). It pairs with the World 1-1 case study.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/habit_learning_curves.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-habit-learning-curves-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-habit-learning-curves-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-habit-learning-curves-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-habit-learning-curves-4) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/habit_learning_curves.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and compare the curve before and after the redesign.

<details><summary>Speaker notes</summary>

Fast improvement early, slow improvement later. Then ask what a redesign costs people who already built the habit.

</details>

## Explore Further

- [Laws of UX - Jakob's Law](https://lawsofux.com/jakobs-law/) - "users spend most of their time on other sites," so matching existing habits makes a design feel intuitive.
- [Game Maker's Toolkit - Super Mario 3D World's 4 Step Level Design](https://www.youtube.com/watch?v=dBmIkEvEBtA) (video, about 12 minutes) - how Nintendo introduces a mechanic safely, develops it, twists it and lets players show mastery. It is the scaffold you are asked to design.

Readings behind today's discussion:

- [What Ethics Should Guide the Use of Robots in Policing?](https://www.nytimes.com/roomfordebate/2016/07/14/what-ethics-should-guide-the-use-of-robots-in-policing)

<details><summary>Speaker notes</summary>

The video is the best twelve minutes on teaching by level design.

</details>
