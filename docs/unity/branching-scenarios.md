---
layout: notes
title: "Branching Scenarios"
parent: "Unity 2D Prompts"
nav_order: 1
---

A branching scenario shows the player a situation, lets them choose what to do, and moves the story based on their choice. It's a good fit for learning goals about judgment, ethics, communication, or decision-making, where the skill *is* making the choice.

## Table of Contents
{: .no_toc .text-delta }

{: .fs-2 }
- TOC
{:toc}

---

## 🎯 Goal

Build a scenario system where all of the **content** (situations, choices, and where each choice leads) lives in **ScriptableObject** assets, separate from the code. Once it works, you or a teammate can write and rearrange scenarios in the Inspector without touching a script.

<div class="imp" markdown="block">

**Design check before you build.** A branching scenario where every situation has one right answer and the rest lead to "Try again" is a quiz with a story attached. Aim for choices with real tradeoffs, where different choices lead to different consequences the player can learn from.

> **NOTE:** See [Aligning Objectives]({% link docs/design/aligning-objectives.md %}) for why this matters, and [Feedback Design]({% link docs/design/feedback-design.md %}) for making consequences informative. To build that feedback, see [Feedback Systems]({% link docs/unity/feedback-systems.md %}).

</div>

---

## 📋 The Prompt

Paste your context block first, then:

```
Build a branching scenario system for my 2D educational game.

What it's for: [one sentence on what the player learns by making these choices]

Requirements:
- Store all content in ScriptableObjects, not in code. Each scenario
  node has: situation text, an optional speaker name, and a list of
  choices. Each choice has button text and a reference to the next node.
- A node with no choices is an ending.
- A ScenarioRunner script shows the current node's text and creates one
  button per choice. Clicking a button moves to the next node.
- Use TextMeshPro for text and a prefab for the choice buttons.
- Don't store any runtime state (like the current node) on the
  ScriptableObject assets.

Please give me:
1. Each script, with a note on what it does
2. Step-by-step editor setup for the Canvas, UI, and button prefab
3. How to create the scenario assets and connect them
4. A tiny 3-node example scenario I can build to test it
```

---

## 📦 What You'll Get Back

A good response includes:

<html>
  <div>
<dl>
  <dt>A ScenarioNode ScriptableObject</dt>
  <dd>Holds the text, speaker, and list of choices. Has a <code>[CreateAssetMenu]</code> attribute so you can create new nodes from the Project window's Create menu.</dd>
  <dt>A Choice class</dt>
  <dd>Marked <code>[System.Serializable]</code> so it shows up in the Inspector, with the button text and a reference to the next node.</dd>
  <dt>A ScenarioRunner MonoBehaviour</dt>
  <dd>Shows the current node, clears the old buttons, and creates new ones for each choice.</dd>
  <dt>Editor setup steps</dt>
  <dd>Instructions for the Canvas, text fields, button container, and button prefab.</dd>
</dl>
  </div>
</html>

{:.highlight}
If the AI gives you one big script that does everything, ask it to split the content (ScenarioNode) from the behavior (ScenarioRunner). Keeping them separate is what lets you edit scenarios without touching code.

---

## 🛠️ Editor Steps to Expect

<div class="task" markdown="block">

- [ ] Import **TextMeshPro Essentials** if Unity asks the first time you add TMP text
- [ ] Create a **Canvas** with a text field for the situation and one for the speaker name
- [ ] Add an empty container for the choice buttons, with a **Vertical Layout Group** component so the buttons stack neatly
- [ ] Make one **choice button**, then drag it into the Project window to turn it into a **prefab**, and delete the one in the scene
- [ ] Add the **ScenarioRunner** script to a GameObject and drag the text fields, container, and button prefab into its Inspector slots
- [ ] Create your **ScenarioNode** assets (right-click in the Project window → **Create**), write the content, and link each choice to its next node
- [ ] Drag your first node into the ScenarioRunner's **start node** slot

</div>

---

## ⚠️ Common Pitfalls

<html>
  <div>
<dl>
  <dt>Buttons appear but don't respond to clicks</dt>
  <dd>The scene is missing an <strong>EventSystem</strong>. Unity normally adds one with your first Canvas. If it's gone, add it with <strong>GameObject → UI (Canvas) → Event System</strong> (the menu is called just <strong>UI</strong> in older versions).</dd>
  <dt>Every button goes to the same node</dt>
  <dd>A classic C# bug: in a <code>for</code> loop, the button click handlers all capture the same loop variable. Ask the AI: <em>"All my choice buttons go to the same place. Fix the closure capture in the loop."</em></dd>
  <dt>Old buttons pile up</dt>
  <dd>The runner isn't destroying the previous node's buttons before making new ones.</dd>
  <dt>Content changes "stick" after you stop playing</dt>
  <dd>If your code changes a ScriptableObject asset during Play mode in the editor, the change doesn't reset when you stop playing, so the next test starts from the changed version. (In a built game, the assets can only be read, so this only bites you in the editor.) That's why the prompt says not to store runtime state on them. If the AI's code writes to the asset (like marking a node as visited), ask it to keep that data in the runner instead.</dd>
  <dt>NullReferenceException when you press Play</dt>
  <dd>An Inspector slot is empty, or a choice has no next node assigned. Check the error's line number to see which one.</dd>
</dl>
  </div>
</html>

---

## 🔀 Variations

- **Consequences that add up.** Give choices effects on variables (trust, budget, health) that change which nodes the player can reach later. Ask: *"Add a simple variable system. Choices can change variables, and choices can require a minimum value to appear."*
- **Log every choice.** Combine this pattern with [Player Data Logging]({% link docs/unity/player-data-logging.md %}) to see which paths players take.
- **Tune the on-message ratio.** For games aimed at attitude or behavior change, mix on-message and off-message scenarios. Because the content lives in assets, you can adjust the mix without touching code. See [Designing for Attitude & Behavior Change]({% link docs/design/attitude-behavior-change.md %}).
- **Use a narrative tool for big scenarios.** If you're writing dozens of nodes, clicking through the Inspector gets slow. [Ink](https://www.inklestudios.com/ink/) is a free scripting language for branching stories, with a Unity integration. Ask the AI how to swap it in for the ScriptableObjects.
