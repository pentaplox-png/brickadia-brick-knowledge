# SYNC DRAFT: Wire Port Labels

Jim's draft for the repo, proposed as docs/wire-port-labels.md, delivered Dec 19, 2026; written only from Bungo-supplied settled facts (item 53 records); Bungo-reviewed: faithful to the facts; held for the next sync.

---

# Wire Port Labels (EA4)

Status: verified in game (EA4 CL18263). Audience: builders, plain language, no scripting.

## What labels are

Any wire output port can carry a label: text plus a background color. The label renders in the world as a small dark tag directly on the output port.

Labels are documentation only. They do not route signals, name connections, or replace wires. Every connection is still made wire by wire.

## Storage, copying, and independence

A label is stored on the source brick's output port.

- Copying that brick on its own carries the label with it.
- Wires do not travel with a copied brick.
- Labels and wires are independent of each other: a port can have a label with no wire, and a wire can exist with no label.

## Set and clear

- Set: Ctrl+middle-click a wire output port to open the Wire Label dialog. Enter the text and pick a background color.
- Clear: clearing a label deletes it outright.
- The exact clear button wording or shortcut is UNVERIFIED.

## What labels are good for

- Documenting a chip's output ports so they read at a glance.
- Marking what a long wire carries across a build.

## Caution

The tag covers the start of the wire, so a labeled port can look unwired at a glance. Do not assume a labeled output is disconnected without checking.

## Not yet verified

The following are UNVERIFIED:

- Whether wire input ports can carry labels.
- Maximum label text length or allowed characters.
- Color picker defaults and presets.
- Whether labels appear anywhere besides the world tag, such as menus, logs, or downstream rerouters.
