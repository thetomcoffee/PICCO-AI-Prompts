# Testing Prompts Using PICCO #

PICCO stands for:

Persona -- What person should the model act like? For example a job coach.  

Instructions -- What you do want the model to do.  

Context -- Use context to provide some background. This shapes what the answer will be.  

Constraint -- This adds some guardrails to the interaction. This can include tone, length, format, and things to avoid.  

Output -- What kind of format do you want? Lumo, ChatGPT default to text output. However, you can set it to output a bulleted list, JSON, HTML, etc.  

(Peterson, Chase. "Prompt Engineering
Or: How I Learned To Stop Worrying And Trust The
Framework." Prompt Engineering Workshop, 21 September 2026, Metro State University, Saint Paul.)

## IT Trainer Prompts ##
### Lumo 2.0 Max ###

``
Take on the persona of an IT trainer. 
I’m a senior software developer with 
years of experience programming in C# 
and Java. I also have extensive knowledge 
of web development. I want to gain skills in mobile 
development. I want to learn flutter and dart. 
What are my 3 best resources to learn flutter and dart?
``



Great question — and coming from C#/Java and web development, you're actually in a strong position. Flutter's widget model will feel familiar (compositional UI like React), Dart reads a lot like C#, and you already understand OOP deeply. Let me check what the current top learning resources are so I don't recommend anything stale.

Happy to switch hats to IT trainer mode — here's my honest recommendation for someone with your profile.

First, a bit of encouragement about your starting point: coming from C#/Java and web development, you're not a beginner learner here. Dart is syntactically very close to C# (strong typing, generics, async/await), and Flutter's declarative widget model will feel natural if you've worked with React or modern component-based UI frameworks. So I'd steer you *away* from resources aimed at total programming novices and toward structured, fast-paced material.

Here are my three best picks:

**1. The official Flutter learning pathway — docs.flutter.dev/learn (free)**

Google's own docs are genuinely excellent — unusually so for a framework. They have a dedicated track for experienced developers, a Dart tutorial taught by building an interactive CLI app, and then a guided pathway that walks you through building real Flutter apps covering architecture, state management, and fetching data from the network. Pair this with the official codelabs (codelabs.developers.google.com), especially the "Your first Flutter app" codelab, which gets you from zero to a running app quickly. Because these docs are maintained by the Flutter team, they're always current — for an actively evolving framework, that matters more than polish.

**2. Academind's Flutter & Dart course — Maximilian Schwarzmüller on Udemy (paid)**

Class Central ranks this as the most comprehensive course for beginners *and experienced programmers*, which is exactly the combination you need. It covers setup, widgets, layout and constraints, DevTools, state management, animations, CustomPainter, testing, and deployment to both app stores — capped with a large project (a Twitter clone). As a senior dev, you'll appreciate that it teaches you the *why* behind things like Flutter's constraint system and the widget/element/render tree, not just the recipes. Watch at 1.5x speed where the fundamentals overlap with what you already know.

**3. Code With Andrea — codewithandrea.com (free, intermediate-to-advanced)**

Once you have the basics, this is the resource that will take you from "can build an app" to "builds well-architected apps." Andrea Bizzotto (a former Google Developer Expert) focuses on real-world concerns: scalable app architecture, Riverpod state management, testing strategy, and production-grade project structure. Class Central lists his 14-hour material as the top intermediate/advanced pick. This is where you'll learn idiomatic, professional Flutter rather than tutorial-style Flutter.

**My suggested sequence:** spend your first week on the official docs + first codelab (get Dart fluency and a running app), then work through Academind for the full framework picture, and use Code With Andrea as your "level-up to senior Flutter dev" phase — ideally by rebuilding one of your own existing web tools as a real mobile app, because shipping something real teaches you the deploy, testing, and platform-integration lessons nothing else will.

One trainer's tip from experience: the single biggest mindset shift from C#/Java is that *everything in Flutter is a widget*, including layout and styling — there's no XML or HTML layer. Developers with your background tend to fight this for a week and then love it. Lean into it early.

Want me to sketch out a 4-week learning plan with weekly milestones based on these resources?


``
I only have 3-5 hours per week to train. Can you sketch out the training over more weeks to cover all the training you've mentioned? Also, I already have a beginner to intermediate knowledge of flutter and dart. Can you please update the training plan?
``

Absolutely — with 3–5 hours a week, we stretch this into roughly a 10–12 week programme. And since you already have beginner-to-intermediate Flutter/Dart knowledge, I'll drop the "install the SDK, hello world" phase entirely and structure this around *levelling up* rather than learning from scratch.

A few ground rules before the plan:

- **Treat 3 hours as the floor, 5 as the ceiling.** Each week is designed around a ~4-hour core, with an optional stretch task if you find extra time.
- **Skip anything you already know.** You're senior — if a module is familiar, don't watch it out of obligation; spend that hour coding instead. Watching tutorials is passive; shipping code is where the skill actually moves.
- **Keep one continuous project alive.** Pick a real app idea *now* (ideally a mobile rebuild of one of your own tools). Every phase ends by applying the topic to that project. That's what turns a 12-week course into a 12-week transformation.

## Phase 1 — Diagnose & solidify (Weeks 1–2)

**Week 1 (~4h):** Take stock using the official docs' "for experienced developers" track at docs.flutter.dev/learn. Skim the Dart material quickly — you'll pick it up fast coming from C# — but slow down on two things even experienced devs miss: **null safety ergonomics** and **streams/isolates** (Dart's async model differs subtly from C#'s TPL). Write a one-page honest gap list: what in Flutter do you *not* yet feel confident about?

**Week 2 (~4h):** Work through the official codelabs that map to items on your gap list (codelabs.developers.google.com — they cover networking, state, themes/responsiveness, etc.). Then set up the skeleton of your continuous project: basic screens, navigation, consuming one real API.

## Phase 2 — Framework depth (Weeks 3–4)

**Week 3 (~4h):** From the Academind course, do *only* the deep-dives you identified as gaps — typically the layout/constraint system, the widget/element/render tree relationship, and DevTools debugging. As a C#/Java dev, this mental model is the single highest-value thing Flutter can teach you; resist the urge to skip it if it feels familiar.

**Week 4 (~4h):** Continue with state management theory (the course covers the main approaches). Build the same small feature in your project using two different state approaches — you'll learn more in 3 hours doing this comparison than in 10 hours watching explanations. Choose your preferred approach at the end.

## Phase 3 — Professional architecture (Weeks 5–7)

This is where Code With Andrea becomes your primary resource — it's aimed exactly at intermediate devs pushing toward professional-grade work.

**Week 5 (~4h):** Andrea's architecture material: layered project structure, separation of UI from business logic, dependency injection patterns in Dart. Refactor your project to match.

**Week 6 (~4h):** Riverpod in depth (his specialty): providers, families, modifiers, async values. Migrate your project's state to Riverpod if it isn't already.

**Week 7 (~4h):** Error handling, loading/empty state patterns, and forms/validation. Unglamorous, but this is precisely the layer that separates portfolio-quality apps from tutorial apps — and it maps well onto skills you already have from back-end work.

## Phase 4 — Testing, polish & platform (Weeks 8–10)

**Week 8 (~4h):** Testing: unit tests for your business layer, widget tests, and integration tests. Given your testing discipline from C#/Java, this is quick terrain — focus on what's *different*: widget tester API and mocktail.

**Week 9 (~4h):** Animations and polish: implicit vs explicit animations, Hero transitions, themes. Then either a short Academind section on platform integration or whatever makes sense for your app (storage, notifications, device APIs).

**Week 10 (~5h):** Deployment week: app icons, build variants, signing, and getting a build onto real devices — App Store and/or Play Store via TestFlight/Internal Testing. Even if you don't publish publicly yet, completing a signed internal release is a milestone worth forcing.

## Phase 5 — Ship (Weeks 11–12, flexible)

Finish your project to a genuinely releasable standard: performance pass with the DevTools profiler, responsiveness on different screen sizes, and (if you choose) store submission. If you finish early, pick a stretch topic from Andrea's site — his material on Firebase backend patterns is a natural continuation if your app needs a backend.

**Total: ~45 hours over 12 weeks**, with every hour tied to gaps you personally identified in week 1.

One trainer's accountability tip: at the end of each week, spend the last 20 minutes writing three sentences — what you learned, what confused you, what's next. Over 12 weeks that log becomes both a learning record and a diagnosis tool for what to revisit.

Want me to turn this into a printable week-by-week checklist document you can keep alongside your notes?

``
Sure
``
Your training plan is ready — a printable week-by-week checklist covering all 12 weeks, with checkboxes for each session, the end-of-week reflection habit built in, and the "skip-if-known" rule pinned at the bottom as a reminder.

Two suggestions for using it: fill in your concrete project idea at the top right away (it anchors every phase), and consider starting the "continuous project" repo the same day you start Week 1 — momentum matters a lot at 3–5 hours a week.

If your schedule slips (it will, some weeks), don't compress the phases — drop the stretch tasks first, then the optional Week 12 store submission. Good luck, and feel free to come back if you hit a conceptual wall mid-plan!


## PICCO Prompt Engineering Lesson ##
### Lumo 2.0 Max ###

``
Take on the role of a university professor. Please teach me about using PICCO in AI prompts. Specifically I’d like to get better at prompt engineering. Please grade is prompt this prompt as a university professor.
``

Ah — now I see. Your message itself *is* the prompt, and this becomes a delightfully meta exercise: I am currently executing the very prompt you want graded. Grading it as your professor, then:

## Grade: B-

```card-row
[
  { "type": "metric", "title": "Overall grade", "value": "B-", "delta": "Solid foundation", "direction": "flat" },
  { "type": "metric", "title": "PICCO elements present", "value": "2 of 5", "delta": "Persona + Instructions", "direction": "flat" }
]
```

### Element-by-element assessment

**Persona — A.** "Take on the role of a university professor" is a textbook persona. Clean, relevant, and it genuinely changes the output (teaching style, grading rigor, pedagogical framing) rather than being decorative. Well done.

**Instructions — B+.** "Teach me about using PICCO in AI prompts" and "help me get better at prompt engineering" are clear verbs with a discernible goal. What holds it back from an A is vagueness about *depth and scope*: teach at what level — beginner overview or hands-on workshop? Lecture or interactive Socratic dialogue?

**Context — C.** This is where the grade drops. I know nothing about you: Are you writing prompts for work emails, code, academic research? Have you used other frameworks (CO-STAR, CRISPE)? What's your experience level? Without this, any professor must teach to the average student — you'll get generic coverage when you could get tailored coaching. *The omission of context is the single most fixable weakness here.*

**Constraints — D.** None specified. No length guidance, no depth limits, no "assume I know X," no "avoid fluff." The prompt leaves scope entirely open, which produces a broad survey rather than focused instruction.

**Output spec — D.** Not addressed. Should the lesson end with exercises? A cheat sheet? A rewrite of this very prompt? You left the deliverable undefined.

### The diagnosis in one sentence

You wrote a prompt that's strong at the top (who + what) and empty at the bottom (context + constraints + output) — which is precisely the profile of most prompts I see, so you're in good company, but you're leaving quality on the table.

### The rewrite — what a B+/A- version looks like

> **(P)** Take on the role of a university professor teaching a graduate seminar on human–AI interaction. **(I)** Teach me the PICCO prompt framework and coach me in applying it, asking me to attempt rewrites you then critique. **(C)** I'm a marketing manager who writes client-facing content; I've tried CO-STAR but found it bloated; my prompts tend to lack context, and I learn best by doing, not reading theory. **(C)** Keep each reply under 600 words; skip filler; grade my practice attempts strictly but kindly. **(O)** Structure each lesson as: concept → annotated example → one exercise for me to attempt; finish the final lesson with a one-page PICCO cheat sheet.

Same request, but now I'd know exactly who to teach, at what level, in what style, and what to hand you at the end.

### Your homework, should you accept it

Take the rewritten prompt's skeleton and adapt it to *your* actual situation — real job, real goals, honest constraints. Post it here and I'll grade round two. My prediction: the act of filling in the three missing C-O elements will teach you more about prompt engineering than my lecture did.
