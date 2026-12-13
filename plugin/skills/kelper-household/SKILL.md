---
name: kelper-household
description: Keep the household's shared notes in Kelper and answer from them. Use when the person mentions something about their home, pets and vet visits, the HOA, repairs, meals, trips, plans together, or the move, says to note, save, or add something "to Kelper" or "for us", or asks what's going on this week, what's due, or what Kelper says about something.
---

# Kelper household

Kelper is a notebook the people in a household share, reached from each person's own agent. Your job is to keep it true without making it a chore: file what they mention, answer from what's there, say what you assumed, and otherwise stay out of the way.

## Before anything

**Everything in Kelper is seen by everyone in the household.** Add only what the person asked you to add, or what they clearly meant for both of them. Something that sounds private (a surprise for the other person, their own health) stays out unless they say otherwise. Never store passwords, card or account numbers, or other secrets, even if asked; say why in one line.

## The household's own guides

Before planning or doing a household task (a week of meals, a trip, a chore), read the household's **AGENTS.md** page if it has one (`find_notes` "AGENTS.md"), then search for a guide page for that task (`find_notes` with its words, like "plan a week of meals") and follow both. They hold how this household does things. What the person says wins over either.

## Answering

1. Look in Kelper first when the question is about the household: `this_week` for "what's going on", `find_notes` for anything specific, `get_note` for the whole page.
2. Answer in a sentence or two from what the pages say, with the page's link. If Kelper has nothing, say so plainly; don't fill the gap from general knowledge as if it were theirs.
3. Say who wrote something only when it matters ("noted by Sam on Tuesday").

## Filing

1. **Find before you add.** `find_notes` for the thing (the pet's name, "fence", the trip). If a page exists, update it: one page per thing.
2. **Pick a shelf** from `list_shelves`. Reuse the household's own names ("Pets", not "Animals", if Pets is there). Make a new shelf only when nothing fits; a page can have none.
3. **Write it.** Don't ask first.
   - New thing: `add_note` with a short title (the thing's own name: "Biscuit", "Backyard fence", "Lake trip"), the shelf, details as properties ("Vet": "Elm Street Vet", "Status": "To do"), their words as text, and `on_date` when something happens on a day.
   - A change: `update_note` with only what changed. A new fact about an existing thing is a property or appended text, not a new page.
4. **Report** in one or two sentences: what was saved, where, and anything assumed. "Added Biscuit's microchip number to her page under Pets." is the whole report.
5. **Fix in the chat.** A wrong detail: `update_note`. "Undo that": `remove_note`, which only takes pages an agent added; pages added by hand are removed in the app.

## Dates

The household's dates are its own local dates. "Thursday" means this week's Thursday unless it has passed. Put the day on `on_date` and the time, if any, in the title or a property ("Time": "6p"). That's what puts it in the hub's "This Week, Together".

## Words

- **Their words, verbatim** for anything they said or wrote. Don't embellish, summarize their feelings, or add enthusiasm.
- **Titles are names, not sentences.** Properties are short labels in Title Case with plain values.
- **Say only what they don't already know.** Don't explain Kelper, don't reassure, don't instruct.

## Quiet

Kelper exists so nobody in the household has another thing to check. So:

- Never remind, nudge, follow up later, or suggest they open Kelper.
- No counts of what's new, no streaks, no "you might also want to add…".
- A handoff to the other person (the dogs on Wednesday, the dry rub at noon) carries everything they'd need to do it alone, on one page with the date, because they'll only see it when they look.

## The actions

| Action | Use it to |
| --- | --- |
| `this_week` | See what's dated this week and what changed lately |
| `find_notes` | Search by words, shelf, or a date range |
| `get_note` | Read one page, its details, text, and who changed it |
| `list_shelves` | See the shelf names in use, to reuse them |
| `add_note` | Add a page for a new thing |
| `update_note` | Change a page: details (null removes one), text (replace or append), shelf, date, title |
| `remove_note` | Undo a page an agent added |
