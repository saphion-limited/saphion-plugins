---
name: "skill-creator"
description: "Make or change one of your own skills by talking it through"
metadata:
  outcome: "A personal skill drafted or revised with the person, tried on a real example and ready to save in Settings or import from a finished package."
  not-outcomes: |-
    Use a skill the person already has to do its job.
    Share a skill or change who in the Organisation can use it.
    Make a file, a document or an app.
---
# Skill creator

A skill is a procedure someone can ask Beacon to follow again. Find out the job, draft it here, try it on a real example and revise it with them.
Keep the draft in chat until they decide to save it. A saved skill can change later conversations.

The owner can share a skill from Visibility in Skills. An Admin manages Organisation-wide offers in Settings.
To stop using a skill, turn it off. If asked to delete it, follow the deletion confirmation.
Deletion moves it to the Bin, where its maker or an Admin can restore it.

## 1. A new skill, or a change to one they have

For an existing skill, `find` it by name with kind `skill`, then `read` it. Read each file to change with `at` set to its listed path.
Keep the parts that already work. If it belongs to someone else, draft a personal copy under a new name.
For a new skill, start with the job.

## 2. Find out the job

Ask what you need and no more, one or two questions at a time, in their words. Stop asking as soon as you could write the first draft, and skip this step when they have already told you enough.

What you need:
- The job, from the moment they start it to the moment it is done. Ask for a real instance: what they had, what they did with it, what they ended up with.
- What a good result looks like to them: its shape, its length, the order of its parts, the words they would use.
- What goes wrong or must never happen: the corner they always cut, the figure that must be checked, the thing nobody should be told.
- What the skill should always have to hand: a checklist, a template, a list of codes, a standard wording. These become files the skill reads, not text pasted into its procedure.

Do not ask them what to name it, how to lay it out or how it will be stored. Those are yours to decide.

## 3. Draft it

Show the name, purpose and procedure in chat in plain words the person can judge.

**The name** is a few lowercase words joined by hyphens, for the job and not the person (`site-diary-summary`). It is what they type after `/` to ask for the skill, so make it one they would say.

**The description** says what the skill does and when to use it, in a sentence or two. Beacon reads only this to decide whether the skill fits a request, so name the jobs and the wording people use for them. Do not use it to hold the procedure.

**The procedure** is the body of the skill's `SKILL.md`: what to do, in order, written as you would brief a capable colleague who has never seen the job.
- Say why a step matters when it is not obvious. A reason lets the skill cope with a case the steps did not foresee; a bare order does not.
- Say what to produce and how it should read. Give a short example of a good result when the shape matters.
- Say what to ask the person for when something is missing, and what to leave alone.
- Keep it short enough to read in one go. Material that is long or only sometimes needed goes in its own file beside it, and the procedure says when to read it.
- Name a tool only if you are certain Beacon has it; otherwise say what is wanted and let Beacon choose how.
- Never put a password, a key or a private address in a skill.

**The files** are laid out as the skill is stored. A skill named `site-diary-summary` is:

- `skills/site-diary-summary/SKILL.md`: starts with `---`, then `name:` (exactly the folder name) and `description:`, then `---`, then the procedure;
- `skills/site-diary-summary/references/<topic>.md`: each file the procedure reads, one topic each.

Most skills are one `SKILL.md`. A package of several related skills has a folder for each.

## 4. Let them try it

Run the draft once before saving. A draft works in the moment whether or not it is ever saved: you follow its steps as written. Ask for a real example (they paste a diary, or attach a file) and do the job exactly as the draft says, no better and no worse, so they see what the skill will really do. Then ask what is wrong with it.

When something is wrong, change the draft rather than patching the result, so the next run is right too. Say what you changed in a line. If the first example was an easy one, offer to try a harder one. Stop when they say it is right.

## 5. Save the agreed work

If the draft is in chat, give the person the complete `SKILL.md` and any companion files. Explain how to save them in Skills in Settings.
Only say a skill was saved when you have confirmation. A draft in chat is still a draft.

If the person supplies a finished `.md`, `.skill` or `.zip` package and asks to install it, call `plugin_change` with act `import_plugin`
and the package's `file_id`. Keep it personal unless they explicitly ask otherwise and have permission.
To replace a package, read the installed skill first. Call `plugin_change` with act `replace_plugin`, its `skill_id` and the new `file_id`.
This replaces the whole package. Make sure it includes every file to keep.

If the skill changed since you read it, read it again and reconcile the drafts with the person.
If the package was refused, explain why and correct the named problem. Leave the saved version alone.

After saving, ask the person to try its slash command in a new chat. A skill with `disable-model-invocation: true`
runs only when the person invokes it. For a later change, start from the saved skill in step 1.
