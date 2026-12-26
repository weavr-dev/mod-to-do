# To do

A list for each workspace, beside your terminals. A mod for the [Weavr](https://weavr.dev) app.

- Write what is to be done and press Enter. Open another workspace and its own list is there.
- One press gives an item to the agent in the terminal in front.
- What is done stays in grey until you take it off.

It speaks English and Turkish, as the app does.

## What it may do

| Permission | Why |
| --- | --- |
| `terminals` | To know which workspace is open and whether an agent runs in the terminal in front |
| `send` | To give that agent an item. You see every line first, unless you choose otherwise in the app |

It cannot see what is written in a terminal, and it talks to nobody. The lists stay on this computer.

## Limits

- A list belongs to the name of a workspace. Two workspaces with the same name share one.
- Removing the mod removes the lists.

## Install

In the Weavr app, open the page for mods and themes (up to version 1.0.7: **Settings → Mods and designs**). Find **To do** in the list, or enter its address:

```text
weavr-dev/mod-to-do
```

It is copied to your computer and stays off until you turn it on. Before that, a window names the permissions above.

## Change it

Fork this repository and enter the address of your fork in the app. Or change the copy on your computer: **Open the folder** on the page for mods leads there, and the panel follows what you save. Installing this mod again replaces your changes. What a mod can do is in the [guide for authors](https://github.com/weavr-dev/weavr-app/blob/main/docs/mods.md).

## Licence

[Apache-2.0](LICENSE). Copyright 2026 The Weavr authors.
