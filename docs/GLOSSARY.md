# Glossary

## From scope to plan

**Scope**: What has been decided to build, and what has been decided to leave out. `/define-scope` settles it; the `## Scope` section of `plan.md` summarises it.

**Brief**: A document that fixes a scope, one decision per line. An interview ends in one, and `/write-plan` takes one, whether it came from an interview or was written by hand.
_Not_: context, what you decided in the session

**Plan**: What `/write-plan` writes from a brief: `plan.md` plus one `task-N.md` per task, together in a folder under `.plans/`. The run's ledger lives in the same folder but is not part of the plan.
_Not_: plan folder

**Slug**: The name of a plan's folder without its date prefix. It names the integration branch and the task branches of the plan's run.

**Task**: One unit of a plan: a vertical slice of the scope, verifiable on its own, described in its own `task-N.md`.
_Not_: slice

## Prototyping

**Prototype**: Throwaway code that answers one design question, about logic or UI. The user tries it and judges.
_Not_: spike, proof of concept, mockup

**Verdict**: What a prototype ends in: the question, the user's answer, the reason for it, and the branch `prototype/<slug>` that holds the code.
_Not_: result, conclusion

## Implementing a plan

**Integration branch**: The branch `<type>/<agent>/<slug>` that an `implement-plan` run creates from its base and squash-merges every approved task into. The run's pull request is opened from it.

**Task branch**: The branch `<slug>-task-N` that one task of an `implement-plan` run is built on, off the integration branch. It is the task's identity on disk: its worktree is whichever one has this branch checked out, wherever that worktree lives.
_Not_: task worktree path

## TDD

**Contract**: The tests written for one unit of behaviour before its implementation, failing on their assertions against stubs. Once implementation starts, what they assert is fixed; only how they reach the behaviour may change. An `implement-plan` run commits it alone, red, before the implementation. That commit is the contract commit.
_Not_: spec, test batch
