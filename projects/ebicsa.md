---
layout: project
type: project
image: img/ebicsa/ebicsa-square.png
title: "Even Better ICS Advising (EBICSA)"
date: 2026
published: true
labels:
  - Next.js
  - TypeScript
  - React
  - Prisma
  - PostgreSQL
  - Bootstrap 5
  - Gemini API
  - Vercel
  - Playwright
summary: "A web app for UH Mānoa ICS students with a course browser, a schedule builder, and an AI chat assistant that answers advising questions using UH course and degree data."
---

<img class="img-fluid" src="../img/ebicsa/ebicsa-landing.png">

## Overview

Students in the Information and Computer Sciences (ICS) department at the University of Hawaiʻi at Mānoa ask a lot of the same advising questions: which courses count toward a B.S. or B.A., what the prerequisites for a class are, and what to take next semester. The answers are spread across the UH catalog, the ICS department site, STAR, and the advising office, and booking an appointment is a lot of effort for a quick question.

Even Better ICS Advising (EBICSA) puts those answers in one place. Anyone can browse ICS and gen-ed courses, with current-term sections pulled from UH's course system. Students who sign in can set up a profile with their degree pathway and the courses they have finished, either by checking them off or by importing a STAR transcript PDF. The app uses that profile to build recommended schedules and to answer questions in an AI chat assistant, such as "What can I take next semester?" The assistant answers only from the site's own course and degree data.

We built EBICSA as a team of four over about five weeks (November to December 2026), in three milestones: page mockups, then the database and app features, then real course data, a reworked Schedule Builder, and transcript import. The app is deployed on Vercel.

## My contributions

**Chat assistant.** In the first milestone I built the chat widget: a floating button that opens a small popup or a full panel with message bubbles, course cards, and suggestion chips. It is available on every page. Later I made the launcher draggable, made the panel resizable, and restyled it in the Mānoa green theme.

For the rest of the project I built the chat's back end: the `/api/chat` route that sits between the chat window and Gemini. The route checks the request, looks up the right course data in the database, builds the prompt, calls Gemini, and turns its reply into text, course cards, and suggestion chips. Over about three weeks I added to that route:

- request checks (message roles, length limits, only the last 20 messages sent to the model)
- sign-in checks
- rate limiting (10 messages per minute per user, tracked in the database), so one user can't flood the AI with requests
- the student's completed courses and grades, so answers fit where they are in their degree
- their degree pathway, with each course marked as taken, eligible, or missing prerequisites
- current-term sections with gen-ed tags (WI, ETH, OC, FQ, and others)
- UH Mānoa graduation requirements (gen eds, credits, B.S. science rules)

Because that logic is all in one route, most of these features never touched the chat window. We could also swap Gemini for a different AI model by changing the route alone.

**Transcript import.** I built a transcript import on the Profile page. A student uploads their STAR transcript PDF, Gemini reads the courses and grades, my code checks each row (including in-progress courses and COVID-era credit/no-credit marks), and the student reviews a preview table before anything is saved. Only the course list is kept, not the PDF.

**Database.** I owned the Prisma schema. I wrote the Milestone 2 schema (courses, sections, meeting times, saved schedules) and later added the tables for completed courses and chat usage. I also wrote the server functions behind the Profile page for saving a student's profile and completed courses.

**Testing and deployment.** I wrote Playwright tests that check every page loads for signed-in and signed-out users, and tests for the onboarding form, the Profile page, and saving a schedule. I also fixed the README and CI badge, and reseeded the production database when schedule saving broke on the live site.

My teammates were Rodemar Cadiz, Rocky Acasio, and Jonathan Chung. Rodemar built the landing page, sign-in and sign-up, the navbar, onboarding, the Profile page, and account settings (profile pictures, password change, account deletion). Rocky built the Schedule Builder, the Manual Builder, and My Schedules, where students save and compare schedules. Jonathan built the course browser and the course data, including a sync that pulls courses and sections straight from UH's course system.

<img class="img-fluid" src="../img/ebicsa/ebicsa-chat.png">

*The chat assistant answering a course question with course cards and suggested follow-up questions.*

## What I learned

- Keeping the chat logic behind one route (the Facade pattern) let me keep adding features without breaking my teammates' work.
- Splitting the app into small components meant each of us could build our own piece and it still fit together.
- Our database client setup works in production but can create extra connections during development. That taught me to check the "textbook" version of a pattern before assuming my version is complete.
- Once a database migration has been pushed, even on a branch that hasn't merged yet, it should never be edited. We edited one, and teammates who had already applied it were prompted to reset their local databases. The fix is to add a new migration.
- The AI model was unreliable at deciding things like whether a student had met a prerequisite, and rewording the prompt helped very little. Working out those answers in TypeScript and passing the results to the model worked much better.
- Our first milestone merge took more than five hours in one night because several people had changed the same files. After that, we gave each shared file one owner and merged schema changes the same day they were made, and later merges went much more smoothly.
- Deploying to Vercel builds the app but doesn't update or seed the database, so after database changes I had to update the production database myself.

<img class="img-fluid" src="../img/ebicsa/ebicsa-profile.png">

*The Profile page, where students set their degree pathway and completed courses, or import them from a transcript.*

## Links

- Source code and project info: <a href="https://github.com/ebicsa-uhm"><i class="large github icon"></i>ebicsa-uhm</a>
- Project home page: <a href="https://ebicsa-uhm.github.io/">ebicsa-uhm.github.io</a>
- Live app: <a href="https://ebicsa.vercel.app/">ebicsa.vercel.app</a>
