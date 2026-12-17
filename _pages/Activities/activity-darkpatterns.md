---
layout: activity
permalink: /Activities/DarkPatterns
title: "CS474: Human Computer Interaction - Dark Patterns"


info: 
  goals: 
    - To identify examples of dark patterns in everyday life
    - To classify dark patterns into various common categories
    - To avoid infusing dark patterns into designs and implementations
  additional_reading:
    - link: "https://www.reuters.com/article/us-eu-ai/eu-mulls-five-year-ban-on-facial-recognition-tech-in-public-areas-idUSKBN1ZF2QL"
      title: "EU mulls five-year ban on facial recognition tech in public areas"      
    - link: "https://medium.com/@maud.im.marechal/darkpatterns-c938502cee49"
      title: "Fresh Cambridge Analytica leak 'shows global manipulation is out of control'"      
    - link: "https://www.theguardian.com/uk-news/2020/jan/04/cambridge-analytica-data-leak-global-election-manipulation"
      title: "Dark Patterns - the Worst Counterexamples of User Experience Design"
    - link: "https://web.archive.org/web/20220321120422/https://www.darkpatterns.org/types-of-dark-pattern"
      title: "Types of Dark Patterns"
      
  models:
    - model: |
        <a title="Jimmy answering questions.jpg: Wikimania2009  Beatrice Murch
        derivative work: Sylenius, CC BY 2.0 &lt;https://creativecommons.org/licenses/by/2.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Face_detection.jpg"><img width="512" alt="Face detection" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Face_detection.jpg"></a>
      title: Facial Recognition Software
      questions:
        - "What are some examples in which we use facial recognition software today?"
        - "What's wrong with this picture?"
        - "The faces recognized in this screenshot were done using the <code>opencv</code> library.  Given what you know about eye tracking applications, how do you think faces are recognized by software?"
        - "What can you hypothesize about the manner in which this software was trained to recognize faces?"
    - model: |
        <img src="https://static.scientificamerican.com/sciam/cache/file/01E7FF34-0BE9-4D4E-8A9AD915B3A8E146_source.png?w=590&h=800&EBA6CE72-3658-49DF-89E1B976C04931A4" alt="A Snopes.com screenshot on a Scientific American article discussing a fake news post claiming that the Pope endorsed a US presidential candidate.">
        <br>
        <a title="Lord Belbury, CC BY-SA 4.0 &lt;https://creativecommons.org/licenses/by-sa/4.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Clickjacking.png"><img width="512" alt="Clickjacking" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Clickjacking.png"></a>
        <br>
        <a title="Andrew Levine, Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:PhishingTrustedBank.png"><img width="512" alt="PhishingTrustedBank" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/PhishingTrustedBank.png"></a>
        <br>
        <img src="https://www.ricksdailytips.com/wp-content/uploads/2019/08/fraudulent-unsubscribe-email.jpg" alt="A fake unsubscribe email link as shown on Ricks Daily Tips">
      title: Manipulating Human Behavior
      questions:
        - "How do people exploit human behaviors and needs?"
    - model: |
        <a href="https://web.archive.org/web/20220321120422/https://www.darkpatterns.org/types-of-dark-pattern">Types of Dark Patterns</a>
        <br>
        <img src="../images/usps-dark-pattern/USPS-foia-portal-404.gif" alt="Screencast of the USPS FOIA portal with links to required documents that lead to 404 not found pages">
      title: Dark Patterns
      questions:
        - "Have you ever encountered a website whose registration was broken into multiple steps, in which the first step asks only for non-personal information, but the last step requires contact or payment information?  Which dark pattern does this fall into?"
        - "For each of the types of dark patterns discussed, identify some real examples that exemplify each from your own personal experience."
        - "What kind of dark pattern(s) does the United States Postal Service (USPS) example fall into?  What incentive might the USPS have in requiring forms that cannot be accessed?  Is an account required to submit this form (and why or why not)?  What protocols might you put into place to enable accessible reporting of issues such as these?"
      embed: |
        <iframe width="560" height="315" src="https://www.youtube.com/embed/lJUW0iZzAaQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
        
tags:
  - darkpatterns
  - psychology
  
---

## Explore Further

These curated resources go deeper into recognizing, cataloging, and regulating dark patterns:

- [Deceptive Design (formerly darkpatterns.org)](https://www.deceptive.design/)  - Harry Brignull's original pattern library, with a taxonomy of deceptive patterns and a "hall of shame" of real examples.  Browse a few patterns and notice how each one exploits a specific cognitive habit (skimming, default acceptance, loss aversion).
- [Mathur et al. - Dark Patterns at Scale: Findings from a Crawl of 11K Shopping Websites (CSCW 2019)](https://arxiv.org/abs/1907.07032)  - researchers automated the detection of dark patterns across the web and found them on more than 11% of shopping sites.  Skim the taxonomy in Section 5; it is more rigorous than most popular articles.
- [FTC Report - Bringing Dark Patterns to Light (2022)](https://web.archive.org/web/20261210183512/https://www.ftc.gov/reports/bringing-dark-patterns-light)  - the U.S. Federal Trade Commission's staff report on deceptive design, showing that dark patterns are now a legal and regulatory issue, not just a UX ethics debate.
- [Nielsen Norman Group - Deceptive Patterns](https://www.nngroup.com/articles/deceptive-patterns/)  - a practitioner-oriented overview connecting deceptive patterns to the usability heuristics they violate, with guidance on how honest designs handle the same flows.
