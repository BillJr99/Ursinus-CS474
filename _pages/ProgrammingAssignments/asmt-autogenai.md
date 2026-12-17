---
layout: assignment
permalink: /Assignments/Programming/AutoGenAI
title: "CS474: Human Computer Interaction - AI Agents using AutoGen and OpenAI"


info:
  coursenum: CS474
  points: 100
  goals:
    - "Experiment with building, defining, and customizing AI agents and skills in AutoGen Studio."
    - "Create and run a session in AutoGen Studio's Playground using a predefined workflow."
    - "Comprehend the principles and methods of creating custom agents programmatically using the AutoGen library."
    - "Implement a custom AI solution using AutoGen, focusing on a specific application."
    - "Evaluate the capabilities and limitations of retrieval-augmented generation agents within the AutoGen framework."
    
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan: chosen application and Part 1 features"
        one: "No plan yet."
        two: "A chosen application but no Part 1 features or test plan."
        three: "A chosen application, the Part 1 features you need and why, and how you will check it works."
      - description: "Working start: Studio and agent"
        one: "Studio or a programmatic agent does not run on your machine."
        two: "Studio or the programmatic agent runs, but not both."
        three: "A Studio session runs and your agent demonstrably calls one custom skill."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question is asked, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted after the draft deadline closed, or not submitted."
        two: "Submitted 1 or more days late, so the late penalty applies."
        three: "Submitted on or before the due date and time."
      - description: "Documentation and submission logistics"
        one: "No README or notes, or the draft is not where the directions say to put it."
        two: "Notes are included but do not say how to run what exists so far, or one link or file does not open."
        three: "A README or note says how to run what exists so far; the draft is submitted once, in the right place, and opens."
      - description: "Files, organization and naming"
        one: "Files are missing or unlabeled, or the folder holds build output, caches or secrets."
        two: "Files are present but some are extra, hard to find, or named so that no one can tell what they hold."
        three: "Only the needed files are included, in a clear layout, with names the assignment specifies and otherwise a consistent convention of your choosing."
  rubric:
    - weight: 4
      description: "Part 1.1: AutoGen Studio session and custom skill"
      preemerging: "No Studio session or skill is shown."
      beginning: "The stock visualization session runs, but no custom skill was added."
      progressing: "The stock session runs and a sample skill was added, but the agent's use of it is not shown."
      proficient: "A Studio session ran the stock visualization workflow and a session used your new skill, with screenshots or a transcript of both."
    - weight: 4
      description: "Parts 1.2 and 1.3: programmatic agent with a custom function"
      preemerging: "No programmatic agent runs."
      beginning: "An assistant and user proxy agent run, but without a custom function."
      progressing: "A custom function is registered, but the transcript does not show the agent calling it."
      proficient: "The assistant and user proxy agents run from your OAI_CONFIG_LIST-based config and the transcript shows the agent calling a registered function."
    - weight: 4
      description: "Part 1.4: retrieval-augmented agent"
      preemerging: "No RAG agent is shown."
      beginning: "A RAG agent is set up but cannot answer questions from the documents."
      progressing: "A RAG agent answers questions from documents in docs, with at least one wrong or unsupported answer left unexplained."
      proficient: "A RAG agent reads documents from docs and answers questions from them, with at least one example that shows its capabilities and one that shows a limitation."
    - weight: 3
      description: "Part 1.5: multi-agent group chat"
      preemerging: "No group chat is shown."
      beginning: "Several agents are defined but do not converse."
      progressing: "A group chat runs with distinct personas, but the roles overlap."
      proficient: "A GroupChat with agents of distinct personas completes a task, and the transcript shows each agent contributing."
    - weight: 3
      description: "Part 1.6: LangChain tool as a custom function"
      preemerging: "No LangChain tool is shown."
      beginning: "A tool is installed but not called by an agent."
      progressing: "An agent calls a LangChain tool, with errors in the result."
      proficient: "An agent calls a LangChain tool (such as StackExchange) as a custom function and the transcript shows the result used."
    - weight: 7
      description: "Part 2: solution runs end to end"
      preemerging: "The solution does not run, or cannot finish a session."
      beginning: "A session runs end to end, but only with stock agents and skills."
      progressing: "A session runs end to end using at least one custom skill or persona; bad input or an unanswerable query is not handled."
      proficient: "A session runs end to end using several custom skills or agents; the transcript shows them invoked, and foreseeable failures are handled or documented."
    - weight: 7
      description: "Custom agents and skills for the application"
      preemerging: "No working custom agent or skill is submitted."
      beginning: "A custom skill or agent follows the tutorial with only cosmetic changes."
      progressing: "At least one skill adds new functionality and one persona is tailored by its system message."
      proficient: "Several skills and tailored agents work together, and the write-up explains why each agent and skill exists and which Part 1 features were chosen and why."
    - weight: 5
      description: "Human-centric design of the conversation"
      preemerging: "A trivial chat with no regard for what the user should say or expect."
      beginning: "Some guidance is given, but the user is unsure what to do or what the agent can do."
      progressing: "The user can complete a task in most cases, with a few ambiguities."
      proficient: "A first-time user can complete a real task without coaching; prompts say what the system can and cannot do."
    - weight: 4
      description: "Hooked framework and engagement timing"
      preemerging: "The Hooked model is not used."
      beginning: "The Hooked model is named but not tied to features."
      progressing: "Triggers, action, variable reward or investment are tied to features, with no timed test."
      proficient: "Each part of the Hooked model is tied to a feature, and testers' time in the system is recorded."
    - weight: 4
      description: "Design report: initial design and rationale"
      preemerging: "No design report is included."
      beginning: "A design report exists but describes the program only, with no reasons for the design choices."
      progressing: "The report describes the initial design and gives a reason for most choices, but is not in academic journal format or is missing the flowchart or figures."
      proficient: "A LaTeX report in academic journal format describes the initial design and the rationale for each major choice, with the flowchart or figures the assignment calls for."
    - weight: 3
      description: "Design report: stakeholder evaluation"
      preemerging: "No stakeholder testing is reported."
      beginning: "One tester is mentioned, but what they did and said is not recorded."
      progressing: "At least one outside tester's session is documented, including what they did, where they struggled and what they said."
      proficient: "Sessions with several stakeholders are documented, with what each did, where they struggled, what they said afterward, and what you concluded."
    - weight: 3
      description: "Design report: revisions from feedback"
      preemerging: "No revisions are described."
      beginning: "A change is mentioned but is not tied to any tester feedback."
      progressing: "At least one revision is described and tied to a specific observation or comment from a tester."
      proficient: "Each revision is tied to a specific observation or comment, with before and after descriptions and what you would still change."
    - weight: 3
      description: "Personalization discussion and recorded queries"
      preemerging: "No tester queries or personalization ideas are recorded."
      beginning: "Queries are listed, but the agent's responses are not."
      progressing: "Another student's queries and the responses are recorded, with a short discussion of personalization."
      proficient: "Another student's queries and your responses are recorded, with specific ways you could add personalization."
    - weight: 4
      description: "Re-creation tutorial"
      preemerging: "No tutorial is included."
      beginning: "A tutorial exists but a reader could not rebuild the solution from it."
      progressing: "A tutorial lists the main steps, but leaves out configuration or dependencies."
      proficient: "A tutorial lets a reader re-create the solution: dependencies, configuration (without keys), skills, agents and run commands in order."
    - weight: 4
      description: "Ethics reflection"
      preemerging: "No reflection on the ethics of the solution is included."
      beginning: "A reflection mentions ethics in general terms."
      progressing: "A reflection names specific risks (for example, replacing a faculty advisor with a virtual one)."
      proficient: "A reflection names specific risks, weighs whether the solution should be used at all, and states what safeguards you would add."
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
      progressing: "The documentation covers how to install AutoGen and Studio, the config file layout (without the key), the exact command to run each part, and answers to every question the assignment asks with one gap, and comments or explanations are present at most non-obvious points."
      proficient: "The documentation covers how to install AutoGen and Studio, the config file layout (without the key), the exact command to run each part, and answers to every question the assignment asks; comments and explanations say why, not just what; a grader can run or follow the work from the documentation alone."
    - weight: 3
      description: "All required files included"
      preemerging: "Two or more required items are missing, or they cannot be opened."
      beginning: "One required item is missing, or an item opens but is empty or unfinished."
      progressing: "Every required item is present, but one is hard to find or needs extra steps to open."
      proficient: "Every required item is present and opens: the Part 1 scripts, your Part 2 solution and skills, the docs folder or its source, saved transcripts, the design report PDF with its source, the re-creation tutorial and the ethics reflection."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission includes the work and groupchat output folders, an OAI_CONFIG_LIST or other file containing the class API key, build output, large downloaded data, API keys or other credentials, or several old copies."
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
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  readings:
    - rtitle: "AutoGen Studio - Interactively Explore Multi-Agent Workflows"
      rlink: "https://microsoft.github.io/autogen/blog/2023/12/01/AutoGenStudio/"
    - rtitle: "AutoGen Studio"
      rlink: "https://github.com/microsoft/autogen/tree/main/python/packages/autogen-studio"
    - rlink: "https://microsoft.github.io/autogen/docs/Use-Cases/agent_chat/#diverse-applications-implemented-with-autogen"
      rtitle: "Multi-agent Conversation Framework"
    - rlink: "https://web.archive.org/web/20240527213708/https://www.mlq.ai/building-ai-agents-autogen/"
      rtitle: "Building AI Agents with AutoGen"
    - rlink: "https://microsoft.github.io/autogen/blog/2023/10/18/RetrieveChat/"
      rtitle: "Retrieval-Augmented Generation (RAG) Applications with AutoGen"
    - rlink: "https://web.archive.org/web/20240918081905/https://github.com/microsoft/autogen/blob/main/notebook/agentchat_groupchat.ipynb"
      rtitle: "Auto Generated Agent Chat: Group Chat"
    - rlink: "https://web.archive.org/web/20231212085424/https://github.com/microsoft/autogen/blob/main/notebook/agentchat_langchain.ipynb"
      rtitle: "Auto Generated Agent Chat: Task Solving with Langchain Provided Tools as Functions"
      
tags:
  - ai
  - gpt
  - psychology
  
---
## Purpose, Task, and Criteria

**Purpose.**  This assignment develops your ability to build *conversational agent systems* - the fastest-growing interaction modality in modern software - and to evaluate them as HCI artifacts, not just as code.  You will practice composing agents, skills, and knowledge bases; applying engagement psychology to a conversational interface; and reflecting on the ethics of automating a human role.

**Task.**  Work through the AutoGen tutorial in Part 1 (Studio, programmatic agents, custom skills, RAG, and multi-agent group chat), then design and build your own personalized agent solution in Part 2, testing it with classmates and documenting the work in a LaTeX design report plus a re-creation tutorial and ethics reflection.

**Criteria.**  Your work is assessed with the rubric above.  Concretely, a strong submission demonstrates custom skills and agent personas that your application actually invokes during a session, a first-time user accomplishing a real task through your agent, and a report that ties design decisions to stakeholder feedback and to the Hooked psychological framework.  The milestones at the end of this page describe what should be working at each checkpoint.


In recent years, AI has transformed from an estimator/predictor to a creator with the advent of generative AI.  With the progression of agent systems, AI has become a "doer" capable of engaging multiple personas (or "agents") in conversatios oriented around problem solving.  In this assignment, we will explore the creation of custom AI agents, and develop our own personalized AI solution. 

## Part 1 - Introduction to AutoGen

[AutoGen](https://github.com/microsoft/autogen) is a Microsoft framework that allows you to define various agents that can interact with one another to solve problems using AI.  They can prompt the user for context and input that they use to work together to solve a problem according to a workflow that you can customize.  For example, whereas traditional Chat GPT can create text to respond to questions, an agent can take a problem statement and call functions, invoke APIs, and converse with other agents to provide custom solutions to your inquiry.  

### Part 1.1 - AutoGen Studio - A No-Code Solution

You can specify AutoGen agent behaviors, and invoke those behaviors, in Python.  However, there is also a no-code solution called [AutoGen Studio](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-studio) in which you can add skills, define agents, and chat with the resulting system using a web interface.  You can install this web interface directly within your local environment.  To do this, run:

```
export HISTIGNORE='*' # skip on Windows
pip install autogenstudio autogen
pip uninstall pyautogen
pip install pyautogen
pip install pyautogen[retrievechat] # pip install pyautogen\[retrievechat\] on zsh shells (mac)
export AUTOGEN_USE_DOCKER=0 # set AUTOGEN_USE_DOCKER=0 on Windows, or $env:AUTOGEN_USE_DOCKER=0 on PowerShell (VSCode)
export OPENAI_API_KEY=<your key here> # replace export with set on Windows, or with $env: on PowerShell as above
autogenstudio ui --port 8081
```

An API key will be provided to you for use in this class.  Please shut down your applications when you're not using them, to avoid incurring additional charges against this API key!  Your instructor is funding this API key directly, and is sharing it with the entire class.  Please be judicious about its usage.  You are welcome to create an account and key for yourself for further exploration, but this is not required for this class.

Once this executes, you can open the autogen tool using a web browser by navigating to [http://localhost:8081](http://localhost:8081).

To try it out, click on the **Build** tab and select **Skills** from the left menu.  You can click on the sample skills to view the code that drives each.  Notice that each invokes a custom API to answer your question (such as scraping a web page, or writing code to create visualizations in `matplotlib`, etc.).  Agents can invoke these skills, which you can think of as functions, to answer questions.

In the **Agents** menu, you can create your own custom agents.  It's possible to do this directly from the **Workflows** section, so just take a look at some of the provided agents for now.  Notice that they can import skills as well as language models like `gpt-4` to answer questions.

In the **Workflows** menu, you can connect an agent to skills by selecting each through the menu.  Try creating one of your own that uses some of the example skills provided.  In this example, we'll use the **Visualization Workflow** which uses the **Visualization Agent** to generate plots using `matplotlib` in Python.

#### Part 1.1.1 - Creating a Session

Click on the **Playground** Tab, and click **New** under **Sessions** on the left menu.  Choose the **Visualization Workflow**, and ask it the following query (from the [Microsoft autogen GitHub repository tutorial page](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-studio)):

```
Plot a chart of NVDA and TESLA stock price YTD from January 1 of this year to the current date. Save the result to a file named nvda_tesla.png
```

Simply paste this query into the workflow chat page, and give it a few moments to execute.  The chatbot will install Python dependencies for `matplotlib` and other libraries, so this will take a few minutes, but you'll see a plot of the stock when it is finished!

Click below the image to expand the messages.  It provides not only the image that it saved to your session, but also the code that it generated to execute your request.  The agent ran that code automatically.  Sometimes, agents will require more information from the user, and it will ask you questions that you can type in just as with a traditional GPT.  In this case, no such additional information should be needed to answer your query, so you should just see the result.

#### Part 1.1.2 - Creating Custom Skills

Go back to the **Skills** menu under the **Build** tab.  You can click **New** to create a new Skill, which provides the agent additional functionality that it can execute.

Here is a simple example that generates a random story given a theme.  It's not terribly creative as this is a deliberately minimal example, but you could imagine substituting API calls here to execute outside functionality.  Try pasting this into a new Skill definition, and give your Skill a name.

```python
import random

def generate_story(theme):
    """
    Generates a short story based on the given theme.

    Args:
    theme (str): The theme of the story.

    Returns:
    str: A short story.
    """

    # Sample beginnings, middles, and endings for the story
    beginnings = [
        "Once upon a time, in a distant land, ",
        "In a small village, surrounded by mountains, ",
        "In a futuristic city, where technology ruled, "
    ]

    middles = [
        "a young hero decided to embark on a journey, ",
        "an unexpected event turned everything upside down, ",
        "a mysterious figure appeared, offering a challenge, "
    ]

    endings = [
        "and thus, the adventure came to a joyful end.",
        "which led to unexpected friendships and lessons learned.",
        "and the hero's courage changed their world forever."
    ]

    # Randomly select parts of the story
    beginning = random.choice(beginnings)
    middle = random.choice(middles)
    ending = random.choice(endings)

    # Combine the parts to form the story
    story = f"{beginning}when {theme}, {middle}{ending}"

    return story
```

Now, create a new workflow, and when it asks you to specify the Agent, click on the button to customize the Agent.  Under the list of skills you will see an **Add** button, and you can add this new Skill to the list that it can execute.

Go back to the **Playground** and set up a Session with this new workflow.  Tell it to tell you a story about something (you can make up what it is).  The chatbot will take your theme, pass it as a parameter to the skill, and provide you with the response!

### Part 1.2 - Creating Custom Agents with AutoGen

AutoGen Studio is a front-end user interface to AutoGen, but you can create these agents programmatically directly through the AutoGen library.  To do this, we will first provide our OpenAI API key similar to the way we did before.  This time, we'll add the key to a dictionary file, which we'll load in our Python program.  Create a file called `OAI_CONFIG_LIST` and populate it as follows:

```
[
    {
        "model": "gpt-4",
        "api_key": "<your api key here>"
    }
]
```

In addition, create a working directory for the chatbot to store files.  We'll call ours `work`:

```
mkdir work
```

Now, your Python program can do the following:

```python
from autogen import AssistantAgent, UserProxyAgent, config_list_from_json
import autogen

config_list = autogen.config_list_from_json(
    env_or_file="OAI_CONFIG_LIST",
    file_location=".",
    filter_dict={
        "model": {
            "gpt-4",
            "gpt4",
            "gpt-4-32k",
            "gpt-4-32k-0314",
            "gpt-35-turbo",
            "gpt-3.5-turbo",
        }
    },
)
assistant = AssistantAgent("assistant", llm_config={"config_list": config_list})
user_proxy = UserProxyAgent("user_proxy", code_execution_config={"work_dir": "work"})
user_proxy.initiate_chat(assistant, message="Plot a chart of NVDA and TESLA stock price YTD from January 1 of this year to the current date.")
```

This creates the agent (`assistant`), configured with our API key by passing it the filename in which the key is provided, and the user proxy agent (`user_proxy`) which acts as the user typing in questions to the chatbot agent.  Calling `initiate_chat` will pass the message to the chatbot agent, and any followup questions will be prompted to you by the `user_proxy` agent.  Otherwise, the result will appear on-screen.  Of course, this is a console application, so the plot won't appear like it did with AutoGen Studio.  Instead, it will provide you the code that you can execute to generate the plot for yourself, and if the agent is able to execute that code, it will output the plot file to your working directory (called `work`).

### Part 1.3 - Creating Custom Skills

These agents can also provide custom functionality similar to the "Skills" we saw in the AutoGen Studio UI.  Here, they're just functions.

Start out by defining your `config_list` as before to specify your OpenAI API key, and import the following packages:

```python
import json
import os
from typing_extensions import Annotated

import autogen
from autogen import AssistantAgent, UserProxyAgent
```

This time, we'll specify an LLM configuration dictionary that specifies a timeout for calling these custom functions, and we'll pass our `config_list` to that to initialize this particular agent (from the [Microsoft autogen documentation](https://microsoft.github.io/autogen/docs/Use-Cases/agent_chat/#diverse-applications-implemented-with-autogen)):

```python
llm_config = {
    "config_list": config_list,
    "cache_seed": 42,
    "timeout": 120,
}
```

Now, you can create an assistant agent and a user proxy agent, just like before, but we'll specify some custom behaviors (from the [Microsoft autogen documentation](https://microsoft.github.io/autogen/docs/Use-Cases/agent_chat/#diverse-applications-implemented-with-autogen)):

```python
chatbot = autogen.AssistantAgent(
        name="chatbot",
        system_message="You are a chatbot assistant that generates a random number using only the function provided.  Reply with TERMINATE when your task is done.",
        llm_config=llm_config
)

user_proxy = autogen.UserProxyAgent(
        name="user_proxy",
        is_termination_msg=lambda x: x.get("content", "") and x.get("content", "").rstrip().endswith("TERMINATE"),
        human_input_mode="NEVER", # or ALWAYS by default
        max_consecutive_auto_reply=10
)
```

The `system_message` allows you to tell the chatbot more about itself.  You could make it a professor, a student, a travel agent, or anything you can imagine.  Here, we'll tell the agent that it should execute a custom function that we will provide it in order to answer questions.  To help us determine when the response has ended, we'll tell it to respond with the word "TERMINATE" when it has finished.

The `user_proxy` specifies an `is_termination_msg` function that returns true when the message ends with the word `TERMINATE`.  Since we told the agent to respond with `TERMINATE` when it is finished, this gives us an easy way to know when to stop providing input to the chatbot agent.  We also tell it that it can converse with the user agent up to 10 times before finishing.  In this simple example, we will likely never reach that limit.

Additionally, there is a parameter `human_input_mode` which is set to `NEVER`.  This can be changed to `ALWAYS` (or removed as `ALWAYS` is the default) to allow the chatbot to prompt the user with questions for feedback or additional context.

Next, let's provide a custom function to the chatbot, to give it a "Skill" like we did earlier:

```python
@user_proxy.register_for_execution()
@chatbot.register_for_llm(description="Random number generator.")
def gen_random(n: Annotated[int, "Upper limit for random number generation"]) -> str:
    import random
    value = random.randint(0, n)
    return f"{value}"
```

This minimal example tells the agent that it can call the `gen_random` function to compute a random number up to a certain threshold, given as a parameter.  The agent will extract this parameter from your input message, and pass it to the function automatically.

Finally, initiate the chatbot as follows:

```python
user_proxy.initiate_chat(
        chatbot,
        message="Generate 5 random numbers up to 100"
)
```

### Part 1.4 - Retrieval-Augmented Generation Agents with AutoGen

You can also provide your own knowledge base documents that the agent can use to formulate its responses.  For example, we could download the [Ursinus course catalog](https://www.ursinus.edu/live/files/5040-catalog-2023) as a PDF, and save it in a `docs` subdirectory of our project, and our agent would read that document and use it to formulate responses.  We could populate this directory with other documents as well (for example, past course catalogs).

As before, set up your `config_list` and `llm_config` variables, and import the following packages:

```python
import json
import os

import autogen
from autogen.agentchat.contrib.retrieve_assistant_agent import RetrieveAssistantAgent
from autogen.agentchat.contrib.retrieve_user_proxy_agent import RetrieveUserProxyAgent
```

And, as before, create your chatbot and user proxy agents (from the [Microsoft autogen blog post about Retrieval-Augmented Generation (RAG)](https://microsoft.github.io/autogen/docs/Use-Cases/agent_chat/#diverse-applications-implemented-with-autogen)):

```python
assistant = RetrieveAssistantAgent(
    name="assistant",
    system_message="You are a helpful assistant.",
    llm_config=llm_config,
)

ragproxyagent = RetrieveUserProxyAgent(
    name="ragproxyagent",
    max_consecutive_auto_reply=3,
    retrieve_config={
        "task": "qa",
        "docs_path": [
            os.path.join(os.path.abspath(""), "docs"),
        ]
    }
)
```

This agent reads documents from the `docs` directory, under the current directory.  Now, you can interact with the agent like before:

```python
assistant.reset()
ragproxyagent.initiate_chat(assistant, message=ragproxyagent.message_generator, problem="Recommend courses based on my interest in Machine Learning and Biomedicine")
```

Since the catalog knows when courses are generally offered, and what prerequisites courses have, etc., you could ask it more interesting questions like "Suggest courses for the Fall Semester of 2024 for a Computer Science major."  Additionally, you could add documents to the knowledge base repository that provide information about major requirements.  `docs_path` supports URL's, so you could provide it the URL of the course major page itself and create a "virtual advisor" agent.

### Part 1.5 - Multi-Agent Collaborations

You can create multiple agents by providing custom personas via the agent `system_message` (from the [Microsoft autogen GroupChat Documentation](https://web.archive.org/web/20240918081905/https://github.com/microsoft/autogen/blob/main/notebook/agentchat_groupchat.ipynb)):

```python
import autogen
from autogen import AssistantAgent, UserProxyAgent, config_list_from_json

coder = autogen.AssistantAgent(
    name="Coder",
    llm_config=llm_config,
)

pm = autogen.AssistantAgent(
    name="Product_manager",
    system_message="Creative in software product ideas.",
    llm_config=llm_config,
)

qa = autogen.AssistantAgent(
    name="Tester",
    system_message="QA expert in unit, regression, and user acceptance testing.",
    llm_config=llm_config,
)

rq = autogen.AssistantAgent(
    name="Requirements_Engineer",
    system_message="Software requirements expert capable of interfacing between the product manager, tester, and user proxy agent to ensure software meets user needs.",
    llm_config=llm_config,
)
```

To create the group of agents, pass an array to the `GroupChat` constructor:

```python
groupchat = autogen.GroupChat(agents=[user_proxy, coder, pm, qa, rq], messages=[], max_round=100)
manager = autogen.GroupChatManager(groupchat=groupchat, llm_config=llm_config)
```

And initiate with a user proxy agent as usual:

```python
user_proxy = autogen.UserProxyAgent(
    name="User_proxy",
    system_message="A human admin.",
    code_execution_config={
        "last_n_messages": 2,
        "work_dir": "groupchat",
        "use_docker": False,
    },  # Please set use_docker=True if docker is available to run the generated code. Using docker is safer than running the generated code directly.
    human_input_mode="TERMINATE",
)

user_proxy.initiate_chat(
    manager, message="Work with the requirements engineer to propose a new software product that allows students to identify courses according to their interests, and work with the coder a solution in Python and flask using the MVC framework that queries a relational database in sqlite to allow students to identify such courses.  Specify detailed requirements to be implemented by the coder.  Include API URL endpoints in REST that use the CRUD pattern, and write classes that will be written to the database.  Create unit tests for all code modules via the testing agent.  It is not necessary to execute the code locally, so there is no need to run python or install any libraries directly; just write and save the code to the workng directory.  When finished, reply with the word TERMINATE to end your interaction with the other agents.  When you receive TERMINATE from an agent, stop communicatig with that agent."
)
```

Don't forget your `config_list` and `llm_config` configuration objects as before, and create a directory called `work` and called `groupchat` to save the intermediate files created by the agents.

### Part 1.6 - Invoking Langchain Tools As Custom Functions

[LangChain](https://www.langchain.com/) provides toolchain [integrations](https://python.langchain.com/docs/integrations/tools) to connect to API and search functionality such as Google, StackExchange, and others.  You can integrate these into your autogen agents by providing these as custom functions that the agents can invoke, just as we did in Part 1.3 above.

Install langchain and the Stack Exchange integration as follows:

```
pip install Langchain stackapi
```

Set up your agents and configuration like you did in Part 1.3:

```python
import json
import os
from typing_extensions import Annotated

import autogen
from autogen import AssistantAgent, UserProxyAgent

chatbot = autogen.AssistantAgent(
        name="chatbot",
        system_message="You are a chatbot assistant that searches Stack Exchange using the provided function to answer coding questions.  Reply with TERMINATE when your task is done.",
        llm_config=llm_config
)

user_proxy = autogen.UserProxyAgent(
        name="user_proxy",
        is_termination_msg=lambda x: x.get("content", "") and x.get("content", "").rstrip().endswith("TERMINATE"),
        human_input_mode="NEVER", # or ALWAYS by default
        max_consecutive_auto_reply=10
)
```

This time, we'll map a function that invokes the langchain functionality to query StackExchange:

```python
@user_proxy.register_for_execution()
@chatbot.register_for_llm(description="Stack Exchange query.")
def query_stackexchange(q: Annotated[str, "Query for Stack Exchange"]) -> str:
    import stackapi
    from langchain_community.utilities import StackExchangeAPIWrapper
    stackexchange = StackExchangeAPIWrapper()
    result = stackexchange.run(q)
    return result
```

And, as usual, kick off the agent:

```python
user_proxy.initiate_chat(
        chatbot,
        message="Help me figure out what no module named pycrypto means."
)
```

## Part 2 - Developing Your own AI Solution

Using the AutoGen AI Studio or the AutoGen library, create a custom agent with skills for a personalized solution (for example, a "virtual academic advisor," or a programming tutor, etc.).  

You may select from this non-exhaustive list of possibilities:

- A tutor for Introduction to Java students
- A video game that does not feature text-based signifier instructions
- Learning another language

Utilize the psychological triggers in the Nir Eyal book Hooked to develop your system, and document your strategic approach.  Test your program with classmates and time how long they are incentivized to remain in the system.

I strongly recommend running your program with your classmates to obtain feedback.  Pay particular attention to the way in which they use the program, and look for "mistakes" that they make along the way.  Don't tell them anything, but consider instead that these "mistakes" may be ambiguities in your program that you can address.  Obtain feedback from them at the end, and document and consider it in any revisions you might make.

In addition to your implementation, be sure to include a LaTeX design report in academic journal format (you can use [Overleaf](https://www.overleaf.com/) for this purpose) that describes your initial design, rationale, stakeholder evaluation, and any subsequent revisions you made from your stakeholder input.  Ask another student to execute queries against your chatbot., and record which queries they execute and your responses, and discuss ways in which you could add additional personalization capabilities to your solution.

Write up a tutorial to re-create your solution.  In addition, reflect upon the ethical considerations of using your solution.  For example, what could go wrong by replacing a faculty advisor with a virtual one; does this mean one should not use a virtual advising solution at all?

## Getting Started

Part 1 of this page is itself the scaffold - work through it in order rather than jumping straight to your own solution:

1. **Get one Studio session working (Part 1.1).**  Install AutoGen Studio, configure the class API key, and run the stock visualization workflow.  This confirms your environment and key before you write any code.  Remember to shut the tool down when not in use - the class shares one API key.
2. **Add the sample custom skill (Part 1.1.2)** and watch an agent invoke it.  Understanding the skill-invocation flow in the UI makes the programmatic version much easier to follow.
3. **Reproduce the programmatic agent (Parts 1.2-1.3).**  Get the minimal AssistantAgent/UserProxyAgent pair running, then register one custom function and confirm the agent actually calls it (add a print inside your function to be sure).
4. **Pick the Part 1 features your application needs.**  RAG (Part 1.4) if your solution needs a knowledge base; group chat (Part 1.5) if it benefits from multiple personas; LangChain tools (Part 1.6) if it needs outside APIs.  You do not need all of them - you need the right ones, and your report should say why.
5. **Prototype your Part 2 solution with one user path.**  Get a single realistic conversation working end-to-end before broadening; save transcripts as you go - they are evidence for your report.

## Milestones

- **Checkpoint 1 (end of the first week): the tutorial works.**  AutoGen Studio runs a stock workflow session on your machine, and your programmatic agent with one custom skill runs and demonstrably invokes that skill.
- **Checkpoint 2 (roughly halfway): your solution exists in prototype.**  Your Part 2 application completes one full, realistic user conversation using at least one custom skill or persona of your own design, with the relevant Part 1 features (RAG, group chat, or tools) wired in.
- **Checkpoint 3 (several days before the deadline): tested and documented.**  Classmates have used your system while you recorded their queries, timing, and stumbles; you have made at least one revision in response; and the design report, re-creation tutorial, and ethics reflection are drafted.

## What to Turn In

- Naming: name files clearly and use the same convention throughout.
- Your Part 1 scripts and your Part 2 solution, including your custom skills and agent definitions, with comments that explain why, not just what.
- The saved transcripts of your tester sessions (these are evidence for your report), and the `docs` folder or its source if your solution uses a knowledge base.
- `README.md`: how to install AutoGen and AutoGen Studio, the layout of your config file (without your API key), and the exact command to run each part.
- Your design report as a PDF and its LaTeX source (`.tex` and any figures): your design and rationale, how the Hooked framework shaped the design, stakeholder evaluation, and revisions.
- A re-creation tutorial that lets someone else rebuild your solution, and your ethics reflection on automating a human role (each as its own file or a clearly labeled section of the report).
- Do not include: compiled files or `__pycache__` folders, virtual environments, IDE or operating system files (such as `.idea`, `.vscode` or `.DS_Store`), large downloaded data, old copies of your work, or API keys and other secrets. For a repository submission, add a `.gitignore` file that excludes these.
- Where to submit: submit through Canvas, as a link to your GitHub repository (make sure the link opens without a login request) or as one zip file. Submit once, and put your name at the top of the README and the report. This is an individual assignment unless your instructor tells you otherwise.
