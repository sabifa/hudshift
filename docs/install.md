# Installing hudshift

> [!NOTE]
> There is no release yet. This page describes how the installation is going to work, and details may still change.

There is no installer. Instead there is [a page with instructions](agent-install.md) for an AI agent, for example Claude Code or Codex on your laptop. The agent checks the car first and asks you before it changes anything.

## What you need

- a [supported car](../README.md#supported-cars)
- a laptop with an AI agent that can run commands
- an ENET cable from the OBD port to the laptop
- SSH opened on the head unit. The [guide of NBT-AAD](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto/blob/main/install.md) explains how that works for your car
- about half an hour, parked, with the ignition on

## What to tell the agent

```text
Install hudshift in my car. Follow this page step by step, and read all of it before you start:
https://github.com/sabifa/hudshift/blob/main/docs/agent-install.md
Ask me before every step that changes something in the car.
```

## What happens then

1. The agent checks whether your car is supported. Nothing is changed for that.
2. It starts hudshift from memory so you can see it in your windshield. Nothing is installed yet, and after a restart it is gone.
3. If you want to keep it, the agent backs up the existing files, copies the new ones and checks each of them.
4. iDrive restarts, and hudshift has its own entry in the menu.

You can stop at any point.

## Removing it

```text
Remove hudshift from my car. Follow the section "Remove hudshift" of this page, and read all of the page before you start:
https://github.com/sabifa/hudshift/blob/main/docs/agent-install.md
Ask me before every step that changes something in the car.
```

The agent removes the files that belong to your version, restores the backup and checks that nothing is left.

## Without an agent

[The same page](agent-install.md) is a list of commands with the answers to expect, so you can also type them yourself.
