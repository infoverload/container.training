# Autopilot

The training materials include many commands, demos, etc, that are generally clearly indicated, e.g. like this:

```bash
kubectl get nodes
```

Autopilot is a test harness in Python, to extract these commands and then run them automatically in a test environment. This system serves two purposes:

1. Check that all commands work correctly (for people trying to reproduce the labs at home).

2. Have a way to run all the demos automatically (injecting the commands in "slow motion") to record these demos automatically, potentially even recording slides+demos automatically.

## Getting started

### Install dependencies

```bash
pip install -r requirements.txt
npm install
```

Make sure tmux is installed on your system and running.

```bash
tmux
```

If you're just testing locally without a cluster, use a dummy IP:

```bash
IPADDR="127.0.0.1"  # or any IP
export PS1="\n[$IPADDR] \u@\h:\w\n\$ "
```

To start the pub/sub server:

```bash
node server.js
```

Then run:

```bash
python autotest.py
```
