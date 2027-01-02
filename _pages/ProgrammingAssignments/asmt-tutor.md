---
layout: assignment
permalink: /Assignments/Programming/Tutor
title: "CS474: Human Computer Interaction - An Online Tutor"


info:
  coursenum: CS474
  points: 100
  purpose: "We have spent weeks on the psychology of engagement: triggers, action, variable reward, and the investment that brings a user back. This assignment asks you to put that psychology to work for the user's own goal. You will build a tutor that keeps a learner going because the learner wants to, not because the app nags them."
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
      proficient: "A first-time user starts a session and reaches a first success without verbal coaching, and the interface tells the user what to do next."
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
      proficient: "Sessions with two or more stakeholders are documented, including what each did, where they struggled, what they said afterward, and what you concluded."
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
      preemerging: "Code structure is absent or departs widely from the style guide, with no functions or one long block."
      beginning: "Code is split into a few functions, but it departs from the style guide in places or repeats code."
      progressing: "Code is split into functions whose names say what they do, and it mostly follows the style guide, with a few lapses."
      proficient: "Code is organized into small functions with one job each, no repeated code, and follows the style guide throughout."
    - weight: 4
      description: "On time"
      preemerging: "Not submitted before the deliverable locks (10 days after the due date)."
      beginning: "Submitted two or more days late, before it locks. The late penalty applies for each day."
      progressing: "Submitted up to one day late. One late penalty applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing was submitted in the place the directions give, or the link or upload does not open."
      beginning: "Submitted in the right place, but a problem forced extra work: a broken link, a second copy, the wrong file type, or the wrong folder."
      progressing: "Submitted once in the right place and format, with one small slip, such as one link that asks for a login or one file in the wrong format."
      proficient: "Submitted once, in the place and format the directions give (the course repository or Canvas upload), with the code, README and report PDF together. Every link opens (for the repository, check that I am a collaborator, so I can open it), and the work names its author (or every team member)."
    - weight: 5
      description: "Documented"
      preemerging: "No README and few or no comments in the code."
      beginning: "A README or write-up exists but leaves out how to install and run the work, or the comments only restate the code."
      progressing: "The documentation covers your chosen subject, how to install and run the tutor, how to add content to the content bank, and answers to every question the assignment asks with one gap, and comments or explanations explain most non-obvious points."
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
      beginning: "Three or more unneeded items: compiled files, cache folders, IDE or operating system files, or duplicate and old versions."
      progressing: "One or two stray items, such as a .DS_Store file, a __pycache__ folder, or a leftover test file."
      proficient: "Only the required items are included: no compiled files, caches, IDE or operating system files, virtual environments, large data, old copies, or secrets such as API keys."
    - weight: 3
      description: "Well organized"
      preemerging: "All files are in one folder, and the grader cannot tell which file is which part of the work."
      beginning: "Folders exist, but source code, data, report and README are mixed together, or formatting differs from file to file."
      progressing: "Each part has its own place, with one or two slips in folder structure or formatting."
      proficient: "source code, data, report and README each have their own folder or file, the README says where each one is, and formatting is the same throughout."
    - weight: 3
      description: "Properly named"
      preemerging: "Names do not say what they hold, and the names the assignment specifies are ignored."
      beginning: "Some names follow the assignment, but many others do not say what they hold, or a reader cannot see any convention."
      progressing: "You use the names the assignment specifies; other names follow one convention of your choosing, with a few lapses."
      proficient: "You use the names the assignment specifies exactly; every other name follows one convention of your choosing, applied the same way throughout, and says what the item is."
tags:
  - psychology
  
---
## What to Do

Build an online tutoring system for a subject you choose, shaped around the Hooked model, and measure how long test users stay with it. Write a LaTeX design report that explains where each psychological mechanism lives in your system, what your testers did, and what you changed as a result.

Pick one subject. These are examples, not a menu you must copy:

- A tutor for students in an introductory Java course.
- A video game that teaches without text-based signifier instructions.
- Learning another language.

Use the triggers from Nir Eyal's *Hooked* and say in your report which one each feature implements. Test the program with classmates and time how long they keep going.

Run it with classmates before you polish anything. Watch how they use it. When they get stuck, do not help them out of it: that stumble is often an ambiguity in your design, and it is the most useful feedback you will get. Ask for their thoughts at the end and fold what they say into your revisions.

Your LaTeX report goes in academic journal format; [Overleaf](https://www.overleaf.com/) is fine for writing it. Cover your initial design and why you made each choice, what your stakeholders did and said, and what you revised afterward.

## Getting Started

Design the psychology first, then write the code:

1. **Map the Hooked loop on paper.** For your subject, write one sentence per stage. What trigger brings the learner back, and is it external or internal? What is the smallest action they take? What is variably rewarding about the feedback? Vary the reward itself, not just the schedule: consider rewards of the tribe, the hunt, and the self. What investment do they make that makes the next session better? This table goes straight into your report.
2. **Build a content bank.** A dozen exercises with answers, difficulty levels, and encouraging feedback messages. A list of dictionaries or a JSON file is fine. Make adding content trivial.
3. **Build the plain loop first.** Present an exercise, take an answer, give feedback, repeat. No psychology yet. You want a working tutor with a clear, friendly interface, and this is also your human-centric design foundation.
4. **Layer in the mechanisms one at a time.** Add streaks or progress that survives between runs (investment), variable praise or bonus challenges (variable reward), and a session-start hook that references the learner's past progress (trigger). One at a time, so your report can say what each one changed.
5. **Time your testers.** Recruit classmates, start a timer when they begin, and note when they stop and why. Their engagement time is your main measurement. Their confusion is your main design feedback.

## Milestones

- **Checkpoint 1 (end of the first few days): the design exists.** Subject chosen, Hooked-loop table written, content bank drafted, interface sketched. You can explain to a classmate which feature implements which mechanism.
- **Checkpoint 2 (about halfway): the plain tutor works.** A user can finish a full practice session, with exercises presented, answers checked, and feedback given, and their progress persists between runs.
- **Checkpoint 3 (several days before the deadline): the loop works.** Trigger, variable reward, and investment are all in place and visible in a session. You have timed at least two classmates, documented what they did, and drafted the report, including your ethical reflection on where motivation would shade into manipulation.

## What to Turn In

- Name files clearly and use the same convention throughout. This assignment does not require fixed file names; a convention of your own, applied consistently, is fine.
- Your program's source code (`.py` files), with comments that explain why, not just what.
- Your content bank: the exercises, answers, and feedback messages.
- `README.md`: your subject, how to install and run the tutor, and how to add content.
- Your design report as a PDF and its LaTeX source (`.tex` and any figures): the Hooked-loop table, where each mechanism lives, your timed sessions, your revisions, and your ethical reflection.
- Do not include: compiled files, `__pycache__` folders, virtual environments, IDE or operating system files (`.idea`, `.vscode`, `.DS_Store`), large downloads, old copies, or API keys and other secrets. For a repository submission, add a `.gitignore` that excludes them.
- Submit through Canvas, as a link to your GitHub repository (check that I am a collaborator, so I can open it) or as one zip file. Submit once, and put your name at the top of the README and the report. This is an individual assignment unless your instructor tells you otherwise.

## How It Is Graded

The rubric at the bottom of this page lists every item. Each row has four levels, and the Proficient column describes full credit. The first-draft rubric, if there is one, scores the draft on its own. Read the Proficient column before you start, and again before you submit.

## Self-Check

Before you submit, check that:

- The Hooked loop table names your trigger, action, variable reward and investment, and each appears in the running program.
- A first-time user reaches an early success without coaching, and progress persists between runs.
- You timed at least two classmates, and the report says what they did and what you changed.
- The ethical reflection separates motivating a learner from manipulating one.
- The files are named by one convention, and nothing extra (build files, secrets) is in the submission.
