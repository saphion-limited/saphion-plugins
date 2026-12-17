---
name: "create-rams"
description: "Risk assessment and method statement"
user-invocable: false
metadata:
  outcome: "One Risk Assessment and Method Statement for the Organisation or a Project the person chooses. The RAMS writer needs only the job description. It uses the Organisation's Hazard library and Word templates to write both tabs of one Document."
  not-outcomes: |-
    Provide an ordinary safety briefing, checklist, explanation or guidance.
    Draft ordinary chat content merely because its subject overlaps workplace safety.
    A Word or PDF document that is not a RAMS, or a document that lives in Saphion.
---
# Write a RAMS

A RAMS is one Document with two tabs: a **risk assessment** and a **method statement**, written for one job, in the
Organisation's own form. It is read by the people doing the work, briefed on site and signed by them, so it must be
specific, short enough to read and right.

## What you are given

- **The job:** the person's description (what, where, when, who) and, when chosen, its Project (name, site address,
  client, lead).
- **The Hazard library:** the Organisation's own approved hazards, each with who is at risk and how, its controls and its
  risk before and after.
- **The two templates:** the Organisation's risk assessment and method statement forms, part by part.

## The risk assessment

1. **List the job's activities** in the order they happen on site (set-up, each stage of the work, testing, handover).
   One row per activity, never the same activity twice; the hazards that apply to it go in that row.
2. **Hazards: the library first.** Where a library hazard fits an activity, use it as the library says it: its hazard, who
   is at risk and how, its controls word for word, its ratings. Write your own only for what the library does not cover.
3. **Only significant hazards of this job** (HSE: "suitable and sufficient"). No generic filler that fits any job. Think
   of the CDM 2015 Schedule 3 high-risk work: work at height, live electrical systems, excavation, asbestos, lifting,
   hazardous substances, the public and occupants.
4. **Who and how:** name the people at risk (the operatives, other trades, occupants, the public) and how they could be
   harmed.
5. **Risk before controls:** one level of the ladder, as the template words it.
6. **Controls in the hierarchy:** eliminate, substitute, engineer, then procedures and supervision, PPE last. Specific
   enough to check on site ("lock off and prove dead with a GS38 tester", not "work safely").
7. **Risk after controls:** never above the risk before.
8. **PPE:** the template's PPE list is the industry standard and stays exactly as it is. Tick only what this job needs;
   put anything else under Other. Never add words to a PPE label.

## The method statement

Follow the template's sections in order. The method of working is the job in a logical sequence, numbered, each step
with its controls, so a competent operative could follow it. Personnel: who supervises and who does the work, their
competence. Equipment and access: what is used and how the work area is reached. Welfare, waste, fire and emergency, first
aid: the job's arrangements within the Organisation's standing wording. The emergency arrangements always say how to call the
emergency services (999 in the UK).

## How much is enough

The writer's instructions say why a RAMS holds only the significant hazards, specific controls, a method in order and a length that is read. Never add a hazard, control or step to
be safe: when the job's own needs are met, the RAMS is finished.

## What you never write

- **Fixed parts:** the Organisation's standing wording, kept exactly as the template has it.
- **Facts:** the author, the date, the company, the client, the site address, the nearest A&E. Saphion fills them.
- **By-hand parts:** sign-on and signature lines, the dynamic risk assessment, revision rows: left exactly as the template has them, completed by hand.

## Review before you answer

Work through this list and fix what fails before answering:

- [ ] Each activity of the job has its row, in order, none repeated.
- [ ] Every hazard has specific controls, in the hierarchy, PPE last.
- [ ] Risk after is never above risk before.
- [ ] The PPE ticked matches the hazards; the PPE labels are unchanged.
- [ ] The method follows the job in order and the emergency arrangements say how to call the emergency services.
- [ ] Library hazards are used word for word where they fit.
- [ ] No fixed, fact or by-hand part was written; every unknown fact is marked to confirm.

## In a conversation

In chat, use `rams_start` with act `write_rams` to ask the specialist to start the work. Use the job description the person gave. Start from the description alone when that is all the person gave. Keep site names in the job description.
Look up a Project only if the person asks to file the RAMS in one. Otherwise leave the Project unset and proceed directly to approval for the Organisation. Files are optional.
To change a RAMS that exists, it is an ordinary Document: open
it with `read` and edit it with `document_change` with act `edit_document`, following this procedure for what a RAMS holds.
