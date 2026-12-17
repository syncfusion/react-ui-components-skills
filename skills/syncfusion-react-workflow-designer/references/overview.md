# Workflow Designer Overview Reference

## Table of Contents
- [What it is](#what-it-is)
- [Key features](#key-features)
- [Layout](#layout)
- [Step categories](#step-categories)
- [Related references](#related-references)

## What it is

The React Workflow Designer (`WorkflowDesignerComponent` from `@syncfusion/ej2-react-workflow-designer`) is a visual editor for building, validating, and running workflows in the browser. Users add steps from the step palette, connect them on the canvas, and configure each step in the property panel. When a workflow runs, the execution log reports progress and result of every step, while the host application handles work only it can do (for example delivering notifications).

## Key features

- **Visual canvas:** add, connect, select, arrange steps; panning, zooming, undo/redo, automatic layout.
- **Built-in steps:** 18 step types for triggers, data operations, branching, loops, approvals, notifications, AI, output formatting.
- **Custom steps:** application-specific steps with their own fields, icon, appearance, run through your code.
- **Property panel:** type-specific editor per step; settings accept expressions reading data from earlier steps.
- **In-browser execution:** run the whole workflow from a trigger, or execute a single step. Execution events report every stage.
- **Host integration:** deliver notifications, run custom steps, inspect/change/block outgoing API and AI requests.
- **Validation:** detect structural/configuration problems before a run, identifying the affected step or connection.
- **Appearance customization:** step templates, default sizes, colors, connector styles.
- **Programmatic editing:** add, update, remove steps, connections, sticky notes from code.
- **Import and export:** save/load workflows as JSON. Sensitive values (AI API keys, authorization headers) are removed on export.
- **AI Assist:** generate or change a workflow from a natural-language prompt.
- **Sticky notes:** Markdown-formatted notes on the canvas.
- **Localization and accessibility:** translate all text, right-to-left, keyboard shortcuts.

## Layout

Each region except the canvas can be shown, hidden, or configured (see [user-interface.md](user-interface.md)).

| Region | Description |
|---|---|
| Top toolbar | Workflow commands: **Execute**, **Layout**, **Lock**, **Undo**, **Redo**, **Import**, **Export**. While a workflow runs, **Execute** is replaced by **Stop**. |
| Step palette | Lists steps users can add, grouped by category. Opens when the user adds a step; collapsed otherwise. |
| Canvas | Displays the diagram. A floating canvas toolbar at the bottom provides add, sticky note, selection, pan, zoom commands. |
| Property panel | Editor of the selected step or connection. |
| Execution log | Docked below the canvas; status, input, output of each step during a run. |
| AI Assist | Optional chat panel that generates or changes workflows from prompts. |

## Step categories

Custom step definitions appear in an additional **Custom** category.

| Category | Step types | Purpose |
|---|---|---|
| Triggers | `ManualTrigger`, `ScheduledTrigger`, `WebhookTrigger`, `FormInputTrigger` | Start a workflow run. |
| Actions | `SetVariable`, `Filter`, `Sort`, `ApiRequest` | Create, transform, fetch data. |
| Flow | `Delay`, `Condition`, `Switch`, `Loop` | Pause, choose a path, repeat steps. |
| Human | `Approve`, `Notify` | Wait for a reviewer's decision or notify people. |
| AI | `AI` | Send a prompt to an AI provider and use the answer later. |
| Output | `Formatter`, `End` | Format results and end a path. |
| Custom | `Custom` | Run application-specific work through your code. |

> Workflows run in the user's browser, and API Request and AI steps make real network calls during a run. Review security considerations (security reference) before building a production integration.

## Related references

- [getting-started.md](getting-started.md)
- [workflow-steps.md](workflow-steps.md)
- execution.md (running workflows)
- security.md
- expressions.md
