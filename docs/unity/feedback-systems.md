---
layout: notes
title: "Feedback Systems"
parent: "Unity 2D Prompts"
nav_order: 2
---

A feedback system decides what happens after the player acts: how the game world reacts, what the player sees when they fail, and how quickly they can try again. This page turns the principles from [Feedback Design]({% link docs/design/feedback-design.md %}) into working Unity code.

## Table of Contents
{: .no_toc .text-delta }

{: .fs-2 }
- TOC
{:toc}

---

## 🎯 Goal

Build a feedback system around your game's core mechanic with four parts, each based on one of Gee's principles:

<html>
  <div>
<dl>
  <dt>World reaction</dt>
  <dd>The game world visibly and audibly responds to success and failure. (Interaction)</dd>
  <dt>Failure debrief</dt>
  <dd>After a failed attempt, a short explanation of <em>what happened and why</em>. (Risk Taking)</dd>
  <dt>Fast retry</dt>
  <dd>One click puts the player back into the attempt. (Risk Taking)</dd>
  <dt>Tips at the right moment</dt>
  <dd>A tip appears the first time the player meets something new, and a hint button is there when they want more. (Just in Time / On Demand)</dd>
</dl>
  </div>
</html>

The key design move in the code: your game logic **announces** what happened (an event), and the feedback system **listens** and responds. That keeps feedback separate from game rules, so you can change how the game reacts without breaking how it works.

---

## 📋 The Prompt

Paste your context block first, then:

```
Build a feedback system for my 2D educational game.

My core mechanic: [what the player does, and what they're learning by doing it]
What counts as success: [e.g. the bridge holds the weight]
What counts as failure, and the common reasons it happens:
[e.g. bridge collapses because supports are too far apart; because
the weight is off-center]

Requirements:
- When an attempt ends, game logic raises an event with the result:
  success or failure, plus a reason ID for failures. Game logic should
  not call any feedback code directly.
- A FeedbackController listens for that event and triggers the world
  reaction: [describe what should happen in the game world, e.g. the
  bridge sags and breaks, a sound plays, particles appear].
- After a failure, show a short debrief panel with an explanation
  written for that specific failure reason, and a Retry button.
- Retry should put the player back into the attempt within a second
  or two.
- A tip system: tips are triggered the first time the player meets
  something new, and each tip only shows once per player. Add a hint
  button the player can press any time.
- Store failure explanations and tip text in ScriptableObjects, not in
  code.
- No "Correct!" or "Wrong!" pop-ups. Feedback should come from the
  game world reacting.

Please give me:
1. Each script, with a note on what it does
2. Step-by-step editor setup
3. How to hook my existing game logic up to the event
```

---

## 📦 What You'll Get Back

A good response includes:

<html>
  <div>
<dl>
  <dt>An event for attempt results</dt>
  <dd>Usually a C# <code>event</code> or a <code>UnityEvent</code> that game logic raises, carrying whether the attempt succeeded and a failure reason.</dd>
  <dt>A FeedbackController</dt>
  <dd>Subscribes to the event and plays the world reaction: animations, particles, sound, camera shake.</dd>
  <dt>A debrief panel and retry</dt>
  <dd>A UI panel that looks up the explanation for the failure reason and shows it with a Retry button. Retry either reloads the scene or resets the attempt's state.</dd>
  <dt>A tip system</dt>
  <dd>Trigger zones or calls that show a tip the first time, a record of which tips the player has seen, and a hint button.</dd>
  <dt>ScriptableObjects for the text</dt>
  <dd>Failure explanations and tips stored as assets you can edit in the Inspector.</dd>
</dl>
  </div>
</html>

{:.highlight}
If the AI's FeedbackController reaches into your game logic (or your game logic calls the FeedbackController directly), ask it to decouple them: *"Game logic should only raise an event. The feedback system should only listen."*

---

## 🛠️ Editor Steps to Expect

<div class="task" markdown="block">

- [ ] Add an **AudioSource** to a GameObject that stays in the scene, and drag your sound clips into the FeedbackController's slots
- [ ] Create any **Particle Systems** for success and failure, and turn off **Play On Awake** so they only play when triggered
- [ ] Build the **debrief panel** on your Canvas (explanation text and a Retry button), then set the panel inactive so it starts hidden
- [ ] Create **ScriptableObject assets** for each failure reason and each tip, and write the text
- [ ] Drag references (panel, text fields, buttons, audio, particles, assets) into the Inspector slots
- [ ] If Retry reloads the scene, make sure the scene is in your build's scene list: open **File → Build Profiles**, go to the **Scene List**, and click **Add Open Scenes** (the window was called **Build Settings** before Unity 6)

</div>

---

## ⚠️ Common Pitfalls

<html>
  <div>
<dl>
  <dt>The debrief panel never shows up</dt>
  <dd>The listening script is on the panel itself, and the panel starts inactive. Scripts on inactive GameObjects don't run, so it never subscribed to the event. Put the controller on an object that's always active, and have it turn the panel on.</dd>
  <dt>Errors after retrying</dt>
  <dd>A <code>MissingReferenceException</code> after a scene reload usually means a script subscribed to an event and never unsubscribed. Ask the AI to subscribe in <code>OnEnable</code> and unsubscribe in <code>OnDisable</code>.</dd>
  <dt>The game is frozen after retry</dt>
  <dd>If the debrief pauses the game with <code>Time.timeScale = 0</code>, it has to be set back to <code>1</code> on retry. Reloading a scene does <strong>not</strong> reset it.</dd>
  <dt>Tips show up again after every retry</dt>
  <dd>Reloading the scene wiped the record of which tips the player has seen. Ask the AI to store it somewhere that survives a reload, like a static class or <code>PlayerPrefs</code>.</dd>
  <dt>Sound cuts off or never plays</dt>
  <dd>The AudioSource is on an object that gets destroyed or disabled right when the sound should play (like the bridge that just collapsed). Play sounds from an object that stays in the scene.</dd>
</dl>
  </div>
</html>

---

## 🔀 Variations

- **Feedback that gets more specific.** After repeated failures for the same reason, make the debrief more detailed. This pairs with the fading hints idea on [Scaffolding & Difficulty]({% link docs/design/scaffolding-difficulty.md %}). Ask: *"Track failures per reason. Show a short explanation the first time and a more detailed one after the third."*
- **Add "juice."** Screen shake, squash and stretch, and satisfying sounds make success feel good. Keep it in proportion, though: if the effects are bigger than the information, players notice the fireworks and miss the lesson.
- **End-of-level summary.** In addition to in-the-moment feedback, show a short recap at the end of a level: what the player tried, and what worked.
- **Log the results.** The attempt-result event is a natural place to plug in [Player Data Logging]({% link docs/unity/player-data-logging.md %}), since it already knows what happened and why.
