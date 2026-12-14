---
name: cloud
description: Use when the user wants to look at or change something in DataSQRL Cloud other than deploying, checking a deployment's status or logs, or promoting - alerts, alert routes, metrics, projects, secrets, members, or terminating, stopping, starting or resizing a deployment. Not for creating a deployment or reading its status or logs (the deploy skill), or making one the project's main deployment (the promote skill).
allowed-tools: Bash, Read, Skill
---

Work with DataSQRL Cloud through the tools of the `datasqrl` MCP server that this plugin connects.

There is one tool per DataSQRL Cloud API operation, named after it (for example a tool that lists
deployments or runs a deployment action). Pick the tool by its description, and read its input
schema for the ids it needs.

The plugin's script handles sign-in and a few lookups:

```bash
CLOUD="${CLAUDE_PLUGIN_ROOT}/scripts/datasqrl-cloud.sh"
[ -f "$CLOUD" ] || CLOUD=datasqrl-cloud.sh   # fall back to PATH
```

**Never call the DataSQRL Cloud API with `curl` yourself.** Use the tools; the plugin gives them
the token and keeps it fresh.

# Route first

| Request                                         | Use                                      |
| ----------------------------------------------- | ---------------------------------------- |
| Deploy a commit or uploaded content, create a deployment | the `deploy` skill, never a tool: the create-deployment tools skip its commit checks, and one commits content to the repository |
| A deployment's status or logs                   | the `deploy` skill                       |
| Make a deployment the project's main one        | the `promote` skill, not a tool          |
| Diagnose why a running pipeline misbehaves      | Web UI — **Troubleshoot**; that agent has the playbooks |
| Everything else in DataSQRL Cloud               | the tools, as below                      |

The deploy and promote skills check the commit and the current main deployment before they act,
which a bare tool call skips.

# Step 1 — Find the ids

Most tools need an organization id, and many a project or deployment id.

- Organizations the user belongs to: `bash "$CLOUD" orgs`.
- The project for this repository: `bash "$CLOUD" project-id`. With a name: `--name NAME`.
- Otherwise list projects or deployments with the tools and match what the user said.

If more than one candidate fits, ask. Never guess an id for a change.

# Step 2 — Call the tools

Tools that only read (listing, getting, metrics, alerts) can run straight away. Report what they
return in plain words, with the ids the user may need next.

**Every other tool needs the user's yes before you call it**, even when they asked for it by name.
That covers creating something (a project, a secret, an alert route), snoozing an alert, and
changing or deleting anything. The server marks only some of these destructive, and the client may
run any of them without a prompt, depending on its permission settings.

1. Say what the call will do: the action, the target by name and id, and what the user loses, if
   anything (a terminated deployment stops serving and does not come back; deleting a project
   terminates its deployments).
2. Wait for a yes in the user's own words. A request made before they saw this, such as "terminate
   deployment 21fc9306", does not count.
3. If they decline, or the client denies the call, stop; do not look for another way to do it.

# When the tools fail or are missing

- **"not authenticated" or "could not refresh the access token":** sign in, then retry the call.

  ```bash
  bash "$CLOUD" whoami || bash "$CLOUD" login
  ```

  `login` prints a URL and a code and waits. **A human has to approve it in a browser — you
  cannot.** Show the URL and the code verbatim and let the command keep running.

- **No DataSQRL tools at all:** the MCP server is not connected. In Claude Code, the user runs
  `/mcp` and reconnects `datasqrl`. In Codex or Cursor, they restart the session after signing in.
  Say so and stop.

- **HTTP 403:** the signed-in user has no access to that organization or project. Say which one.

- **429, too many requests:** DataSQRL Cloud allows 120 tool calls a minute per client IP. Over
  that, a tool returns an error with `status: 429` and `retryAfter` seconds; an `HTTP 429` error
  gives the seconds in its message. Wait that long, then retry once.
