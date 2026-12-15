---
layout: notes
title: "Debugging & Code Review"
nav_order: 4
permalink: debugging
---

Prompts for when something breaks, and for checking AI-generated code before it causes problems. Each section covers one common situation, with a copy-ready prompt and what to check first.

## Table of Contents
{: .no_toc .text-delta }

{: .fs-2 }
- TOC
{:toc}

---

## 🧭 Before You Ask the AI

The **Console** window is the first place to look when something goes wrong. A minute here makes the AI's answer much better.

<div class="task" markdown="block">

- [ ] **Read the first error, not the last.** One problem often causes a chain of errors. Fix the one at the top and the rest may disappear.
- [ ] **Double-click the error** to open the script at the line that caused it.
- [ ] **Red is an error, yellow is a warning.** Errors break things. Warnings are worth reading (especially ones that say *obsolete*), but your game can still run.
- [ ] **Can't enter Play mode at all?** Unity won't let you play until every compiler error is fixed, even errors in scripts you aren't using.

</div>

{:.highlight}
When you ask for help, paste the **whole** error, including the lines underneath it (the stack trace). Those lines tell the AI which script and method the error came from.

---

## 🔍 Explain an Error

Use this for any error you don't understand.

```
I'm getting this error in Unity:

[paste the full error message, including the stack trace]

Here's the script it points to:

[paste the script]

1. Explain in plain language what this error means.
2. Tell me the most likely cause in MY code, and the line.
3. If the cause might be in the Unity Editor rather than the code
   (an empty Inspector slot, a missing component, a wrong setting),
   tell me exactly what to check.
4. Then give me the fix. Change only what's needed.
```

{:.highlight}
Step 4 matters. Without it, AI assistants often rewrite the whole script to fix one line, which can break things that were working.

---

## 🕳️ NullReferenceException

This is the most common error in Unity. It means your code tried to use something that doesn't exist (yet). It's usually not a code problem at all. The most common causes:

<html>
  <div>
<dl>
  <dt>An empty Inspector slot</dt>
  <dd>A <code>[SerializeField]</code> field was never filled in. Select the GameObject and look for a slot that says <strong>None</strong>.</dd>
  <dt>A missing component</dt>
  <dd>The code calls <code>GetComponent</code> for something that isn't attached to that GameObject, like a Rigidbody2D.</dd>
  <dt>The wrong object</dt>
  <dd>The script is attached to a different GameObject than the one you think, or a copy of it is somewhere else in the scene.</dd>
  <dt>Timing</dt>
  <dd>One script uses another before it's ready. Setting up your own references in <code>Awake</code>, and talking to other objects in <code>Start</code>, avoids most of these.</dd>
  <dt>A destroyed object</dt>
  <dd>The object was destroyed (or its scene was unloaded), but something still holds a reference to it.</dd>
</dl>
  </div>
</html>

```
I'm getting a NullReferenceException:

[paste the full error, including the stack trace]

Here's the script:

[paste the script]

Tell me which variable is null on the line in the error. Then list
the possible reasons it could be null, starting with problems in the
Unity Editor (empty Inspector slots, missing components, the script on
the wrong GameObject) before code problems. For each reason, tell me
how to check it.
```

---

## 🤷 "Nothing Happens When I Press Play"

No errors, but nothing happens. Check these first:

<div class="task" markdown="block">

- [ ] Is the script actually **attached** to a GameObject in the scene?
- [ ] Are the GameObject and the script component **enabled** (checkboxes ticked in the Inspector)?
- [ ] Are Unity's method names spelled exactly right? Unity calls `Update`, not `update`. A misspelled method causes **no error**. It just never runs.
- [ ] For collisions: are you using the **2D** versions (`OnCollisionEnter2D`, `OnTriggerEnter2D`)? Does at least one of the objects have a **Rigidbody2D**? Is **Is Trigger** set the way the code expects?
- [ ] Is the **Console** filtering out messages? Check that the message, warning, and error toggles at the top of the Console are all on.

</div>

```
When I press Play, [describe what should happen] doesn't happen.
There are no errors in the Console.

Here are the relevant scripts:

[paste the scripts]

Here's how my scene is set up:
[describe the GameObjects involved and which components and scripts
are on each one]

Walk me through the likely reasons, starting with editor setup
problems. Then tell me where to add Debug.Log lines to find out
exactly where things stop working.
```

{:.highlight}
`Debug.Log` is your best friend. A line like `Debug.Log("Reached the drop handler");` shows you exactly how far your code gets before it stops.

---

## 🧹 Review AI-Generated Code

AI assistants write code that *looks* right but may use outdated Unity features, invent methods that don't exist, or work fine now and cause problems later. Run this review on any script before you build on it.

```
Review this Unity script as an experienced Unity developer. I'm using
[your Unity version] with the new Input System.

[paste the script]

Check for:
1. Unity APIs that are obsolete or deprecated in my version, with the
   current replacement
2. Methods or properties that don't actually exist in Unity
3. Use of the old Input class (Input.GetKey, Input.mousePosition, etc.)
4. Expensive calls inside Update, like GetComponent, Find, or
   FindAnyObjectByType, that should be cached
5. Physics changes made in Update that belong in FixedUpdate
6. Public fields that should be [SerializeField] private
7. Comparing tags with == instead of CompareTag
8. Game content (text, questions, numbers to tune) hard-coded in the
   script instead of stored in a ScriptableObject
9. Event subscriptions without a matching unsubscribe

List each problem with its line, explain why it matters, and show the
fix. Don't rewrite the whole script.
```

Here are a few outdated APIs that show up constantly in AI-generated code:

| Old (in a lot of AI training data) | Current in Unity 6 |
|:--|:--|
| `Rigidbody2D.velocity` | `Rigidbody2D.linearVelocity` |
| `FindObjectOfType` | `FindAnyObjectByType` |
| `Input.GetKey`, `Input.GetAxis`, `Input.mousePosition` | The Input System package |

<div class="warn" markdown="block">

**Don't trust the AI to fact-check itself.** If a method looks unfamiliar, search for it in the [Unity Scripting API](https://docs.unity3d.com/ScriptReference/). If it's not there, it doesn't exist. Also watch the Console for yellow warnings that say *obsolete*: Unity is telling you the API is outdated, and usually names the replacement.

</div>

---

## 🧩 Refactor Into Components

AI assistants tend to put everything in one big script. That works until you need to change something, and then everything breaks at once. Use this when a script is getting long or doing several jobs.

```
This script is doing too many things:

[paste the script]

Refactor it into small, single-purpose components, following Unity's
component-based design. For example, separate game logic, feedback
(visuals and sound), UI, and content.

- Keep the current behavior exactly the same.
- Use events so components don't depend directly on each other where
  possible.
- Tell me which GameObject each new script goes on, and every
  Inspector slot I'll need to fill in.
- List anything I need to change in the scene after the refactor.
```

{:.highlight}
**Commit to Git before refactoring.** A refactor touches a lot of code at once. If something breaks, you can compare against the last working version or roll back.

---

## 🛟 Habits That Save Time

- **One change at a time.** Test after every prompt. If you ask for three things and something breaks, you won't know which one did it.
- **Commit when it works.** Every working state you commit is a place you can return to.
- **Ask for an explanation before a fix.** Understanding *why* something broke helps you avoid it next time, and helps you spot when the AI's fix is wrong.
- **Watch for loops.** If the AI has "fixed" the same bug three times and it's still broken, stop. Roll back to your last commit, start a new chat with your context block, and describe the problem fresh.
