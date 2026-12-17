# Workflow Designer User Interface Reference

## Table of Contents
- [Top toolbar](#top-toolbar)
- [Canvas toolbar](#canvas-toolbar)
- [Step palette](#step-palette)
- [Show the step palette from code](#show-the-step-palette-from-code)
- [Property panel](#property-panel)
- [Execution log](#execution-log)
- [Canvas](#canvas)
- [Sticky notes](#sticky-notes)
- [Dimensions](#dimensions)
- [Right-to-left rendering](#right-to-left-rendering)
- [Related references](#related-references)

Each UI part can be shown, hidden, or configured. The canvas itself is always displayed. In TSX samples, `type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;` is used to type settings objects.

## Top toolbar

Use `toolbarSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the top toolbar is displayed. |
| `items` | `WorkflowToolbarItem[]` | `['Undo', 'Redo', 'Layout', 'Run', 'ReadOnly', 'Export', 'Import']` | Commands to display. |

Commands always appear in the order shown below, regardless of array order.

| Command | Description |
|---|---|
| `'Run'` | Runs the workflow from its trigger. While running, replaced by **Stop**. |
| `'Layout'` | Arranges all steps automatically left-to-right. |
| `'ReadOnly'` | Switches between editable and read-only. |
| `'Undo'` | Reverts the most recent change. |
| `'Redo'` | Reapplies the most recently undone change. |
| `'Import'` | Opens a JSON file and replaces the current workflow. |
| `'Export'` | Downloads the workflow as a JSON file. |

```tsx
type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const toolbarSettings: WorkflowProps['toolbarSettings'] = { visible: true, items: ['Run', 'Undo', 'Redo', 'Export'] };
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    toolbarSettings={toolbarSettings}
/>
```

## Canvas toolbar

Floats at the bottom of the canvas. Use `canvasToolbarSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the canvas toolbar is displayed. |
| `items` | `WorkflowCanvasToolbarItem[]` | All commands | Commands to display. |

| Command | Description |
|---|---|
| `'AddStep'` | Opens the step palette. |
| `'AddStickyNote'` | Adds a sticky note. |
| `'Select'` | Selection tool (select and move items). |
| `'Pan'` | Pan tool (scroll by dragging). |
| `'ZoomOut'` | Decreases zoom. |
| `'ZoomIn'` | Increases zoom. |
| `'FitToPage'` | Zooms/scrolls so the whole workflow is visible. |
| `'ResetZoom'` | Restores zoom to 100%. |
| `'Clear'` | Removes all steps, connections, sticky notes after confirmation. |

```tsx
const canvasToolbarSettings: WorkflowProps['canvasToolbarSettings'] = { items: ['AddStep', 'ZoomOut', 'ZoomIn', 'FitToPage'] };
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    canvasToolbarSettings={canvasToolbarSettings}
/>
```

## Step palette

Panel users pick new steps from. Opens when the user adds a step (`AddStep` command or the add handle of a step); collapsed otherwise. Use `stepPaletteSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether users can add steps. When `false`, the palette isn't available and `AddStep` is disabled. |
| `triggerSteps` | `WorkflowTriggerStepType[]` | `undefined` | Listed triggers: `ManualTrigger`, `ScheduledTrigger`, `WebhookTrigger`, `FormInputTrigger`. Not set = all. Empty array hides the category. |
| `actionSteps` | `WorkflowActionStepType[]` | `undefined` | `SetVariable`, `Filter`, `Sort`, `ApiRequest`. Empty array hides the category. |
| `flowSteps` | `WorkflowFlowStepType[]` | `undefined` | `Delay`, `Condition`, `Switch`, `Loop`. Empty array hides the category. |
| `humanSteps` | `WorkflowHumanStepType[]` | `undefined` | `Approve`, `Notify`. Empty array hides the category. |
| `aiSteps` | `WorkflowAIStepType[]` | `undefined` | `AI`. Empty array hides the category. |
| `outputSteps` | `WorkflowOutputStepType[]` | `undefined` | `Formatter`, `End`. Empty array hides the category. |
| `customSteps` | `WorkflowCustomStepDefinition[]` | `empty array` | Application-defined steps in the **Custom** category; hidden when none. See [custom-steps.md](custom-steps.md). |

Offer only manual and form triggers and hide the AI category:

```tsx
const stepPaletteSettings: WorkflowProps['stepPaletteSettings'] = {
    triggerSteps: ['ManualTrigger', 'FormInputTrigger'],
    aiSteps: []
};
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    stepPaletteSettings={stepPaletteSettings}
/>
```

> Category settings only change what users can add. Steps of a hidden type already in a workflow, or loaded with `loadWorkflow`, are still displayed and run.

### Show the step palette from code

`toggleStepPalette(show?: boolean)` opens/closes the palette. No argument switches state; `true` opens; `false` closes. Only panel visibility changes (workflow, selection, zoom, scroll are kept). Calling with the current state has no effect. Opening also has no effect while the workflow is read-only or running, or when `stepPaletteSettings.visible` is `false`.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function addStep(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        designer.toggleStepPalette(true);
    }

    return (
        <>
            <button type="button" onClick={addStep}>Add step</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

## Property panel

Editor of the selected step or connection. Use `propertyPanelSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the panel is available. `false` = never opens (viewer scenarios). |
| `openOnStepSelection` | `boolean` | `false` | Opens the panel on single-click selection of a step. When `false`, the user double-clicks a step or connection, or presses <kbd>Enter</kbd>. Once open, it follows the selection. |

```tsx
const propertyPanelSettings: WorkflowProps['propertyPanelSettings'] = { openOnStepSelection: true };
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    propertyPanelSettings={propertyPanelSettings}
/>
```

> Selecting a sticky note doesn't open the property panel; notes are edited on the canvas.

## Execution log

Docked below the canvas; lists progress, status, input, output per step during a run. Collapsed initially; users can expand, search, clear. Use `executionLogSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the log is displayed. When `false`, runs still work and execution events still fire (see execution.md), so you can show progress in your own UI. |

```tsx
const executionLogSettings: WorkflowProps['executionLogSettings'] = { visible: false };
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    executionLogSettings={executionLogSettings}
/>
```

> Changing `executionLogSettings` after render rebuilds the log, clearing earlier entries.

## Canvas

Use `canvasSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `tool` | `WorkflowTool` | `'SingleSelect'` | Active tool: `'SingleSelect'`, `'MultipleSelect'`, or `'ZoomPan'` (scroll by dragging). |
| `minZoom` | `number` | `0.2` | Smallest zoom (`1` = 100%). |
| `maxZoom` | `number` | `30` | Largest zoom (`1` = 100%). |
| `showGridLines` | `boolean` | `true` | Whether grid lines are drawn. |
| `readonly` | `boolean` | `false` | Read-only: users can't edit or import, but can still run and export. Locks the property panel and editing commands of both toolbars. The `ReadOnly` toolbar command toggles it. |

Read-only viewer without grid lines, top toolbar, or step palette:

```tsx
const canvasSettings: WorkflowProps['canvasSettings'] = { readonly: true, showGridLines: false };
const toolbarSettings: WorkflowProps['toolbarSettings'] = { visible: false };
const stepPaletteSettings: WorkflowProps['stepPaletteSettings'] = { visible: false };
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    canvasSettings={canvasSettings}
    toolbarSettings={toolbarSettings}
    stepPaletteSettings={stepPaletteSettings}
/>
```

## Sticky notes

Documentation on the canvas, saved with the workflow, never run. Text supports basic Markdown: headings, bold, italic, inline code, bulleted lists. Users add one with the **Sticky Note** canvas command or <kbd>Shift</kbd> + <kbd>S</kbd>, and double-click to edit. To add from code see update-workflow.md ("Add workflow items").

## Dimensions

`width` and `height` (both default `'100%'`). A number is pixels (`640` = `'640px'`); a string is a CSS length (`'800px'`, `'100%'`, `'80vh'`). With a percentage height, the parent element must have a height.

## Right-to-left rendering

Set `enableRtl` to `true` to mirror toolbars, panels, dialogs. To translate text see localization.md.

```tsx
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    enableRtl={true}
/>
```

## Related references

- [appearance.md](appearance.md)
- [step-templates.md](step-templates.md)
- [custom-steps.md](custom-steps.md)
