# Localization and Right-to-Left in React Emoji Picker

How to translate the texts of the Emoji Picker and render it from right to left.

## Table of Contents

- [Localization](#localization)
- [Locale keys](#locale-keys)
- [Right-to-left](#right-to-left)
- [Localized item names](#localized-item-names)

## Localization

The texts of the Emoji Picker can be translated to any culture. Load the translated texts for the `emojipicker` module with the
`L10n.load` method, and set the `locale` property to the culture.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import { L10n } from '@syncfusion/ej2-base';
import * as React from 'react';

// Loads the German texts of the Emoji Picker.
L10n.load({
    'de': {
        'emojipicker': {
            emojiPicker: 'Emoji-Auswahl',
            searchEmoji: 'Emoji suchen',
            noResultsFound: 'Keine Ergebnisse gefunden',
            recentlyUsed: 'Zuletzt verwendet',
            searchResults: 'Suchergebnisse',
            resultsFound: '{0} Ergebnisse gefunden',
            emojiCategories: 'Emoji-Kategorien',
            escToClose: 'Esc zum Schließen',
            other: 'Andere'
        }
    }
});

function App() {
    return (
        <EmojiPickerComponent locale='de'></EmojiPickerComponent>
    );
}

export default App;
```

## Locale keys

The following table lists the texts of the Emoji Picker and their default values in English.

| Locale key | Default text | Used for |
|---|---|---|
| `emojiPicker` | Emoji Picker | The accessible name of the button. |
| `searchEmoji` | Search emoji | The search box label and placeholder. |
| `noResultsFound` | No results found | The message shown when no item matches. |
| `recentlyUsed` | Recently Used | The name of the recent category. |
| `searchResults` | Search results | The name of the search results. |
| `resultsFound` | {0} results found | The result count that is announced to screen readers. `{0}` is the number of results. |
| `emojiCategories` | Emoji categories | The accessible name of the category toolbar. |
| `escToClose` | Esc to close | The hint in the footer of the popup. |
| `other` | Other | The category of items that have no `groupBy` value when other items have one. |

## Right-to-left

To render the Emoji Picker from right to left, set the `enableRtl` property to `true`. The <kbd>Left Arrow</kbd> and
<kbd>Right Arrow</kbd> keys are also reversed in the palette.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

<EmojiPickerComponent enableRtl={true}></EmojiPickerComponent>
```

## Localized item names

The names of the built-in categories and emojis are not localized. To show them in another language, provide your own items with
translated `name`, `keywords`, and `groupBy` values. See [emoji-items.md](emoji-items.md).
