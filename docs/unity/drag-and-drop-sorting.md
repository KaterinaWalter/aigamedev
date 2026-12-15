---
layout: notes
title: "Drag-and-Drop Sorting"
parent: "Unity 2D Prompts"
nav_order: 3
---

A sorting game asks players to drag items into the right categories, match pairs, or put things in order. It's a good mechanic for learning goals about classifying, identifying, and telling similar things apart.

## Table of Contents
{: .no_toc .text-delta }

{: .fs-2 }
- TOC
{:toc}

---

## 🎯 Goal

Build a drag-and-drop system where players sort items into categories. Like the other patterns, the **content** (items, categories, and an explanation for each item) lives in ScriptableObjects, so you can add or change items without touching code.

<div class="imp" markdown="block">

**Design check before you build.** Sorting can easily turn into a flashcard drill with extra steps. To make sorting do the learning, choose items that make players *think*: borderline cases, items that look like they belong in one category but don't, and items that target common misconceptions.

> **NOTE:** In [LM-GM]({% link docs/design/lm-gm-mapping.md %}) terms, sorting can support **Identify** and **Analyze**. Whether it actually reaches those levels depends on your items, not the drag-and-drop code.

</div>

---

## 📋 The Prompt

Paste your context block first, then:

```
Build a drag-and-drop sorting system for my 2D educational game.

What players sort: [e.g. claims into "fact" and "opinion"]
Categories: [list them]
What players learn by sorting: [one sentence]

Requirements:
- Build it with UI elements on a Canvas, using Unity's EventSystem
  drag interfaces (IBeginDragHandler, IDragHandler, IEndDragHandler,
  IDropHandler). It needs to work with the new Input System.
- Store items in ScriptableObjects. Each item has display text or a
  sprite, its correct category, and a short explanation of why it
  belongs there.
- Items start in a tray. The player drags each item into a category
  bin.
- If an item is dropped in the wrong bin, it returns to the tray, and
  the game shows that item's explanation. Don't just say "wrong."
- If it's dropped in the right bin, it stays there.
- When every item is sorted, raise an event so other systems (like
  feedback or data logging) can respond.

Please give me:
1. Each script, with a note on what it does
2. Step-by-step editor setup for the Canvas, tray, bins, and item prefab
3. How to create item assets and load them into the tray
```

---

## 📦 What You'll Get Back

A good response includes:

<html>
  <div>
<dl>
  <dt>A SortItem ScriptableObject</dt>
  <dd>Holds the item's text or sprite, its correct category, and its explanation.</dd>
  <dt>A DraggableItem script</dt>
  <dd>On the item prefab. Handles picking up, following the pointer, and snapping back to the tray. Uses a <strong>CanvasGroup</strong> to let drops pass through it while it's being dragged.</dd>
  <dt>A DropBin script</dt>
  <dd>On each category bin. Checks whether a dropped item belongs there.</dd>
  <dt>A SortingManager</dt>
  <dd>Fills the tray with items, tracks progress, shows explanations, and raises an event when everything is sorted.</dd>
</dl>
  </div>
</html>

---

## 🛠️ Editor Steps to Expect

<div class="task" markdown="block">

- [ ] Check that your scene has an **EventSystem**, and that it uses the **Input System UI Input Module**. If it still has the older **Standalone Input Module**, select the EventSystem and Unity shows a button in the Inspector to replace it
- [ ] On your Canvas, create a **tray** area (a Layout Group keeps items lined up) and one **bin** per category
- [ ] Make an **item prefab** (an Image with a text label), and add the **DraggableItem** script and a **CanvasGroup** component
- [ ] Add the **DropBin** script to each bin and set its category in the Inspector
- [ ] Create a **SortItem** asset for each item, and write its explanation
- [ ] Drag the item assets, prefab, tray, and explanation text into the **SortingManager**'s Inspector slots

</div>

---

## ⚠️ Common Pitfalls

<html>
  <div>
<dl>
  <dt>Dropping on a bin does nothing</dt>
  <dd>The dragged item is blocking the pointer, so the bin never receives the drop. The item's <strong>CanvasGroup</strong> needs <code>blocksRaycasts</code> set to <code>false</code> while dragging and back to <code>true</code> afterward.</dd>
  <dt>OnBeginDrag or OnEndDrag never runs</dt>
  <dd>Unity only sends begin-drag and end-drag events to a script that <em>also</em> implements <code>IDragHandler</code>, even if <code>OnDrag</code> is empty. Check that the item script implements all three.</dd>
  <dt>Items don't drag at all</dt>
  <dd>Check for a missing EventSystem, the wrong input module (the older Standalone Input Module can conflict with the new Input System), or "Raycast Target" turned off on the item's Image.</dd>
  <dt>The item lags behind or drifts from the pointer</dt>
  <dd>The drag math isn't accounting for the Canvas scale. Ask the AI: <em>"The item doesn't stay under my pointer. Account for the Canvas scale factor."</em></dd>
  <dt>The item disappears behind other UI while dragging</dt>
  <dd>UI draws in hierarchy order. While dragging, the item should move to the top of the Canvas (for example with <code>SetAsLastSibling</code> or by moving it to the Canvas root) and go back afterward.</dd>
  <dt>The AI used <code>OnMouseDown</code> or <code>OnMouseDrag</code></dt>
  <dd>Those methods rely on the old Input Manager, so they won't work in a project using only the new Input System. Ask for the EventSystem drag interfaces instead.</dd>
</dl>
  </div>
</html>

---

## 🔀 Variations

- **Matching pairs.** Instead of category bins, each drop target is another item (a term and its definition, a cause and its effect).
- **Sequencing.** Players drag items into slots to put them in order: steps of a process, events on a timeline.
- **Explain your sort.** After sorting, ask the player to pick (or type) *why* they sorted a tricky item the way they did. This moves the activity up toward Evaluating in the [LM-GM]({% link docs/design/lm-gm-mapping.md %}) table.
- **Sprites in the game world.** To drag sprites instead of UI, add a **Physics 2D Raycaster** to the camera and a **Collider2D** to each sprite. The same drag interfaces work.
- **Richer feedback.** Plug the sorting events into [Feedback Systems]({% link docs/unity/feedback-systems.md %}) so bins react visibly when an item lands.

{:.highlight}
Be careful adding a timer. Time pressure turns a sorting game into a speed test, which rewards recall over reasoning. If you add one, save it for later levels, after players have had time to learn the categories. See [Scaffolding & Difficulty]({% link docs/design/scaffolding-difficulty.md %}).
