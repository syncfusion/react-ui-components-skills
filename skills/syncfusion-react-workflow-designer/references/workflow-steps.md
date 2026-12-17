# Workflow Steps Reference

## Table of Contents
- [Step properties](#step-properties)
- [Identifier rules](#identifier-rules)
- [Triggers](#triggers)
- [Actions](#actions)
- [Flow](#flow)
- [Human](#human)
- [AI](#ai)
- [Output](#output)
- [Custom](#custom)
- [Condition rules](#condition-rules)
- [Related references](#related-references)

A step is a `WorkflowStep` object in the `workflowSteps` array. `stepType` determines what it does; `props` holds its settings.

## Step properties

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique identifier; connections and expressions refer to it. See [Identifier rules](#identifier-rules). |
| `stepType` | `WorkflowStepType` | What the step does, e.g. `'ApiRequest'`. Defaults to `'ManualTrigger'`. |
| `label` | `string` | Display label on canvas, execution log, variable picker. |
| `props` | `object` | Step settings (depend on `stepType`). Values must be JSON-safe. |
| `customStepId` | `string` | Custom step definition the step was created from (only for [custom steps](custom-steps.md)). |
| `customProps` | `object` | Optional JSON-safe metadata preserved with the step (e.g. owner). Also used for simulation-only Formatter output, removed when the workflow is persisted. |
| `position` | `WorkflowPosition` | `x` and `y` on the canvas. |
| `stateAppearance` | `WorkflowStepStateAppearance` | Appearance during a run; `running`, `completed`, `failed` each take a `WorkflowStepAppearance`. A [step template](step-templates.md) can read it from `args.step.stateAppearance`. |

String settings in `props` accept expressions such as `{{$.previousStep.response.body.id}}` (see expressions.md). For size/colors see [appearance.md](appearance.md); to replace content see [step-templates.md](step-templates.md).

## Identifier rules

The `id` of a step, connection, or sticky note:
- must be unique across all steps, connections, sticky notes;
- must start with a letter or underscore (`_`);
- may contain only letters, digits, underscores, hyphens (`-`);
- can't be a reserved name (built-in JS object properties such as `constructor`, `toString`, `hasOwnProperty`, `valueOf`, `__proto__`).

| Valid | Invalid |
|---|---|
| `getOrder`, `_start`, `step-2`, `approval_1` | `2ndStep`, `-step`, `send email`, `constructor` |

Missing/invalid/reserved/duplicate ids:
- `loadWorkflow` rejects with `IMPORT_IDS` or `IMPORT_INVALID_STRUCTURE`.
- `validateWorkflow` reports `ID_REQUIRED`, `ID_INVALID`, `ID_DUPLICATE`.
- `addWorkflowItem` ignores the item and returns `false`.

## Triggers

A trigger starts a run; every workflow needs at least one. No input port. With several triggers, the user chooses one; `runWorkflow` takes the trigger id as its second argument.

### Manual trigger

`ManualTrigger` starts a run on **Execute** or `runWorkflow`. No settings. Pass input via the `context` argument of `runWorkflow` (see expressions.md, "Provide input data").

### Scheduled trigger

`ScheduledTrigger` runs at a set time or repeatedly while the page is open.

| Setting | Description |
|---|---|
| `scheduleType` | `'Once'`, `'Recurring'`, or `'Cron'`. |
| `startDateTime` | When the schedule starts; `'Once'` runs at this time. |
| `interval`, `intervalUnit` | For `'Recurring'`: interval and unit `'Minutes'`, `'Hours'`, `'Days'`, `'Weeks'`. |
| `cronExpression` | For `'Cron'`: five-field cron, e.g. `'0 9 * * 1-5'`. |
| `endDateTime`, `maxOccurrences` | Optional limits. |
| `timeZone` | IANA time zone, e.g. `'Europe/London'`. Defaults to UTC. |

Two stages: (1) user clicks **Execute** or code calls `runWorkflow`; the trigger is armed and the log shows when it will run. (2) The trigger starts the workflow when the time is reached. `'Once'` runs at `startDateTime` (immediately if passed). `'Recurring'`/`'Cron'` run at each occurrence until end time, max occurrences, or **Stop**.

> Schedules run only while the page is open; closing/reloading cancels them. For unattended schedules run the exported workflow on your server.

### Webhook trigger

`WebhookTrigger` starts a run when your app passes a webhook message to `triggerWebhook`. See webhook-trigger.md.

### Form input trigger

`FormInputTrigger` shows a form at run start and passes submitted values to the workflow.

| Setting | Description |
|---|---|
| `formTitle` | Title of the form dialog. |
| `fields` | Form fields: each has `name`, `type`, `label`, optionally `placeholder`, `defaultValue`, `required`, and `options` (choice fields). |

Field types: `'TextBox'`, `'TextArea'`, `'Number'`, `'Date'`, `'Password'`, `'Email'`, `'DropDown'`, `'CheckBoxes'`, `'RadioButton'`. Submitted values become the trigger's response (e.g. `$.nodes["expenseForm"].response.amount`). Canceling ends the run.

Choice fields (`'DropDown'`, `'CheckBoxes'`, `'RadioButton'`) require `options` as an array of `{ label, value }` where `label` is a string and `value` is a string, number, or boolean. Plain strings or `{ text, value }` objects give an `undefined` caption and an undefined submitted value. (Custom step field options are different: they use `{ text, value }`; see [custom-steps.md](custom-steps.md).)

```ts
{
    id: 'expenseForm', stepType: 'FormInputTrigger', label: 'Expense form', position: { x: 80, y: 200 },
    props: {
        formTitle: 'Expense request',
        fields: [
            { name: 'employee', type: 'TextBox', label: 'Employee', required: true },
            { name: 'amount', type: 'Number', label: 'Amount', required: true },
            { name: 'days', type: 'DropDown', label: 'Days', options: [{ label: '1 day', value: '1' }, { label: '3 days', value: '3' }] },
            { name: 'tags', type: 'CheckBoxes', label: 'Tags', options: [{ label: 'Travel', value: 'travel' }, { label: 'Meals', value: 'meals' }] },
            { name: 'priority', type: 'RadioButton', label: 'Priority', options: [{ label: 'Low', value: 'low' }, { label: 'High', value: 'high' }] }
        ]
    }
}
```

Read each value with `$.nodes["expenseForm"].response.<name>`, where `<name>` is the field `name`.

#### Submitted value types

| Field type | Submitted value |
|---|---|
| `TextBox`, `TextArea`, `Email`, `Password`, `Date` | String |
| `Number` | Number |
| `DropDown` | String (`String(value)`, even if the option value is numeric) |
| `CheckBoxes` | Array of strings |
| `RadioButton` | The selected option value |

#### Common mistakes

- Writing `options: ['A', 'B']`: use `{ label, value }` objects.
- Writing `{ text, value }` in form options: form fields use `label`, not `text`.
- Comparing a `DropDown` value numerically (`GreaterThan`): it is a string. Use a `Number` field, or convert it with a Set variable step whose `valueType` is `'Number'`.

## Actions

### Set variable

`SetVariable` creates named values for later steps.

| Setting | Description |
|---|---|
| `variables` | List of variables; each has `variableName`, `value`, `valueType` (`'Auto'`, `'String'`, `'Number'`, `'Boolean'`, `'Json'`). To calculate, set `isMathOperation` to `true` and provide `firstValue`, `operator`, `secondValue`. |

Variables become the step's response; e.g. variable `status` on step `setStatus` is read with `{{$.nodes["setStatus"].response.status}}`.

### Filter

`Filter` keeps list items matching conditions; response is the filtered list.

| Setting | Description |
|---|---|
| `itemsPath` | Expression for the list, e.g. `$.nodes["getOrders"].response.body.items`. |
| `conditions` | [Condition rules](#condition-rules) tested per item. Refer to the item with `$.loop.currentItem`. |
| `conditionLogic` | `'AND'` (all rules) or `'OR'` (any rule). |

### Sort

`Sort` orders list items by one field; response is the sorted list.

| Setting | Description |
|---|---|
| `itemsPath` | Expression for the list. |
| `sortBy` | Item field name to sort by. |
| `sortDirection` | `'Ascending'` or `'Descending'`. |

### API request

`ApiRequest` sends an HTTP request from the browser.

| Setting | Description |
|---|---|
| `method` | `'GET'`, `'POST'`, `'PUT'`, `'PATCH'`, `'DELETE'`. |
| `url` | Request URL; must use `http` or `https`. |
| `queryParams` | List of `{ key, value }` pairs (**Query Parameters**). |
| `headers` | List of `{ key, value }` pairs. Credential headers can also be added at run time in the `beforeRequestSend` event (host-integration.md, "Intercept requests"). |
| `bodyType`, `body` | Body kind `'Json'`, `'Text'`, `'Expression'` and body. `GET`/`DELETE` send no body. |
| `authRef` | Credential name (**Auth Reference**); only the name is saved, never a secret. |

Response contains `status`, `statusText`, `headers`, `body`. A non-2xx status fails the step.

> Requests use Fetch `credentials: 'omit'` (no cookies/HTTP auth), but explicitly configured headers such as `Authorization` are sent. The target server must allow CORS.

## Flow

### Delay

`Delay` pauses the run.

| Setting | Description |
|---|---|
| `delayType` | `'Fixed'` (duration), `'Until'` (date/time), `'Dynamic'` (only when conditions match). |
| `duration`, `timeUnit` | For `'Fixed'`: duration and unit `'Seconds'`, `'Minutes'`, `'Hours'`, `'Days'`. |
| `untilDateTime`, `timeZone` | For `'Until'`: date/time and IANA zone. |
| `dynamicCondition`, `dynamicConditionLogic`, `dynamicDuration`, `dynamicTimeUnit` | For `'Dynamic'`: condition rules and the duration applied when they match. |

> When `executionSettings.stepDelay` is `0`, Delay steps complete without waiting (see execution.md, "Execution speed").

### Condition

`Condition` evaluates [condition rules](#condition-rules) and continues from `true` or `false`.

| Setting | Description |
|---|---|
| `conditions` | Rules to evaluate. |
| `conditionLogic` | `'AND'` (default) or `'OR'`. |

### Switch

`Switch` continues from the first branch whose condition matches; use instead of nested Conditions for >2 outcomes.

| Setting | Description |
|---|---|
| `branches` | List of `{ branchName, condition }`; each branch name becomes an output port. |
| `defaultBranch` | Port used when nothing matches. Defaults to `'default'`. |

### Loop

`Loop` runs steps connected to its `loop` port once per list item, then continues from `done`.

| Setting | Description |
|---|---|
| `itemsPath` | Expression for the list. A single value is a one-item list; a missing value runs zero times. |
| `maxIterations` | Maximum iterations (protects against long lists). |

| Expression | Description |
|---|---|
| `$.loop.currentItem` | Item of the current iteration. |
| `$.loop.index` | Zero-based position. |
| `$.loop.count` | Number of items. |
| `$.loop.all` | Whole list. |

> Loop body steps don't connect back to the Loop step; the body ends at its last step and the Loop starts the next iteration.

## Human

### Approve

`Approve` pauses until a reviewer approves or declines, then continues from `approved` or `declined`.

| Setting | Description |
|---|---|
| `reviewers` | List of `{ type, value }`; `type` is `'User'`, `'Role'`, `'Group'`, `'Email'`. |
| `requestMessage` | Message shown to the reviewer. |
| `requestFields` | List of `{ label, value }` (**Request Details**); values accept expressions. |

A built-in approval dialog shows the request details; the run continues from the port matching the decision.

### Notify

`Notify` sends a notification through your app; `channel` determines fields.

| Channel | Fields |
|---|---|
| `'Email'` | `to`, `cc`, `subject`, `message` |
| `'Sms'` | `phoneNumber`, `message` |
| `'Push'` | `deviceToken` or `userId`, `subject`, `message` |
| `'Teams'`, `'Slack'` | `channelId`, `mentionUsers`, `subject`, `message` |
| `'Webhook'` | `webhookUrl`, `method` (`'POST'` or `'PUT'`), `headers`, `body`, `message` |
| `'Custom'` | `target`, `subject`, `message` |

The designer doesn't send notifications itself: handle the `notificationRequested` event; with no handler, Notify steps fail (host-integration.md, "Notifications").

## AI

`AI` sends a prompt to an AI provider and passes the answer on. Settings shown depend on `executionSettings.aiConnectionMode` (see security.md, "AI connection mode").

| Setting | Displayed as | Description |
|---|---|---|
| `serverUrl` | **Server URL** | Your backend endpoint that calls the provider. Shown when `aiConnectionMode` is `'Server'` (default). |
| `provider` | **Provider** | `'Gemini'`, `'OpenAI'`, `'Claude'`. Shown when `'Direct'`. |
| `model` | **Model** | Model name, e.g. `gemini-2.5-flash`. Shown when `'Direct'`. |
| `apiKey` | **API Key** | Provider key used by the browser. Shown when `'Direct'`. Never exported; development only. |
| `systemPrompt`, `prompt` | **System Prompt**, **Prompt** | Instructions and prompt; accept expressions. |
| `outputFormat` | **Output Format** | `'Text'`, `'Json'`, `'Markdown'`. |
| `responseFields` | **Desired Response Fields** | For `'Json'`: fields with `name`, `type`, `description`. |
| `memoryEnabled` | **Conversation Memory** | Remember recent prompts/answers from earlier runs (browser session storage; cleared when tab closes). |
| `memoryHistorySize` | **Memory History Size** | Pairs to remember, 1 to 50. Default `10`. |
| `timeoutSeconds` | **Timeout (seconds)** | Default `30`. |

## Output

### Formatter

`Formatter` converts data into readable output.

| Setting | Description |
|---|---|
| `inputSource` | `'PreviousStep'` (previous response) or `'ContextPath'` (value of `sourcePath`). |
| `sourcePath` | Expression for the data when `inputSource` is `'ContextPath'`. |
| `format` | `'Text'`, `'JSON'`, `'Markdown'`, `'Table'`. |

### End

`End` ends the current path; no output ports. The log shows its `endMessage` (accepts expressions).

## Custom

`Custom` hands work to your app through the `customStepRequested` event; configured values are in `args.step.props` with expressions resolved. See [custom-steps.md](custom-steps.md).

## Condition rules

Used by Condition, Filter, Switch, Delay.

| Property | Description |
|---|---|
| `field` | Value to test, usually an expression such as `{{$.previousStep.response.body.total}}`. |
| `valueType` | `'String'`, `'Number'`, `'Date'`, `'Boolean'`, `'Array'`. |
| `operator` | Comparison (below). |
| `value` | Value to compare with; not needed for `IsEmpty`, `IsNotEmpty`, `IsTrue`, `IsFalse`. |

| Operator | Matches when |
|---|---|
| `Equal`, `NotEqual` | Field is equal / not equal to value. |
| `Contains`, `NotContains` | Text contains / doesn't contain value. |
| `StartsWith`, `NotStartsWith` | Text starts / doesn't start with value. |
| `EndsWith`, `NotEndsWith` | Text ends / doesn't end with value. |
| `MatchesRegex`, `NotMatchesRegex` | Text matches / doesn't match the regex in value. |
| `IsEmpty`, `IsNotEmpty` | Field is empty / has a value. |
| `ArrayContains`, `ArrayNotContains` | List contains / doesn't contain value. |
| `LengthEqual`, `LengthNotEqual`, `LengthGreaterThan`, `LengthLessThan` | Length of text or list compares as named. |
| `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual` | Number compares as named. |
| `Before`, `BeforeOrEqual`, `After`, `AfterOrEqual` | Date earlier/later than value. |
| `IsTrue`, `IsFalse` | Boolean field is `true` / `false`. |

### Value types

Conditions are strictly typed; no value is converted. Each operator checks the real runtime type of the field and the value.

- Numeric operators (`GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`) and `Length*` operators need real numbers on the right-hand side. In JSON write `value: 5` with `valueType: 'Number'`, not `'5'`.
- Boolean rules use `true` or `false` (the strings `'true'` and `'false'` are also accepted).
- String operators (`Contains`, `StartsWith`, `EndsWith`, `MatchesRegex`, and their negations) need strings on both sides.
- `Equal` and `NotEqual` with `valueType` `'String'`, `'Number'`, or `'Array'` need both sides to be that type; `'3'` does not equal `3`.
- An expression that is the whole `field` or `value` (for example `{{$.nodes["form"].response.days}}`) keeps the source type. A `DropDown` choice is therefore a string: use `valueType: 'String'` and a string value, or collect the value with a `Number` field, or convert it with a Set variable step (`valueType: 'Number'`).
- A `CheckBoxes` value is an array: use `valueType: 'Array'` with `ArrayContains` or `ArrayNotContains`. Member matching is type-strict, so compare with strings.
- Date operators accept ISO date strings or `Date` values.
- Literal values (no `{{ }}` and no leading `$.`) stay as written.

| `valueType` | Operators | Field and value must be |
|---|---|---|
| `String` | `Equal`, `NotEqual`, `Contains`, `StartsWith`, `EndsWith`, `MatchesRegex`, `IsEmpty` and negations | Strings |
| `Number` | `Equal`, `NotEqual`, `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual` | Numbers |
| `Array` | `ArrayContains`, `ArrayNotContains`, `Equal`, `NotEqual`, `Length*` (value is a number) | Field is an array |
| `Boolean` | `IsTrue`, `IsFalse` | Booleans |
| `Date` | `Before`, `BeforeOrEqual`, `After`, `AfterOrEqual` | ISO strings or `Date` |

A mismatch fails the step at run time with `Condition type mismatch for <Operator>: expected <Type>, received <Type>.` (error code `CONDITION_TYPE_MISMATCH`, details `{ operator, expected, actual }`). An invalid value fails with `Condition validation failed for <Operator>: invalid <Type> value` (error code `CONDITION_INVALID_VALUE`).

```ts
conditions: [{ field: '{{$.nodes["expenseForm"].response.amount}}', valueType: 'Number', operator: 'GreaterThan', value: 1000 }]
```

## Related references

- [connections.md](connections.md)
- expressions.md
- [custom-steps.md](custom-steps.md)
- validation.md
