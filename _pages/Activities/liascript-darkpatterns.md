<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-darkpatterns.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Psychopathology of Dark Patterns

A dark pattern is an interface built to trick a person into something they did not mean to do. Today we learn to spot them, sort them and refuse to build them.

**By the end of today you can:**

- Give examples of dark patterns from everyday life
- Sort dark patterns into the common categories
- Say how you would avoid building one

<details><summary>Speaker notes</summary>

Last week we talked about what good signifiers do. Today we look at what happens when the same tools are pointed against the user. Keep your own experiences in mind as we go.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Facial recognition | Look at how software finds a face and where it can go wrong |
| Manipulating behavior | Find the human habit each example exploits |
| Dark patterns | Name real examples for each type |
| A case study | Analyze the USPS records portal |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Think alone, then compare. The Presenter reports where the team disagreed.

</details>

## Facial Recognition Software

<a title="Jimmy answering questions.jpg: Wikimania2009  Beatrice Murch derivative work: Sylenius, CC BY 2.0 &lt;https://creativecommons.org/licenses/by/2.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Face_detection.jpg"><img width="512" alt="Face detection" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Face_detection.jpg"></a>

**Discuss:** What are some examples in which we use facial recognition software today? What's wrong with this picture?

**Discuss:** The faces recognized in this screenshot were found using the `opencv` library. Given what you know about eye tracking applications, how do you think faces are recognized by software? What can you hypothesize about the manner in which this software was trained to recognize faces?

**Do:** Write down who might be missed or misidentified, and why.

<details><summary>Speaker notes</summary>

Look at the picture first and let teams find what is wrong before I say anything. Then connect it to last week: a detector is only as good as the examples it learned from.

</details>

## Manipulating Human Behavior

<img src="https://static.scientificamerican.com/sciam/cache/file/01E7FF34-0BE9-4D4E-8A9AD915B3A8E146_source.png?w=590&h=800&EBA6CE72-3658-49DF-89E1B976C04931A4" alt="A Snopes.com screenshot on a Scientific American article discussing a fake news post claiming that the Pope endorsed a US presidential candidate.">

<a title="Lord Belbury, CC BY-SA 4.0 &lt;https://creativecommons.org/licenses/by-sa/4.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Clickjacking.png"><img width="512" alt="Clickjacking" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Clickjacking.png"></a>

<a title="Andrew Levine, Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:PhishingTrustedBank.png"><img width="512" alt="PhishingTrustedBank" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/PhishingTrustedBank.png"></a>

<img src="https://www.ricksdailytips.com/wp-content/uploads/2019/08/fraudulent-unsubscribe-email.jpg" alt="A fake unsubscribe email link as shown on Ricks Daily Tips">

**Discuss:** How do people exploit human behaviors and needs?

**Do:** For each of the four pictures, write the habit or need it relies on.

<details><summary>Speaker notes</summary>

We have a fake news post, a clickjacking overlay, a phishing page and a fake unsubscribe link. Ask each team to take one and say what the victim was relying on.

</details>

## Types of Dark Patterns

[Types of Dark Patterns](https://web.archive.org/web/20220321120422/https://www.darkpatterns.org/types-of-dark-pattern)

**Discuss:** Have you ever encountered a website whose registration was broken into multiple steps, in which the first step asks only for non-personal information, but the last step requires contact or payment information? Which dark pattern does this fall into?

**Discuss:** For each of the types of dark patterns discussed, identify some real examples that exemplify each from your own personal experience.

**Do:** Make a table with one row per type and one real example in each.

<details><summary>Speaker notes</summary>

Have the catalog open as a reference. The point is practice naming: if you can name the pattern, you are more likely to notice it and to avoid building it.

</details>

## Case Study: The USPS Records Portal

<img src="https://billjr99.github.io/Ursinus-CS474/images/usps-dark-pattern/USPS-foia-portal-404.gif" alt="Screencast of the USPS FOIA portal with links to required documents that lead to 404 not found pages">

<iframe width="560" height="315" src="https://www.youtube.com/embed/lJUW0iZzAaQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

**Discuss:** What kind of dark pattern(s) does the United States Postal Service (USPS) example fall into?

**Discuss:** What incentive might the USPS have in requiring forms that cannot be accessed? Is an account required to submit this form (and why or why not)?

**Discuss:** What protocols might you put into place to enable accessible reporting of issues such as these?

**Do:** Write a three-step process that would let a person report the broken links.

<details><summary>Speaker notes</summary>

Watch the screencast together. Ask who is hurt when a required document cannot be opened, and who gains. This is the question we will keep asking all semester: whose interests does the design serve?

</details>

## Explore Further

- [Deceptive Design (formerly darkpatterns.org)](https://www.deceptive.design/) - Harry Brignull's pattern library, with a taxonomy and a "hall of shame" of real examples. Notice how each pattern exploits a habit such as skimming, default acceptance or loss aversion.
- [Mathur et al. - Dark Patterns at Scale (CSCW 2019)](https://arxiv.org/abs/1907.07032) - an automated crawl that found dark patterns on more than 11% of 11,000 shopping sites. Skim the taxonomy in Section 5.
- [FTC Report - Bringing Dark Patterns to Light (2022)](https://web.archive.org/web/20261210183512/https://www.ftc.gov/reports/bringing-dark-patterns-light) - a regulator's view: dark patterns are a legal issue, not only an ethics debate.
- [Nielsen Norman Group - Deceptive Patterns](https://www.nngroup.com/articles/deceptive-patterns/) - how deceptive patterns break usability heuristics, and how honest designs handle the same flows.

Readings behind today's discussion:

- [EU mulls five-year ban on facial recognition tech in public areas](https://www.reuters.com/article/us-eu-ai/eu-mulls-five-year-ban-on-facial-recognition-tech-in-public-areas-idUSKBN1ZF2QL)
- [Fresh Cambridge Analytica leak 'shows global manipulation is out of control'](https://medium.com/@maud.im.marechal/darkpatterns-c938502cee49)
- [Dark Patterns - the Worst Counterexamples of User Experience Design](https://www.theguardian.com/uk-news/2020/jan/04/cambridge-analytica-data-leak-global-election-manipulation)
- [Types of Dark Patterns](https://web.archive.org/web/20220321120422/https://www.darkpatterns.org/types-of-dark-pattern)

<details><summary>Speaker notes</summary>

The first link is the one to bookmark. The research paper is optional, but it shows how a practice becomes a measurable thing.

</details>
