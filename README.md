# skills

My skills for coding agents (Claude Code, Codex, Cursor).

## Install

```bash
npx skills@latest add javierscode/skills
```

## Main workflow

From an idea to a pull request, one skill per step:

1. **`/define-scope`** — settle every decision with you, writing the glossary and the ADRs along the way.
2. **`/write-plan`** — turn that brief into a plan, one file per task.
3. **`/implement-plan`** — run the plan's tasks as reviewed subagents into a single pull request.

## Skills

### You invoke these

Typed as `/name`. Nothing else can reach them, so this list is what you have to remember.

- **[address-review](./skills/address-review/)** — works through your pull request's review comments one at a time, with approval before commits, pushes and replies.
- **[commit-work](./skills/commit-work/)** — cuts your working tree into one commit per intent, shows you the proposal, and commits once you approve.
- **[define-scope](./skills/define-scope/)** — interviews you one question at a time until every decision is settled, writing the glossary and the ADRs as it goes.
- **[implement-plan](./skills/implement-plan/)** — runs a plan's tasks as parallel subagents, each one reviewed before it merges, into a single pull request.
- **[write-plan](./skills/write-plan/)** — turns a brief into a plan of vertical-slice tasks, one file per task, written once you approve the breakdown.

### The agent invokes these

Reached on its own when the task fits, or by the skills above. You can type them too.

- **[conventional-commits](./skills/conventional-commits/)** — where a commit is cut and how its message reads, so any skill that ends in commits writes them the same way.
- **[domain-modeling](./skills/domain-modeling/)** — sharpens your project's vocabulary while you talk, writing the glossary and the ADRs under it the moment they settle.
- **[interviewing](./skills/interviewing/)** — the design-tree interview itself, behind `/define-scope`. Type `/interviewing` for the interview without the docs.
- **[open-pull-request](./skills/open-pull-request/)** — opens your branch's pull request with a body written for the reviewer and before/after evidence of the change.
- **[prototype](./skills/prototype/)** — answers one design question with throwaway code you try. Logic gets an HTML page with a button per action, and UI gets several variants on the real page. When the idea is the agent's, it asks you before building.
- **[research](./skills/research/)** — answers questions that need facts from outside the repository, citing every claim, primary sources first.
- **[tdd](./skills/tdd/)** — TDD adapted to agents. The tests go first as a contract and go red before any code exists, and the code turns them green without changing what they assert.
- **[ts-handbook](./skills/ts-handbook/)** — my house rules for TypeScript apps on Effect and React, alone or in a monorepo: how code is split into deep modules, where each file goes, how it is named, and how it is tested. It is strongly opinionated and fires on any TypeScript backend or frontend work, so install it only in projects that follow these rules.

### How they compose

```mermaid
---
config:
  flowchart:
    rankSpacing: 70
    subGraphTitleMargin:
      top: 10
      bottom: 20
---
flowchart TB
  subgraph you["You invoke these"]
    direction LR
    define-scope(["/define-scope"])
    write-plan(["/write-plan"])
    implement-plan(["/implement-plan"])
    commit-work(["/commit-work"])
    address-review(["/address-review"])
  end
  subgraph agent["The agent invokes these"]
    direction LR
    interviewing(["interviewing"])
    domain-modeling(["domain-modeling"])
    conventional-commits(["conventional-commits"])
    open-pull-request(["open-pull-request"])
    prototype(["prototype"])
    research(["research"])
    tdd(["tdd"])
    ts-handbook(["ts-handbook"])
  end

  define-scope --> interviewing
  define-scope --> domain-modeling
  implement-plan --> conventional-commits
  implement-plan --> open-pull-request
  implement-plan --> tdd
  commit-work --> conventional-commits
  address-review --> conventional-commits
  open-pull-request --> conventional-commits
  prototype --> conventional-commits

  classDef user fill:#2563eb,stroke:#1d4ed8,color:#fff
  classDef model fill:#7c3aed,stroke:#6d28d9,color:#fff
  class define-scope,write-plan,implement-plan,commit-work,address-review user
  class interviewing,domain-modeling,conventional-commits,open-pull-request,prototype,research,tdd,ts-handbook model
  style you fill:transparent,stroke:#2563eb,stroke-dasharray:4 4
  style agent fill:transparent,stroke:#7c3aed,stroke-dasharray:4 4
```

## Acknowledgements

These skills draw on the work of [Matt Pocock](https://github.com/mattpocock/skills), [Emil Kowalski](https://github.com/emilkowalski/skills), [HumanLayer](https://github.com/humanlayer/skills), [Addy Osmani](https://github.com/addyosmani/agent-skills), [CodelyTV](https://github.com/CodelyTV/agent-harness), [Jesse Vincent's Superpowers](https://github.com/obra/superpowers), [TDD Guard](https://github.com/nizos/tdd-guard) and [Anthropic's Claude Code best practices](https://code.claude.com/docs/en/best-practices), among others. The `tdd` skill also draws on [Kent Beck on augmented coding](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes), [Birgitta Böckeler on TDD inside the agent loop](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html) and [Simon Willison on red/green TDD](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/).

## License

MIT — see [LICENSE](./LICENSE).
