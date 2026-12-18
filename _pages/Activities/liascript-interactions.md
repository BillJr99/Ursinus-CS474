<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-interactions.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The Way We Interact: Affordances and Signifiers

An affordance is what an object lets you do. A signifier is the clue that tells you so. Today we learn to tell them apart and notice when a design gets either one wrong.

**By the end of today you can:**

- Say the difference between an affordance and a signifier
- Find signifiers in everyday life
- Point out where a technology fails at one or the other

<details><summary>Speaker notes</summary>

This is the vocabulary for the rest of the course. We start with some history of why computers look the way they do, then move to doors and phones.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| As We May Think | Place a 1945 article in its technology |
| The Mother of All Demos | Decide what the 1968 demo was really about |
| Human behavior | Look at your own phone habits |
| Affordances and signifiers | Find them in doors, crosswalks and games |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Think alone, then compare. The Presenter reports disagreements.

</details>

## As We May Think

<a title="Time Inc., Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:The_Memex_(3002477109).jpg"><img width="512" alt="The Memex (3002477109)" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/The_Memex_%283002477109%29.jpg"></a>

Vannevar Bush published *As We May Think* in 1945.

**Discuss:** What was the temporal context of this article? What was the state of technology?

**Discuss:** What are some fields whose body of knowledge is so great that one person cannot possibly hold all of it? What are some ways in which we organize our expanding collective knowledge?

**Do:** List one field and one tool people use to organize what they know about it.

<details><summary>Speaker notes</summary>

Place Bush in time before we say anything about his idea. The picture is his memex. Ask what problem it was meant to solve.

</details>

## The Mother of All Demos

<img src="https://blogs.commons.georgetown.edu/cctp-797-fall2013/files/2013/12/programming-the-ENIAC.jpg" alt="Two operators working on the ENIAC">

<a title="SRI International, CC BY-SA 3.0 &lt;https://creativecommons.org/licenses/by-sa/3.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:SRI_Computer_Mouse.jpg"><img width="512" alt="SRI Computer Mouse" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/SRI_Computer_Mouse.jpg"></a>

<img src="https://blogs.commons.georgetown.edu/cctp-797-fall2013/files/2013/12/Brad-Myers-HCI-Timeline.png" alt="A Timeline of University and Corporate Research Since 1965">

The Mother of All Demos represented a shift from mainframe computing to personal computing directly at the terminal.

**Discuss:** What were some technologies demonstrated at the Mother of All Demos?

**Discuss:** Was the Mother of All Demos really about technologies? What was the central thesis of the presentation?

**Do:** Skim the timeline and circle one technology you use every day.

<details><summary>Speaker notes</summary>

The first picture is the ENIAC, the second is the first mouse. Your written assignment is about this demo, so ask what Engelbart wanted his audience to take away besides the gadgets.

</details>

## Human Behavior

<iframe width="560" height="315" src="https://www.youtube.com/embed/NUMa0QkPzns" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

**Discuss:** What are some ways in which you feel compelled to use, or to continue to use, your smartphone or portable device?

**Do:** Write down one habit you noticed in the video that you also have.

<details><summary>Speaker notes</summary>

This one is personal, so let people share only what they are comfortable sharing. We come back to this when we talk about triggers and rewards.

</details>

## Affordances and Signifiers

<a title="Erik Sergeant, CC BY-SA 4.0 &lt;https://creativecommons.org/licenses/by-sa/4.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Mundham_Norman_Door_1.jpg"><img width="256" alt="Mundham Norman Door 1" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Mundham_Norman_Door_1.jpg"></a>

<a title="Maplestrip, CC0, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:World_1-1_obstacle_schematic.PNG"><img width="256" alt="World 1-1 obstacle schematic" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/World_1-1_obstacle_schematic.PNG"></a>

**Discuss:** What are examples of visual signifiers in the physical world? What are some intuitive or universal signifiers in technology?

**Discuss:** Are some affordances made clear without signifiers? What and how? For example, how might a Norman Door be remedied without requiring signed instructions?

**Do:** Pick one door in this building and write what it tells you to do, and whether it is right.

<details><summary>Speaker notes</summary>

Keep the two words apart. The door lets you push or pull: that is the affordance. The plate, handle or sign tells you which: that is the signifier. When the two disagree, we call it a Norman door.

</details>

## Who Does the Design Leave Out?

**Discuss:** Consider a walk/don't walk sign at a crosswalk. What non-visual signifiers would better indicate instructions to visually impaired persons?

**Discuss:** What are some examples of affordances that exist for some people but not for others? How can these be improved?

**Discuss:** In the original Super Mario Bros., how does World 1-1 serve as a tutorial for new players without requiring textual instructions?

**Do:** Choose one of the three and write your team's best answer in two sentences.

<details><summary>Speaker notes</summary>

Here the vocabulary does work. A sign that only changes color gives a blind pedestrian nothing to go on. The Mario level is a signifier lesson in disguise: look at what the first screen asks you to do.

</details>

## Try It: Fitts's Law

Affordances invite an action. Fitts's law predicts how *fast* that action can be performed. This notebook simulates a classic pointing experiment, fits the law with a linear regression and uses the fitted model to compare design choices (bigger buttons, closer buttons, screen-edge targets). You can reproduce its core analysis in about twenty lines of Python.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/fitts_law_pointing.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-fitts-law-pointing-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-fitts-law-pointing-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-fitts-law-pointing-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-fitts-law-pointing-4) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/fitts_law_pointing.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and compare two designs of your own choosing.

<details><summary>Speaker notes</summary>

This is one of the few quantitative laws in HCI. We will not derive it. Run it and see what it says about big, near targets.

</details>

## Explore Further

- [Laws of UX - Fitts's Law](https://lawsofux.com/fittss-law/) - a one-page summary of the law and its design takeaways.
- [Fitts, P. M. (1954) - The Information Capacity of the Human Motor System](https://psycnet.apa.org/record/1955-02059-001) - the original paper, which frames human movement as an information channel, an idea borrowed from Shannon.
- [Interaction Design Foundation - Fitts's Law](https://www.interaction-design.org/literature/article/fitts-s-law-the-importance-of-size-and-distance-in-ui-design) - a beginner-friendly walkthrough with interface examples.

Readings behind today's discussion:

- [50 Years Later, We Still Don't Grasp the Mother of All Demos](https://www.wired.com/story/50-years-later-we-still-dont-grasp-the-mother-of-all-demos/)
- [Engelbart - Augmenting Human Intellect](https://www.dougengelbart.org/pubs/papers/scanned/Doug_Engelbart-AugmentingHumanIntellect.pdf)
- [Haubursin, C. - It's not you. Phones are designed to be addicting.](https://www.vox.com/2018/02/27/17053758/phone-addictive-design-google-apple)
- [Bush, V. - As We May Think](https://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/303881/)
- [Schalk, Z. - Humans in Control](https://blogs.commons.georgetown.edu/cctp-797-fall2013/archives/807)
- [What are Affordances?](https://www.interaction-design.org/literature/topics/affordances)
- [What are Signifiers?](https://www.interaction-design.org/literature/topics/signifiers)

<details><summary>Speaker notes</summary>

The last two links are short definitions. Read them before the written assignment, so your terms match the course.

</details>
