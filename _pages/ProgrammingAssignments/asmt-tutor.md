---
layout: assignment
permalink: /Assignments/Programming/Tutor
title: "CS474: Human Computer Interaction - An Online Tutor"


info:
  coursenum: CS474
  points: 100
  goals:
    - To write a program that builds habits to serve as an online tutor
  rubric:
    - weight: 8
      description: "Hooked loop table (trigger, action, variable reward, investment)"
      preemerging: "No Hooked mapping is included."
      beginning: "The stages are named but not tied to your subject or program."
      progressing: "Each stage has a sentence for your subject, but internal or external triggers or reward types are not separated."
      proficient: "A table in the report gives one entry per stage for your subject, names the trigger type and reward types (tribe, hunt, self), and points to the feature that implements each."
    - weight: 8
      description: "Plain tutoring loop"
      preemerging: "The program does not run, or cannot present an exercise."
      beginning: "An exercise is presented but answers are not checked."
      progressing: "A session presents exercises, checks answers and gives feedback, with one bug or missing step."
      proficient: "A user completes a full practice session: exercises are presented, answers are checked, feedback is given and the loop repeats."
    - weight: 6
      description: "Content bank"
      preemerging: "No exercises are included."
      beginning: "Fewer than 12 exercises, or no answers."
      progressing: "A dozen or so exercises with answers, but no difficulty levels or feedback messages."
      proficient: "At least a dozen exercises with answers, difficulty levels and encouraging feedback, stored so that adding content is trivial (a list of dictionaries or a JSON file)."
    - weight: 6
      description: "Trigger: session start"
      preemerging: "No trigger is implemented."
      beginning: "A generic greeting is shown at the start."
      progressing: "The start of a session refers to the user, but not to their past progress."
      proficient: "The session start refers to the learner's past progress or a reason to continue, and the trigger type is named in the report."
    - weight: 6
      description: "Variable reward"
      preemerging: "Rewards are the same each time, or absent."
      beginning: "Praise varies, but only randomly."
      progressing: "Rewards vary in schedule or in kind, but one reward type is used."
      proficient: "Rewards vary in what is given (not just when) and use more than one type, for example tribe, hunt and self, and the report shows where."
    - weight: 6
      description: "Investment: progress persists between runs"
      preemerging: "Nothing persists between runs."
      beginning: "Progress is saved, but not used the next session."
      progressing: "Streaks or progress persist and are shown, but do not change the next session."
      proficient: "Streaks, progress or preferences persist between runs and improve the next session; the report says what each change did."
    - weight: 8
      description: "Human-centric design: first success without coaching"
      preemerging: "A trivial interface with no signifiers."
      beginning: "Some guidance, but the user does not know what to do at times."
      progressing: "A first-time user reaches a first success with a few ambiguities."
      proficient: "A first-time user starts a session and reaches a first success without verbal coaching, and the interface makes clear what to do next."
    - weight: 6
      description: "Timed testing with classmates"
      preemerging: "No user testing is reported."
      beginning: "One tester is mentioned with no time recorded."
      progressing: "At least two classmates are timed, but the reason they stopped is not recorded."
      proficient: "At least two classmates are timed from start to stop, with when and why they stopped and the mistakes they made."
    - weight: 5
      description: "Design report: initial design and rationale"
      preemerging: "No design report is included."
      beginning: "A design report exists but describes the program only, with no reasons for the design choices."
      progressing: "The report describes the initial design and gives a reason for most choices, but is not in academic journal format or is missing the flowchart or figures."
      proficient: "A LaTeX report in academic journal format describes the initial design and the rationale for each major choice, with the flowchart or figures the assignment calls for."
    - weight: 4
      description: "Design report: stakeholder evaluation"
      preemerging: "No stakeholder testing is reported."
      beginning: "One tester is mentioned, but what they did and said is not recorded."
      progressing: "At least one outside tester's session is documented, including what they did, where they struggled and what they said."
      proficient: "Sessions with several stakeholders are documented, with what each did, where they struggled, what they said afterward, and what you concluded."
    - weight: 4
      description: "Design report: revisions from feedback"
      preemerging: "No revisions are described."
      beginning: "A change is mentioned but is not tied to any tester feedback."
      progressing: "At least one revision is described and tied to a specific observation or comment from a tester."
      proficient: "Each revision is tied to a specific observation or comment, with before and after descriptions and what you would still change."
    - weight: 5
      description: "Ethical reflection: motivation versus manipulation"
      preemerging: "No ethical reflection is included."
      beginning: "Ethics is mentioned in general terms."
      progressing: "The reflection names specific features that could manipulate."
      proficient: "The reflection says where motivation shades into manipulation in your tutor, with specific features and the safeguards you chose."
    - weight: 4
      description: "Code quality and style guide"
      preemerging: "Code structure is absent or departs significantly from the style guide, with no functions or one long block."
      beginning: "Code is split into some functions, but with minor departures from the style guide or repeated code that hurts readability."
      progressing: "Code is organized into well-named functions and mostly follows the style guide, with a few lapses."
      proficient: "Code is organized into small functions with one job each, no repeated code, and follows the style guide throughout."
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted 5 or more days late, or not accepted because the deadline closed 10 days after the due date."
      beginning: "Submitted 2 to 4 days late, so the 10% per day late penalty applies for each day."
      progressing: "Submitted 1 day late, so one 10% late penalty applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing was submitted in the place the directions give, or the link or upload does not open."
      beginning: "Submitted in the right place, but the grader had to work around a problem: a broken link, a second copy, the wrong file type, or the wrong folder."
      progressing: "Submitted once in the right place and format, with one small slip, such as one link that asks for a login or one file in the wrong format."
      proficient: "Submitted once, in the place and format the directions give (the course repository or Canvas upload), with the code, README and report PDF together; every link opens without a login request; the author (or every team member) is named."
    - weight: 5
      description: "Documentation"
      preemerging: "No README and few or no comments in the code."
      beginning: "A README or write-up exists but leaves out how to install and run the work, or the comments only restate the code."
      progressing: "The documentation covers your chosen subject, how to install and run the tutor, how to add content to the content bank, and answers to every question the assignment asks with one gap, and comments or explanations are present at most non-obvious points."
      proficient: "The documentation covers your chosen subject, how to install and run the tutor, how to add content to the content bank, and answers to every question the assignment asks; comments and explanations say why, not just what; a grader can run or follow the work from the documentation alone."
    - weight: 3
      description: "All required files included"
      preemerging: "Two or more required items are missing, or they cannot be opened."
      beginning: "One required item is missing, or an item opens but is empty or unfinished."
      progressing: "Every required item is present, but one is hard to find or needs extra steps to open."
      proficient: "Every required item is present and opens: the program source, the content bank file, the README, and the LaTeX design report as a PDF with its source."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission includes build output, caches or virtual environments, large downloaded data, API keys or other credentials, or several old copies."
      beginning: "Several unneeded items: compiled files, cache folders, IDE or operating system files, or duplicate and old versions."
      progressing: "One or two stray items, such as a .DS_Store file, a __pycache__ folder, or a leftover test file."
      proficient: "Only the required items are included: no compiled files, caches, IDE or operating system files, virtual environments, large data, old copies, or secrets such as API keys."
    - weight: 3
      description: "Organization"
      preemerging: "Everything is in one unlabeled pile, with no folder structure and no way to tell one part of the work from another."
      beginning: "Some structure, but source code, data, report and README are mixed together, or the layout and formatting change from file to file."
      progressing: "A clear layout with one or two inconsistencies in folder structure or formatting."
      proficient: "A clear layout (source code, data, report and README each in an obvious place), the parts appear in a logical order, and formatting is consistent."
    - weight: 3
      description: "Naming"
      preemerging: "Names do not say what they hold, and any names the assignment specifies are ignored."
      beginning: "Some names follow what the assignment specifies, but many others do not say what they hold, or no convention is visible."
      progressing: "Names the assignment specifies are used; all other names follow a reasonable convention, with a few lapses."
      proficient: "Names the assignment specifies are used exactly; all other names follow a reasonable convention of your choosing, applied consistently, and say what each item is."
tags:
  - psychology
  
---
## Purpose, Task, and Criteria

**Purpose.**  This assignment asks you to *apply* the psychology we have been studying - triggers, action, variable reward, and investment from Eyal's Hooked model - to a system whose engagement loop serves the user's own goals (learning) rather than exploiting them.  You will practice designing an engagement loop deliberately, measuring engagement empirically, and reflecting on the ethical line between motivating and manipulating.

**Task.**  Build an online tutoring system in the subject of your choice, structured around the Hooked model, and measure how long test users stay engaged.  Accompany the program with a LaTeX design report documenting your strategic use of each psychological mechanism, your stakeholder testing, and your revisions.

**Criteria.**  Your work is assessed with the rubric above.  Concretely, a strong submission has an identifiable trigger-action-reward-investment loop you can point to in the running program, a first-time user who reaches an early success without coaching, and timed test sessions documented in the report.  The milestones at the end of this page describe what should be working at each checkpoint.


In this assignment, you will develop a habit-leveraging online tutoring system.  You may choose your tutoring subject from this non-exhaustive list of possibilities:

- A tutor for Introduction to Java students
- A video game that does not feature text-based signifier instructions
- Learning another language

Utilize the psychological triggers in the Nir Eyal book Hooked to develop your system, and document your strategic approach.  Test your program with classmates and time how long they are incentivized to remain in the system.

I strongly recommend running your program with your classmates to obtain feedback.  Pay particular attention to the way in which they use the program, and look for "mistakes" that they make along the way.  Don't tell them anything, but consider instead that these "mistakes" may be ambiguities in your program that you can address.  Obtain feedback from them at the end, and document and consider it in any revisions you might make.

In addition to your implementation, be sure to include a LaTeX design report in academic journal format (you can use [Overleaf](https://www.overleaf.com/) for this purpose) that describes your initial design, rationale, stakeholder evaluation, and any subsequent revisions you made from your stakeholder input.

## Getting Started

Design the psychology first; the code follows from it:

1. **Map the Hooked loop on paper.**  For your chosen subject, write one sentence for each stage: What *trigger* brings the learner back (and is it external or internal)?  What is the smallest *action* they take?  What is *variably rewarding* about the feedback (vary the reward, not just the schedule - consider rewards of the tribe, the hunt, and the self)?  What *investment* do they make that improves the next session?  This table goes straight into your design report.
2. **Build a content bank.**  A dozen questions/exercises with answers, difficulty levels, and encouraging feedback messages - a simple list of dictionaries or a JSON file is fine.  Design so adding content is trivial.
3. **Build the plain loop first.**  Present an exercise, accept an answer, give feedback, repeat.  No psychology yet - just a working tutor with a clear, friendly interface (this is also your Human-Centric Design foundation).
4. **Layer in the mechanisms one at a time.**  Add streaks or progress that persists between runs (investment), variable praise/bonus challenges (variable reward), and a session-start hook that references the user's past progress (trigger).  Adding them one at a time lets you say in your report what each one changed.
5. **Time your testers.**  Recruit classmates, start a timer when they begin, and note when (and why) they choose to stop.  Their engagement duration is your primary measurement; their confusion is your primary design feedback.

## Milestones

- **Checkpoint 1 (end of the first few days): the design exists.**  Subject chosen, Hooked-loop table written, content bank drafted, and interface sketched.  You can explain to a classmate exactly which feature will implement which psychological mechanism.
- **Checkpoint 2 (roughly halfway): the plain tutor works.**  A user can complete a full practice session - exercises presented, answers checked, feedback given - and their progress persists between runs.
- **Checkpoint 3 (several days before the deadline): the engagement loop works.**  Triggers, variable rewards, and investment are all implemented and observable in a session.  You have timed at least two classmates using the system, documented and acted on their feedback, and drafted the design report including your ethical reflection on where motivation would shade into manipulation.

## What to Turn In

- Naming: name files clearly and use the same convention throughout.
- Your program's source code (`.py` files), with comments that explain why, not just what.
- Your content bank file (the exercises, answers and feedback messages).
- `README.md`: your chosen subject, how to install and run the tutor, and how to add content to the content bank.
- Your design report as a PDF and its LaTeX source (`.tex` and any figures): your Hooked-loop table, the strategic use of each psychological mechanism, your timed tester sessions, revisions, and your ethical reflection on where motivation shades into manipulation.
- Do not include: compiled files or `__pycache__` folders, virtual environments, IDE or operating system files (such as `.idea`, `.vscode` or `.DS_Store`), large downloaded data, old copies of your work, or API keys and other secrets. For a repository submission, add a `.gitignore` file that excludes these.
- Where to submit: submit through Canvas, as a link to your GitHub repository (make sure the link opens without a login request) or as one zip file. Submit once, and put your name at the top of the README and the report. This is an individual assignment unless your instructor tells you otherwise.
