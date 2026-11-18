# Workflow

Work is tracked on Taiga and code lives on GitHub. A commit can move a card, but moving a card never touches GitHub.

## The shape of the board

An epic holds stories. A story holds tasks. A sprint decides when the stories happen.

| Level | Meaning | Example |
| --- | --- | --- |
| Epic | A big area of the game | #19 Engine, #20 Gameplay, #23 Delivery |
| Story | One feature the team delivers | #28 Tile Collision |
| Task | About a day of one person's work | Write the function that checks if Lee touches a tile |
| Sprint | A time box with one goal | Greybox |

## Columns

Stories and tasks share the same columns, except that stories end at Done and tasks end at Closed.

| Column | Meaning |
| --- | --- |
| New | Not started |
| Ready | Written, pointed, ready to pull into a sprint |
| In progress | Someone is working on it, at most two cards per person |
| Ready for test | On a branch, waiting for review and QA |
| Needs Info | Blocked. Add a comment saying what is missing |
| Done | Story meets the Definition of Done |
| Closed | Task meets the Definition of Done |
| Archived | Cut or replaced, kept for history |

Only the Scrum Master moves a card to Done or Closed.

## One card from start to finish

Using #28 Tile Collision as the example. Swap in your own number.

1. **Find your card.** Open the sprint Taskboard and move it to In progress when you start.
2. **Update `main`.** `git checkout main` and `git pull`.
3. **Branch.** `git checkout -b TG-28-tile-collision`. One branch per card.
4. **Commit often.** Start each message with the card number:
   ```text
   TG-28 #in-progress add tile collision check
   ```
5. **Build clean.** Compile with `-Wall -Wextra` and fix every warning before pushing.
6. **Push and open a pull request.** `git push -u origin TG-28-tile-collision`.
7. **Ask for review.** Commit `TG-28 #ready-for-test` and message a teammate.
8. **Merge after review.** The reviewer must be able to explain the change.
9. **QA runs the build.** The Scrum Master moves the card to Done once QA passes.

## Branch names

A branch uses the same reference as the commits on it: `TG-`, the card number, then a short description.

| Part | Rule | Example |
| --- | --- | --- |
| Prefix | uppercase `TG-` | `TG-` |
| Card number | the Taiga ref, no padding | `28` |
| Description | lowercase, dashes, two to four words | `-tile-collision` |

Result: `TG-28-tile-collision`.

- One branch per card. Never reuse a branch for a second card.
- No `task-` prefix, no spaces, no underscores.
- Branches created before this rule keep their names. New work follows the format.

## Commit messages that move cards

`TG-` plus the card number, `#` plus the status word, then what you did.

| Card kind | Status | Word | Who sets it |
| --- | --- | --- | --- |
| Story | In progress | `#in-progress` | You |
| Story | Ready for test | `#ready-for-test` | You |
| Story | Needs Info | `#needs-info` | You, when blocked |
| Story | Done | `#done` | Scrum Master |
| Task | In progress | `#in-progress` | You |
| Task | Ready for test | `#ready-for-test` | You |
| Task | Needs Info | `#needs-info` | You, when blocked |
| Task | Closed | `#closed` | Scrum Master |

If a card does not move, check four things: the commit was pushed, the card number is right, the status word is spelled exactly as in the table in lowercase with dashes, and the word fits the card kind. `#done` does nothing on a task.

## Multi-line commit messages

A commit that changes more than a line gets a subject and a body. The subject still carries the card and the status word. The body explains why, so the reviewer does not have to reverse-engineer the diff.

The shape is fixed: subject, one blank line, body.

```text
TG-28 #ready-for-test add tile collision check

Resolve the horizontal axis before the vertical axis, so Lee cannot
clip a corner on a jump. Adds a test map with a one-tile gap.
```

Rules:

- **Line 1 carries the reference and the status word.** Put `TG-<ref> #<status>` first, then a short description. Keep it under 72 characters.
- **Line 2 is blank.** Without it, git treats the whole block as one subject line and the log becomes unreadable.
- **The body says why.** What the diff cannot show: the constraint, the bug, the tradeoff. Wrap at 72 characters.
- **Status words belong on line 1 only.** A `#ready-for-test` in the body moves nothing and confuses whoever reads the log.
- **One card per commit.** If a change touches two cards, split the commit, not the message.

### Writing it

Two `-m` flags give you a subject and a body. Each flag starts a new paragraph.

```sh
git commit -m "TG-28 #ready-for-test add tile collision check" \
           -m "Resolve the horizontal axis before the vertical axis, so Lee cannot clip a corner on a jump."
```

Or let the editor handle the layout:

```sh
git commit
```

Write the subject, leave one empty line, then the body. Lines starting with `#` are ignored, so the template comments do not end up in the message.

### Editing the last message

```sh
git commit --amend
```

Use it before pushing. After a push, amend rewrites history that teammates may already have, so fix the message in a new commit instead.

### Examples

Made-up changes. Copy the shape, not the content.

A fix that needs context:

```text
TG-33 #ready-for-test stop the walker walking through walls

Walker movement reused the player's collision call, which skips the
stomp check. Split the two so a stomp still lands on a solid tile.
```

A card moving to review with several pieces:

```text
TG-41 #ready-for-test build the main menu with keyboard navigation

Adds main_menu_draw and main_menu_update, wires them into game.c, and
maps Up, Down, and Enter. Mouse input stays out of scope.
```

A blocked card:

```text
TG-29 #needs-info level loader waits on the file format

The loader needs the tile legend before it can parse level1.txt.
Blocked until the format is agreed at sprint planning.
```

## Definition of Ready

A story may be pulled into a sprint only if it has a "Done when" line, points, and an epic, nobody is waiting on an unanswered question about it, and it fits inside one sprint. If it does not fit, split it.

## Definition of Done

A card is Done only when all of these are true:

- [ ] It compiles with zero errors and zero warnings (`-Wall -Wextra`)
- [ ] The code uses snake_case and 4-space indentation, and every function has a comment header
- [ ] It uses no global variables
- [ ] A second member reviewed it and can explain it
- [ ] The QA Lead ran the build and checked the "Done when" line
- [ ] It is merged into `main`, and `main` still builds and runs

## Working agreements

- Two hours a day per person while finals run. Post the standup even on a day you did nothing.
- Stuck for more than a day means Needs Info, a comment, and a message to the Scrum Master.
- Do not start a new task until your Ready for test cards have a reviewer.
- Never push straight to `main`.
- Scope changes and story order go through the Product Owner.

## When something goes wrong

| Situation | Next step |
| --- | --- |
| Stuck for more than a day | Move the card to Needs Info, comment what is missing, post in the chat |
| Card feels too big | Add tasks to the story. If it still feels big, tell the Scrum Master |
| Found a bug | Add an Issue in Taiga with steps to repeat it |
| Behind schedule | Say so in the standup so the Product Owner can move or cut work |
| No cards left | Ask the Product Owner |
| Want to change the plan | Ask the Product Owner before building it |
