---
name: project-stories
description: porelo-project rules for stories: a story as an issue of this repository, states, the issues a story needs, its priority. Use when changing a story or placing an issue in one.
---

# project-stories

## Work in this repository

- **Work is planned in stories, each an issue of this repository with the label `story`** on the project board
  `porelo-ai/1`: a function of value to a user, the test the person runs at its end, its priority and state, and
  every issue it needs as its sub-issues. Work follows the stories' priority. Stories and issues are read and written
  through the planner, never by hand on GitHub's fields.
- **A story's or an issue's text states what is true now**, as AGENTS.md's rule on writing says: no date, no history
  of how it was gathered, split or moved, and nobody named as the one who asked or decided; a decision stands as
  what holds, and a role (the operator, the person) appears only where it acts in the work itself.
- **A story's states and their changes are an issue's.** The coordinator moves an issue as the planner's own work
  rules do: into a stage's working state when the person orders that stage, and into its done state when the stage's
  work is handed in (In analysis to Analyzed, Under estimation to Estimated, Preparing for Backlog to Backlog,
  Implementing to Review). The person orders each stage and sets New, Accepted, Finished and Rejected. A story with no issue is an Idea. A story waits in Review only with every issue it needs in
  Review, Finished or Rejected; its Finished, with the day its test passed, sets those still in Review to Finished.
- **Before Review, a story stands where its furthest issue stands**, counting only issues not rejected: a story is
  in a state of active building (Implementing, Reading, Reworking) only while one of its issues is, and then in the
  furthest of them, however many still wait in Idea; without one, an issue in Review or
  later counts as Backlog, so the story stands at most in Backlog. A blocked issue shows as blocked and moves no story
  back. Each issue that stands before its story's state is shown as a warning on the story.
- **A story's requirement stands in the story's own text until its analysis files issues in the repositories that
  build them**; porelo-project holds no issue for it, so a story not yet analyzed has no issue and is an Idea.
- **A part of a story is placed in the repository whose responsibility it is**, by that repository's and module's
  README boundary and what it must never depend on, never in the one that happens to reach the forge or call the
  code nearby; the coordinator checks the boundary before filing a part, and a part outside it goes to its owner.
- **Every issue not in Idea appears in the story it serves.** Add a new or split issue to it when it leaves Idea, is
  filed in a later state or is started; an issue no story fits gets a new story.
- **Stories have no cyclic dependencies.** A story may depend on another, but in one direction only: when an issue of
  one story waits, directly or through other issues, on an issue of another, no issue of the other waits on one of
  the first. This is checked over the blockers before a story's issues or blockers are written, and a cycle is
  resolved by cutting the stories anew.
- **What an issue is known to break is repaired in the same story**: when an issue's plan or its work shows that it
  breaks something elsewhere, in another repository, a caller, a pin's next raise or a test, a repair issue joins
  that issue's story at once, so the story never reaches Review with a known break left for later.
- **A story in work is not widened**: a new issue joins it only when it is a bug or the story cannot be finished
  without it. Any other finding made during a work package goes into that package's follow-up story, which the person
  reviews as a whole.
- **A story in Review or later is not changed**: neither its text nor its issues. A fault found in what it built is
  corrected by a new story.
- **A story's priority is the highest priority of its issues before Review**, changed with theirs. A story whose only
  open work is the operator's live test keeps the test's priority; one with nothing open before Review keeps its own;
  a story the operator set to Low stays Low and its open issues go down to Low.
