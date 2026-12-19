---
layout: essay
type: essay
title: "The browser was just the practice field"
# All dates must be YYYY-MM-DD format!
date: 2026-12-18
published: true
labels:
  - Software Engineering
  - Agile Project Management
  - Configuration Management
  - Coding Standards
---

<img class="img-fluid rounded mb-3" src="../img/ebicsa-issues.png">

## Where I thought I was going

When I signed up for a software engineering class, I figured it would be a semester of building websites. And on paper, that's exactly what happened. I wrote with TypeScript, styled pages with Bootstrap, and spent the last stretch of the semester building Even Better ICS Advising (EBICSA) with three teammates, a web app with an AI chat assistant that answers advising questions for computer science students at UH Mānoa.

Looking back though, the website was kind of the least important part. Software engineering is the practice of building software with other people in a way that holds up over time: which is planning the work, keeping track of changes, and agreeing on how things get written so the next person can pick it up. The web app was just where we got to practice that. The more I think about it, the more I notice I had already run into these problems outside of web development, before I had names for them. Here are three of them.

## Agile project management, or how to not lose track of a twelve person team

### What it means

Agile project management is a way of running a project in short cycles. Instead of planning everything up front and hoping the plan survives, you break the work into small pieces, finish some, check in, and adjust. In this class we used a style of it called Issue Driven Project Management (IDPM). An "issue" is a small task written down on GitHub, like "add rate limiting to the chat route." In IDPM every bit of work starts as an issue, gets assigned to one person, gets its own branch of the code (more on branches below), and gets closed when it's done. On EBICSA our branches were literally named after issues, so a test version of the site would have something like `issue-39` right in its web address. At any point, anyone on the team could open the issue list and see who was doing what and what was left.


### Where I'd use it again

In high school I directed LazuNight Funkin', a fan-made rhythm game built by twelve volunteers: programmers, artists, and composers. Nobody was getting paid, and people would sometimes disappear for a week without warning. In essence, we also communicated through discord, but instead of keeping track of our progress via a project board similar to the one on github, I, as the manager, would need to check-in and review with individual members and ensure that we would be on track to accomplish certain tasks under a deadline. If I ran that project again, I'd make every song, sprite, and bug fix its own issue with one name on it and manage it on a channel where I can actually see all the individual project's progress rather than scrubbing through dms. When someone went quiet, I'd know exactly which pieces were stuck instead of finding out the night before a deadline. None of that depends on the project being a website (an issue for "finish the background art for week 2" works the same way as one for a login page).

## Configuration management, or keeping a history

### What it means

Configuration management is keeping track of every change made to a project, who made it, and why, so you can always rebuild or roll back to a version that worked. The main tool for this is version control, and the one we used was Git with GitHub. Each saved change is called a "commit." A "branch" is a separate copy of the code where you can work on one thing without breaking anyone else's work, and when it's ready you merge it back in. With three of us pushing changes to EBICSA at the same time, this is what kept us from overwriting each other.

### The Christmas tree that taught me this first

Before this class, I worked at ResNet, the team that keeps internet service running in UH Mānoa's student housing. There was a little Christmas tree on the desk that was supposed to light up whenever a service ticket was sitting unanswered. A student worker built it years before me, it had been broken for a while, and nobody since had gotten it working again. All I had to go on was whatever documentation was left on our employee site, so I rebuilt it from scratch in Python. 

That whole project was basically a configuration management problem. If the first version had lived in a Git repository with a history of commits and a README file explaining it, I could have seen what changed and when it stopped working, instead of starting over. And the funny part (or not so funny part) is that my version is stored on the office computer and the ResNet servers, not in a repository either. The next student who touches that tree could end up exactly where I started. After this class, I'd put a project like that under version control even if I'm the only one who ever commits to it.

## Coding standards, or writing for the next person

### What it means

A coding standard is a set of rules a team agrees on for how code should look and be written, like how far to indent, how to name things, and which shortcuts to avoid. A linter is a tool that checks your code against those rules automatically. We used one called ESLint. My first week with it was annoying. My editor was set to indent with 4 spaces and ESLint wanted 2, so I got warned on basically every line until I gave in and changed my settings. Over time it also caught real mistakes, like variables I declared and never used.

### Rules for more than code

The point of a coding standard is that anyone on the team can read anyone else's work without getting used to their personal habits first. I saw this outside of class at my internship with the Hawaiʻi Department of Transportation Harbors Division, where a lot of my work was writing instructions (prompts) for AI tools. I built reusable prompt libraries for our team, and they only worked because every prompt followed the same layout, so a teammate could pick one up and know where everything was. That's a coding standard too, just for a different kind of text. It was the same idea on my high school robotics team, where I kept our GitHub repository and code comments up to date so whoever came after us could follow what we built.

## What I'm taking with me

The tools we used this semester will probably look different in a few years, but these habits will still apply. Write the work down as issues so nobody gets lost. Keep a history so nothing has to be rebuilt from scratch. Agree on the rules so the next person can read what you made. I had already felt what happens without these on a game mod, a Christmas tree, and a robot. This class gave me names for them, and the tools to actually do better next time.
