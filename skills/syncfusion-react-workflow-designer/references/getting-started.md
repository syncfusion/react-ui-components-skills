# Workflow Designer Getting Started Reference

## Table of Contents
- [Prerequisites](#prerequisites)
- [Dependencies](#dependencies)
- [Set up the environment](#set-up-the-environment)
- [Install the package](#install-the-package)
- [Import CSS styles](#import-css-styles)
- [Add the component](#add-the-component)
- [Load a workflow](#load-a-workflow)
- [Run the application](#run-the-application)
- [Destroy the designer](#destroy-the-designer)
- [Related references](#related-references)

## Prerequisites

Git, Node.js (latest LTS recommended), Visual Studio Code.

## Dependencies

Installed automatically with the package:

```
|-- @syncfusion/ej2-workflow-designer
    |-- @syncfusion/ej2-base
    |-- @syncfusion/ej2-diagrams
    |-- @syncfusion/ej2-buttons
    |-- @syncfusion/ej2-inputs
    |-- @syncfusion/ej2-dropdowns
    |-- @syncfusion/ej2-calendars
    |-- @syncfusion/ej2-navigations
    |-- @syncfusion/ej2-popups
    |-- @syncfusion/ej2-interactive-chat
```

## Set up the environment

Create a React + TypeScript app with Vite:

```bash
npm create vite@latest my-workflow-app -- --template react-ts
cd my-workflow-app
npm install
```

## Install the package

```bash
npm install @syncfusion/ej2-react-workflow-designer --save
```

## Import CSS styles

A Syncfusion theme is required. Install the Tailwind 3 theme:

```bash
npm install @syncfusion/ej2-tailwind3-theme --save
```

Add to `src/App.css`:

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css';
```

- `workflow-designer/index.css` includes styles of the designer and every control it uses; no separate imports per dependency.
- For another theme, replace the theme package name in the path (e.g. `ej2-fluent2-theme`).
- `src/App.tsx` must import `./App.css`.

## Add the component

```tsx
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import './App.css';

function App() {
    return (
        <WorkflowDesignerComponent
            id="workflow"
            width="100%"
            height="640px"
        />
    );
}

export default App;
```

`width` and `height` accept a number of pixels or any CSS length; both default to `'100%'`.

## Load a workflow

A workflow is a JSON object with steps, connections, and optional sticky notes. Use the `loadWorkflow` method (returns a Promise; rejects with `WorkflowImportError` having `code` and `message`).

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

const paidExpression: string = '{' + '{$.previousStep.response.body.paid}' + '}';

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0',
    id: 'order-check',
    name: 'Order check',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
        {
            id: 'getOrder', stepType: 'ApiRequest', label: 'Get order', position: { x: 340, y: 200 },
            props: { method: 'GET', url: 'https://example.com/api/orders/1' }
        },
        {
            id: 'isPaid', stepType: 'Condition', label: 'Is paid?', position: { x: 580, y: 200 },
            props: {
                conditions: [{ field: paidExpression, valueType: 'Boolean', operator: 'IsTrue' }]
            }
        },
        { id: 'done', stepType: 'End', label: 'Done', position: { x: 820, y: 120 } },
        {
            id: 'remind', stepType: 'Notify', label: 'Send reminder', position: { x: 820, y: 280 },
            props: { channel: 'Email', to: 'customer@example.com', message: 'Your order is awaiting payment.' }
        }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'getOrder' },
        { id: 'c2', sourceStepId: 'getOrder', targetStepId: 'isPaid' },
        { id: 'c3', sourceStepId: 'isPaid', sourcePort: 'true', targetStepId: 'done' },
        { id: 'c4', sourceStepId: 'isPaid', sourcePort: 'false', targetStepId: 'remind' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            width="100%"
            height="640px"
        />
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

Notes:
- `schemaVersion` identifies the JSON format; keep `'1.0'` (written by **Export**). A workflow without a supported schema version isn't imported.
- `workflowSteps`: each step has `id`, `stepType`, `label`, `position`; settings go in `props` (see [workflow-steps.md](workflow-steps.md)).
- The Condition step reads the API response with the expression `{{$.previousStep.response.body.paid}}` (see expressions.md).
- `workflowConnections`: `sourcePort` selects the output port (`true`/`false` on Condition); when unset, `output` is used (see [connections.md](connections.md)).

## Run the application

```bash
npm run dev
```

To run the workflow, click **Execute** in the top toolbar or press <kbd>Ctrl</kbd> + <kbd>Enter</kbd>; the execution log shows each step's result. The sample uses a placeholder URL, so **Get order** fails; use an API that returns JSON with a `paid` field and allows CORS from your page to see a full run.

## Destroy the designer

Call `destroy` when no longer needed (e.g. leaving the page in an SPA). It stops any active run, removes the designer, and releases resources. Call `saveWorkflow` first to keep the current workflow.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function destroyDesigner(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        const json: string = designer.saveWorkflow();
        designer.destroy();
    }

    return (
        <>
            <button type="button" onClick={destroyDesigner}>Destroy designer</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

## Related references

- [workflow-steps.md](workflow-steps.md)
- [connections.md](connections.md)
- execution.md
- [user-interface.md](user-interface.md)
