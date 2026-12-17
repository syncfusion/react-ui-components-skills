# Workflow Designer Custom Steps Reference

## Table of Contents
- [Define a custom step](#define-a-custom-step)
- [Fields](#fields)
- [Field types](#field-types)
- [Run a custom step](#run-a-custom-step)
- [Limitations](#limitations)
- [Related references](#related-references)

Custom steps add application-specific work (e.g. checking a credit score) to the step palette. Each definition has its own label, icon, fields, configured in the property panel like a built-in step. When one runs, the designer triggers the `customStepRequested` event; your app does the work and returns the result.

## Define a custom step

Add definitions to `customSteps` in `stepPaletteSettings`. They appear in the **Custom** category (hidden when none).

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';

type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const stepPaletteSettings: WorkflowProps['stepPaletteSettings'] = {
    customSteps: [{
        id: 'check-credit-score',
        label: 'Check Credit Score',
        description: 'Looks up the credit score of an applicant.',
        appearance: { iconCss: 'e-icons e-check' },
        fields: [
            { key: 'applicant', label: 'Applicant', type: 'TextBox', required: true },
            { key: 'bureau', label: 'Credit bureau', type: 'DropDownList', defaultValue: 'experian',
              options: [{ text: 'Experian', value: 'experian' }, { text: 'Equifax', value: 'equifax' }] },
            { key: 'minimumScore', label: 'Minimum score', type: 'NumericTextBox', defaultValue: 650,
              validation: { min: 300, max: 850 } }
        ]
    }]
};

function App() {
    return (
        <WorkflowDesignerComponent
            id="workflow"
            height="640px"
            stepPaletteSettings={stepPaletteSettings}
        />
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

`WorkflowCustomStepDefinition` properties:

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Stable identifier; unique within `customSteps`; stored in `customStepId` of every created step, so don't change it after workflows are saved. |
| `label` | `string` | `''` | Label in the palette and default label of new steps. |
| `description` | `string` | `''` | Short description shown as tooltip in the palette. |
| `fields` | `WorkflowCustomFieldDefinition[]` | `[]` | Fields users fill in the property panel. |
| `size` | `WorkflowSize` | `{}` | `width` and `height` of new steps; default step size when unset. |
| `appearance` | `WorkflowStepAppearance` | `{}` | Colors and icon of new steps. Set `appearance.iconCss` to an icon CSS class (e.g. `'e-icons e-check'`). See [appearance.md](appearance.md#appearance-properties). |

## Fields

Each `WorkflowCustomFieldDefinition` is one setting; the user's value is stored in the step's `props` under `key`.

| Property | Type | Default | Description |
|---|---|---|---|
| `key` | `string` | `''` | Name under which the value is stored in `props`; unique within the definition. |
| `label` | `string` | `''` | Label above the field. |
| `type` | `WorkflowCustomFieldType` | `'TextBox'` | Input displayed (see below). |
| `defaultValue` | `any` | `null` | Value when a step is created. |
| `required` | `boolean` | `false` | Whether a value is required. |
| `disabled` | `boolean` | `false` | Disabled fields are dimmed and can't be focused or changed. |
| `placeholder` | `string` | `''` | Hint text when empty. |
| `description` | `string` | `''` | Help text shown with the field. |
| `options` | `WorkflowCustomFieldOption[]` | `[]` | Choices of a `DropDownList` or `RadioButton` field, each with `text` and `value`. |
| `validation` | `WorkflowCustomFieldValidation` | `{}` | `minLength`, `maxLength` (text), `min`, `max` (numbers), `regex`. |

## Field types

| Type | Description |
|---|---|
| `'TextBox'` | Single-line text. |
| `'TextArea'` | Multiline text. |
| `'NumericTextBox'` | Numeric with optional `min`/`max`. |
| `'DropDownList'` | Select one option. |
| `'DatePicker'` | Date. |
| `'DateTimePicker'` | Date and time. |
| `'CheckBox'` | `true`/`false`. |
| `'RadioButton'` | Radio group of options. |

> `validation` rules are checked in the property panel and by `validateWorkflow`. Invalid custom field values also prevent the step from running.

## Run a custom step

The designer triggers `customStepRequested` (args `WorkflowCustomStepRequestedEventArgs`). Identify the definition with `args.step.customStepId`, read values from `args.step.props` (expressions already resolved), then call `args.complete(result)` or `args.fail(error)`. The value passed to `complete` becomes the step's response, readable by later steps through expressions. `args.signal` is an abort signal usable with `fetch`.

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowCustomStepRequestedEventArgs, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'credit-workflow', name: 'Credit check',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'credit', stepType: 'Custom', customStepId: 'check-credit-score', label: 'Check Credit Score', position: { x: 380, y: 200 }, props: { applicant: 'Jane Doe', bureau: 'experian', minimumScore: 650 } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'credit' },
        { id: 'c2', sourceStepId: 'credit', targetStepId: 'end' }
    ]
};

const stepPaletteSettings: WorkflowProps['stepPaletteSettings'] = {
    customSteps: [{
        id: 'check-credit-score',
        label: 'Check Credit Score',
        description: 'Looks up the credit score of an applicant.',
        appearance: { iconCss: 'e-icons e-check' },
        fields: [
            { key: 'applicant', label: 'Applicant', type: 'TextBox', required: true },
            { key: 'bureau', label: 'Credit bureau', type: 'DropDownList', defaultValue: 'experian',
              options: [{ text: 'Experian', value: 'experian' }, { text: 'Equifax', value: 'equifax' }] },
            { key: 'minimumScore', label: 'Minimum score', type: 'NumericTextBox', defaultValue: 650,
              validation: { min: 300, max: 850 } }
        ]
    }]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    function onCustomStepRequested(args: WorkflowCustomStepRequestedEventArgs): void {
        if (args.step.customStepId !== 'check-credit-score') {
            args.fail(new Error('Unknown custom step: ' + args.step.customStepId));
            return;
        }
        const props: { [key: string]: unknown } = args.step.props as { [key: string]: unknown };
        // '/api/credit-score' stands for your application's endpoint.
        fetch('/api/credit-score?applicant=' + encodeURIComponent(String(props.applicant)), { signal: args.signal })
            .then((response: Response) => response.json())
            .then((data: { score: number }) => args.complete({ score: data.score, passed: data.score >= Number(props.minimumScore) }))
            .catch((error: Error) => args.fail(error));
    }

    function runWorkflow(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        designer.runWorkflow();
    }

    return (
        <>
            <button type="button" onClick={runWorkflow}>Run workflow</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                width="100%"
                height="600px"
                stepPaletteSettings={stepPaletteSettings}
                customStepRequested={onCustomStepRequested}
            />
        </>
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

## Limitations

- **Sensitive values:** field values are saved and exported as entered. Don't use custom step fields for secrets such as tokens; resolve secrets in your handler.

## Related references

- host-integration.md
- [appearance.md](appearance.md)
- [workflow-steps.md](workflow-steps.md)
