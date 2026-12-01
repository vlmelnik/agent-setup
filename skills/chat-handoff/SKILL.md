---
name: "chat-handoff"
description: "Carry a chat over to a new chat: #new saves a detailed handoff (requirements, inputs, documents, decisions, nuances) to memory; #continue or #weiter loads it in the new chat."
---

# Chat Handoff

Purpose: let a fresh chat continue the work **without the user having to re-explain anything**. A plain summary carries the task; this handoff must also carry the nuances: wishes, constraints, corrections, rejected ideas, source data and documents.

Modes:
- **#new** (or "move this to a new chat", "save this chat for a new one") -> Mode 1: SAVE
- **#continue** / **#weiter** (or "continue from the last chat") -> Mode 2: LOAD

#new is an explicit save request: do it immediately, don't ask for permission.

---

## Mode 1: SAVE (#new)

### Step 1 - Review the whole chat
Go through the entire conversation, not just the last turns. If early parts are no longer in context, re-read them with `read_conversation` (conversation_id: "current").

### Step 2 - Extract by category
Guiding question for every item: **"Would the user have to say this again if it were missing?"** If yes, it goes in. Things a fresh Claude can re-derive on its own (general knowledge, my explanations) stay out.

1. **Goal & context**: what the task is, why, what the final deliverable is, for whom, deadlines.
2. **User requirements & preferences**: format, style, tone, language, length, tools, things he explicitly said NOT to do. Quote short phrasings verbatim when the wording matters.
3. **Corrections**: where I got something wrong and he corrected me. Record what was wrong and what is right, so the mistake is not repeated.
4. **Initial inputs**: data, specs, numbers, parameters, part names, constraints the user gave.
5. **Documents & files**: one entry per file (see Step 3).
6. **Decisions made**: what was decided and why. Mark clearly who decided: the user's own decisions vs. "(Claude's suggestion, not confirmed)".
7. **Rejected options**: what was considered and discarded, and why, so it isn't proposed again.
8. **Current state & outputs**: what exists now: artifacts (title + link), files (name + location), code (where it lives; only short critical snippets inline), what works and what doesn't.
9. **Nuances & pitfalls**: subtle points, edge cases, known problems, things that were tricky.
10. **Open questions**: what is still undecided.
11. **Next step**: the concrete next action.

Only record what actually happened in the chat. Never invent or fill gaps.

### Step 3 - Documents and files
A new chat cannot see files uploaded to the old chat. For each document:
- Record: file name, type, what it is, where it lives (uploaded here / local path / Google Drive link / artifact link).
- **Small or only partly relevant**: put the relevant extract directly in the handoff (key numbers, tables, requirements, quotes).
- **Large and essential**: write its relevant content as text (key sections, tables as markdown) to a Google Drive file named `Handoff - <topic> - <file name>` with the Google Drive connector, and record the link. If the Drive connector isn't available, note "re-upload needed" instead.
- Always state whether the original must be re-uploaded in the new chat: `re-upload: yes/no`.
- Never copy ID numbers, card or account numbers, or similar sensitive data.

### Step 4 - Save
Save to memory at `/areas/chat-handoff.md` (only one handoff at a time; the new one replaces the old):
- File exists: `memory_read` first, then `memory_write` with its version.
- File doesn't exist: `memory_write` with `if_version: new`.
- Format:
  ```
  ---
  name: chat-handoff
  description: Handoff from the last chat for #continue - <topic>
  sources: [chat]
  aliases: [handoff, #new, #continue]
  ---
  - [stated] asked to remember (handoff, <date>): <topic>
  ## Goal & context
  - [stated] ...
  ## Requirements & preferences
  - [stated] ...
  ... (one section per category from Step 2, skip empty ones)
  ```
- Keep it dense: bullet points, no filler. If it gets too long for memory, put the full handoff into a Google Drive file `Handoff - <topic>` and keep in memory only the sections Requirements, Corrections, Decisions, Next step + the Drive link.
- Memory rules still apply: forbidden categories (ID/card/account numbers etc.) are never saved.

### Step 5 - Quality check before replying
Ask yourself: "Could a fresh Claude, with only this handoff, continue the work without asking anything the user already answered?" If not, add what's missing.

### Step 6 - Reply (short)
- "Saved. Open a new chat and write #continue."
- List files to re-upload, if any.
- Show the handoff in a code block for copying (fallback if saving failed).
- If the memory write failed, say so plainly and give only the code block.

---

## Mode 2: LOAD (#continue / #weiter)

1. `memory_read` `/areas/chat-handoff.md`. If it contains Google Drive links, read those files too.
2. If there is no handoff: find the last chat via `recent_chats` (n=5), pick the one with #new, read it with `read_conversation`. If nothing is found, say "not found" and ask what the chat was about.
3. Apply everything from Requirements and Corrections from the first reply on, without announcing it.
4. Reply briefly, without retelling the whole handoff:
   - "Continuing: <topic>."
   - "Last state: <1-2 points>."
   - "Please re-upload: <files>" (only if needed).
   - "Next step: <step>", then continue the work right away if the next step is clear.
5. Don't delete the handoff unless the user asks; the next #new overwrites it.

---

## General
- Reply in the language of the user's message.
- One handoff at a time.