<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-bias.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Bias in Design

Every designer has blind spots. Today we look at where they come from, how to measure the harm they cause and what we can do about them.

**By the end of today you can:**

- Identify potential blind spots in design and their underlying cause
- Name methods to reduce those blind spots
- Compute basic fairness measures on a dataset

Work in teams. Answer each question on your own first, then compare, and choose one person to report back.

## Unconscious Bias

[<img src="https://ichef.bbci.co.uk/news/976/cpsprodpb/126CF/production/_86917457_surgeon_dilemma-03.jpg" alt="A slide in which a surgeon says that they are about to operate on their son.">](https://www.bbc.com/news/science-environment-34910954)

**Discuss:** Can you think of examples of unconscious bias that are beneficial from an evolutionary perspective?

<details><summary>Speaker notes</summary>

Give people a moment with the slide before anyone speaks. Then ask what they assumed and where it came from.

</details>

## Bias in Trained Systems

**Discuss:** How might AI be trained to recognize certain groups of people, and what real-world consequences can you think of?

## Reducing Blind Spots

**Discuss:** What can we do to mitigate our unconscious bias, given that we can't necessarily identify them all specifically?

<details><summary>Speaker notes</summary>

Listen for methods that work without naming the bias.

</details>

## Try It: Measuring Bias with Fairness Metrics

Bias in a system can be measured. This notebook builds a small simulated resume-screening dataset in which a historical process disadvantaged one group. It then computes the standard fairness metrics used in real audits: selection rates, demographic parity, the four-fifths (80%) rule and equal opportunity. You will also see why a model that "never sees" a group attribute can still discriminate through proxies.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BillJr99/Ursinus-CS474/blob/gh-pages/files/notebooks/bias_fairness_metrics.ipynb)

[Visualize this notebook's examples](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-bias-fairness-metrics-3): [cell 3](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-bias-fairness-metrics-3) [cell 4](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-bias-fairness-metrics-4) [cell 5](https://billjr99.github.io/Ursinus-CS474/viz/#cs474-nb-bias-fairness-metrics-5) <!-- code-viz link -->

Click the badge to run the notebook in your browser with Google Colab. You can also [download the notebook](https://www.billmongan.com/Ursinus-CS474/files/notebooks/bias_fairness_metrics.ipynb) and run it locally with Jupyter.

**Do:** Run the notebook and find the group with the lower selection rate.

## Explore Further

- [ProPublica - Machine Bias](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing) - an investigation of the COMPAS risk tool, where two fairness definitions in the notebook mathematically conflict.
- [Gender Shades (Buolamwini and Gebru, 2018)](http://gendershades.org/) - an audit that found commercial face-analysis systems performed far worse on darker-skinned women.
- [Google - People + AI Guidebook](https://pair.withgoogle.com/guidebook/) - patterns for AI interfaces that show model limits and confidence to users.

Readings behind today's discussion:

- [The Bias Blind Spot and Unconscious Bias in Design](https://www.interaction-design.org/literature/article/the-bias-blind-spot-and-unconscious-bias-in-design)
- [Color blind? Artificial intelligence could improve the treatment of breast cancer, but there are worries it might worsen disparities](https://edition.pagesuite.com/popovers/dynamic_article_popover.aspx?artguid=96716b03-dbbf-43e2-988d-5905d1a1167c&appid=1165)
