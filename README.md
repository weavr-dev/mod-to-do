# To do

A list for each workspace, beside your terminals. One press gives an item to the agent in front. A mod for the [Weavr](https://weavr.dev) app.

![The Weavr window with the list of the workspace shop-api on the right: three things to do and two that are done](pictures/overview.png)

The pictures show a made-up shop. “Demo Agent” stands for the coding agent you use.

## What you get

A panel on the right side of the window with the list of the workspace that is open. Open another workspace, and its own list is there.

![The panel from close: a field at the top, three open items, two grey ones that are done, and a button at the bottom](pictures/panel.png)

By itself it only keeps the lists. It sends nothing to an agent before you press, and it never marks an item as done. It speaks English and Turkish, as the app does.

The panel takes the colours of the app, dark or light, or those of a theme:

![The same panel in the light colours of the app](pictures/overview-light.png)

## How to use it

1. **Write** what is to be done in the field at the top and press Enter. It is added at the end of the list.
2. **Give it to an agent:** press the sign of a terminal beside an item. Weavr shows you the line and to whom it goes. Press **Send**, and it is typed as soon as the agent is free.

   ![Weavr asks before the line goes: To do wants to write to refund-limit, with the buttons Not now and Send](pictures/give.png)

   The sign is there only when an agent runs in the terminal in front.
3. **Done?** Press the arrow before the item. It turns grey and stays. The arrow back opens it again.
4. **Take it off** with the cross at its end, or all grey ones at once with **Take the finished ones off**.

The cross at the top closes the panel. **Show To do** in the command list (`F1`) brings it back.

## Settings

Press the sign with the two sliders at the top of the panel. Weavr has these for every mod like this one:

| Setting | At first | What it does |
| --- | --- | --- |
| Where it stands | Right | Left, right, top, bottom, or in a window over the terminals |
| Lines for agents without asking | off | An item goes to the agent without being shown to you first |

## What it may do

| Permission | Why |
| --- | --- |
| `terminals` | To know which workspace is open and whether an agent runs in the terminal in front |
| `send` | To give that agent an item. You see every line first, unless you turn that off in the settings |

It cannot see what is written in a terminal, and it talks to nobody. The lists stay on this computer.

## Good to know

- A list belongs to the name of a workspace. Two workspaces with the same name share one.
- A line waits up to ten minutes for an agent that is not free. After that, or when you press **Not now**, it is not sent. The panel does not say so; the item stays on the list.
- Removing the mod removes the lists.

## Install

1. In the Weavr app open **Settings → Mods and themes → Browse** and choose **To do**.
2. Press **Install**. It is copied to your computer, and nothing changes yet.
3. A window names what it may do. Read it and press **Turn on**.

Without the list it works too: enter `weavr-dev/mod-to-do` at the end of **Installed**.

To take it away, choose **Details** beside it under **Installed**, then **Remove**.

## Change it

Fork this repository and enter the address of your fork in the app. Or change the copy on your computer: **Open the folder** on the same page leads there, and the panel follows what you save. Installing this mod again replaces your changes; the app asks before it does. What a mod can do is in the [guide for authors](https://github.com/weavr-dev/weavr-app/blob/main/docs/mods.md).

## Licence

[Apache-2.0](LICENSE). Copyright 2026 The Weavr authors.
