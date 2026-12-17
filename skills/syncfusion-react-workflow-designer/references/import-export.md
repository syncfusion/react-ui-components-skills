# Import and Export Reference

## Table of Contents
- [Overview](#overview)
- [Export](#export)
- [Import](#import)
- [Import error codes](#import-error-codes)
- [See also](#see-also)

## Overview

Workflows are saved and loaded as JSON. A workflow has `id`, `name`, `workflowSteps`, `workflowConnections`, `stickyNotes`. Exported JSON also contains `schemaVersion` identifying its format; keep it unchanged when storing.

## Export

`saveWorkflow()` returns the current workflow as a JSON string.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function saveWorkflow(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        const json: string = designer.saveWorkflow();
        // myApi stands for your application's save endpoint.
        myApi.save(json);
    }

    return (
        <>
            <button type="button" onClick={saveWorkflow}>Export workflow</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

Users can also download JSON with the **Export** toolbar command or <kbd>Ctrl</kbd> + <kbd>S</kbd>.

### Values removed on export

- **AI steps:** the `apiKey` setting (in `'Direct'` mode users must re-enter it after import).
- **API Request and Notify steps:** values of credential headers: `Authorization`, `Proxy-Authorization`, `Cookie`, `X-API-Key`, `API-Key`, `X-Auth-Token`, and any header whose name contains `secret`, `token` or `password`. Header names are kept.

The credential name in `authRef` is kept (not a secret).

> Other settings are exported as entered. Don't type secrets into other fields (e.g. [custom steps](custom-steps.md) fields); add credentials in your application.

## Import

`loadWorkflow(input)` replaces the current workflow from a JSON string, a workflow object, or a `File`. Returns a promise resolving when loaded.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function onFileChange(event: React.ChangeEvent<HTMLInputElement>): void {
        const designer = workflowInstance.current;
        const file: File | undefined = event.currentTarget.files?.[0];
        if (designer && file) {
            designer.loadWorkflow(file).catch((error: WorkflowImportError) => {
                console.error(error.code, error.message);
            });
        }
    }

    return (
        <>
            <input type="file" onChange={onFileChange} />
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

Users can also import with the **Import** toolbar command or <kbd>Ctrl</kbd> + <kbd>O</kbd>.

On success: any active run is stopped, workflow replaced, canvas fitted, and `workflowChanged` triggered with change type `WorkflowImported`. On failure the promise rejects with `WorkflowImportError` and the current workflow is unchanged.

## Import error codes

| Code | Description |
|---|---|
| `IMPORT_INVALID_JSON` | Input isn't valid JSON. |
| `IMPORT_TOO_LARGE` | File or JSON larger than 5 MB. |
| `IMPORT_UNSUPPORTED_VERSION` | No supported `schemaVersion`. Designer exports always have one. |
| `IMPORT_IDS` | A step, connection or sticky note has an empty or duplicated identifier. |
| `IMPORT_INVALID` | JSON isn't workflow-shaped (e.g. `workflowSteps` isn't an array). |
| `IMPORT_INVALID_STRUCTURE` | Structural error such as a cycle; the error's `messages` property lists problems. See [validation.md](validation.md#validation-on-import). |

> To change one item after loading, use [update-workflow.md](update-workflow.md) instead of re-importing.

## See also
- [validation.md](validation.md)
- [security.md](security.md)
