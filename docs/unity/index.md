---
layout: notes
title: "Unity 2D Prompts"
nav_order: 2
has_children: true
permalink: unity
---

Prompts for building common learning-game patterns in Unity 2D. Each pattern is a building block you can combine with others, like a branching scenario that logs every choice the player makes.

---

## 🧰 Before You Start

<div class="task" markdown="block">

- [ ] Paste your **context block** from [Start Here]({% link docs/start-here.md %}) at the top of the chat. Every prompt in this section assumes the AI already knows your Unity version, your input setup, and that you want editor steps along with the code.
- [ ] Know your **learning objective** and **core mechanic**. If you don't have them yet, start with [Design for Learning]({% link docs/design/index.md %}).
- [ ] **Commit to Git** before running a prompt, so you can roll back if the AI rewrites more than you asked for.

</div>

---

## 🗂️ How Each Page Works

Every page in this section follows the same layout:

<html>
  <div>
<dl>
  <dt>Goal</dt>
  <dd>What the pattern builds, and when to use it in a learning game</dd>
  <dt>The Prompt</dt>
  <dd>Copy-ready text, with brackets for the parts you customize</dd>
  <dt>What You'll Get Back</dt>
  <dd>The scripts and assets a good AI response should include</dd>
  <dt>Editor Steps to Expect</dt>
  <dd>The Unity setup you'll need to do yourself</dd>
  <dt>Common Pitfalls</dt>
  <dd>What usually goes wrong, and how to fix it</dd>
  <dt>Variations</dt>
  <dd>Ways to adapt the pattern for different games</dd>
</dl>
  </div>
</html>

{:.highlight}
Run one prompt at a time, and get it working in Unity before moving on. Small, tested steps are much easier to debug than one giant prompt.

---

## 🧩 Patterns

| Pattern | What it builds | Design page it supports |
|:--|:--|:--|
| [Branching Scenarios]({% link docs/unity/branching-scenarios.md %}) | Choices with consequences, built from content files | [Aligning Objectives]({% link docs/design/aligning-objectives.md %}), [Attitude & Behavior Change]({% link docs/design/attitude-behavior-change.md %}) |
| [Feedback Systems]({% link docs/unity/feedback-systems.md %}) | How the game world reacts to success and failure | [Feedback Design]({% link docs/design/feedback-design.md %}) |
| [Drag-and-Drop Sorting]({% link docs/unity/drag-and-drop-sorting.md %}) | Sorting, matching, and classifying items | [LM-GM Mapping]({% link docs/design/lm-gm-mapping.md %}) |
| [Player Data Logging]({% link docs/unity/player-data-logging.md %}) | A record of player actions, exported to CSV | [LM-GM Mapping]({% link docs/design/lm-gm-mapping.md %}) |
