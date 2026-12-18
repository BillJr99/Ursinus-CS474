<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS474/gh-pages/_pages/Activities/liascript-accessibility.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Accessibility

A design is accessible when people with disabilities can use it as well as anyone else. Today we use real tools and real pages to find what is wrong and what it costs to fix.

**By the end of today you can:**

- Identify and use best practices for accessible design
- Use those practices to improve a web page
- Compare what you find by hand with what a tool finds

<details><summary>Speaker notes</summary>

Accessibility is a thread through this whole course. Today we make it concrete, with a checklist and a tool you can use on your own project.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Color | Compare high-contrast and complementary schemes |
| Disabilities | Think about who benefits from accessible design |
| By hand | Review a page against the W3C guidelines |
| By tool | Check the same page with WAVE |

**Do:** Join your team and choose a Presenter. Answer each question on your own first, then compare.

<details><summary>Speaker notes</summary>

Think alone, then compare. The Presenter reports where the team disagreed.

</details>

## Complementary and High Contrast Colors

Open these two pages: [High contrast color schemes](https://www.schemecolor.com/high-contrast.php) and [the Canva color wheel](https://www.canva.com/colors/color-wheel/).

**Discuss:** What is the benefit of each color scheme?

**Do:** Pick one scheme from each page and test it with the [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/).

<details><summary>Speaker notes</summary>

A color scheme can look good and still fail a reader. The contrast checker gives a number, and AA asks for at least 4.5 to 1 for normal text.

</details>

## Design for Persons with Disabilities

> "Clearing a path for people with special needs clears the path for everyone!" From @RightsOnWheels, #universaldesign (posted by Gerard K. Cohen, April 1, 2016). [See the post](https://twitter.com/gerardkcohen/status/715984593384448000)

**Discuss:** What types of impairments would benefit from intentional design for accessibility?

**Discuss:** Name an example in which a universal design would obviate the need for special accessible structures.

**Do:** Look up the "curb-cut effect" and describe some applications in which disability-friendly enhancements have enabled universal accessibility.

<details><summary>Speaker notes</summary>

Include permanent, temporary and situational impairments. A broken arm and a baby on your hip both count.

</details>

## Review a Page by Hand

Go to the [Web Content Accessibility Guidelines quick reference](https://www.w3.org/WAI/WCAG21/quickref/). Then choose a before and after page from [this list](https://www.w3.org/WAI/demos/bad/).

**Discuss:** Name as many areas of improvement as you can for the "before" page. How difficult would these items be to improve?

**Do:** Open the "after" page. Were any of the items you identified fixed?

<details><summary>Speaker notes</summary>

Do this one slowly. Keep a list, because the next slide asks you to compare it to a tool.

</details>

## Check It with a Tool

Open the [WAVE Accessibility Evaluation Tool](https://wave.webaim.org/) (or install the [WAVE extension](https://wave.webaim.org/extension/)) and evaluate the same before and after pages.

**Discuss:** Which of the deficiencies that you identified by hand were also identified by the tool? Did you find any that the tool did not? Did the tool find any additional ones?

**Do:** Make three lists: found by hand only, found by the tool only, found by both.

<details><summary>Speaker notes</summary>

I used this tool on these course pages and found several things to fix. Plan to use it everywhere you build web material. The same ideas apply to slides and other visual media.

</details>

## Explore Further

- [W3C WAI - Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/) - short videos with transcripts on how people with disabilities use the web.
- [WebAIM - WCAG 2 Overview and Checklist](https://webaim.org/standards/wcag/) - the perceivable, operable, understandable and robust principles as checkable requirements.
- [WebAIM - Contrast Checker](https://webaim.org/resources/contrastchecker/) - paste two colors and get a pass or fail. Use it on your final project.
- [The A11Y Project - Checklist](https://www.a11yproject.com/checklist/) - a checklist in the order developers work. Use it before you submit.
- [Microsoft - Inclusive Design Toolkit](https://inclusive.microsoft.design/) - disability as a mismatch between a person and a design.

Readings behind today's discussion:

- [Accessible Design for Users With Disabilities](https://www.nngroup.com/articles/accessible-design-for-users-with-disabilities/)

<details><summary>Speaker notes</summary>

If you only keep one tool, keep the contrast checker. It takes a minute and catches a common failure.

</details>
