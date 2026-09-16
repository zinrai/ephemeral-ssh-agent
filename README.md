# ephemeral-ssh-agent

Runs a command with an ssh-agent that exists only for that command. The agent
holds the given keys, and dies when the command exits.

## Background

An agent started from a shell rc file lives per terminal and outlives the
terminal that started it. Keychain manages the agent instead: it records the
connection details to a file and shares one agent across sessions.

ephemeral-ssh-agent does not manage the agent. It belongs to one command and
dies with it.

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
