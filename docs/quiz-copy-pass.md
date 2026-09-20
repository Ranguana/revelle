# The quiz, question by question

> **Founder, 2026-09-20:** *"ask per day. but the questions all have to change,
> they are weird and esoteric and hard to answer"*

Nineteen screens, every one of them below. **Nothing here is committed.** This
is the before/after for her to read first.

---

## The rule the whole pass is applied under

**REWRITE THE WORDS. DO NOT CHANGE WHAT IS COLLECTED.**

Titles, help lines and option **labels** are copy. Option **codes** are data —
they feed `fedBy`, the matrix columns, the pruning gates and the tone vector.
**No code changes in this pass. No option added. None removed.** Where a screen
needs more than words, it is called out separately and not folded in.

Three tests each question is held to:

1. **Does she already have the answer?** If answering means deciding something
   she has not decided, or summarising her friends, the question is wrong.
2. **One task per screen, and no help line that corrects her before she
   answers.** Every *"not X, Y"* construction is a defect — it means the
   question asked the wrong thing and the help is apologising for it.
3. **The voice stays.** This is not a flattening into form-speak.

---

## The eight that change

### 1 · `ending` — "How does it end?"

| | |
|---|---|
| **was** | **How does it end?** · *"You already know this one."* |
| **now** | **How late does it go?** · *(no help line)* |

The help line told her she was wrong about her own mind before she answered.
And the title asked her to PREDICT. She cannot predict how a party ends; she
can say how late she is willing for it to run, which is a decision she has
already made when she picked the date and the room.

**The three options are not touched and that is deliberate.** They are the
founder's own sentences from `docs/destination-contrasts.md`, and
`src/lib/quiz.ts` already argues why a tidier rewrite would break them: each
one contains its own judgement, so she is agreeing with a host rather than
grading an evening. Only the question above them moves.

### 2 · `schedule` — "Does anything happen at a time?"  **(ours, shipped last week)**

| | |
|---|---|
| **was** | **Does anything happen at a time?** · *"The hours themselves, not how strictly you keep them."* |
| **now** | **Does anything have an hour?** · *(no help line)* |

Opaque as a sentence, and the help was a *"not X, Y"*. The new title asks the
thing the column actually records.

**And one option was a label doing a hint's job** — fourteen words before she
reached the hint:

| | |
|---|---|
| **was** | *"Nothing is announced, and it always goes the same way"* — Nobody is told the order. Everybody somehow knows it |
| **now** | *"Nothing is announced"* — Nobody is told the order. Everybody somehow knows it |

Code `standing` unchanged. The words moved from the label to the hint; none
were lost.

### 3 · `taste` — "Which of these pulls at you?"

| | |
|---|---|
| **was** | **Which of these pulls at you?** |
| **now** | **Which of these would you be happy to walk into?** |

*"Pulls at you"* asks about a feeling. The new one asks about a room, which is
what the options are.

The help — *"Pick two or three. Contradicting yourself is allowed."* — stays.
It permits rather than corrects.

**The coined names stay and here is the argument, because it is the one I am
least sure of.** *Nordic quiet* and *Deco hotel* are names she may not know —
but every one of them carries a concrete hint underneath (*"Pale wood, one
perfect thing on the table"*), and those hints are what she actually reads.
Replacing the names with the descriptions would make eleven long labels and no
handle. **If she says the names are the problem, that is a second pass and it
is a bigger one.**

### 4 · `fun` — "What do they actually play?"

| | |
|---|---|
| **was** | **What do they actually play?** · *"Not what they should. What they do."* |
| **now** | **What does this group play?** · *(no help line)* |

*"Actually"* is a scold, and the help scolds again in a *"not X, Y"*. It tells
her the house expects her to lie. The fact wanted is the same one.

### 5 · `play` — "Where do games sit in this?"

| | |
|---|---|
| **was** | **Where do games sit in this?** |
| **now** | **How much of it is games?** |

A metaphor replaced with the question the four options answer — none, one,
underneath, the whole night.

### 6 · `dress` — "Jackets, or not?"  **(ours)**

| | |
|---|---|
| **was** | **Jackets, or not?** · *"About this evening. Not about your friends."* |
| **now** | **Jackets, or not?** · *(no help line)* |

The title is already plain and concrete. The help is a pre-emptive correction
for a misreading the two options do not invite — *"Everyone dresses"* and
*"Nobody changes"* are both about the evening. Deleting it is the whole fix.

### 7 · `secret` — "Tell us one thing we could not possibly know."

| | |
|---|---|
| **was** | **Tell us one thing we could not possibly know.** · *"A history, a rivalry, a rule, a person. Optional — and the one that makes it yours."* |
| **now** | **Anything we should know?** · *"A history, a rivalry, a rule, a person. Optional, and usually the best part."* |

A blank box asking for an essay. *"One thing we could not possibly know"* sets
a bar — it asks for something extraordinary, so a host with an ordinary useful
fact writes nothing. *"Anything"* lowers it to what the field is for.

### 8 · `contrast` — "What would ruin it?"  **THE STRUCTURAL ONE**

Two tasks on one screen, and the help admitted it: *"Tap what you never want to
see, then what you want more of."*

**It becomes two screens.** Same two fields, same options, same codes, same
answers — one task each.

| | |
|---|---|
| **was** | one screen: **What would ruin it?** · *"Tap what you never want to see, then what you want more of."* · fields `anti_preferences` ("Not this") + `affinities` ("More this") |
| **now** | screen A: **What would ruin it?** · field `anti_preferences` |
| | screen B: **And what would make it?** · field `affinities` |

**This is the one change that is not purely words**, so it is flagged rather
than folded in: `QUIZ_STEPS` grows by one. **Nothing collected changes** — no
field, option or code is added, removed or renamed, and every existing answer
resolves exactly as it does today. The step-count assertions in
`application.test.ts` are relative (`QUIZ_STEPS.length - 1`), so they hold.

---

## The nine that do not change

Each one already passes all three tests — she reads the answer off a plan.

| screen | title | why it works |
|---|---|---|
| `email` | Where should we send it? | a fact she has |
| `occasion` | What are you planning? | the first thing she knows |
| `environment` | Where does it happen? | a place. Help permits "still deciding" rather than correcting |
| `water` | Is there water? | fixed 2026-09-20; the second field is now gated |
| `food` | What are they eating? | a plan she has already made |
| `making` | How much of this do you want to make? | a decision she is entitled to have an opinion on |
| `guests` | How many of you are there? | a number. Help says guest lists move, which permits |
| `spend` | Roughly what are you spending a head? | a number, and "Not sure yet" is a real option |
| `music` | Where does the music play? | which service she uses — a fact about her phone |

---

## What I am STOPPING on rather than rewording

### `voice` — "How do these people talk to each other?" · **63 options**

**It is the largest instance of rule 1 in the quiz and it was not on the list,
so I have not touched it.**

The screen asks her to summarise her friends — which rule 1 names as
disqualifying — and it asks it across **sixty-three** multi-select options,
from *"Says the outrageous thing with a straight face"* to *"Any excuse at all,
and the glass goes up"*. No amount of rewording fixes sixty-three.

It is also the most load-bearing screen in the quiz: `voice_tones` is the tone
vector, and the vector is how rooms are ranked in voice space. **So this is not
a copy pass — it is a question design problem with a scoring cost attached, and
picking at its wording would make it sound friendlier without making it
answerable, which is the outcome worth least.**

**Her call.** If she wants it opened I will bring options and what each costs.

---

## Separately: the hour, per day

Her other ruling — *"ask per day"* — is a change to **what is collected** and is
therefore not in this pass. It is specified on its own, with its costs, in the
report accompanying this document. The `when` screen's help line
(*"The month is enough. The hour is when it starts, not when it ends"*) carries
a *"not X, Y"* and is rewritten there rather than here, because the sentence
depends on what that question becomes.

---

# Appendix · The hour, per day

> *"ask per day"*

**Not part of the copy pass.** This changes what is collected, so it is
specified here with its costs and built separately.

## What it replaces

`meal_time` is one required, ungated single-select. A weekend answers it once
for three days, which is the defect she found. The rest of a weekend is
**already planned per day** — `the_appetizer`, `the_main`, `the_dessert`,
`the_menu`, `the_drinks` and `the_table_set` all carry `per_day` on the
multi-day occasions, and db/022's note reads *"A table per day, nothing
insisted on."* The hour is the only thing still assuming one sitting.

Multi-day occasions, from `occasion_shape`: **girls_weekend (3), getaway (3),
bridal (2)**. Six others run one day and are unaffected.

## Three pieces, in dependency order

### 1 · A client-safe owner of `occasion_shape.days`

`QuizFlow.tsx` is `"use client"`, so `quiz.ts` ships to the browser and cannot
read `db/*.sql` — `OCCASION_SHAPES` is unusable here. The quiz needs a TS-side
authority plus a drift guard that reads db/009, which is exactly the
`seed-chain.ts` pattern: one authority per side, and a test that compares them
through the consumers. **Not** a hand-written list (rule 19); the guard is what
makes it not one.

### 2 · Storage — **this is the migration, and the real cost**

`quiz_response.meal_time` is a single `meal_shape` column (db/026:218). One
column cannot hold three answers.

**Recommended: a `quiz_response_day` table** — `(quiz_response_id, day_index,
meal_time)` — rather than widening the column to an array. An array would need
`statedMeal`'s bridge to resolve a list, and the answer bridge
(`field → dimension → code`) is built for scalars; every reader would learn
about days. A table keeps `meal_time` resolving exactly as it does for the six
single-day occasions and adds a join only where days exist.

**Backfill:** every existing response has one hour and one day. `day_index = 1`,
value copied. Rule 33: it backfills before anything constrains it.

### 3 · The quiz mechanism — **the largest piece**

Fields are static in `QUIZ_STEPS`. Asking N times means the `when` step's
fields depend on an earlier answer, and five surfaces iterate fields today:
render, `stepErrors`, `fieldsInvalidatedBy`, the bench, and `application.ts`.
Either the step becomes a function of answers, or a repeating field type is
added and all five learn it. **This is the part to sequence carefully; it is
not a wording change wearing a migration.**

## Which day feeds `starts` — my argument

`starts` is one matrix column with one value per room, and it separates **108
of 190 room pairs (57%)**. It cannot take three answers. So:

**Read the MODE of her per-day hours, and state nothing when there is no mode.**

- **Why the mode.** `starts` ranks rooms by the register the evening runs at.
  A weekend of brunch, lunch, lunch runs at an afternoon register and should
  reach Portofino and Big Sur; the mode says exactly that, and it needs no
  extra question. For the six single-day occasions the mode is the only answer,
  so nothing changes for them at all.
- **Why not day one.** db/009 says a girls' weekend's *"arrival is its own
  event"* — day one is the atypical day, so reading it would rank every
  weekend off its least representative hour.
- **Why not "the principal evening".** There is no such field. Adding *"which
  day is the big one?"* is another question, and she has just told us there are
  too many.
- **Why silence on a tie is correct, not a cop-out.** Brunch, lunch and a late
  supper across three days is a weekend with no single register. Saying
  `afternoon` would be inventing one. `statedStructure` already omits unstated
  columns without penalty, so the reveal is honestly quieter rather than wrong.

**The cost, counted both ways.** Today three of nine occasions would lose the
column entirely under a gate; under the mode they keep it whenever their days
agree, and lose it only when they genuinely disagree. **That is strictly better
than the gate I recommended and she was right to refuse it.**

## And `meal_shape` — already fixed

`mealShape()` ended `chosen ?? "long_dinner"`, which could not tell "written
before the question existed" from "she was never asked". Fixed and pinned at
`f722f78`: the constant is named, and a test reads the quiz's own declaration
to prove only legacy rows reach it. **It goes red the day `meal_time` gains a
gate** — so the per-day work cannot land without somebody deciding, out loud,
what an unasked host's table is.
