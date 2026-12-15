# DateTimePicker: Date and Time Search Navigation

Search navigation lets users type a date, or a date and time, into the DateTimePicker input and have the calendar jump to that date. The popup opens while the user types. Once the typed text parses as a valid date, the calendar navigates to it and highlights the day. The `value` and the time list do not change until the user commits.

## Table of Contents

- [Enable Search Navigation](#enable-search-navigation)
- [Properties](#properties)
- [Events](#events)
- [Typed Date and Time Rules](#typed-date-and-time-rules)
- [Out of Range Dates](#out-of-range-dates)
- [Keyboard Behaviour](#keyboard-behaviour)
- [Cancel or Track Navigation](#cancel-or-track-navigation)
- [When the Feature Has No Effect](#when-the-feature-has-no-effect)
- [Troubleshooting](#troubleshooting)

---

## Enable Search Navigation

```tsx
import { DateTimePickerComponent } from '@syncfusion/ej2-react-calendars';

function App() {
  return (
    <DateTimePickerComponent
      format="dd/MM/yyyy hh:mm a"
      placeholder="Type a date and time"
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
| `searchNavigationDelay` | `number` | `200` | Milliseconds between the last keystroke and the navigation. Values outside 0 to 5000 are clamped. Use `0` for immediate navigation. |

```tsx
<DateTimePickerComponent
  enableSearchNavigation={true}
  searchNavigationDelay={300}
/>
```

## Events

| Event | Args | When |
|---|---|---|
| `searchNavigating` | `searchNavigatingEventArgs` | Before the calendar navigates. Set `cancel = true` to stop it. |
| `searchNavigated` | `searchNavigatedEventArgs` | After the calendar has navigated. |

The args are the same as for DatePicker: `inputText`, `parsedDate`, `previousViewDate`, `targetViewDate` and `cancel` for `searchNavigating`; `inputText`, `navigatedDate` and `view` for `searchNavigated`. See [datepicker-search-navigation.md](datepicker-search-navigation.md#events).

```tsx
<DateTimePickerComponent
  enableSearchNavigation={true}
  searchNavigating={(args: any) => {
    console.log('Typed:', args.inputText, 'parsed as', args.parsedDate);
  }}
  searchNavigated={(args: any) => {
    console.log('Calendar now at', args.navigatedDate);
  }}
/>
```

## Typed Date and Time Rules

- The text is parsed with `format` first, then with each entry of `inputFormats` in order.
- A date typed **with** a time navigates to that date. The time is kept as the committed time.
- A date typed **without** a time navigates to that date. The committed time is kept, and the value is merged with it on commit.
- A date followed by a time that is still being typed navigates using the date in front of the time.
- A time typed without a date does not navigate.
- A two-digit year with a `yyyy` format does not navigate. A time typed without separators needs a four-digit year.
- Parsing uses the culture of `locale`.

## Out of Range Dates

- A date before `min` navigates to the `min` month. A date after `max` navigates to the `max` month.
- `targetViewDate` is the boundary. `parsedDate` is the date the user typed.
- A disabled typed date is previewed with the disabled style.

## Keyboard Behaviour

- Typing opens the popup without moving focus out of the input.
- Down Arrow moves focus into the calendar grid on the previewed date.
- Enter commits the typed date and time and closes the popup. A date typed without a time commits with the committed time.
- Escape reverts the typed text to the committed value, keeps the value, and closes the popup.

## Cancel or Track Navigation

```tsx
<DateTimePickerComponent
  enableSearchNavigation={true}
  searchNavigating={(args: any) => {
    // Block dates after a cut-off
    if (args.parsedDate > new Date(2030, 0, 1)) {
      args.cancel = true;
    }
  }}
/>
```

## When the Feature Has No Effect

The feature is inactive when:
- `disabled` or `readonly` is set.
- `allowEdit` is `false`.
- The Islamic calendar mode is used.

When it is off, the DateTimePicker behaves as before.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| Typing a time does not navigate | Time typed without a date | Type the date first |
| Two-digit year does not navigate | `yyyy` format needs four digits | Type the full year |
| Time changes when typing a date | Expected: the committed time is kept | Commit with Enter to apply the time you want |
| Calendar does not move on typing | `enableSearchNavigation` not set | Set `enableSearchNavigation={true}` |
