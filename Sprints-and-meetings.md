# Sprints and meetings

The project runs in three sprints after a short planning sprint. Each one ends with a build that runs.

## Plan

| Sprint | Dates | Goal | Points |
| --- | --- | --- | --- |
| Planning & Proposal | 8 to 10 Nov | Proposal written and submitted | 3 |
| Greybox | 12 to 20 Nov | Lee runs and jumps on a blockout level with tile collision | 35 |
| Core Prototype | 21 to 26 Nov | Start from the launcher, open the menu, play Level 1 with bubbles, a walker, hearts, and lives | 26 |
| Final Build | 23 Nov to 3 Dec | The full game runs from the installer to the ending, and the report is done | 30 |

Planning & Proposal is closed. Greybox is in progress with 16 of 35 points closed. Core Prototype and Final Build overlap from 23 to 26 November, which is deliberate: boss and level work starts before the prototype demo.

A sprint goal is a promise about what works, not a list of tasks. If the goal is missed, say so at the review and move the unfinished stories forward.

## The four routines

| Routine | When | Length | What happens |
| --- | --- | --- | --- |
| Planning | First day of the sprint | 30 minutes | Read the goal, pull stories until the points fit capacity, break them into tasks, assign owners |
| Standup | Every day, posted by 10:00 | 2 minutes to write | Three lines in the group chat. Talk live only if someone is blocked |
| Review | Last day of the sprint | 20 minutes | Run the build together, check each story against its "Done when" line |
| Retro | Right after the review | 15 minutes | What went well, what slowed us down, one change for next sprint |

Standup post:

```text
Done since last post:
Doing today:
Blocked by:
```

The retro produces one change, and that change gets written on this wiki so the next sprint can check it.

## Capacity

Treat 1 point as about 2 hours of one person's focused work. At 2 hours a day each, three people finish about 3 points a day. Check the sprint total against its days at planning, before the sprint starts.

## Velocity and cuts

Velocity is the points of stories that reached Done in a sprint. The first sprint's velocity replaces the guesses in the plan.

Taiga counts points only when a story is Done, so a 5-point story shows nothing until it is finished. Close stories as they finish, not on the last day.

| Signal | Response |
| --- | --- |
| Halfway through a sprint, less than a third of the points are Done | Scrum Master asks what is blocked, Product Owner drops one story |
| A story survives two sprints unfinished | Split it into smaller stories |
| Final Build starts with more points than velocity | Cut music and sound effects, then save and high scores, then shorten Levels 2 and 3 |
| Two missed standups in a row | Scrum Master asks directly and the team moves the tasks |

Never cut the graded deliverables: the zero-warning build, the installer, the final report, and defense practice.
