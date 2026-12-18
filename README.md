# nodumbmode

agent skills built from real mistakes on real projects.

every new skill starts with a specific screwup. no theoretical best practices
make it in here.

made by [elia hanumatori](https://t.me/hanumatori)

## what's inside

### nodumb

[nodumb](./nodumb/SKILL.md) is a common sense manifesto for agents. a few
rules to keep them from doing dumb stuff. understand the problem, check the
scale, get the facts. then write code.

use it before writing nontrivial code, making a bulk edit or taking a second
shot at a bug. you get a short answer covering what we know, where the risk
is, what to do next and how to tell if it worked.

### edge-hunt

[edge-hunt](./edge-hunt/SKILL.md) finds the edge cases you miss when you
read a task straight through. it combines states, data, event order, failures
and concurrent changes, then turns the findings into expected behavior and
scenarios you can test.

### changelog-discipline

[changelog-discipline](./changelog-discipline/SKILL.md) records every finished
code change. mechanical edits get a short entry. decisions get the reasoning,
what came before and which options didn't make the cut.

### system-feedback

[system-feedback](./system-feedback/SKILL.md) checks whether what people think
is happening in the UI matches what's actually happening in the system. it
designs feedback where someone could reasonably be unsure. you don't need a
toast or a spinner for every click.

### ask-nodumb

[ask-nodumb](./ask-nodumb/SKILL.md) helps you think through product and UX
decisions. it asks questions to pin down the problem, surfaces hidden assumptions
and weighs options against your product goals and constraints. it explains what
you gain and give up with each approach, then makes a case for one. you decide.

for a full walkthrough of an idea, there's [metoda](./ask-nodumb/references/05-metoda.md).
it takes you from an observable trigger and a job through a separate product
or business goal to options, a hypothesis, what would prove it wrong and a cheap
test. includes a card, examples and rules for dropping a solution, reworking a
hypothesis, parking an idea or closing it out.

### nodumb-design

[nodumb-design](./nodumb-design/SKILL.md) helps you design screens and user
flows. it picks up wherever you are, from choosing references and prioritizing
content to reviewing composition and UI states. it gives you options and the
reasoning behind them. you make the design calls.

### nodumb-loop

[nodumb-loop](./nodumb-loop/SKILL.md) routes a long task between skills as
the work changes. it picks only the check that can move the task forward,
gets the evidence already within reach and goes straight back to the level
affected by what it found. no restarting the whole process.

use it when a task spans several levels of decision-making, changes modes along
the way or keeps going after a failed check. skip the loop for a clear local fix.

## install

```bash
npx skills@latest add hanumatori/nodumbmode
```

you'll need `node`. the cli asks whether to install globally or just for this
project, finds the agents you have installed and lets you pick which ones get
the skills. works the same for claude code, codex, cursor, windsurf, continue
and dozens more.

<details>
<summary>install for specific agents without prompts</summary>

for a noninteractive run in ci or a script, spell everything out:

```bash
npx skills@latest add hanumatori/nodumbmode -g -y -a claude-code -a codex --skill '*'
```

`-g` installs globally (skip it inside a repo to install for that project),
`-y` skips prompts, `--skill '*'` picks every skill and `-a` names a target
agent. check the list during a regular install for agent names.

avoid `--all`. it picks every known agent, including ones that don't support
global installs, and throws an error for each of those.

</details>

<details>
<summary>what actually gets written to disk</summary>

the skills live in `~/.agents/skills/` with symlinks in each agent's directory.
one copy on disk, one update for everyone.

if you pick every detected agent, even the ones you never use get the skills.
the cli checks whether a directory exists. it has no idea whether you've ever
launched the tool. the install list shows exactly where things will go.

</details>

## update

```bash
npx skills@latest update nodumb-loop nodumb nodumb-design edge-hunt ask-nodumb changelog-discipline system-feedback
```

pulls the latest version from the repo. no reinstall needed. the cli remembers
the source.

we name each skill because plain `skills update` updates every installed skill,
including other people's. if that's what you want, here's the short version:

```bash
npx skills@latest update
```

<details>
<summary>if your agent can't see the skills</summary>

sometimes the cli copies the files to `~/.agents/skills/` but doesn't link them
to a particular agent. link them by hand, swapping in your agent's directory
for `~/.codex`:

```bash
for s in nodumb-loop nodumb nodumb-design edge-hunt ask-nodumb changelog-discipline system-feedback; do
  ln -sfn ~/.agents/skills/$s ~/.codex/skills/$s
done
```

use symlinks so changes from `skills update` show up automatically.

</details>

the core rules live in `SKILL.md`. examples and details live in `references/`.
