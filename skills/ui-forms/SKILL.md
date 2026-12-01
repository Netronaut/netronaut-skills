---
name: ui-forms
description: Use when building or changing a form, a text input, an autocomplete, typeahead or combobox, a save or create button, or a field whose value is derived from another field such as a slug, and before opening a PR that touches one of these.
---

# ui-forms

## Overview

A form field behaves like the platform's native control. The user's keyboard habits keep working, the form shows whether there is something to save, and nobody has to guess what a valid value looks like.

These rules hold for any component library. Rules that depend on one library live in that library's skill, such as `shadcn-conventions`. A project `AGENTS.md` or `CLAUDE.md` overrides this skill.

## Keyboard

- Escape closes what is open on top of the field, such as a suggestion list. It never changes or clears the value, however often it is pressed.
- Undo and redo work in every text field, also after the code inserted text: Ctrl-Z and Ctrl-Shift-Z, Cmd on macOS, and Ctrl-Y on Windows. Undo after an accepted suggestion restores what the user had typed.
- Text is inserted through the browser's editing interface: select the range, then `document.execCommand("insertText", false, text)`. Setting the value from state or assigning `input.value` clears the undo history.
- Enter accepts a highlighted suggestion and does not submit. Enter without an open list submits the form as before.
- A ready-made component that breaks one of these rules is corrected once, in the shared component. Forms do not work around it one by one.

## Saving

- The button that saves or creates is disabled while the form holds what was last saved. For a form that creates, that is its initial state.
- Values are compared, not a "touched" flag. A change the user takes back by hand disables the button again.
- Every kind of field counts: text, number, select, checkbox, custom controls. A custom control that raises no native `input` event tells its form about a change.
- A save that fails validation keeps the entered values and leaves the button enabled.
- All forms share one mechanism for this. No form compares its fields by hand.
- A form that only triggers something, such as starting a run, is exempt.
- Saving sometimes does more than store, such as re-running a check. Disabling the button removes the way to trigger that without a change. Ask the user whether the effect gets its own action or is dropped.

## Suggestions

- A free-text field whose valid values come from a known set suggests them while the user types. Where nothing is typed at the caret, it offers all of them.
- Suggestions apply to the word at the caret. Accepting one replaces that word only, keeps the rest of the field and puts the caret behind the inserted value.
- A suggestion shows what helps to choose, such as how many records carry a tag.
- The list is help, not validation. A value outside the set stays allowed where the domain allows it, and validation happens on save.
- No suggestion appears where no value can go, such as on an operator.

## Derived fields

A derived field takes its value from another field, such as a slug from a name.

- It follows its source only while the record is created, and only until the user edits it by hand.
- On an existing record it never follows. Addresses and identifiers do not change silently.
- It stays editable and passes the same validation as a typed value.
- A collision is rejected on save with a message at the field, also for a generated value. The store's unique index decides, not a check before saving. No counter is appended silently.
- Characters are spelled out, not dropped: `ä` becomes `ae`, `ß` becomes `ss`, accents are removed. A library's slugify often drops everything outside ASCII, so check its output with such a name before relying on it.

## Reuse

- An element that the project has a standard component for uses that component. Its styles are not copied into a new one.

## Check before the PR

Run these in a real browser for every field and form the change touches. Type checks and unit tests do not show any of them.

1. Type text, press Escape three times: the value is unchanged.
2. Accept a suggestion, undo, redo: the typed word comes back, then the suggestion.
3. Accept a suggestion in the middle of the field: only the word at the caret changed.
4. Open the form: the save button is disabled. Change each kind of field once: it is enabled. Take the change back: it is disabled.
5. Submit an invalid value: the entries stay and the button is enabled.
6. Press Enter with the list closed: the form submits.

## Red flags

| Thought                                          | Reality                                                                       |
| ------------------------------------------------ | ----------------------------------------------------------------------------- |
| "The component library handles the keyboard"     | Libraries clear on Escape and reset undo. Press the keys in a browser.        |
| "I set the new value in state, React updates it" | That clears the undo history. Insert through the editing interface.           |
| "Dirty means the user typed something"           | Dirty means the values differ from what was saved.                            |
| "The select is not a text field, it will work"   | Custom controls often raise no `input` event. Change it and watch the button. |
| "I append `-2` so the save never fails"          | Reject the collision at the field. The user picks the name.                   |
| "The slug should stay in sync with the name"     | Only while creating and until the first manual edit.                          |
| "Tests pass, the form is done"                   | None of these rules shows in a unit test. Run the browser check.              |
