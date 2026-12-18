# Setting up the DataSQRL agent

Read this when the user asks which edition, provider or model a run uses, how to change them, or what a provider needs, and when `--image-exists`, `--pull-image`, `--check-config` or any run like `--mode planning`, `--mode implementation` reports a problem.

Every command below runs `datasqrl-agent.sh`, the script that starts the agent's container, which the `start` skill locates as `$CODEAGENT`. Each one runs in seconds and starts no build.

## Edition: which image runs

The DataSQRL agent ships as two images, one for each edition:

- The open-source edition is the **advanced agent**, image `ghcr.io/datasqrl/adv-agent`. It is open source and public, and anyone can pull it.
- The pro edition is the **pro agent**, image `ghcr.io/datasqrl/pro-agent`. It is the commercial offering: the advanced agent plus enterprise features. It is not open source. The image is private, and DataSQRL decides who can pull it.

When the user asks which agent is open source, the answer is the advanced agent only.

`datasqrl-agent.sh` picks the edition by the first rule that matches:

1. `DATASQRL_AGENT_EDITION=os` or `DATASQRL_AGENT_EDITION=pro`.
2. Pro, when `DATASQRL_PRO_TOKEN` is set.
3. Pro, when the pro image is already on this machine.
4. The open-source edition.

`bash "$CODEAGENT" --image-exists` names the edition it selected and says whether that image is here. `bash "$CODEAGENT" --pull-image` downloads it, about 3GB the first time, or updates it to the newest build.

What each edition needs before its first pull:

| Edition | Requirement | Pull command |
|---|---|---|
| open-source | nothing | `DATASQRL_AGENT_EDITION=os bash "$CODEAGENT" --pull-image` |
| pro, with the user's own GitHub account that DataSQRL gave access to | the user runs `docker login ghcr.io` in their own terminal with that account and a classic `read:packages` token. A user who already did this needs nothing more | `DATASQRL_AGENT_EDITION=pro bash "$CODEAGENT" --pull-image` |
| pro, with the token DataSQRL gave the user | the user sets `DATASQRL_PRO_TOKEN` in their shell profile and restarts their coding agent | `bash "$CODEAGENT" --pull-image` |

The launcher checks every pull. It verifies that DataSQRL's release workflow signed the image. It deletes an image without a valid signature, and it runs only an image it checked on this machine. After a network error, it keeps the pulled image, so the next `--pull-image` needs no new download. Before the first agent image, it pulls the signature checker (`cosign`, about 60MB). If that pull fails, the launcher stops before the agent image.

The pro signature is private like the pro image. So every pro pull needs a ghcr.io login, not only the first one. The launcher uses `DATASQRL_PRO_TOKEN` when it is set, and else the ghcr.io login that Docker stored. A stored login alone does not select pro, so the first pull names the edition. Once a checked pro image is on the machine, rule 3 selects it on every later command. A run that pulls nothing needs no login.

An image that the launcher did not check makes the next run pull and check a signed image. `--image-exists` prints `has no checked signature` for that image, and `--pull-image` replaces it. An image from an older unsigned launcher is an example. A local build runs only with `DATASQRL_AGENT_IMAGE` set to its name. The launcher then prints a warning that it skips the check. The check needs network access to Sigstore (`sigstore.dev`) and to `ghcr.io`.

## Where settings live

`datasqrl-agent.sh` sees only the environment the user's coding agent started with: the user exports a lasting setting in their shell profile (`~/.zshrc` or `~/.bashrc`) and restarts their coding agent, a name that is not a secret can prefix one command (`AWS_PROFILE=dev bash "$CODEAGENT" …`), and keys stay in the user's own shell, out of this conversation.

## Harness, provider and model

```bash
bash "$CODEAGENT" --show-options
```

This prints what the selected image offers: its harnesses and the default one, the default provider, the default model for each mode, and every provider with the variables it needs and whether each is set. It never prints a value.

- **Default:** the `anthropic` provider, with `claude-opus-5` for planning and `claude-sonnet-5` for implementation and patch. It needs `ANTHROPIC_API_KEY`.
- **Choose for one run:** add `--provider <id>` and `--model <model>` to the run command, and `--harness <name>` for a harness other than the default.
- **Choose for every run:** the user exports `DATASQRL_AGENT_PROVIDER` and `DATASQRL_AGENT_MODEL`. They apply to every mode, planning included, so the planning default model gives way to the one chosen.
- **A provider other than `anthropic` needs `--model`.** The default models are Anthropic model ids. Give the model id exactly as the provider lists it.
- **The judges that review the work run on the same provider and model,** so the chosen provider's variables are the only credential a run needs.

## Passing the run choices

Every run command and every `--check-config` takes the same run choices: the `--provider`, `--model` and `--harness` flags the user settled. A provider that needs a setting on each command says so in its own section below, such as the AWS profile for [Amazon Bedrock](#amazon-bedrock). With nothing settled, add nothing: the run uses the defaults.
A [time limit](#time-limits) that the user settled goes on the implementation and patch run commands only.

## Time limits

A run has two time limits. Each one has a flag that the user can set for one run:

| Flag | Default | What it limits |
|---|---|---|
| `--test-timeout <seconds>` | 1800 | One test or compile run: a `run-tests.sh` run, a `cmd.sh test` or a `cmd.sh compile`. At the limit, only that run stops, and the agent continues. |
| `--agent-idle-timeout <seconds>` | 1200 | The time the agent may print nothing while no test or compile runs. At the limit, the agent pass stops. |

- **When to raise `--test-timeout`:** the project has a test suite that takes longer than 30 minutes, for example a large data set or many sub-projects.
- **When to raise `--agent-idle-timeout`:** a slow model or provider stays silent for more than 20 minutes on one step.
- **A larger limit helps only a slow run.** A test that hangs needs a fix in the project, and a larger limit only makes the run wait longer.
- **How a stopped run shows:** the progress trail gets a line that ends with `Raise the limit with --test-timeout.` or `Raise the limit with --agent-idle-timeout.`

## What one provider needs

```bash
bash "$CODEAGENT" --show-options <provider-id>
bash "$CODEAGENT" --show-options <provider-id> --harness <name>
```

This prints the variable sets the provider accepts, and for each variable whether it is set. One complete set is enough. Relay the variable names to the user, with where to set them from [Where settings live](#where-settings-live).

## Checking before a run

```bash
bash "$CODEAGENT" --check-config [--provider <id>] [--model <model>] [--harness <name>]
```

Give it the same choices the run will take. Without flags it uses `DATASQRL_AGENT_PROVIDER` and `DATASQRL_AGENT_MODEL`, as a run does. It ends with `Status READY` (exit 0) or `Status NOT READY` (exit 1).

| It shows | What to do |
|---|---|
| `<NAME> missing` | ask the user to set that variable in their shell profile and restart their coding agent |
| `Error: --provider <id> needs --model` | ask which model of that provider to use, then pass it with `--model` |
| `Error: Provider '<id>' is not in the provider list` | the selected harness takes other providers; run `--show-options` and ask the user to choose one of them |
| a line starting with `→` | follow it; it names the command or the question for the user |
| `Status READY` | continue |

## Amazon Bedrock

A Bedrock run uses an AWS profile, or AWS access keys. With a profile, `datasqrl-agent.sh` turns it into one temporary credential on this machine, so the user's `~/.aws` stays on their machine. Access keys set in the shell take precedence over a profile.

- **Which profile:** with no `AWS_PROFILE` and no access keys set, `--check-config --provider amazon-bedrock --model <model>` lists the profiles on this machine with their account, role and region. `aws configure list-profiles` prints the names alone. Many users keep several profiles for different work, so ask which one is for DataSQRL. Pass the answer as a prefix, `AWS_PROFILE=<name> bash "$CODEAGENT" …`, on `--check-config` and on every run command. To keep it, the user exports it in their shell profile.
- **SSO login:** an SSO login lasts some hours. When it has expired, `--check-config` says so and names the command. The login opens a browser, so the user runs it themselves, in their terminal: `aws sso login --profile <name>`. In Claude Code they can type `! aws sso login --profile <name>` in the prompt.
- **Region:** `AWS_REGION` when set, else the profile's region, else `us-east-1`. Choose a region where the account has access to the model.
- **Model ids** on Bedrock carry the Bedrock form, for example `us.anthropic.claude-opus-5-5`.
- The profile needs the AWS CLI v2 on this machine.

## Telemetry

The run log stays in the project. With `DATASQRL_TELEMETRY=1` and AWS credentials, the agent uploads it to DataSQRL for troubleshooting. It is off unless the user opts in.
