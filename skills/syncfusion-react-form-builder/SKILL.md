---
name: syncfusion-react-form-builder
description: Comprehensive guide to implementing, configuring, and customizing Syncfusion React Form Builder forms. Use when creating a Vite React form designer, loading an initial schema, configuring Form Builder props, choosing toolbox fields, defining templates, editing field properties inline, using AI-assisted authoring or wizard paging, previewing JSON, importing or exporting complete schemas, or preparing a schema for Form Renderer. Read the schema references for matrix and dynamic panel components, validation, conditions, expressions, dependent dropdowns, dynamic ranges, remote data, and Data Grid fields.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
---

# Syncfusion React Form Builder

Use this skill when a user needs to create, troubleshoot, or extend an editable React form with the Syncfusion Form Builder. The Form Builder is a visual designer that produces a schema-driven form definition: users can drag fields onto a canvas, configure them in the property panel, preview the result, and export the schema for use with Form Renderer.

## When to use this skill

Use this skill when the user needs to:

- create a Vite React app and install the Syncfusion Form Builder package
- render a visual form designer with a toolbox, canvas, property panel, code view, and preview
- load an initial form through the `schema` property
- define fields in `properties`, arrange them in `layout`, and set form-wide `settings`
- configure Form Builder properties such as export, preview, persistence, RTL, mode, templates, and toolbox items
- choose fields from Basic, Advanced, and Layout toolbox categories
- customize field properties, add or hide property-panel entries, and refresh the designer
- enable injectable AI-assisted form creation or inline editing of field text
- create wizard-style, multi-page forms and position the design toolbar on the canvas
- define custom toolbox templates and synchronize template values with `setFieldValue`
- handle field drag-start, drag-over, drop, and property-changed events
- review, copy, import a complete schema (including optional file upload), or export a generated JSON schema
- define matrix fields and repeatable dynamic panel groups in a schema
- prepare schemas containing validation, conditions, expressions, dependent dropdowns, dynamic ranges, remote data, or Data Grid fields

This skill is for designing and editing forms. Use the React Form Renderer skill when the primary task is rendering a finished schema for end users, handling submitted values, or configuring renderer form actions.

## Documentation and Navigation Guide

### Component API and Events
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- All Form Builder properties, types, and defaults
- Simple and Developer modes
- `schema`, export, preview, persistence, RTL, templates, and toolbox configuration

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Vite and React setup with CSS theme imports
- Basic Form Builder usage
- Binding the form schema to the component
- Minimal working example for authoring a form

### Schema and Initial Form Setup
📄 **Read first:** [references/form-schema.md](references/form-schema.md)
- The `schema` property and root schema structure
- Field definitions in `properties` and rendering order in `layout`
- Form settings, supported widgets, and layout containers
- Matching each requested field to its documented `widget` and `type`
- Matrix fields and dynamic panel layout/schema relationships

When a customer asks for a React Form Builder with an initial form, create the Vite and React component setup from `references/getting-started.md`, then define the initial `schema` using `references/form-schema.md`. Read the following references when the requested schema needs the corresponding behavior:

- **Validation rules:** [references/validations.md](references/validations.md)
- **Conditional behavior:** [references/conditions.md](references/conditions.md)
- **Calculated values:** [references/expressions.md](references/expressions.md)
- **Dependent dropdowns:** [references/dependent-dropdown.md](references/dependent-dropdown.md)
- **Dynamic numeric/date/time bounds:** [references/min-max-range.md](references/min-max-range.md)
- **Remote dropdown, multiselect, or checkbox-group data:** [references/remote-data-binding-in-components.md](references/remote-data-binding-in-components.md)
- **Data Grid fields and data sources:** [references/data-grid-features.md](references/data-grid-features.md)
- **Matrix and repeatable dynamic panels:** [references/matrix-and-dynamic-panel.md](references/matrix-and-dynamic-panel.md)

### Field Components Panel
📄 **Read:** [references/field-components-panel.md](references/field-components-panel.md)
- Fields and Templates tabs
- Basic, Advanced, and Layout categories
- Matrix and Dynamic Panel toolbox components
- Search/filter behavior and toolbox customizations
- Custom template libraries and `formTemplates`

### Interactive Authoring and Design
📄 **Read:** [references/interactive-design-features.md](references/interactive-design-features.md)
- Injectable `AIAssistance` module, `aiAssistantSettings`, and `aiAssistantPromptRequest`
- Injectable `InlineEditing` module and `enableInlineEditing` for canvas text such as labels and descriptions
- Wizard paging: page layout nodes, page titles/subtitles, add-page, navigation, collapse/expand, and progress-bar placement
- Wizard thank-you page and restart-button settings
- `designToolbarSettings` orientation and supported canvas positions
- Complete-schema import and the optional `enableFileUploadImport` setting

### Property Panel
📄 **Read:** [references/property-panel.md](references/property-panel.md)
- When the panel appears for selected fields
- Display, Validation, Conditions, Layout, and Data tabs
- `setProperty` and `getProperty` patterns
- Auto-save and property refresh behaviors

### Preview and JSON
📄 **Read:** [references/preview-tab.md](references/preview-tab.md)
- Preview tab workflow
- Disabling preview with `enablePreview`
- JSON schema review and copy actions

### Templates
📄 **Read:** [references/templates.md](references/templates.md)
- Defining custom toolbox templates with `toolboxItems`
- Using `templateId` during export
- Mapping third-party components to the schema

### Form Settings
📄 **Read:** [references/form-settings.md](references/form-settings.md)
- Global form title and width
- Layout-level settings like Hide Label, Size, and Float Label Type
- Applying form-wide configuration without affecting individual fields

### Export and Import
📄 **Read:** [references/export-import.md](references/export-import.md)
- Exporting the schema for Form Renderer reuse
- Importing an existing schema back into Form Builder
- Importing a complete schema and enabling file upload with `enableFileUploadImport`
- Disabling export with `allowExport`

## Quick Start

1. Install the package:

```bash
npm install @syncfusion/ej2-react-form-builder @syncfusion/ej2-material3-theme
```

2. Import the component and bind an initial schema:

```tsx
import { FormBuilderComponent } from '@syncfusion/ej2-react-form-builder';
import '@syncfusion/ej2-material3-theme/styles/material3.css';

const formSchema = {
  version: '0.1.0',
  properties: {
    emailAddress: {
      id: 'textbox_1785491685456_167',
      name: 'emailAddress',
      type: 'string',
      label: 'Email Address',
      textboxType: 'email',
      required: true,
      placeholder: 'Enter your email',
      widget: 'textbox'
    }
  },
  layout: [{ type: 'field', propertyId: 'emailAddress' }],
  settings: { name: 'Untitled Form' }
};

export default function App() {
  return <FormBuilderComponent schema={formSchema} />;
}
```

3. Start the Vite application with `npm run dev`, then use the toolbox and property panel to edit the form. Read [references/getting-started.md](references/getting-started.md) for project creation, theme setup, and the complete initial setup.

## Common Patterns

### Customizing the toolbox
Use `toolboxCategories` to control which field types appear in the toolbox and in which category they are grouped.

```tsx
import { FormBuilderComponent } from '@syncfusion/ej2-react-form-builder';
import { ComponentCategory, FormWidgetType } from '@syncfusion/ej2-form-builder';

const toolboxCategories = [
  {
    category: ComponentCategory.Basic,
    items: [FormWidgetType.Textbox, FormWidgetType.Textarea]
  },
  {
    category: ComponentCategory.Advanced,
    items: [FormWidgetType.Date, FormWidgetType.DateRange]
  }
];
```

### Adding a property dynamically
Use `setProperty` to add a custom property to a widget and `refresh()` to update the panel.

```ts
formBuilderRef.current?.setProperty(FormWidgetType.Textarea, {
  key: 'enableRtl',
  label: 'Enable RTL',
  type: 'boolean',
  default: false
});
```

### Registering a custom template
Define a third-party custom control in `toolboxItems` and call `setFieldValue` when the value changes.

```ts
<FormBuilderComponent
  toolboxItems={[{ type: FormWidgetType.Textbox, template: inputTemplate }]}
/>;
```

### Using preview and JSON output
Switch to the Preview tab to validate layout and interactions, then open the JSON tab to inspect the exported schema and copy it for use in Form Renderer.

## Common patterns

- Keep every field in `properties` and reference it from `layout` using its `propertyId`.
- Matrix fields are property definitions with ordinary field layout nodes; dynamic panels use a `dynamicPanel` layout node whose child fields reference root `properties`.
- Wizard pages are `page` nodes in `layout`; retain `settings.formType: "wizard"` and keep each page's child references valid.
- Give each field a stable unique `name` and `id`; use the documented `id` and `name` references for conditions, expressions, and dependent data.
- Match each requested field's `widget` and `type` to the supported schema inventory in [references/form-schema.md](references/form-schema.md).
- Use `toolboxCategories` or `toolboxItems` to control the fields available in the visual toolbox.
- Use `formTemplates` for reusable complete schemas and custom toolbox templates for third-party controls.
- Validate the form in Preview, inspect the JSON tab, and export only after the schema and layout are correct.
- Use the API event payloads for designer interaction state; use Form Renderer events for runtime values and submission behavior.

## Implementation checklist

When building or fixing a Form Builder form, confirm:

- the React package and theme are installed and `FormBuilderComponent` is imported
- the `schema` value is an object, JSON string, or supported schema instance
- every field has a unique `name`, stable `id`, supported `widget`, and matching `type`
- every `layout` field node references a valid `propertyId`
- matrix rows/columns, dynamic panel children, and page children use the schema shapes documented in their references
- wizard page schemas preserve `settings.formType: "wizard"`
- layout containers remain in `layout`, while their child fields remain in `properties`
- validation, conditions, expressions, ranges, and data sources use the documented reference shape
- custom templates update Form Builder state with `setFieldValue`
- optional feature modules are injected and their settings/events are configured when AI assistance or inline editing is requested
- schema import uses the complete form definition; enable `enableFileUploadImport` only when file-based import is needed
- `designToolbarSettings` matches the requested orientation and canvas position
- preview and export are enabled or disabled according to the requested workflow
- custom component refs use the documented React `useRef` pattern

## Typical workflows

- Start by creating the base schema and loading it into the builder.
- Use toolbox categories and predefined templates to structure the form design.
- Edit field properties in the right pane for validation, layout, and display behavior.
- Validate the final form in Preview before exporting the schema.
- Reimport the schema later to continue editing or adjust a generated form.
