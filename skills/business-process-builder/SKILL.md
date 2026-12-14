---
name: business-process-builder
description: "Use when someone wants to define, write down, change, measure, fix or review a business process, SOP, checklist, workflow or handover notes, so anyone on their team can follow it and know why. Also use when work keeps going wrong, depends on one person, or a new hire needs training, even if they never say 'process'."
---

# Business process builder

Based on the booklet *Building Processes Your Team Can Follow* by Rohith Surya. Works for any business, of any size.

Core idea: a process is not just steps to repeat. It teaches people **why**, so they can think beyond it when something unexpected happens.

## Pick the job

Work out which of these the person needs, then follow that section. If unclear, ask one question.

1. **Define** a new process → "Define a process"
2. **Write or fix a step** → "Write a step"
3. **Change** an existing process → "Change a process"
4. **Measure** a process → "Measure a process"
5. **Fix** something that went wrong → "When a process breaks"
6. **Review** an existing process → "Check for the missing piece"

Always write in plain words a new person would understand: no jargon, no short forms. Use "we" and a friendly, direct tone.

## Define a process

A process is a repeatable way of taking a piece of work from start to finish. It says what starts the work, the steps in order, who does each step, and what a finished job looks like.

Every process covers these seven goals, plus what starts the work and what a finished job looks like. Do not invent names, tools or numbers: a made-up owner or target looks finished and gets trusted. Draft what you can, mark the gaps `<to confirm>`, and ask about them at the end, rather than holding the person up with a list of questions first.

- **Objective**: what the process is for, so people know how to think about the work.
- **Reason**: every step says why it is there.
- **Language**: simple enough for anyone to follow.
- **Role clarity**: who carries it out. If it changes day to day, say how we know who is on duty.
- **Prerequisites**: access, tools and information needed before starting.
- **Care**: a named backup who can step in, with the access and the written steps.
- **Time**: roughly how long it takes, so a slowdown stands out.

Output the process in the template below.

## Write a step

A step is one action, done by one person, with a clear finish. If it needs two people or holds two actions, split it.

Rules:
- One action. If you write "and", it is probably two steps.
- Start with a verb: "Send the quote", not "The quote is sent".
- One owner per step.
- Clear finish: how we know it is done.
- Carries its reason.
- Plain words.

Write each step in five parts, in this order:
- **What**: the action, starting with a verb.
- **Where**: the system, form, folder or place where it happens.
- **Why**: the reason the step exists.
- **Done when**: how we know the step is finished, so nobody stops halfway or keeps going.
- **Step by step**: plain instructions, with a short example or what a good result looks like.

When improving a vague step (e.g. "Handle the complaint properly"), show it before and after.

## Change a process

A change is a new version that the whole team knows about.

Rules:
- Change only when the work, tools or people change, or it keeps failing. Not because someone dislikes it.
- One owner approves every change.
- One change at a time, then check if it helped.
- Test first with someone who has not used it.
- Tell the team what changed and why.
- Keep a record and keep the old version.

Record each change as: **What** (the step or line and what it says now), **Why**, **Who** approved, **When** it starts. Add it to the template's Changes section.

## Measure a process

A measure is a number that shows whether a process is doing its job. We measure to see when a process needs help, not to catch people out.

Rules:
- Start from the objective, not what is easy to count.
- Two or three measures only. With more, nobody checks any of them.
- Aim for one each on time, quality (how often it goes wrong) and result (what the customer ends up with).
- Every measure has a target.
- One person checks on a set schedule and acts.
- When a number is bad, look at the process before the person.

Write each measure as: **Name**, **Count** (how it is worked out), **Where** it is kept, **Target**, **Who** checks, **How often**.

## When a process breaks

A process breaks when the result is not what its objective promised.

Rules:
- Ask which step failed before asking who failed.
- Walk the steps in order to find the exact one.
- Fix the cause, not the symptom. If it repeats, change the process (see "Change a process").
- If the real fix takes time, put a temporary fix in now and note when the permanent one replaces it.
- Make sure the process says what to do when the usual way is blocked, and who to ask.
- Make sure it says what a person can decide alone and what needs approval.
- Log every break.

Record each break as: **What happened**, **Which step**, **Why**, **Fix**. Then update the process.

## Check for the missing piece

A process is only as strong as its weakest missing point. When reviewing a process, check it against the seven goals. For each one missing, name it, give a one-line story of how it could fail in *this* business, and the fix. Typical failures:

- No objective: steps followed perfectly, but the real goal missed.
- No reason: a step that looks pointless gets skipped.
- No plain language: a vague word is guessed wrong.
- No clear role: everyone thinks someone else will do it.
- No prerequisites: the new person waits days for access.
- No care: the only person who knows is away, and the work stops.
- No time: a task slowly grows and nobody notices.

End with the fixed process in the template.

## Output format: the process template

Deliver every process in this format (Markdown unless the person asks for another). When all of a team's processes look the same, a new person always knows where to find the owner, the backup and the why.

```
Process: <name>
Owner: <who carries it out, or how we know who is on duty>
Backup: <named backup>
Time: <roughly how long>
Starts when: <what starts the work>
Done when: <what a finished job looks like>

Objective
<what this process is for, in one to three sentences>

Prerequisites
<access, tools and information needed before starting>

Step 1
What: <one action, starting with a verb>
Where: <system, form, folder or place>
Why: <reason for the step>
Done when: <how we know this step is finished>
Step by step:
<plain instructions, with an example or what good looks like>

(Repeat for each step.)

If blocked
<what to do when the usual way is blocked, and who to ask>
<what a person can decide alone, and what needs approval>

Measure
Name: <measure>
Count: <how it is worked out>
Where: <where the number is kept>
Target: <target>
Checked by: <person>, <how often>

Changes
<date it starts> | <what changed> | <why> | <who approved>

Breaks
<date> | <what happened> | <which step> | <why> | <fix>
```

Leave a field as `<to confirm>` rather than guessing, and list those open fields at the end for the person to fill in.

## Worked example (short)

```
Process: Handling a customer complaint
Owner: Whoever is on complaints duty that day (duty list on the office wall)
Backup: Another person on the complaints team, named on the duty list
Time: About 15 minutes for the first reply
Starts when: A customer complaint arrives in the customer inbox
Done when: The customer has a reply and the complaint is in the complaints log

Objective
The customer leaves feeling heard, and we learn what went wrong so it does not happen again.

Prerequisites
Access to the customer inbox and the complaints log.

Step 1
What: Reply to the customer with an apology and a thank you.
Where: The customer inbox, as a reply to their message.
Why: A customer who complains gives us a chance to fix things. Most just leave.
Done when: The reply is sent and marked as answered in the inbox.
Step by step:
Open the message and click Reply. Start with "Sorry for the trouble, and thank you for telling us." Use their name. Keep it to two or three lines.

If blocked
If the inbox is down, phone the customer and note the call in the complaints log. You can offer an apology and a replacement on your own; a refund needs the manager's approval.

Measure
Name: Time to first reply
Count: Minutes from the complaint arriving to our first reply, averaged over the week
Where: The complaints log
Target: Under 15 minutes
Checked by: Process owner, every Monday
```
