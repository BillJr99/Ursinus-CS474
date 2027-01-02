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

Work in teams. Answer each question on your own first, then compare, and choose one person to report back.

## Complementary and High Contrast Colors

Open these two pages: [High contrast color schemes](https://www.schemecolor.com/high-contrast.php) and [the Canva color wheel](https://www.canva.com/colors/color-wheel/).

**Discuss:** What is the benefit of each color scheme?

**Do:** Pick one scheme from each page and test it with the [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/).

### A Real Pair From This Site, by Hand and in Code

The course pages load the `jekyll-theme-slate` stylesheet. Two colors from it, both on the `#f2f2f2` content background, are body text `#373737` and the visited-link color `#0F79D0`.

Relative luminance linearizes each channel `c` from 0 to 1: `c / 12.92` when `c <= 0.03928`, otherwise `((c + 0.055) / 1.055) ^ 2.4`. Then `L = 0.2126 R + 0.7152 G + 0.0722 B`, and the ratio is `(Lighter + 0.05) / (Darker + 0.05)`.

By hand for `#373737` on `#f2f2f2`: `55 / 255 = 0.2157`, so `((0.2157 + 0.055) / 1.055) ^ 2.4 = 0.0382` for each channel, and `L = 0.0382`. For `#f2f2f2`: `242 / 255 = 0.9490`, so `((0.9490 + 0.055) / 1.055) ^ 2.4 = 0.8879`, and `L = 0.8879`. The ratio is `(0.8879 + 0.05) / (0.0382 + 0.05) = 10.63`, which passes.

Now the visited link. Linearizing `#0F79D0` gives channel values `R = 0.0048`, `G = 0.1912`, `B = 0.6308`, so `L = 0.1833`. Against `#f2f2f2` the ratio is `(0.8879 + 0.05) / (0.1833 + 0.05) = 4.02`. That passes large text (3:1) but fails WCAG AA for normal text (4.5:1).

Fix it by darkening only visited links: `#0B5A9E` has `L = 0.0985`, and the same background gives `(0.8879 + 0.05) / (0.0985 + 0.05) = 6.32`. Add this override after the theme import:

```css
a:visited { color: #0B5A9E; }
```

Check all three numbers with a few lines of Python:

```python
def lum(h):
    h = h.lstrip('#')
    f = lambda c: (c / 12.92) if c <= 0.03928 else ((c + 0.055) / 1.055) ** 2.4
    r, g, b = (int(h[i:i + 2], 16) / 255 for i in (0, 2, 4))
    return .2126 * f(r) + .7152 * f(g) + .0722 * f(b)

def ratio(a, b):
    la, lb = lum(a), lum(b)
    return (max(la, lb) + .05) / (min(la, lb) + .05)

for pair in [('#373737', '#f2f2f2'), ('#0F79D0', '#f2f2f2'),
             ('#0B5A9E', '#f2f2f2')]:
    print(pair, round(ratio(*pair), 2))
```

**Do:** Run the snippet, then open this course's built syllabus and confirm that body text passes while visited links do not. Pick one failing pair on your own project page, choose a darker color until the ratio reaches at least 4.5, and record the before and after numbers.

## Design for Persons with Disabilities

> "Clearing a path for people with special needs clears the path for everyone!" From RightsOnWheels (posted by Gerard K. Cohen, April 1, 2016).

[See the post](https://twitter.com/gerardkcohen/status/715984593384448000)

**Discuss:** What types of impairments would benefit from intentional design for accessibility?

**Discuss:** Name an example in which a universal design would obviate the need for special accessible structures.

**Do:** Look up the "curb-cut effect" and describe some applications in which disability-friendly enhancements have enabled universal accessibility.

## Review a Page by Hand

Go to the [Web Content Accessibility Guidelines quick reference](https://www.w3.org/WAI/WCAG21/quickref/). Then choose a before and after page from [this list](https://www.w3.org/WAI/demos/bad/).

**Discuss:** Name as many areas of improvement as you can for the "before" page. How difficult would these items be to improve?

**Do:** Open the "after" page. Were any of the items you identified fixed?

## Check It with a Tool

Open the [WAVE Accessibility Evaluation Tool](https://wave.webaim.org/) (or install the [WAVE extension](https://wave.webaim.org/extension/)) and evaluate the same before and after pages.

**Discuss:** Which of the deficiencies that you identified by hand were also identified by the tool? Did you find any that the tool did not? Did the tool find any additional ones?

**Do:** Make three lists: found by hand only, found by the tool only, found by both.

<details><summary>Speaker notes</summary>

I used this tool on these course pages and found several things to fix. Plan to use it on everything you build.

</details>

## Explore Further

- [W3C WAI - Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/) - short videos with transcripts on how people with disabilities use the web.
- [WebAIM - WCAG 2 Overview and Checklist](https://webaim.org/standards/wcag/) - the perceivable, operable, understandable and robust principles as checkable requirements.
- [WebAIM - Contrast Checker](https://webaim.org/resources/contrastchecker/) - paste two colors and get a pass or fail. Use it on your final project.
- [The A11Y Project - Checklist](https://www.a11yproject.com/checklist/) - a checklist in the order developers work. Use it before you submit.
- [Microsoft - Inclusive Design Toolkit](https://inclusive.microsoft.design/) - disability as a mismatch between a person and a design.

Readings behind today's discussion:

- [Accessible Design for Users With Disabilities](https://www.nngroup.com/articles/accessible-design-for-users-with-disabilities/)
