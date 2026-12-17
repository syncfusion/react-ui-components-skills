# Expressions Reference

## Table of Contents
- [Overview](#overview)
- [Expression syntax](#expression-syntax)
- [Use the variable picker](#use-the-variable-picker)
- [Provide input data](#provide-input-data)
- [Rules](#rules)

## Overview

During a run each step can read data produced by earlier steps (API response body, submitted form values). Step settings refer to it with expressions, resolved just before the step runs. The variable picker in the property panel inserts the right expression.

## Expression syntax

Expressions start with `$` followed by the value path.

- **Whole setting value:** `$.nodes["getOrder"].response.body.total` — keeps the value's type (number, list).
- **Inside text, in double braces:** `Order {{$.nodes["getOrder"].response.body.id}} has shipped` — value converted to text.
- **Special characters in a field name:** `$.nodes["orderForm"].response["Delivery date"]` — use brackets and quotes.

| Root | Description |
|---|---|
| `$.nodes["<stepId>"]` | Result of an earlier step by `id`. `response` holds the step output. Bracket form works for every valid identifier, including those with hyphens. |
| `$.previousStep` | Result of the step that ran just before the current step. |
| `$.loop` | Current item, index, item count and whole list, for steps inside a Loop step and in Filter conditions. See [workflow-steps.md](workflow-steps.md#loop). |
| `$.input` | Input data of the run (also the response of the trigger step). See [Provide input data](#provide-input-data). |

## Use the variable picker

Settings that accept expressions have a variable picker button in the property panel. It shows only data the selected step can reach.

| Card | Description | Inserted expression |
|---|---|---|
| A card per earlier step (titled with step label) | Response of that step: API response, form values, Set Variable variables, webhook payload. | `$.nodes["<stepId>"].response...` |
| **Previous step response** | Response of the step directly before the selected step. | `$.previousStep.response...` |
| **Loop** | Current item, index, count, whole list, for steps inside a Loop step. | `$.loop.currentItem`, `$.loop.index`, `$.loop.count`, `$.loop.all` |
| **Array item fields** | Fields of list items, for Filter and Sort steps. | `$.loop.currentItem...` |

Run the workflow once to fill the cards with real data; until then they show fields known from settings (form fields, Set Variable names).

A Notify step reading from an earlier step, a Set Variable step and the previous step:

```tsx
const notifyStep = {
    id: 'notify', stepType: 'Notify', label: 'Notify customer',
    props: {
        channel: 'Email',
        to: '{{$.nodes["getCustomer"].response.body.email}}',
        subject: 'Order {{$.nodes["setOrder"].response.orderId}}',
        message: 'Total: {{$.previousStep.response.body.total}}'
    }
};
```

## Provide input data

Pass data in `input.response` of the `context` argument of `runWorkflow`. It becomes the response of the trigger step.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function runWithInput(): void {
        // The workflow starts from a Manual Trigger step with the identifier 'start'.
        workflowInstance.current?.runWorkflow({ input: { response: { orderId: 'SO-1001' } } });
        // A later step reads the value with {{$.nodes["start"].response.orderId}}.
    }

    return (
        <>
            <button type="button" onClick={runWithInput}>Run with input</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

## Rules

- Expressions only read values; they can't call functions or change data.
- `__proto__`, `prototype`, `constructor` path segments are rejected, as are globals such as `window` and `document`.
- Values whose names look like secrets (`password`, `token`, `apiKey`) are masked in the execution log.
- An expression that can't be resolved during a run produces an empty value, and the execution log reports it.
- `validateWorkflow` reports invalid syntax as `EXPRESSION_SYNTAX` errors ([validation.md](validation.md)).
