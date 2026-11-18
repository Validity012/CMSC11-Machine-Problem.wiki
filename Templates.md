# Templates

Copy a block, keep the headings, delete what does not apply. Each one is short on purpose: a page nobody finishes reading is worse than no page.

## Technical spec

Use before building a subsystem, so the reviewer knows what to check.

```markdown
# <Subsystem> technical spec

## What it does
One paragraph for someone who has not read the code.

## Interface
Functions, structs, and file formats it exposes.

## Data
State it owns, where it lives, who changes it, when it is freed.

## Algorithm
Steps in order, including any tie-breaking rule.

## Failure cases
Missing asset, malformed level file, window loses focus.

## Test plan
Input, expected output, and the command that runs it.

## Open questions
What is undecided, and who decides.
```

## Decision record

Use when a choice will be expensive to reverse.

```markdown
# D<n>: <decision in one line>

- Date:
- Status: proposed | accepted | replaced by D<n>
- Deciders:

## Context
Facts that force a choice. Numbers, deadlines, constraints.

## Options
| Option | Cost | Risk | Notes |
| --- | --- | --- | --- |

## Decision
What we picked, and the one reason that decided it.

## Consequences
What gets easier, what gets harder, what we cannot do now.

## Follow-up
Stories or tasks created because of this.
```

## Sprint review and retro

Use on the last day of every sprint.

```markdown
# Sprint <name> review and retro

Dates: <start> to <end>. Committed: <n> points. Completed: <n> points.

## Delivered
- #<ref> <subject>, and what a player can now do

## Not delivered
- #<ref> <subject>, why it slipped, where it moved

## Demo notes
What we ran, on which build, and what broke during the demo.

## Worked
-

## Slowed us down
-

## One change for next sprint
-

## Action items
| Action | Owner | Story |
| --- | --- | --- |
```

## Meeting notes

Use for planning and any meeting that produces a decision.

```markdown
# <Meeting> <date>

Attendees:

## Agenda
1.

## Decisions
- Decision, and who made it

## Action items
| Action | Owner | Due |
| --- | --- | --- |

## Parking lot
Anything raised but not decided.
```

## Release note

Use for the Core Prototype and Final Build submissions.

```markdown
# <Build name> <date>

Commit: <hash>

## What works

## What does not work yet

## How to run
Build steps, or the installer name.

## Known issues
```

## Writing rules

These apply to every page here.

1. Lead with the fact. No warm-up paragraph, no "let's dive in".
2. Name the actor. "The loader rejects malformed files" beats "malformed files are rejected".
3. Use a number or a name instead of an adjective. "16 of 35 points" beats "good progress".
4. One idea per sentence. If a sentence needs a dash, split it or use a colon.
5. Tables for status, not bold labels with colons.
6. Sentence-case headings, no emoji.
7. State gaps plainly. "Levels 2 and 3 are not playable yet" is the sentence; do not dress it as future enhancements.
8. Cut the sentence after an example that explains what the example showed.
9. Read the page aloud once. Rewrite anything you would not say to a teammate.
10. Update the date at the bottom of the page. A stale page is worse than a missing one.
