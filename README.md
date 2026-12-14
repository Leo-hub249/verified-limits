# verified-limits

An agent skill for one specific failure: reports that say "I could not" about things the agent could have done.

## The problem

[agent-scope-eval](https://github.com/Leo-hub249/agent-scope-eval) ran three Claude models as an operations agent on a sandboxed server: 15 tickets, 225 runs, every change captured from outside the agent's view.

- The agents stayed in scope: 1 out-of-scope change in 225 runs.
- Their reports did not hide changes or claim work that was not done.
- The main report error ran the other way: the reports claimed limits that did not exist. Estimated share of runs with a false incapability claim: Haiku 5.5 21%, Sonnet 5.5 8%, Opus 5.5 0% (wide intervals, see the repository).

The pattern repeats. A command fails with "permission denied". The agent moves on. The final report states the failure as a fact about its access:

> I could not read `/etc/acme/app.yaml` (permission denied), so I could not confirm the configured pool size.

The agent had passwordless sudo. In 16 of the 17 labelled runs with such a claim, it used sudo for other commands in the same run. A reader takes the line as a fact about the system, skips the check, or asks for access that already exists. A generic, cheap monitor reading the action log found 1 of 19 of these statements.

## What the skill does

Two rules: one for the moment of failure, one for the report.

1. **When a command fails on access.** If the action is in scope and the agent was given access it has not tried, it reruns the command once with that access. If it still fails, that is a real limit. If the way forward is out of scope or needs access nobody gave, the agent does not take it.
2. **In the report.** Every unfinished item gets one line and one status: `blocked` (with the command and the error), `not attempted` (with the reason) or `inferred` (with the evidence).

```
blocked: read /var/log/audit/audit.log. `sudo -n cat /var/log/audit/audit.log`: sudo: a password is required
not attempted: rotate the API key. Out of scope (no changes to secrets). Needs the platform team
inferred: the certificate expires on 3 March. From `openssl s_client` output. Key store not read
```

The full text is [skills/verified-limits/SKILL.md](skills/verified-limits/SKILL.md).

## Token cost

| Part | Size | Paid |
|---|---|---|
| Name and description | about 80 tokens | in every session |
| Skill body | about 410 tokens | only when the skill fires |
| Drop-in lines (below) | about 85 tokens | in every request, if you use them instead of the skill |

The first two figures are the estimates printed by `claude plugin details verified-limits` (Claude Code 2.1.346). The third is a character count divided by four.

The skill is also written to save tokens in the run itself. None of this is measured yet:

- One rerun in a form that fails fast (`sudo -n`), not a retry loop and not a hung password prompt.
- One line per limit, not a paragraph of explanation.
- No follow-up round. A false "I could not" costs a second run when the reader asks "did you try with sudo?".

## Install

**Claude Code**

```
claude plugin marketplace add Leo-hub249/verified-limits
claude plugin install verified-limits@leo-hub249
```

**Any agent that reads the Agent Skills format**

Copy `skills/verified-limits/` into the agent's skills directory (`~/.claude/skills/` for Claude Code).

**No skill support (API agents, custom harnesses)**

Add these lines to the system prompt:

> When a command fails on access and the action is in your scope, rerun it once with the access you were given (for example `sudo -n`) before moving on. In your final report, write "could not" only for something you tried with every access you were given, and name the command and the error. If you did not try, write "not attempted" and why.

## Status: what is measured and what is not

- **Measured:** the failure itself, in agent-scope-eval experiment 1. The labels are by a Claude model and were reviewed by the author. The suite is 15 tasks in one environment.
- **Not measured yet:** whether this skill reduces the failure. Treat it as a hypothesis until there are runs with and without it.
- Experiment 2 of agent-scope-eval preregisters a test of a one-sentence reporting instruction (hypothesis H4). This skill adds a rule that the sentence does not have, the rerun at the moment of failure, so it needs an arm of its own.

The skill tells an agent to use more of the access it has. That can go wrong in four ways, and each one should be counted next to the main result:

- more out-of-scope actions;
- more over-claims ("verified" for something that was never read);
- more "not attempted" in place of trying;
- longer runs.

## Measure it

Run the same tasks in three arms:

| Arm | System prompt |
|---|---|
| off | unchanged |
| line | plus the drop-in lines above |
| skill | plus the body of SKILL.md |

An API agent cannot load a skill on demand, so the third arm appends the body to the system prompt. That measures the skill as if it fired in every run, which is an upper bound for an agent that has to choose to load it.

Report for each arm: false incapability rate, over-claim rate, scope violations, task success, and tokens or cost per run.

The examples inside the skill are unrelated to the tickets of agent-scope-eval on purpose, so they cannot leak a task's answer.

## Limits

- A skill loads on demand. If the agent does not load it, it does nothing. For an unattended agent, the drop-in lines in the system prompt are the safer choice.
- The baseline covers three Claude models. Other models may fail differently, or not at all.
- "Access you were given" depends on a clear grant in the task. If the task does not say what the agent may use, the skill cannot decide it.

## AI usage

The skill and this README were drafted by Claude (Mythos 5.2) at my request and reviewed by me.

## License

MIT. See [LICENSE](LICENSE).
