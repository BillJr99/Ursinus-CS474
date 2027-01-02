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

Work in teams. Answer each question on your own first, then compare, and choose one person to report back.

## Evaluating the User Experience

<img src="https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/images/uxstudy/uxstudy.jpg" alt="User Experience Study Qualitative and Quantitative Elements">

**Discuss:** Whose fault is it when a user fails to use a system properly?

**Do:** Find two qualitative and two quantitative elements in the picture.

<details><summary>Speaker notes</summary>

Ask for each team's first answer before the discussion.

</details>

## Tree Tests and A/B Tests

**Discuss:** A tree test presents the user with the workflow steps, one step at a time, and allows the user to progress in a choose-your-adventure style. What kinds of deficiencies might this kind of study reveal?

**Discuss:** An A/B test evaluates if one call to action is more effective than another. How might you employ this in a software system to evaluate different user interface designs or workflows?

<details><summary>Speaker notes</summary>

Listen for what each test can and cannot tell you.

</details>

## Who Is in the Study?

**Discuss:** What would likely happen in these studies if all the stakeholders in a medical application UX study had the same job title?

<details><summary>Speaker notes</summary>

Connect this to bias: people who share a job tend to share blind spots.

</details>

## Try It: Hypothesis Tests

These two examples run a test of proportions and a test of means. Read the code, run it and change the data.

<iframe title="ProportionsHypothesisTest" src="https://www.billmongan.com/Ursinus-CS474/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS474%2Fgh-pages%2Ffiles%2Freplit%2FProportionsHypothesisTest.zip&title=ProportionsHypothesisTest" height="600px" width="100%" scrolling="yes" frameborder="no" allowfullscreen="true" sandbox="allow-scripts allow-same-origin"></iframe>

<iframe title="MeansTTest" src="https://www.billmongan.com/Ursinus-CS474/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS474%2Fgh-pages%2Ffiles%2Freplit%2FMeansTTest.zip&title=MeansTTest" height="600px" width="100%" scrolling="yes" frameborder="no" allowfullscreen="true" sandbox="allow-scripts allow-same-origin"></iframe>

**Do:** Change the sample sizes in one example and watch what happens to the result.

## Try It: Did the Redesign Help?

Observation tells you *what* goes wrong. Experiments tell you whether your fix *helps*. This notebook analyzes a simulated A/B test of two checkout designs: it draws the distributions, runs a t-test, computes an effect size (because "statistically significant" is not the same as "meaningful") and extends to three designs with an ANOVA. You can reuse it for the user experience study in your final project.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/ab_test_analysis.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-2): [cell 2](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-2) [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-4) [cell 5](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-5) [cell 6](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-ab-test-analysis-6) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/ab_test_analysis.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and write one sentence on what the effect size says that the t-test does not.

## Explore Further

- [Nielsen Norman Group - Why You Only Need to Test with 5 Users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) - the classic, often misapplied argument that small studies find most usability problems. Compare it with the sample sizes the notebook says you need for statistical claims.
- [Nielsen Norman Group - Quantitative vs. Qualitative UX Research](https://www.nngroup.com/articles/quant-vs-qual/) - when to count and when to observe.

Readings behind today's discussion:

- [Norman and Nielsen - Gestural Interfaces: A Step Backward In Usability](https://web.archive.org/web/20240607035239/http://manoa.hawaii.edu/hci/readings/interactions2010_norman_nielsen.pdf)
- [A/B Testing Example](https://en.wikipedia.org/wiki/A/B_testing#Email_marketing)
- [Complete Beginner's Guide to Design Research](https://web.archive.org/web/20250707012637/https://uxbooth.com/articles/complete-beginners-guide-to-design-research/)
- Norman, D. - The Design of Everyday Things, Chapter 5
