---
name: patch
description: Use for a small, well-scoped change to an existing DataSQRL project. Runs the DataSQRL agent in patch mode, which implements the requested changes, updates the tests and documentation they affect, runs the tests and refines if tests fail. Patch mode is not for anything complex or requiring large updates.
argument-hint: "<what to change>"
allowed-tools: Bash, Read
---
Run the DataSQRL agent in **patch** mode on the current project: the request goes straight to the implementing agent, which makes the change, updates and run the tests, updates what the change breaks, gets one round to fix what it catches, and updates the documentation.

No planning stage, no judge panel, one round to fix whatever the tests catch.

**Working directory:** run everything below from the **project** directory. `datasqrl-agent.sh` derives
the project and its mounts from the current directory (`git rev-parse --show-prefix`), so launching
from the repository root instead treats the whole repo as one project and makes all of it writable.

## When this is the right mode

Patch fits a change that satisfies all three:

- the project already exists
- the request determines the minor change
- it touches a handful of existing files at most

When any of the three fails, tell the user which condition the request misses and that the change needs designing, then ask whether to switch to the full workflow: `requirements` → `plan` → `implement`. When they choose the full workflow, hand off to the [`start` skill](../start/SKILL.md). When they choose to patch anyway, continue with Step 1 below.

For such a change `patch` is the whole workflow: one run, straight to implementation. The request string is the requirement, and the agent container writes it to `adr/requirements_<ts>.md` at runtime.

**Working directory**: run `datasqrl-agent.sh` in the project directory, the one containing the `adr` subfolder and the project implementation files. The command mounts the entire repository for the agent to read, and the invocation directory is the only one it writes to.

## Step 1 — start the run

The launch command starts a detached container and returns in about two seconds, printing the run name. Launch once, in the foreground, with the default timeout. The container is owned by the Docker daemon and keeps running after this session is interrupted or closed.

```bash
CODEAGENT="${CLAUDE_PLUGIN_ROOT}/scripts/datasqrl-agent.sh"
[ -f "$CODEAGENT" ] || CODEAGENT=datasqrl-agent.sh   # fall back to PATH

bash "$CODEAGENT" "$ARGUMENTS" --mode patch --detach [run choices]
```

- **Run the first two lines exactly as written.** They locate the launcher (`datasqrl-agent.sh`).
- **Run choices:** run with the choices settled during setup, as [`agent-setup.md`](../start/reference/agent-setup.md#passing-the-run-choices) describes. With none settled, add nothing: the run uses the defaults.
- Pass the user's request as `$ARGUMENTS`, a single quoted string. Include the context user gave you, in particular anything they already changed by hand. The container sees only this string.
- The printed run name confirms the container **started**.
- A non-zero exit means the run never started — failed preflight (Docker down, image missing, no credential), or a run already in progress for this project. Report that message verbatim and end the turn.

## Step 2 — start the background wait

Start this command **in the background**, with the longest timeout you can set:

```bash
bash "$CODEAGENT" --wait
```

It waits until the run ends and then prints one line with the result. Because it runs in the background, you get a notice when it ends, and the user does not have to ask you. If you cannot run a command in the background, skip this step; the user will ask you how the run went.

## Step 3 — inform the user, then end your turn

Write this message after the background command has started, as the last message of the turn, so the user sees it in full (text written before a command call can be hidden by the user's interface). The message contains, in full:

- the run name the launch printed;
- the block of commands the launch printed under the run name, copied word for word — each line is an action the user can take from a terminal;
- that the user can ask you at any time how the run is going or what a progress line means (the [`progress` skill](../progress/SKILL.md) answers that), and can ask you to stop the run;
- that the container keeps working while this session sits idle;
- that you will report when the run ends (only when the background wait is running).

Then end your turn.

## Step 4 — when the background `--wait` stops because of the timeout

The run is still going. Start the same `--wait` command again in the background and end your turn.

## Step 5 — when the run finishes

Do this when the background `--wait` ends with the line `No run in progress. Last result: …`, or when the user asks you how the run went (the [`progress` skill](../progress/SKILL.md) tells you whether it has finished) and it shows that the run finished.

Read the newest run, the first entry of `runs` in `.datasqrl_agent_results.json`, and report success, mode and refinements. If the file is absent, say so.
`success: true` means the patch passed its tests. `success: false` means the tests still failed after the fix round, or the agent could not run.
A patch run has no judges, so its `issue_score` is `null` and it has no issues to report.

Then check whether a time limit stopped part of the run:

```bash
grep -F "Raise the limit with --" .datasqrl/datasqrl-agent-progress.txt
```

Each line it prints names one of the two limits that [`agent-setup.md`](../start/reference/agent-setup.md#time-limits) describes:

- `Test or compile run killed after …s` means one test or compile run passed `--test-timeout` (default 1800 s). Only that run stopped, and the agent continued.
- `no output for …s; process killed` means the agent printed nothing for `--agent-idle-timeout` (default 1200 s).

For each line, tell the user which limit stopped the run. Give the Step 1 command for the next run, with the flag of that limit added, for example `--test-timeout 3600`.
Also tell the user that a larger limit helps only a slow run. A test that hangs needs a fix in the project, and a larger limit only makes the next run wait longer.
The user will decide if they are going to start a new run with larger limits.

That report is the complete deliverable, for every outcome. Stop after the report.
The containerized agent has already run its own implement → test → fix loop, so the result it returns is final and every change it made is already applied.
