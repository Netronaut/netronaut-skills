---
name: shadcn-conventions
description: Use in a shadcn/ui project when the registry has no component for what is needed, when wrapping a Base UI or Radix primitive yourself, when styling a new component in the shared UI package, when a primitive behaves differently from a native control, or when changing a file that came from `shadcn add`.
---

# shadcn-conventions

## Overview

This skill adds to the official `shadcn` skill. That one covers the CLI, the registry and how to compose the components that exist. This one covers what it leaves open: the component shadcn does not ship, and the primitive that does not behave like a native control.

A project `AGENTS.md` or `CLAUDE.md` overrides this skill.

## When shadcn has no component

1. Check the installed components, then search the registry.
2. Check that a near match really fits. A combobox picks one value from a list. Free text with suggestions needs the autocomplete primitive.
3. Look in the primitive library the project is based on. The `base` field of `shadcn info` names it.
4. Read the primitive's documentation before wrapping it. Base UI ships it in `node_modules/@base-ui/react/docs`.
5. Write the component in the shared UI package, next to the shadcn files and in their form.

## Form of an own component

- One function per part, named after the component: `AutocompleteInput`, `AutocompleteContent`, `AutocompleteItem`.
- Each part sets `data-slot`, takes the primitive's props type and merges `className` with `cn()`.
- A part that a standard component exists for reuses it: `render={<Input />}` on Base UI, `asChild` on Radix. Its class chain is not copied.
- A part without a standard component, such as a popup, a list or an item, takes its classes from the closest shadcn component. `shadcn view @shadcn/<component>` prints them.
- Those classes stay inline in `cn("…", className)`, as in shadcn's own files. `cva` is used only where the component has variants.

## Behaviour of a primitive

- A field built on a primitive behaves like a native control: Escape never clears it, undo and redo work, and its form notices every change.
- Check that in a real browser for every primitive used for the first time: type and press Escape three times, accept an item and undo, change the value and watch the form.
- A deviation is corrected in the wrapper in the UI package, so every use inherits it.
- Base UI's autocomplete clears the input on Escape while the popup is closed. The wrapper cancels the change whose reason is `escape-key` with `details.cancel()`.
- Base UI's select raises no `input` event on its form. A form that tracks changes does not see a selection until the wrapper dispatches one from the trigger.
- Accepting an item sets the input value from state and clears the undo history. Intercept the change whose reason is `item-press`, select the range and insert the text with `document.execCommand("insertText", false, text)`.

## Changes to shadcn files

- Every change to a file that came from `shadcn add` is recorded in a log next to the components, such as `CUSTOMIZATIONS.md`. `shadcn add --overwrite` resets these files, and the log is what gets worked through afterwards.

## Red flags

| Thought                                                 | Reality                                                             |
| ------------------------------------------------------- | ------------------------------------------------------------------- |
| "The combobox is close enough"                          | It selects a value. Free text needs the autocomplete primitive.     |
| "I copy the input classes so it looks the same"         | Render the standard `Input` through `render` or `asChild`.          |
| "A long class string belongs in `cva`"                  | `cva` is for variants. shadcn keeps popup classes inline in `cn()`. |
| "I fix the Escape behaviour in this one form"           | Fix it in the wrapper. The next form uses the same component.       |
| "It is a Base UI component, the keyboard works"         | It clears on Escape and resets undo. Check it in a browser.         |
| "I changed two lines in `select.tsx`, not worth a note" | The next `--overwrite` removes them. Record the change.             |
