---
layout: assignment
permalink: /Projects/FinalDesignPlan
title: "CS474: Human Computer Interaction - Final Project Design Plan"


info:
  coursenum: CS474
  points: 10
  purpose: "The design plan makes you decide what you will build, for whom and how you will test it, before you write code."
  goals:
    - To design a human-centered project from stakeholder input before implementing it
  rubric:
    - weight: 9
      description: "Requirements"
      preemerging: "No requirements are documented."
      beginning: "A short list of features with no users or goals."
      progressing: "Requirements are listed with users and goals, but some are untestable."
      proficient: "Requirements are documented, tied to stakeholder input, and each can be tested."
    - weight: 9
      description: "UI/UX workflow"
      preemerging: "No workflow is described."
      beginning: "A list of screens with no path between them."
      progressing: "The workflow covers the main task, with missing steps or error paths."
      proficient: "The workflow shows each step of the main tasks, including what happens when the user makes a mistake."
    - weight: 9
      description: "Affordances and signifiers"
      preemerging: "Not discussed."
      beginning: "Terms are used without examples."
      progressing: "Affordances and signifiers are identified for some interactions."
      proficient: "Each main interaction has its affordances and signifiers identified, and the plan says what tells the user what to do."
    - weight: 7
      description: "Modalities"
      preemerging: "Not discussed."
      beginning: "Modalities are named only."
      progressing: "Modalities are discussed with limited reasons."
      proficient: "The chosen modalities are justified, and their accessibility consequences are discussed."
    - weight: 9
      description: "Design testing plan"
      preemerging: "No testing is planned."
      beginning: "Testing is mentioned without who, what or how."
      progressing: "A test plan names the testers and tasks, with no measures."
      proficient: "A test plan names the stakeholders as testers, the tasks, and what you will observe and record."
    - weight: 9
      description: "Wireframe"
      preemerging: "No wireframe is included."
      beginning: "A hand sketch or a partial wireframe with no link."
      progressing: "A Figma or Lucidchart wireframe is linked, with some screens missing."
      proficient: "A Figma or Lucidchart wireframe covers every main screen, and its link opens."
    - weight: 12
      description: "Prototype shown to a stakeholder, with feedback"
      preemerging: "You did not show a prototype to a stakeholder."
      beginning: "You showed a prototype but recorded no feedback."
      progressing: "You recorded a stakeholder's feedback, with few details."
      proficient: "You showed the wireframe and prototype to a stakeholder and documented their feedback in detail."
    - weight: 8
      description: "Revisions based on feedback"
      preemerging: "No revisions are reported."
      beginning: "A revision is mentioned but not tied to feedback."
      progressing: "Revisions are tied to feedback, with some left unexplained."
      proficient: "Each revision is tied to specific feedback, and the plan says how the design changed."
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Submission logistics"
      preemerging: "Nothing was submitted in the place the directions give, or the link or upload does not open."
      beginning: "Submitted in the right place, but a problem forced extra work: a broken link, a second copy, or the wrong file type."
      progressing: "Submitted once in the right place and format, with one small slip, such as one link that asks for a login."
      proficient: "Submitted once through Canvas as a PDF with its LaTeX source, with the wireframe link in the document. Every link opens without a login request, and the plan names every team member."
    - weight: 5
      description: "Documented"
      preemerging: "The plan has no explanation of its sections."
      beginning: "Sections exist but do not say how the stakeholder input shaped them."
      progressing: "Sections explain the design, with one gap in the stakeholder input or the references."
      proficient: "Each section says where its content came from (stakeholder input or course material), and references and figures are credited."
    - weight: 3
      description: "All required files included"
      preemerging: "Two or more required items are missing, or they cannot be opened."
      beginning: "One required item is missing, or an item is empty or unfinished."
      progressing: "Every required item is present, but one is hard to find or needs extra steps to open."
      proficient: "Every required item is present and opens: the design plan PDF, its LaTeX source, and the wireframe link."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission includes build output, large downloaded files, credentials, or several old copies."
      beginning: "Three or more unneeded items: LaTeX build files, IDE or operating system files, or old versions."
      progressing: "One or two stray items, such as a .DS_Store file or a leftover draft."
      proficient: "Only the required items are included: no build files, IDE or operating system files, old copies, or secrets."
    - weight: 4
      description: "Well organized"
      preemerging: "All content is in one block with no section headings."
      beginning: "Sections exist but are out of order, or formatting differs from section to section."
      progressing: "Sections follow the order requirements, workflow, affordances and signifiers, modalities, testing, feedback and revisions, with one or two slips in formatting."
      proficient: "The plan follows the order requirements, workflow, affordances and signifiers, modalities, testing, feedback and revisions, with consistent formatting."
    - weight: 3
      description: "Properly named"
      preemerging: "Names do not say what they hold, and the names the assignment specifies are ignored."
      beginning: "Some names follow the assignment, but many others do not say what they hold, or a reader cannot see any convention."
      progressing: "You use the names the assignment specifies; other names follow one convention of your choosing, with a few lapses."
      proficient: "You use the names the assignment specifies exactly; every other name follows one convention of your choosing, applied the same way throughout, and says what the item is."

tags:
  - project

---

## What to Do

This is the design plan for your [Final Project]({{ site.baseurl }}/Projects/Final). Create a design plan in LaTeX that documents the requirements, UI/UX workflow, affordances and signifiers, modalities, and design testing, based on the stakeholder input you obtained. Include a Figma or Lucidchart wireframe to describe your user interface. Show that interface and your prototype implementation to a stakeholder, and document the feedback that you receive from them. Also document how you revise your project based on this feedback.

## What to Turn In

Submit once per team, through Canvas. One team member submits, and every team member is named in the document and in the submission comment.

- Your design plan as a PDF, with the link to your Figma or Lucidchart wireframe in it.
- The LaTeX source (`.tex` and any figures).
- Do not include: LaTeX build files (`.aux`, `.log`, `.out`), IDE or operating system files, or old copies.

## How It Is Graded

The rubric at the bottom of this page has a row for each part of the plan, the prototype shown to a stakeholder, and your revisions, plus the standard rows for submitting. The Proficient column describes full credit.

## Self-Check

Before you submit, check that:

- The plan covers requirements, UI/UX workflow, affordances and signifiers, modalities and design testing.
- The wireframe link opens without a login request.
- A stakeholder saw the prototype, and the document says what they said and what you changed.
- Every team member is named, and the files are named by one convention.
