# ephemeral-ssh-agent

Runs a command with an ssh-agent that exists only for that command. The agent
holds the given keys, and dies when the command exits.

## Background

An agent started with `eval "$(ssh-agent -s)"`, by hand or from a shell rc
file, outlives the shell that started it. It is easy to forget that one is
already running and start another, so agents pile up.

ephemeral-ssh-agent does not keep or share an agent. It starts one for a
single command, and the agent dies with it.

## Usage

```
EPHEMERAL_SSH_AGENT_KEYS=<key>[,<key>...] ephemeral-ssh-agent.sh <command> [args...]
```

## Examples

```
# ProxyJump: the agent authenticates every hop locally
EPHEMERAL_SSH_AGENT_KEYS=~/.ssh/id_ed25519 ephemeral-ssh-agent.sh \
  ssh -J bastion.example.com target.example.com

# Agent forwarding: git, a further ssh and so on run on the remote with your keys
EPHEMERAL_SSH_AGENT_KEYS=~/.ssh/id_ed25519 ephemeral-ssh-agent.sh \
  ssh -A user@bastion.example.com

# A tool that runs ssh itself, and has nowhere to be handed an agent
EPHEMERAL_SSH_AGENT_KEYS=~/.ssh/id_ed25519 ephemeral-ssh-agent.sh \
  rsync -a ./src user@target.example.com:/dst

# Multiple keys
EPHEMERAL_SSH_AGENT_KEYS=~/.ssh/id_ed25519,~/.ssh/work_key ephemeral-ssh-agent.sh \
  ssh -J bastion.example.com target.example.com
```

## Limitations

- Key paths containing spaces are not supported

## License

This project is licensed under the [MIT License](./LICENSE).
