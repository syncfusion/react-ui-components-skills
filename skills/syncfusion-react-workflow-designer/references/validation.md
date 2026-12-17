# Validation Reference

## Table of Contents
- [Overview](#overview)
- [Validate a workflow](#validate-a-workflow)
- [Validation codes](#validation-codes)
- [Validation on import](#validation-on-import)

## Overview

The Workflow Designer validates before every run. Errors stop the run; warnings and info messages don't. The canvas marks problems on affected steps and the execution log lists them.

## Validate a workflow

`validateWorkflow()` validates the current workflow without running it and returns a `WorkflowValidationResult`.

| Property | Description |
|---|---|
| `isValid` | Whether the workflow has no errors. Warnings/info don't affect it. |
| `messages` | List of `WorkflowValidationMessage`. |

`WorkflowValidationMessage`:

| Property | Description |
|---|---|
| `severity` | `'Error'`, `'Warning'`, or `'Info'`. |
| `code` | Stable code identifying the problem, e.g. `'CYCLE'`. |
| `message` | Localized description, suitable for display. |
| `stepId`, `connectionId`, `propertyPath` | Location: affected step/connection and, for a setting, its path such as `'props.url'`. |

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'validation-workflow', name: 'Validation',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'variable', stepType: 'SetVariable', label: 'Set value', position: { x: 380, y: 200 }, props: { variables: [{ variableName: 'amount', value: '100', valueType: 'Number' }] } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'variable' },
        { id: 'c2', sourceStepId: 'variable', targetStepId: 'end' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    function validateButton(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        alert(designer.validateWorkflow().isValid ? 'Workflow is valid' : 'Workflow is invalid');
    }

    return (
        <>
            <button type="button" onClick={validateButton}>Validate workflow</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                width="100%"
                height="600px"
            />
        </>
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

## Validation codes

All codes are errors except `UNREACHABLE_STEP` and `CREDENTIAL_LOOKS_LIKE_KEY` (warnings).

| Area | Codes | Description |
|---|---|---|
| Identifiers | `ID_REQUIRED`, `ID_DUPLICATE`, `ID_INVALID` | Missing, duplicated or invalid identifier. See [workflow-steps.md](workflow-steps.md#identifier-rules). |
| Triggers | `TRIGGER_REQUIRED`, `TRIGGER_INCOMING` | No trigger, or a connection ends at a trigger. |
| Connections | `CONNECTION_ENDPOINT`, `CONNECTION_SELF`, `CONNECTION_DUPLICATE`, `SOURCE_PORT_INVALID`, `TARGET_PORT_INVALID`, `FANOUT`, `MERGE_TOPOLOGY` | Invalid/duplicated connection, unsupported port, or output port shared with another connection. See [connections.md](connections.md#connection-rules). |
| Flow | `CYCLE`, `UNREACHABLE_STEP` | Loops back to an earlier step outside a Loop step; step unreachable from any trigger (warning). |
| Required settings | `REQUIRED_PROP`, `URL_PROTOCOL` | Required setting missing; URL not `http`/`https`. |
| Conditions | `CONDITION_REQUIRED`, `CONDITION_FIELD`, `CONDITION_OPERATOR`, `CONDITION_VALUE`, `CONDITION_VALUE_TYPE` | Condition rule missing or incomplete. |
| Switch | `SWITCH_BRANCH`, `SWITCH_BRANCH_NAME`, `SWITCH_BRANCH_UNIQUE` | No branches, or branch name missing/duplicated. |
| Set Variable | `SET_VARIABLE_REQUIRED`, `SET_VARIABLE_NAME`, `SET_VARIABLE_UNIQUE`, `SET_VARIABLE_TYPE`, `SET_VARIABLE_VALUE`, `SET_VARIABLE_MATH`, `SET_VARIABLE_ZERO` | Variable missing, misnamed, duplicated, wrong value type, or invalid calculation (e.g. division by zero). |
| Form input | `FORM_FIELDS`, `FORM_FIELD_NAME`, `FORM_FIELD_TYPE`, `FORM_FIELD_UNIQUE`, `FORM_FIELD_OPTIONS` | No fields, or field missing name/type/options, or duplicate. |
| Custom fields | `CUSTOM_FIELD_REQUIRED`, `CUSTOM_FIELD_MIN_LENGTH`, `CUSTOM_FIELD_MAX_LENGTH`, `CUSTOM_FIELD_MIN`, `CUSTOM_FIELD_MAX`, `CUSTOM_FIELD_PATTERN`, `CUSTOM_FIELD_PATTERN_INVALID` | Custom step field missing required value or failing length, number or regex rules. |
| Scheduled trigger | `SCHEDULE_TYPE`, `SCHEDULE_INTERVAL` | Invalid schedule type or interval. Problems with dates, time zone or cron expression are reported in the execution log at run start. |
| Webhook trigger | `WEBHOOK_METHOD`, `WEBHOOK_PATH`, `WEBHOOK_AUTH`, `WEBHOOK_AUTH_MODE`, `WEBHOOK_AUTH_HEADER`, `WEBHOOK_AUTH_SIG_HEADER`, `WEBHOOK_RESPONSE_CODE` | Webhook setting missing or invalid. |
| Other steps | `DELAY_DURATION`, `DELAY_DYNAMIC`, `LOOP_MAX`, `APPROVE_REVIEWERS`, `APPROVE_REQUEST_FIELDS` | Invalid/missing Delay, Loop or Approve setting. |
| Expressions and secrets | `EXPRESSION_SYNTAX`, `SECRET_FORBIDDEN`, `CREDENTIAL_LOOKS_LIKE_KEY` | Invalid expression; setting contains a secret value; credential reference looks like a raw API key instead of a name (warning). |

> `CONDITION_TYPE_MISMATCH` and `CONDITION_INVALID_VALUE` are not validation codes. They are runtime errors raised when a condition runs with a value of the wrong type (for example `'5'` with `GreaterThan`) and appear in the execution log. See Value types in [workflow-steps.md](workflow-steps.md#value-types).

## Validation on import

`loadWorkflow` rejects a workflow with a structural error. The promise rejects with a `WorkflowImportError` whose code is `IMPORT_INVALID_STRUCTURE`; its `messages` property lists the problems. Structural codes: `ID_REQUIRED`, `ID_DUPLICATE`, `ID_INVALID`, `CONNECTION_ENDPOINT`, `CONNECTION_SELF`, `CONNECTION_DUPLICATE`, `SOURCE_PORT_INVALID`, `TARGET_PORT_INVALID`, `CYCLE`, `MERGE_TOPOLOGY`, `TRIGGER_INCOMING`.

> Content problems (missing settings, invalid expressions) don't block import; validation reports them, so a workflow saved mid-edit can always be reopened.
