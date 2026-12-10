---
layout: essay
type: essay
title: "Gotta break some eggs to make an Omelette"
date: 2026-12-09
labels:
  - Design Patterns
  - Next.js
  - Software Engineering
---

## The slow burn

I'm a slow programmer. I like to take my time and make sure my code is the best working version before I show it to anyone. For a long time I thought that meant every problem needed a brand new solution from scratch, like a cook who refuses to follow a recipe because it feels like cheating. Then I started working on a team project and realized how much time that wastes. Honestly, a lot of the problems I was "solving" had already been solved by someone else years ago, and they even gave the solution a name.

That is basically what a design pattern is. Think of a cooking technique like making a roux. Nobody owns it, it isn't a specific dish, and it doesn't care if you are making mac and cheese or gumbo. It is just a reliable way to handle a problem that keeps showing up (thickening a sauce). A design pattern is the same thing for code. It is not a library you install or a block you copy and paste. It is a named, proven way of structuring your code for a problem that software engineers run into over and over. With AI, this makes the process so much faster and simpler!

Of course, there is a catch. A technique is only useful when the problem actually calls for it. You wouldn't make a roux for a salad. Forcing a pattern into code that doesn't need it just makes the code more confusing, so I think the real skill is recognizing the problem first and picking the pattern that can be applied, second.

## What we was cooking in EBICSA

Our final project is Even Better ICS Advising (EBICSA), an advising assistant for ICS students built with Next.js, Prisma, and a Gemini powered chat assistant. I'll be honest, when we started I wasn't thinking about patterns at all. Looking back now, a few of them were highkey in our code the whole time.

### the shared ingredient(s)

Every kitchen needs one salt shaker that everyone shares. If every cook brought their own, things would get messy fast. In our project, the Prisma client plays that role. Opening a new database connection every time some code needs data would be wasteful, so we create one Prisma client in a single file and every part of the app imports that same one. That is the Singleton pattern, one instance with one way to get it. Since Node only runs a file once and reuses it, this works well in production. Then again, the textbook version of this problem is Next.js development, where files hot reload and can end up creating extra clients. The usual fix is storing the client on `globalThis` so it survives reloads, and our file doesn't do that yet. So I'd say we use the pattern, just not the whole recipe (still learning).

### The waiter

A customer doesn't walk into the kitchen and talk to the grill cook, the pastry chef, and the dishwasher separately. They talk to the waiter, who deals with all of that behind the scenes. My chat route works like that waiter. The chat widget just sends a message and gets an answer back. It does not need to know how we build the prompt, which course data gets pulled from the database, or which LLM is answering. All of that messy stuff is hidden behind one simple route. This is the Facade pattern, and I got to see it pay off. Over about three weeks I added sign-in checks, rate limiting, completed courses, and degree pathway info to that route, and the widget never had to change. It also means that if we ever swap Gemini for something else, the widget would never know.

### The shift change

When a new order comes in, the whole team reacts. The Observer pattern is that same idea in code, where something keeps a list of listeners and notifies every one of them when something happens. A literal example in our project is the chat widget registering `resize` listeners on the browser window. The browser keeps track of who is listening and tells each one when the window changes size, so nobody has to go around checking manually. React's re-rendering feels a lot like this too. When state changes, like the checked courses in Rod's completed courses component, React updates the screen for you, which is probably why I never thought about it every time I called `useState`.

### The nested stack of plates

Our pages are built from small components inside bigger components, like a navbar and a page both sitting inside a layout. Each piece can be treated the same way no matter how many smaller pieces are inside it. It is a tree, and that is the Composite pattern. Rod built most of our pages, and his landing page is a good example. A `RevealCard` holds a `Card`, which holds a `CardBody`, which holds a `CardTitle`. His profile page does the same thing, with a `ProfileForm` and `CompletedCourses` sitting inside `Card`s inside a `Container`. It is also a good example of how patterns let a team split up work without stepping on each other, since each person can build their own piece and it still fits into the same tree.

## What I took from this

Before this, I thought of design patterns as something people memorize for interviews, which is a little ironic since this assignment came from an interview question. The code in EBICSA would work without me knowing any of these names, but knowing them makes it an interesting topi to talk to about, easier to read someone else's code, and easier to spot when something is getting unorganized. Then again, I'm still in the learning phase, so I'm sure there are patterns hiding in our project that I haven't noticed yet.
