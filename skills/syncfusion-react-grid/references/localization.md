# Localization & Globalization in React Grid

## Table of Contents
- [Overview](#overview)
- [Localization Setup](#localization-setup)
- [Culture Configuration](#culture-configuration)
- [Number Formatting](#number-formatting)
- [Date Formatting](#date-formatting)
- [Currency Formatting](#currency-formatting)
- [RTL Support](#rtl-support)
- [Custom Localization](#custom-localization)

## Overview

Syncfusion React Grid texts are localized through `L10n.load` and the `locale` property; number and date formatting follow the culture set with `setCulture` (CLDR data required for non-English cultures).

---

## Localization Setup

### Set Grid Locale

> `@syncfusion/ej2-base` has no exported `setLocale` function (`setLocale` is only an instance method of `L10n`). Translations are registered with `L10n.load({...})` and selected per grid with the `locale` property. English is built in; every other language needs `L10n.load` with a translation object (get ready-made files from the `ej2-locale` repo). Keys live under the `grid` and `pager` namespaces.

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-grids';
import { L10n } from '@syncfusion/ej2-base';
import deDELocalization from './locale.json'; // { "de-DE": { "grid": {...}, "pager": {...} } }
// (TypeScript needs "resolveJsonModule": true in tsconfig.json)

L10n.load(deDELocalization);

<GridComponent
  dataSource={data}
  locale='de-DE'
>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
  </ColumnsDirective>
</GridComponent>
```

Each grid has its own `locale`, so two grids on one page can use different languages (load both translations). To switch language at runtime, change the `locale` property (`gridRef.current.locale = 'fr-FR'`).

Common keys: `grid`: `EmptyRecord`, `GroupDropArea`, `UnGroup`, `Add/Edit/Delete/Update/Cancel/Save`, `ConfirmDelete`, `CancelEdit`, `BatchSaveConfirm`, `BatchSaveLostChanges`, `EditFormTitle`, `AddFormTitle`, `FilterButton/ClearButton`, `StartsWith/EndsWith/Contains/Equal/...`, `SelectAll`, `Blanks`, `SortAtoZ/SortZtoA`, `Columnchooser`, `ChooseColumns`, `Search`, `Print`, `Pdfexport/Excelexport/Csvexport`, `Copy`, `Group/Ungroup`, `AutoFit/AutoFitAll`, `Expanded/Collapsed`, ARIA texts (`FilterMenuDialogARIA`, `ColumnMenuDescription`, `GroupDescription`, `SortDescription`...). `pager`: `currentPageInfo` (`{0} of {1} pages`), `totalItemsInfo` (`({0} items)`), `firstPageTooltip`, `lastPageTooltip`, `nextPageTooltip`, `previousPageTooltip`, `nextPagerTooltip`, `previousPagerTooltip`, `pagerDropDown`.

### Available Locales

```tsx
// Common locales
const locales = [
  'en',      // English
  'de',      // German
  'fr',      // French
  'es',      // Spanish
  'it',      // Italian
  'pt-BR',   // Portuguese (Brazil)
  'ja',      // Japanese
  'zh',      // Chinese Simplified
  'zh-TW',   // Chinese Traditional
  'ko',      // Korean
  'ru',      // Russian
  'ar',      // Arabic
  'he',      // Hebrew
  'fa',      // Farsi
  'hi',      // Hindi
  'vi',      // Vietnamese
  'th',      // Thai
  'tr',      // Turkish
  'pl',      // Polish
  'nl',      // Dutch
];

const handleLocaleChange = (locale) => {
  gridRef.current.locale = locale;  // translation must already be loaded via L10n.load
};
```

---

## Culture Configuration

### Date Culture Settings

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Page } from '@syncfusion/ej2-react-grids';
import { setCulture, setCurrencyCode, loadCldr } from '@syncfusion/ej2-base';

// Non-English cultures need CLDR JSON loaded first (ca-gregorian, numbers, currencies, timeZoneNames, numberingSystems)
// loadCldr(caGregorian, numbers, currencies, timeZoneNames, numberingSystems);
// setCurrencyCode('EUR');  // currency symbol for 'C' formats
// setCulture only affects number/date formatting; it does NOT translate grid text (use L10n.load + locale)
setCulture('de-DE');  // German - Germany
setCulture('en-US');  // English - United States
setCulture('ja-JP');  // Japanese - Japan
setCulture('zh-CN');  // Chinese - China

<GridComponent
  dataSource={data}
  locale='de-DE'
>
  <ColumnsDirective>
    <ColumnDirective
      field='OrderDate'
      headerText='Order Date'
      type='date'
      format='dd/MM/yyyy'  // German format
    />
  </ColumnsDirective>
  <Inject services={[Page]} />
</GridComponent>
```

### Browser Locale Auto-Detection

```tsx
// Translations for the detected locale must be registered with L10n.load, and CLDR data with loadCldr
function GridWithAutoCulture() {
  const browserLocale = navigator.language;  // e.g., 'en-US'
  
  return (
    <GridComponent dataSource={data} locale={browserLocale}>
      <ColumnsDirective>
        <ColumnDirective field='OrderDate' type='date' format='short' />
      </ColumnsDirective>
    </GridComponent>
  );
}
```

---

## Number Formatting

### Automatic Culture-Based Formatting

```tsx
// German (de-DE): Uses comma as decimal separator
// En-US: Uses period as decimal separator

<ColumnDirective
  field='Freight'
  headerText='Freight'
  type='number'
  format='N2'  // 2 decimal places
/>

// Results:
// de-DE: 1.234,56 EUR
// en-US: 1,234.56 USD
// fr-FR: 1 234,56 €
```

### Number Format Examples

```tsx
<GridComponent locale='de-DE'>
  <ColumnsDirective>
    {/* Percentage */}
    <ColumnDirective
      field='Discount'
      type='number'
      format='P2'  // 15,50% (German format)
    />
    
    {/* Currency */}
    <ColumnDirective
      field='Freight'
      type='number'
      format='C2'  // €1.234,56 (German format)
    />
    
    {/* Large numbers */}
    <ColumnDirective
      field='Amount'
      type='number'
      format='N0'  // 1.234.567 (German thousands separator)
    />
  </ColumnsDirective>
</GridComponent>
```

---

## Date Formatting

### Culture-Aware Date Formats

```tsx
// Different formats by culture
<GridComponent locale='en-US'>
  <ColumnDirective field='OrderDate' type='date' format='short' />
  {/* Result: 3/15/2023 */}
</GridComponent>

<GridComponent locale='de-DE'>
  <ColumnDirective field='OrderDate' type='date' format='short' />
  {/* Result: 15.03.2023 */}
</GridComponent>

<GridComponent locale='ja-JP'>
  <ColumnDirective field='OrderDate' type='date' format='short' />
  {/* Result: 2023/3/15 */}
</GridComponent>
```

### Date Format Codes

```tsx
<GridComponent>
  <ColumnsDirective>
    <ColumnDirective 
      field='OrderDate' 
      type='date' 
      format='yMd'  // Combined format code
    />
    <ColumnDirective 
      field='OrderDate' 
      type='date' 
      format='MMM/dd/yyyy'  // Custom pattern
    />
    <ColumnDirective 
      field='OrderDate' 
      type='datetime' 
      format='MM/dd/yyyy hh:mm a'  // Date + time
    />
  </ColumnsDirective>
</GridComponent>
```

### Date Picker Locale

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Edit } from '@syncfusion/ej2-react-grids';

<GridComponent
  dataSource={data}
  locale='de-DE'
  editSettings={{ mode: 'Dialog' }}
>
  <ColumnsDirective>
    <ColumnDirective
      field='OrderDate'
      headerText='Order Date'
      type='date'
      edit={{
        params: {
          locale: 'de-DE'  // DatePicker uses German locale
        }
      }}
    />
  </ColumnsDirective>
  <Inject services={[Edit]} />
</GridComponent>
```

---

## Currency Formatting

### Automatic Currency by Locale

```tsx
// Format as currency with automatic symbol
<ColumnDirective
  field='Freight'
  type='number'
  format='C2'  // Currency with 2 decimals
/>

// Results by locale:
// en-US: $1,234.56
// de-DE: 1.234,56 €
// fr-FR: 1 234,56 €
// ja-JP: ¥1234
// en-GB: £1,234.56 (with setCurrencyCode('GBP'); the code is global, not per locale)
```

### Custom Currency Format

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Page } from '@syncfusion/ej2-react-grids';

function GridWithCurrency() {
  const userCurrency = 'EUR';  // 'USD', 'EUR', 'GBP', etc.

  const currencyFormat = (value) => {
    return new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: userCurrency,
      minimumFractionDigits: 2
    }).format(value);
  };

  return (
    <GridComponent dataSource={data}>
      <ColumnsDirective>
        <ColumnDirective
          field='Freight'
          headerText='Freight'
          template={(props) => currencyFormat(props.Freight)}
        />
      </ColumnsDirective>
      <Inject services={[Page]} />
    </GridComponent>
  );
}
```

---

## RTL Support

### Enable Right-to-Left Layout

```tsx
import { enableRtl } from '@syncfusion/ej2-base';

// Enable RTL globally
enableRtl(true);

<GridComponent
  dataSource={data}
  locale='ar'  // Arabic
  enableRtl={true}
>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='معرّف الطلب' width='100' />
    <ColumnDirective field='CustomerID' headerText='معرّف العميل' width='120' />
  </ColumnsDirective>
</GridComponent>
```

### Conditional RTL

```tsx
import React, { useState } from 'react';
import { enableRtl } from '@syncfusion/ej2-base';

function GridWithRTLToggle() {
  const [isRTL, setIsRTL] = useState(false);

  const toggleRTL = () => {
    enableRtl(!isRTL);
    setIsRTL(!isRTL);
  };

  return (
    <div>
      <button onClick={toggleRTL}>
        {isRTL ? 'LTR' : 'RTL'}
      </button>

      <GridComponent
        dataSource={data}
        enableRtl={isRTL}
        locale={isRTL ? 'ar' : 'en'}
      >
        {/* columns */}
      </GridComponent>
    </div>
  );
}

export default GridWithRTLToggle;
```

The `enableRtl` property adds the `e-rtl` class to the grid; the Syncfusion theme CSS handles the mirrored layout, so custom RTL CSS is normally unnecessary. `enableRtl(status)` from `@syncfusion/ej2-base` sets the global default for components created afterwards.

---

## Custom Localization

### Override Default Messages

```tsx
import { GridComponent } from '@syncfusion/ej2-react-grids';
import { L10n } from '@syncfusion/ej2-base';

// Define custom locale strings
L10n.load({
  'de': {
    'grid': {
      'EmptyRecord': 'Keine Datensätze gefunden',
      'BatchSaveConfirm': 'Möchten Sie die Änderungen speichern?',
      'ConfirmDelete': 'Datensatz wirklich löschen?'
    },
    'pager': {
      'currentPageInfo': '{0} von {1} Seiten',
      'totalItemsInfo': '({0} Elemente)'
    }
  }
});

<GridComponent dataSource={data} locale='de'>
  {/* columns */}
</GridComponent>
```

### Custom Messages Examples

```tsx
L10n.load({
  'en': {
    'grid': {
      // Empty grid
      'EmptyRecord': 'No records to display',

      // Sorting
      'SortAscending': 'Sort Ascending',
      'SortDescending': 'Sort Descending',

      // Editing
      'EditOperationAlert': 'No records selected for edit operation',
      'DeleteOperationAlert': 'No records selected for delete operation',
      'SaveButton': 'Save',
      'CancelButton': 'Cancel',

      // Grouping
      'GroupDropArea': 'Drag a column header here to group its column',

      // Toolbar export items (note the lower-case second word)
      'Excelexport': 'Excel Export',
      'Pdfexport': 'PDF Export',
      'Csvexport': 'CSV Export'
    },
    'pager': {
      'currentPageInfo': '{0} of {1} pages',
      'totalItemsInfo': '({0} items)'
    }
  }
});
```

### Language Switcher

```tsx
import React, { useState } from 'react';
// L10n.load(...) each language once at module level

function GridWithLanguageSelector() {
  const [language, setLanguage] = useState('en');

  const handleLanguageChange = (newLanguage) => {
    setLanguage(newLanguage);
  };

  const languages = {
    'en': 'English',
    'de': 'Deutsch',
    'fr': 'Français',
    'es': 'Español',
    'ja': '日本語',
    'ar': 'العربية'
  };

  return (
    <div>
      <select 
        value={language} 
        onChange={(e) => handleLanguageChange(e.target.value)}
      >
        {Object.entries(languages).map(([code, name]) => (
          <option key={code} value={code}>{name}</option>
        ))}
      </select>

      <GridComponent dataSource={data} locale={language}>
        {/* columns */}
      </GridComponent>
    </div>
  );
}

export default GridWithLanguageSelector;
```

---

## Best Practices

1. **Use locale codes** (en-US, de-DE, etc.)
2. **Set culture early** in application
3. **Test all locales** with real data
4. **Use format codes** for automatic locale formatting
5. **Provide language switcher** if needed
6. **Support RTL languages** properly
7. **Test with special characters** in each locale
8. **Document locale support** for users
9. **Use browser locale** as default
10. **Cache locale settings** in user preferences
