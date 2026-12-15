---
layout: notes
title: "Source Sleuth"
parent: "Worked Examples"
nav_order: 1
---

A media literacy game where players inspect online sources for clues and sort them as **Reliable**, **Unreliable**, or **Needs More Info**. This page walks through the whole build, from learning objective to playtest, as a sequence of prompts that link back to the rest of the site.

## Table of Contents
{: .no_toc .text-delta }

{: .fs-2 }
- TOC
{:toc}

---

## 🎯 The Game at a Glance

<html>
  <div>
<dl>
  <dt>Learning objective</dt>
  <dd>Players can judge whether an online source is reliable by checking its author, date, outlet, and evidence, and can tell when there isn't enough information to decide.</dd>
  <dt>Players</dt>
  <dd>High school students (swap in your own audience as you go).</dd>
  <dt>Core loop</dt>
  <dd>Inspect a source card's clues → drag it into a bin → see which clue mattered → next card.</dd>
  <dt>Target aesthetics</dt>
  <dd>Challenge and Discovery, with a light layer of Fantasy: the player is a detective on a case.</dd>
  <dt>Patterns used</dt>
  <dd><a href="{% link docs/unity/drag-and-drop-sorting.md %}">Drag-and-Drop Sorting</a>, <a href="{% link docs/unity/feedback-systems.md %}">Feedback Systems</a>, and <a href="{% link docs/unity/player-data-logging.md %}">Player Data Logging</a></dd>
</dl>
  </div>
</html>

{:.highlight}
Work through the steps in order, and **commit to Git at the end of every step**. Each step ends with a checklist so you know it's working before you build on it.

---

## Step 1: Check the Design 🧠

Before any code, make sure sorting actually *is* the skill. Paste this into a fresh chat (no context block needed yet, since this step is about design, not Unity):

```
I'm designing an educational game. Here's my learning objective:
Players can judge whether an online source is reliable by checking its
author, date, outlet, and evidence, and can tell when there isn't
enough information to decide.

My learners are high school students who use the internet daily but
haven't been taught to evaluate sources.
I want the game to feel like: Challenge and Discovery, with a light
detective fantasy.

My core mechanic: players inspect clues on a source card, then drag it
into one of three bins: Reliable, Unreliable, or Needs More Info.

Critique this design using:
1. Squire's exogenous vs. endogenous distinction
2. The removal test: if I took out the learning content, would the
   game still play the same way?
3. LM-GM: build a mapping table with these columns:
   Game Mechanic | Implementation | Learning Mechanic | Thinking Skill |
   Learning-bearing or facilitator?
Then tell me how to make sure players actually inspect the clues
instead of guessing from the headline.
```

The last question is the important one. If players can sort a card correctly just from its headline, they aren't practicing the skill. The fix, which we'll build in, is to make inspecting the clues part of the mechanic.

<div class="task" markdown="block">

**Before moving on:**
- [ ] You have an LM-GM mapping where inspecting and sorting are **learning-bearing**, and dragging itself is a facilitator
- [ ] You know how the game will push players to look at clues before sorting

</div>

Related pages: [Aligning Objectives]({% link docs/design/aligning-objectives.md %}), [LM-GM Mapping]({% link docs/design/lm-gm-mapping.md %})

---

## Step 2: Write the Content 📝

The game is only as good as its source cards. Each card needs a set of clues and one clue that decides its category.

<div class="warn" markdown="block">

**Keep every source fictional.** Use invented authors, outlets, and websites. Don't use real news outlets or real people, and don't present fake quotes as if a real person said them. Fictional sources let you control exactly which clues each card has, and they keep the game from spreading misinformation about real people.

</div>

```
Write 12 fictional source cards for a media literacy game for high
school students. Every author, outlet, and website must be invented.
Don't use real organizations or real people.

Each card has: a headline, an author and their background, an outlet
and a URL, a publication date, a one-sentence excerpt, and what
evidence it cites (or "none").

Each card also has: its correct category (Reliable, Unreliable, or
Needs More Info), the ONE clue that decides it, and a 1-2 sentence
explanation written for a student.

Split them into 3 levels of 4 cards:
- Level 1: clear-cut cases with one obvious clue each
- Level 2: mixed, where the headline alone is misleading
- Level 3: borderline cases, like an expert writing outside their
  field, an outdated statistic, or a claim with no source given

Give them to me as a table so I can review them before they go into
the game.
```

Here are three cards to show what you're aiming for:

| Headline | Key clue | Category |
|:--|:--|:--|
| *Teens Sleep Less Than a Decade Ago, Study Finds* | Written by a sleep researcher, links to the published study, dated this year | Reliable |
| *Doctors Can't Believe This One Trick!* | No author, no date, and the URL is *health-truth-now.biz* | Unreliable |
| *70% of Students Prefer Online Classes* | The statistic has no source and the article has no date | Needs More Info |

<div class="task" markdown="block">

**Before moving on:**
- [ ] Every card has exactly one deciding clue
- [ ] No card can be sorted correctly from the headline alone (at least in Levels 2 and 3)
- [ ] All names, outlets, and URLs are invented
- [ ] Each explanation points to the deciding clue

</div>

---

## Step 3: Set Up the Project 🛠️

<div class="task" markdown="block">

- [ ] Create a new project from the **Unity 6 2D** template
- [ ] Set up Git with a Unity `.gitignore`, and make your first commit
- [ ] Open a new chat and paste your **context block** from [Start Here]({% link docs/start-here.md %}), with this learning goal: *Players judge whether online sources are reliable by inspecting clues.*

</div>

Use this same chat for Steps 4 through 7, so the AI remembers what it's already built.

---

## Step 4: Build the Sorting 🗂️

This is the [Drag-and-Drop Sorting]({% link docs/unity/drag-and-drop-sorting.md %}) prompt, customized for source cards, with one addition: an **inspect** step.

```
Build a drag-and-drop sorting system for my media literacy game.

Players sort source cards into three bins: Reliable, Unreliable, and
Needs More Info.

Requirements:
- Build it with UI elements on a Canvas, using Unity's EventSystem
  drag interfaces (IBeginDragHandler, IDragHandler, IEndDragHandler,
  IDropHandler). It needs to work with the new Input System.
- Store each card in a SourceCard ScriptableObject with: headline,
  author, author background, outlet, URL, date, excerpt, evidence,
  correct category, deciding clue (one of: author, outlet, date,
  evidence), and explanation.
- Cards in the tray show only the headline.
- Clicking a card opens an inspect panel showing all of its clues.
  Each clue is its own UI element, so the game can highlight one
  later.
- A card can only be dragged after it has been inspected at least
  once.
- If a card is dropped in the wrong bin, it returns to the tray and the
  game shows its explanation. If it's dropped in the right bin, it
  stays there.
- When every card is sorted, raise an event so other systems can
  respond.

Please give me each script with a note on what it does, step-by-step
editor setup, and how to create the card assets.
```

{:.highlight}
"A card can only be dragged after it has been inspected" is what makes the clues part of the mechanic. Without it, players can guess from headlines and skip the skill entirely.

Then create card assets for your **Level 1** cards from Step 2.

<div class="task" markdown="block">

**Before moving on:**
- [ ] Clicking a card opens the inspect panel with every clue
- [ ] An uninspected card can't be dragged
- [ ] Right drops stay; wrong drops return to the tray and show the explanation
- [ ] The "all sorted" event fires when the last card is placed

</div>

If something breaks, check the pitfalls on the [Drag-and-Drop Sorting]({% link docs/unity/drag-and-drop-sorting.md %}) page first, then try [Debugging & Code Review]({% link docs/debugging/index.md %}).

---

## Step 5: Add Feedback 💡

Right now, a wrong answer shows the explanation as text. This step makes the game world point at the clue that mattered, based on [Feedback Systems]({% link docs/unity/feedback-systems.md %}).

```
Add a feedback system to my source-sorting game.

Requirements:
- The sorting code should only raise events (card sorted correctly,
  card sorted incorrectly). A FeedbackController listens and responds.
  Don't have the sorting code call feedback code directly.
- On a wrong drop: reopen the card's inspect panel, highlight the
  deciding clue (for example, a glow and a short shake), and show the
  explanation next to it. Add a Try Again button that closes the panel.
- On a right drop: a short, satisfying animation and sound as the card
  settles into the bin.
- The first time a player sees each kind of deciding clue, show a
  one-time tip about that clue (for example, "Check the date. Old
  statistics can be out of date."). Store tip text in ScriptableObjects.
- No "Correct!" or "Wrong!" pop-ups.
```

<div class="task" markdown="block">

**Before moving on:**
- [ ] A wrong drop highlights the **specific** clue that decides that card
- [ ] Each tip shows once, and not again after a retry
- [ ] There are no "Correct!" or "Wrong!" messages anywhere

</div>

Related page: [Feedback Design]({% link docs/design/feedback-design.md %})

---

## Step 6: Add Levels and Fading Hints 🪜

Now the game gets harder in a planned way, using the ideas on [Scaffolding & Difficulty]({% link docs/design/scaffolding-difficulty.md %}). Create card assets for your Level 2 and Level 3 cards first.

```
Add three levels to my source-sorting game, using the three groups of
card assets I've made.

Requirements:
- A Level ScriptableObject lists its cards and its hint setting.
- Level 1: when a card's inspect panel opens, a hint points to the
  clue worth checking.
- Level 2: hints only appear after one wrong drop on that card.
- Level 3: no automatic hints, but a hint button the player can press.
- A player moves to the next level only after sorting every card
  correctly. If they made more than two wrong drops in the level,
  replay it with the cards shuffled before moving on.
- Raise an event when a level is completed.
```

<div class="task" markdown="block">

**Before moving on:**
- [ ] Hints fade across the three levels the way the prompt describes
- [ ] The replay rule works, and the shuffled cards feel like practice, not punishment
- [ ] Level 3 cards feel hard but fair when you play them yourself

</div>

---

## Step 7: Log What Players Do 📊

Logging answers the question the whole design depends on: **do players actually check the right clues?** This step uses [Player Data Logging]({% link docs/unity/player-data-logging.md %}).

```
Build a player data logger for my source-sorting game.

The question I want the data to answer: which clues do players check
before sorting a card correctly, and which mistakes are most common?

Events to log, from the events my game already raises:
- card_inspected (card ID, which clues were viewed)
- card_sorted (card ID, bin chosen, correct or not)
- hint_used (card ID, level)
- level_completed (level, number of wrong drops)

Requirements:
- The DataLogger subscribes to those events. The rest of the game
  should not depend on it.
- One CSV row per event, with these columns: timestamp (ISO 8601, UTC),
  session ID, anonymous player ID, scene name, seconds since session
  start, event type, and a details column.
- Generate a random anonymous player ID on first launch and reuse it
  in later sessions. Never log names or other personal info.
- Write the header row once, when the file is created.
- Save to Application.persistentDataPath, write rows as they happen
  (not only when the game quits), and print the file's location to the
  Console when the game starts.
- Escape commas, quotes, and line breaks so the CSV opens correctly.
- Format numbers and dates the same way regardless of the computer's
  language settings.
- The logger should survive scene changes.
```

<div class="task" markdown="block">

**Before moving on:**
- [ ] Play all three levels yourself, then open the CSV in a spreadsheet
- [ ] Every event appears, with columns lined up
- [ ] Nothing personal is in the file

</div>

---

## Step 8: Playtest 🧪

Run a short session with 3–5 people who match your audience. Watch, don't help, and then look at the log.

<div class="task" markdown="block">

- [ ] **Do players inspect, or rush?** Look for cards sorted right after an inspect panel opened and closed. Fast sorts on Level 2 and 3 cards may mean guessing.
- [ ] **Which cards cause the most wrong drops?** A card almost everyone misses may have an unclear deciding clue, not a learning problem.
- [ ] **Is "Needs More Info" understood?** If players never use that bin, or use it for everything, its cards or tip need work.
- [ ] **Is it fun?** Ask players whether they'd play another case, and what made a card feel satisfying to solve.

</div>

{:.highlight}
If you're testing with real students, check with your instructor and IRB **before** collecting any data. See the privacy note on [Player Data Logging]({% link docs/unity/player-data-logging.md %}).

---

## 🔀 Where to Take It Next

- **More cases.** Because every card is a ScriptableObject, adding a new level is mostly writing.
- **Explain your sort.** After a Level 3 card, ask players to pick *which clue* made them decide. This pushes the activity toward Evaluating on the [LM-GM]({% link docs/design/lm-gm-mapping.md %}) table.
- **A case file story.** Wrap the levels in a light detective story, using a short [Branching Scenario]({% link docs/unity/branching-scenarios.md %}) between cases.
