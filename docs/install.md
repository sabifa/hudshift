# Install hudshift

> [!NOTE]
> There is no release yet. These pages are the plan for it, and the last details come with the first version.

There is no installer. **Your AI agent does it**, for example Claude Code or Codex on your laptop. It follows [a page written for it](agent-install.md), checks everything first and asks you before it changes anything in the car.

## You need

- a car that fits: [check the list](../README.md#will-it-fit)
- a laptop with an AI agent that can run commands
- an ENET cable from the OBD port to the laptop
- SSH opened on the head unit. How that works for your car is explained in the [guide of NBT-AAD](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto/blob/main/install.md)
- half an hour, parked, with the ignition on

## Tell your agent

```text
Install hudshift in my car. Follow this page step by step, and read all of it before you start:
https://github.com/sabifa/hudshift/blob/main/docs/agent-install.md
Ask me before every step that changes something in the car.
```

## What happens then

1. The agent looks at your car and tells you whether it fits. Nothing is changed.
2. hudshift runs **once from memory**, so you see it in your own windshield before anything is installed. Turn the car off and it is gone without a trace.
3. You like it? Then the agent saves what is there, copies the files and checks every one of them.
4. iDrive restarts, and hudshift has its own entry in the menu.

You can stop at any point.

## Remove it

```text
Remove hudshift from my car. Follow the section "Remove hudshift" of this page, and read all of the page before you start:
https://github.com/sabifa/hudshift/blob/main/docs/agent-install.md
Ask me before every step that changes something in the car.
```

Your agent takes out exactly the files that came with your version, puts back what it had saved, and checks that nothing of hudshift is left.

## By hand

The [agent's page](agent-install.md) is a list of plain commands with the answers to expect. You can type them yourself.
