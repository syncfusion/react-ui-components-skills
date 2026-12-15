# DatePicker: Search Navigation

Search navigation lets users type a date into the DatePicker input and have the calendar jump to that date. The popup opens while the user types. Once the typed text parses as a valid date, the calendar navigates to it and highlights the day. The `value` does not change until the user commits the date.

## Table of Contents

- [Enable Search Navigation](#enable-search-navigation)
- [Properties](#properties)
- [Events](#events)
- [How the Typed Text Is Parsed](#how-the-typed-text-is-parsed)
- [Out of Range Dates](#out-of-range-dates)
- [Keyboard Behaviour](#keyboard-behaviour)
- [Cancel or Track Navigation](#cancel-or-track-navigation)
- [When the Feature Has No Effect](#when-the-feature-has-no-effect)
- [Troubleshooting](#troubleshooting)

---

## Enable Search Navigation

```tsx
import { DatePickerComponent } from '@syncfusion/ej2-react-calendars';

function App() {
  return (
    <DatePickerComponent
      format="dd/MM/yyyy"
      placeholder="Type a date"
      enableSearchNavigation={true}
    />
  );
}

export default App;
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `enableSearchNavigation` | `boolean` | `false` | Opens the popup on typing and navigates to a valid typed date. |
| `searchNavigationDelay` | `number` | `200` | Milliseconds between the last keystroke and the navigation. Values outside 0 to 5000 are clamped to that range. Use `0` to navigate on every keystroke. |

```tsx
<DatePickerComponent
  enableSearchNavigation={true}
  searchNavigationDelay={300}
/>
```

## Events

| Event | Args | When |
|---|---|---|
| `searchNavigating` | `searchNavigatingEventArgs` | Before the calendar navigates. Set `cancel = true` to stop it. |
| `searchNavigated` | `searchNavigatedEventArgs` | After the calendar has navigated. |

`searchNavigatingEventArgs`:

| Field | Type | Description |
|---|---|---|
| `inputText` | `string` | Text in the input that was parsed. |
| `parsedDate` | `Date` | Date parsed from the input text. |
| `previousViewDate` | `Date` | Date of the view shown before navigation. |
| `targetViewDate` | `Date` | Date the calendar navigates to. For an out of range date this is the `min` or `max` boundary. |
| `cancel` | `boolean` | Set to `true` to prevent the navigation. |

`searchNavigatedEventArgs`:

| Field | Type | Description |
|---|---|---|
| `inputText` | `string` | Text in the input that was parsed. |
| `navigatedDate` | `Date` | Date the calendar navigated to. |
| `view` | `string` | Calendar view after navigation. |

Order of events for a navigation: `searchNavigating`, then `searchNavigated` (only if the navigation was not cancelled).

```tsx
<DatePickerComponent
  enableSearchNavigation={true}
  searchNavigating={(args: any) => {
    if (args.parsedDate.getFullYear() < 2000) {
      args.cancel = true; // keep the calendar where it is
    }
  }}
  searchNavigated={(args: any) => {
    console.log('Navigated to', args.navigatedDate, 'in', args.view, 'view');
  }}
/>
```

## How the Typed Text Is Parsed

- The text is parsed with `format` first, then with each entry of `inputFormats` in order.
- A typed date is valid only when it parses fully. Partial or invalid text keeps the current view.
- A two-digit year is not accepted when the format uses `yyyy`. Type all four digits.
- Parsing uses the culture of `locale`.

## Out of Range Dates

- A date before `min` navigates to the `min` month. A date after `max` navigates to the `max` month.
- In both cases `targetViewDate` is the boundary, and `parsedDate` is the date the user typed.
- The typed date is previewed with the disabled style when it is disabled.

## Keyboard Behaviour

- Typing opens the popup without moving focus out of the input.
- Down Arrow moves focus into the calendar grid on the previewed date.
- Enter commits the typed date and closes the popup.
- Escape reverts the typed text to the committed value and closes the popup.

## Cancel or Track Navigation

```tsx
<DatePickerComponent
  enableSearchNavigation={true}
  searchNavigating={(args: any) => {
    // Block dates in the past
    if (args.parsedDate < new Date()) {
      args.cancel = true;
    }
  }}
  searchNavigated={(args: any) => {
    // Example: log the navigation for analytics
    console.log('Search navigated:', args.inputText, args.navigatedDate);
  }}
/>
```

## When the Feature Has No Effect

The feature is inactive when:
- `disabled` or `readonly` is set.
- `allowEdit` is `false`.
- The Islamic calendar mode is used.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| Typing does not move the calendar | `enableSearchNavigation` not set | Set `enableSearchNavigation={true}` |
| Calendar does not move until typing stops | Debounce still running | Lower `searchNavigationDelay` (use `0` for immediate) |
| Year 2020 typed as `20` does not navigate | Two-digit year with a `yyyy` format | Type the full four-digit year |
| Navigation blocked | `searchNavigating` set `cancel` to `true` | Check the handler logic |
| Value not updated while typing | Expected behaviour | Value changes only on commit (Enter or blur) |
