<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-experimentalobservation.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Experimentally Evaluating UX

Watching people use a design shows what goes wrong. An experiment tells you whether your fix helps. Today we plan both.

**By the end of today you can:**

- Design an experiment that gets informative feedback from different stakeholders
- Choose between a tree test and an A/B test
- Say what a result means, and what it does not

<details><summary>Speaker notes</summary>

Your final project has a user experience study. This is the day we plan it. Before we start, hold on to a question from Norman Chapter 5: when a person makes an error, whose fault is it?

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Blame | Decide who is at fault when a user fails |
| Tree tests | Say what a tree test can reveal |
| A/B tests | Plan one for an interface or workflow |
| Stakeholders | Think about who must be in the study |
| Try It | Run the statistics in a notebook |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Think alone, then compare. The Presenter reports where the team disagreed.

</details>

## Evaluating the User Experience

<img src="https://www.billmongan.com/Ursinus-CS474/images/uxstudy/uxstudy.jpg" alt="User Experience Study Qualitative and Quantitative Elements">

**Discuss:** Whose fault is it when a user fails to use a system properly?

**Do:** Find two qualitative and two quantitative elements in the picture.

<details><summary>Speaker notes</summary>

Ask for a first answer from each team before any discussion. Most start with "the user," and then change their mind. That change is the lesson from Norman.

</details>

## Tree Tests and A/B Tests

**Discuss:** A tree test presents the user with the workflow steps, one step at a time, and allows the user to progress in a choose-your-adventure style. What kinds of deficiencies might this kind of study reveal?

**Discuss:** An A/B test evaluates if one call to action is more effective than another. How might you employ this in a software system to evaluate different user interface designs or workflows?

**Do:** Write one question for your final project that each kind of test could answer.

<details><summary>Speaker notes</summary>

A tree test checks whether people can find things. An A/B test checks which of two versions does better. Pick the test that fits the question, not the other way around.

</details>

## Who Is in the Study?

**Discuss:** What would likely happen in these studies if all the stakeholders in a medical application UX study had the same job title?

**Do:** List four roles a medical application would need to hear from.

<details><summary>Speaker notes</summary>

Connect this to bias: if everyone in the room shares a job, everyone shares blind spots.

</details>

## Try It: Hypothesis Tests

These two examples run a test of proportions and a test of means. Read the code, run it and change the data.

<iframe src="https://www.billmongan.com/Ursinus-CS474/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS474%2Fgh-pages%2Ffiles%2Freplit%2FProportionsHypothesisTest.zip&title=ProportionsHypothesisTest" height="600px" width="100%" scrolling="yes" frameborder="no" allowfullscreen="true" sandbox="allow-scripts allow-same-origin"></iframe>

<iframe src="https://www.billmongan.com/Ursinus-CS474/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS474%2Fgh-pages%2Ffiles%2Freplit%2FMeansTTest.zip&title=MeansTTest" height="600px" width="100%" scrolling="yes" frameborder="no" allowfullscreen="true" sandbox="allow-scripts allow-same-origin"></iframe>

**Do:** Change the sample sizes in one example and watch what happens to the result.

<details><summary>Speaker notes</summary>

Use the first for counting yes or no outcomes, such as who clicked. Use the second for measuring something like time on task.

</details>

## Try It: Did the Redesign Help?

Observation tells you *what* goes wrong. Experiments tell you whether your fix *helps*. This notebook analyzes a simulated A/B test of two checkout designs: it draws the distributions, runs a t-test, computes an effect size (because "statistically significant" is not the same as "meaningful") and extends to three designs with an ANOVA. You can reuse it for the user experience study in your final project.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/ab_test_analysis.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-4) [cell 5](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-5) [cell 6](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-6) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/ab_test_analysis.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and write one sentence on what the effect size says that the t-test does not.

<details><summary>Speaker notes</summary>

A tiny improvement can be statistically significant with enough users and still not matter. Say that plainly before anyone reports a p-value.

</details>

## Explore Further

- [Nielsen Norman Group - Why You Only Need to Test with 5 Users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) - the classic, often misapplied argument that small studies find most usability problems. Compare it with the sample sizes the notebook says you need for statistical claims.
- [Nielsen Norman Group - Quantitative vs. Qualitative UX Research](https://www.nngroup.com/articles/quant-vs-qual/) - when to count and when to observe.

Readings behind today's discussion:

- [Norman and Nielsen - Gestural Interfaces: A Step Backward In Usability](https://web.archive.org/web/20240607035239/http://manoa.hawaii.edu/hci/readings/interactions2010_norman_nielsen.pdf)
- [A/B Testing Example](https://en.wikipedia.org/wiki/A/B_testing#Email_marketing)
- [Complete Beginner's Guide to Design Research](https://web.archive.org/web/20250707012637/https://uxbooth.com/articles/complete-beginners-guide-to-design-research/)
- Norman, D. - The Design of Everyday Things, Chapter 5

<details><summary>Speaker notes</summary>

If you have time for one reading, take the five-users article. Then ask whether five is enough for what you are testing.

</details>
