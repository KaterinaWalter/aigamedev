---
layout: notes
title: "Player Data Logging"
parent: "Unity 2D Prompts"
nav_order: 4
---

A data logger records what players do while they play, and saves it as a CSV file you can open in Excel, Google Sheets, or R. It's how you find out which choices players make, where they get stuck, and whether the learning is happening, which makes it especially useful for playtesting and research.

## Table of Contents
{: .no_toc .text-delta }

{: .fs-2 }
- TOC
{:toc}

---

## 🎯 Goal

Build a logger that listens for events from the rest of your game (choices made, attempts failed, items sorted) and writes one row per event to a CSV file. The logger only **listens**: the rest of your game doesn't need to know it exists.

<div class="imp" markdown="block">

**Design check before you build.** Logging everything makes a file nobody can analyze. Start from a question, like *"Which failure reason is most common?"* or *"Do players who use hints finish faster?"*, and log what answers it.

> **NOTE:** Your [LM-GM mapping]({% link docs/design/lm-gm-mapping.md %}) is a good place to start: the **learning-bearing** actions are the ones worth logging.

</div>

<div class="warn" markdown="block">

**Protect player data.** Use a random ID for each player instead of names or emails, and don't log free-text answers unless you need them. If you're testing with real students or running a study, check with your instructor and IRB about consent and how the data is stored *before* you collect anything.

</div>

---

## 📋 The Prompt

Paste your context block first, then:

```
Build a player data logger for my 2D educational game.

The question I want the data to answer: [e.g. which mistakes are most
common, and do players recover from them?]
Events to log: [list them, e.g. choice made, attempt failed (with
reason), hint used, level completed]

Requirements:
- A DataLogger that other scripts can send events to, without
  depending on it. If my game already raises events (like an attempt
  result event), the logger should subscribe to those.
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

Please give me:
1. Each script, with a note on what it does
2. Step-by-step editor setup
3. How to send an event to the logger from one of my existing scripts
```

---

## 📦 What You'll Get Back

A good response includes:

<html>
  <div>
<dl>
  <dt>A DataLogger script</dt>
  <dd>Creates the file and header row, assigns the session and player IDs, and appends a row for each event. Usually uses <code>DontDestroyOnLoad</code> so it survives scene changes.</dd>
  <dt>A simple way to log an event</dt>
  <dd>Something like <code>DataLogger.Log("hint_used", "level=2")</code>, or event subscriptions so your other scripts don't need to call the logger at all.</dd>
  <dt>CSV escaping</dt>
  <dd>A helper that wraps values in quotes when they contain commas, quotes, or line breaks.</dd>
  <dt>The file location</dt>
  <dd>A <code>Debug.Log</code> that prints where the file is saved, so you can find it.</dd>
</dl>
  </div>
</html>

---

## 🛠️ Editor Steps to Expect

<div class="task" markdown="block">

- [ ] Add the **DataLogger** script to a GameObject in your **first** scene (it will carry itself into later scenes)
- [ ] Add a logging call, or an event subscription, for each event you want to record
- [ ] Press **Play**, do a few actions, then stop
- [ ] Find the file location printed in the **Console**, open the folder, and check the CSV in a spreadsheet app

</div>

{:.highlight}
Test the logger before your playtest, not during it. Do a full run-through yourself and open the CSV to make sure every column holds what you expect.

---

## ⚠️ Common Pitfalls

<html>
  <div>
<dl>
  <dt>"I can't find the file"</dt>
  <dd><code>Application.persistentDataPath</code> is a hidden system folder, and it's in a different place on Mac, Windows, and in builds. That's why the prompt asks for the path to be printed to the Console.</dd>
  <dt>Missing rows after a crash</dt>
  <dd>The logger only saved when the game quit. Rows should be written (or at least flushed) as they happen.</dd>
  <dt>Columns are shifted in the spreadsheet</dt>
  <dd>A value with a comma in it wasn't escaped, so the spreadsheet split it into two columns.</dd>
  <dt>Numbers or dates look wrong on a classmate's computer</dt>
  <dd>Some language settings write decimals with commas (<code>3,5</code> instead of <code>3.5</code>), which breaks a CSV. Ask the AI to use <code>CultureInfo.InvariantCulture</code> when formatting numbers and dates.</dd>
  <dt>Two loggers, duplicate rows</dt>
  <dd>Going back to the first scene created a second DataLogger. Ask the AI to make sure only one instance exists.</dd>
  <dt>It doesn't work in a WebGL (browser) build</dt>
  <dd>Browser builds can't save files to a normal folder, so there's no CSV for you to open. For browser builds, the data has to be sent to a server or downloaded by the player. Plan for this early if your playtest will run in a browser.</dd>
</dl>
  </div>
</html>

---

## 🔀 Variations

- **Session summary.** At the end of a session, write one extra row (or a separate file) with totals, like attempts per level, hints used, and time played. Summaries are easier to compare across players than raw events.
- **Log from the other patterns.** Branching choices, attempt results, and sorting mistakes from [Branching Scenarios]({% link docs/unity/branching-scenarios.md %}), [Feedback Systems]({% link docs/unity/feedback-systems.md %}), and [Drag-and-Drop Sorting]({% link docs/unity/drag-and-drop-sorting.md %}) all raise events the logger can listen to.
- **Pre/post questions.** Add a short question screen before and after play, and log the answers with the same player ID, so you can compare them with in-game behavior.
- **Send data to a server.** For browser builds or remote playtests, ask the AI how to send each row to a web endpoint with <code>UnityWebRequest</code>. Check your data and privacy rules before sending player data anywhere.
