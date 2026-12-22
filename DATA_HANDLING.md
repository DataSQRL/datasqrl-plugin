# Data handling and telemetry

This page states what the DataSQRL plugin reads, where data goes, and what stays on your machine.

## In short

- The plugin has no telemetry of its own. Its skills are instructions for your coding agent, and they send data only through the two scripts in `scripts/`.
- The DataSQRL agent runs in a Docker container on your machine. It sends your prompts and project code to the model provider you choose, and to nothing else unless you opt in.
- Telemetry is off by default. With `DATASQRL_TELEMETRY=1`, the run log is uploaded to DataSQRL for troubleshooting.
- `deploy`, `promote` and the DataSQRL Cloud MCP tools talk to DataSQRL Cloud. Once you are signed in, your coding agent also connects to the MCP server when a session starts, to list the tools. The skills tell your coding agent to ask you before a tool that changes anything; outside the skills, the agent's own permission settings decide whether it asks.

Your coding agent (Claude Code, Codex, Cursor or Copilot) has its own data policy, which this page does not cover.

## What a run can read and write

`scripts/datasqrl-agent.sh` starts the agent container with these mounts:

| Host path | In the container | Access |
|-----------|------------------|--------|
| The git repository around your project | `/workspace` | read-only |
| Your project directory | `/workspace/<project>` | read-write |
| Claude credentials, when you use a Claude login instead of an API key | `/root/.claude/.credentials.json` | read-only |
| Files named by `GOOGLE_APPLICATION_CREDENTIALS`, `AWS_WEB_IDENTITY_TOKEN_FILE`, `AWS_SHARED_CREDENTIALS_FILE`, `AWS_CONFIG_FILE` or `ANTHROPIC_IDENTITY_TOKEN_FILE`, when set | the same path | read-only |
| gcloud Application Default Credentials, for a Vertex run without `GOOGLE_APPLICATION_CREDENTIALS` | `/root/.config/gcloud/` | read-only |

The project directory is the only place a run can write. A run writes these files there:

- `adr/requirements_<ts>.md` and `adr/plan_<ts>.md`, the requirements and the plan.
- `AGENTS.md`, the agent's instructions.
- `.datasqrl/`, the agent's run files: its progress trail, its structured run log (`.datasqrl/datasqrl-agent-logs.jsonl.bak`), its context block and its survey of the repository.
- `build/`, the compiler output.
- `.datasqrl_agent_results.json`, the run history.
- The DataSQRL project files the agent creates or edits.

## Environment variables

The launcher passes variables into the container by name, and only the names on its `PROVIDER_ENV_VARS` list: the model provider credentials and `DATASQRL_TELEMETRY`. A variable that is unset on your host is skipped, and these values never appear in the `docker run` arguments. To pass more, list their names in `DATASQRL_AGENT_PASS_ENV`.

The launcher also sets these in the container itself:

- `MCP_SERVER_URL`, when you set it.
- `WORKSPACE_DIR`, the project path inside the container.
- `HOST_WORKSPACE_FOLDER`, the name of your project folder (not its full path).
- `HOST_MAC_ID`, the MAC address of your machine's first network interface.

The last two label the run log so that runs from one machine and project can be told apart. They stay in the local log unless you opt in to telemetry.

Everything else in your shell stays outside the container.

## Credentials

- **Model provider.** The coding agent inside the container and its reviewing judges both use the credential of the provider you chose, such as `ANTHROPIC_API_KEY`, `FIREWORKS_API_KEY` or an AWS credential for Amazon Bedrock.
- **Claude login.** Without `ANTHROPIC_API_KEY`, the launcher uses `CLAUDE_CODE_OAUTH_TOKEN`, then `~/.claude/.credentials.json`, then on macOS the Claude Code entry in the Keychain. A token from the variable or the Keychain is written to a temporary file that only your user can read and is mounted read-only. For an attached run the file is deleted when the launcher exits. For a detached run it stays at `${TMPDIR:-/tmp}/datasqrl-agent-creds-<run>.json`, because the container still needs it, and the next run on the same project overwrites it.
- **AWS profile.** For a Bedrock run or an opted-in log upload, `AWS_PROFILE` is turned into one temporary credential on your host and passed in as variables. `~/.aws` is never mounted.
- **Pro edition login.** A pro pull uses `DATASQRL_PRO_TOKEN` when it is set. The launcher sends the token to `api.github.com` to look up its account and to `ghcr.io` for `docker login`. It passes the token on stdin, and the token stays outside the agent container. Without the token, the launcher reads the ghcr.io login that `docker login ghcr.io` stored. It asks the credential helper that your Docker config names, such as `docker-credential-desktop`, for the `ghcr.io` entry only, or it reads the inline `auths` entry in `config.json`. It never asks for another registry, and it never prints the login. Log in to `ghcr.io` with a token that has only the `read:packages` scope, because the signature check receives the whole stored token. The signature check after a pro pull also needs the login. For that check, the launcher writes it as a Docker login to a file that only your user can read. The file is in a folder under `${XDG_STATE_HOME:-~/.local/state}/datasqrl-agent`. The launcher mounts that folder read-only into the `cosign` container, which reads the pro signature from `ghcr.io`. The launcher deletes the folder when the check ends. If the launcher stops during the check, for example after Ctrl-C, it deletes the folder before it exits. Each check deletes only its own folder.
- **DataSQRL Cloud.** `scripts/datasqrl-cloud.sh` signs in with a device-code flow that you approve in a browser. It caches the token in `${XDG_CONFIG_HOME:-~/.config}/datasqrl/credentials.json` with mode `0600`; on Windows NTFS that mode has no effect. `datasqrl-cloud.sh logout` deletes it. The MCP connection (`mcp-headers` in Claude Code, `mcp-bridge` in Codex and Cursor) reads the same cache and sends a token only to the host it was issued for. In Claude Code with no cached token, the MCP connection can instead use Claude Code's own browser sign-in. Claude Code keeps that token in its own credential store, not in this cache, and `claude mcp logout plugin:datasqrl:datasqrl` deletes it.

## Network destinations

| Destination | When | What is sent |
|-------------|------|--------------|
| Your model provider | Every run | Prompts, the plan, project files the agent reads, tool output |
| `ghcr.io` | Pulling the agent image | An image pull, and a login for the pro edition |
| `api.github.com` | Pro edition with `DATASQRL_PRO_TOKEN` | The token, to find its account name |
| Sigstore (`sigstore.dev`) | The signature check after each pull | Requests for Sigstore's public trust data; nothing about you or your project |
| Your MCP server | Only when `MCP_SERVER_URL` is set | What the agent sends to its tools |
| `s3://datasqrl-debug-logs` | Only with `DATASQRL_TELEMETRY=1` | The run log (see below) |
| `cloud.datasqrl.com`, or `DATASQRL_BASE_URL` (the MCP tools in Claude Code always use `cloud.datasqrl.com`) | `deploy`, `promote`, and the MCP tools once you are signed in | Sign-in; the commit, project and deployment ids of a deploy or promote; at session start, a request for the tool list; the inputs of each tool call |
| `api.github.com` or `gh` | Only `resolve-issue` | A request to read the issue you named |

## Telemetry

Telemetry is opt-in and off by default.

When you set `DATASQRL_TELEMETRY=1` and provide AWS credentials, the run log is uploaded at the end of the run to `s3://datasqrl-debug-logs/<mode>/<request-uuid>_logs.jsonl`. DataSQRL uses it to troubleshoot and debug the agent. The log is the structured record of the run: the agent's messages, its tool calls and their output, test and verification results, and the run result. It can therefore contain excerpts of your code, your test data and command output. Every log entry also carries the run mode, your project folder name and your machine's MAC address.

Without `DATASQRL_TELEMETRY=1`, the log stays in your project, whatever AWS credentials are set. With `DATASQRL_TELEMETRY=1` and incomplete AWS credentials, the run logs a warning and keeps the log local.
