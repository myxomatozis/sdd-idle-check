# sdd-idle-check

![sdd idle check — a task dispatched with no completion holds the stop](assets/banner.svg)

A Claude Code plugin. One `Stop` hook for subagent-driven development: if the run's ledger names
a task that was dispatched and never completed, the turn does not end.

The failure it catches is specific. In an SDD run the controller dispatches a subagent, gets a
result, and must immediately dispatch the next thing — the review, the fix round, or the next
task. The failure mode is writing a status summary instead and ending the turn with a slot
sitting empty. That is invisible: every individual message looks productive.

## What it reads

The newest `.superpowers/sdd/*/progress.md` under the repo root — the ledger format from
Superpowers' `subagent-driven-development` skill. A task is outstanding when the ledger has a
`Task N: dispatched` line and no `Task N: complete` line. Bullets (`- Task 3: …`) and
letter-suffixed ids (`Task 1b`, a task inserted mid-plan) both count.

**Your controller has to write those lines.** No ledger, no lines, no guard — the hook exits
silently rather than guessing.

## Install

```
/plugin marketplace add myxomatozis/sdd-idle-check
/plugin install sdd-idle-check@sdd-idle-check
```

Antigravity:

```
agy plugin install https://github.com/myxomatozis/sdd-idle-check
```

Kiro CLI (V3 engine):

```
git clone https://github.com/myxomatozis/sdd-idle-check ~/.kiro/sdd-idle-check
mkdir -p ~/.kiro/hooks && cp ~/.kiro/sdd-idle-check/kiro-hooks.json ~/.kiro/hooks/sdd-idle-check.json
```

Kiro sends no transcript path, so ownership is read from the session's own messages under
`~/.kiro/sessions/`. If that file is not found, the guard blocks as it would without a transcript.

## Escape hatches

A `Stop` hook that cannot be satisfied wedges the session, so there are five ways out:

| | |
|---|---|
| `touch <workspace>/PAUSE` | This plan stops blocking, permanently. |
| Every task has a `complete` line | Nothing to block on. |
| Second stop on an unchanged ledger | Let through. The honest reason for a repeat stop is almost always "waiting on a running subagent", and a guard that argues with that is noise. Real progress changes the ledger and re-arms it. |
| A background subagent or command is still running | Let through. The harness wakes the session when it finishes, so no slot is idle. Claude Code writes each launch and each finish into the transcript, and an id launched after its last finish is still running. |
| Another session owns the run | Silent. Two sessions in one repo share the newest ledger; blocking the one that is *not* executing the plan tells the wrong controller to dispatch, which risks two controllers on one task. Ownership is decided by whether this session's transcript ever names the workspace. |

The guard never fails a stop — on any error it exits 0 and stays out of the way.

## Known limit

Ownership is decided by grepping the transcript, so it is a proxy, not proof: a session that
merely *read* the ledger has the workspace path in its transcript too and will take one spurious
block. There is no better signal available to the hook — a reader's transcript contains the same
text the controller's does. The anti-wedge pass-through bounds it to that one block, and `PAUSE`
ends it.

Likewise, only the newest ledger is judged. An older plan left mid-run is not watched.

## Check

`python3 test_sdd_idle_check.py`
