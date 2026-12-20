<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Manual QA Testing Cycle

**Project Link:** [View Project](https://nextwork.ai/projects/c214c74a-f56e-438a-9352-c2d7e38217d7)

---

![](https://nextwork.ai/sprite_spice/uploads/c214c74a-f56e-438a-9352-c2d7e38217d7_ad9pkks3)

## What This Project Is About

### Why structured testing matters

In this project, I'm completing a full manual testing cycle on a real e-commerce web application. I'll write professional test cases, execute them systematically, and file real bug reports in Jira.

## Setting Up a Professional QA Environment

### Planning the setup

In this step, I'm setting up a Jira project so that I can track bug reports. I'm also setting up a googe sheets test case template with structured columns.

![Setting Up a Professional QA Environment](https://nextwork.ai/sprite_spice/uploads/c214c74a-f56e-438a-9352-c2d7e38217d7_2m8d5gkt)

### Tools and their roles

I set up a Jira space for tracking bugs, and google sheets for documenting test cases, and SauceDemo as the app I'll test.

## Mapping Out Test Scenarios Across Four Modules

### Exploration approach

In this step, I'm navigating every page of SauceDemo as a standard user and documenting my findings in test scenarios, separating them into positive or negative tests. I do this before writing a test case so I know what to test and what to prioritise in testing. This approach is called systematic exploration, which helps reveal all the features that need covering in the test cycle and leaves no area untouched.

![Mapping Out Test Scenarios Across Four Modules](https://nextwork.ai/sprite_spice/uploads/c214c74a-f56e-438a-9352-c2d7e38217d7_4l26o0uo)

### Positive vs. negative test coverage

The modules with only positive scenarios confirm that the app works when used correctly. Negative tests confirm the app does not break or expose confusing behavior when misused.

## Writing and Executing a Structured Test Plan

### Test case design strategy

In this step, I'm writing 15 structured, repeatable test cases and running them against the live app so that I can record pass/fail results and discover any additional bugs.

![Writing and Executing a Structured Test Plan](https://nextwork.ai/sprite_spice/uploads/c214c74a-f56e-438a-9352-c2d7e38217d7_if5khud3)

### Bugs discovered during execution

I found bugs including functional and display defects when I tested each test case against the website. I have a total of 5 fails and 10 passes for all test cases. A good test case is one a stranger could pick up and execute without asking you a single question. Every step must be specific enough that two different people would perform the exact same actions.

## Filing Professional Bug Reports in Jira

### Why structured bug reports matter

In this step, I'm reporting bugs in Jira so that developers can set priorities and severity classifications on each defect. Reporting the bugs allows for developers to have everything they need to reproduce and fix the issue.

### Severity vs. priority in practice

Severity measures technical impact. A crash is Critical severity. A misspelt label is Minor severity. Priority measures business urgency. A typo on the homepage that the CEO noticed becomes High priority despite its low severity. A crash in a feature nobody uses might be Low priority despite its Critical severity. For my bug about Sort-by filters, the severity is low because it has little technical impact, and the priority is low too because it is of little urgency.

## Reflections and Key Takeaways

### Tools and concepts mastered

The key tools I used include google sheets, the saucedemo website and Jira. Key concepts I learnt include test cases and scenarios, bug reports, severity and priority in jira workspace.

### Time and challenges

This project took me approximately 3 hours to complete. The most challenging part was making sure my test cases went into detail, especially in the instructions column as well as classifying each bug by severity and priority.

### Looking ahead

I did this project today to learn how to write a technical bug report, collaborate on Jira, and present my bug reports clearly so developers can read and act on them. Another skill I want to learn is automated testing; this would increase the pace and frequency of bug reports produced, resulting in fewer bugs found and higher functionality.
