# Accessibility Reference

## Table of Contents
- [Overview](#overview)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Screen reader support](#screen-reader-support)
- [See also](#see-also)

## Overview

The Workflow Designer supports keyboard navigation and provides ARIA labels on toolbars, panels, steps and connections. It announces changes and run progress to screen readers.

## Keyboard shortcuts

Available while focus is on the designer. On macOS use <kbd>⌘</kbd> instead of <kbd>Ctrl</kbd>. Shortcuts aren't handled while focus is in a text field or dialog.

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Runs the workflow, or stops the run in progress. |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undo. |
| <kbd>Ctrl</kbd> + <kbd>Y</kbd> or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> | Redo. |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Exports the workflow as a JSON file. |
| <kbd>Ctrl</kbd> + <kbd>O</kbd> | Imports a workflow from a JSON file. |
| <kbd>Ctrl</kbd> + <kbd>L</kbd> | Locks or unlocks editing. |
| <kbd>Ctrl</kbd> + <kbd>+</kbd> | Zoom in. |
| <kbd>Ctrl</kbd> + <kbd>-</kbd> | Zoom out. |
| <kbd>Ctrl</kbd> + <kbd>0</kbd> | Reset zoom to 100%. |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Fit whole workflow to the page. |
| <kbd>Shift</kbd> + <kbd>S</kbd> | Adds a sticky note. |
| <kbd>Shift</kbd> + <kbd>A</kbd> | Arranges the workflow automatically. |
| <kbd>S</kbd> | Selection tool. |
| <kbd>P</kbd> | Pan tool. |
| <kbd>Alt</kbd> + arrow keys | Moves selection to the nearest step in that direction. |
| <kbd>Enter</kbd> | Opens the selected item in the property panel. |
| <kbd>Alt</kbd> + <kbd>N</kbd> | Adds the next step after the selected step. |
| <kbd>Ctrl</kbd> + <kbd>Backspace</kbd> or <kbd>Ctrl</kbd> + <kbd>Delete</kbd> | Clears the workflow after confirmation. |

## Screen reader support

- Steps, connections and sticky notes have accessible names; a step is announced by name and type, a connection by the steps it links.
- Run status changes are announced (starts, waits for input, completes, fails, stopped).
- Validation messages and run errors are reported in the execution log, which screen readers can navigate.

Announced text comes from localization keys and follows the designer `locale`. See [localization.md](localization.md).

## See also
- [localization.md](localization.md)
- [user-interface.md](user-interface.md)
