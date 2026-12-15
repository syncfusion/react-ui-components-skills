# Pages, Matrix, and Dynamic Panel

Use this reference when a Form Renderer schema needs wizard pages, matrix questions, or repeatable groups. Each remains part of the same schema root: field definitions are keyed in `properties`, while the rendered structure is described by `layout`.

## Wizard pages

Represent each step as a `page` node in `layout`. Page children reference fields in root `properties`; use `pageTitle` and `pageSubtitle` for page text. Set `settings.formType` to `"wizard"` for the paged form.

```json
{
  "version": "0.1.0",
  "properties": {
    "textBox": {
      "id": "textbox_1797061463235_282",
      "name": "textbox_207",
      "type": "string",
      "label": "Text Box",
      "widget": "textbox"
    },
    "textBox_535": {
      "id": "textbox_1797061465371_535",
      "name": "textbox_103",
      "type": "string",
      "label": "Text Box",
      "widget": "textbox"
    }
  },
  "layout": [
    {
      "type": "page",
      "id": "page_1797061460743_317",
      "name": "page_409",
      "pageTitle": "Page 1",
      "pageSubtitle": "",
      "children": [
        { "type": "field", "propertyId": "textBox" }
      ]
    },
    {
      "type": "page",
      "id": "page_1797061460743_468",
      "name": "page_874",
      "pageTitle": "Page 2",
      "pageSubtitle": "",
      "children": [
        { "type": "field", "propertyId": "textBox_535" }
      ]
    }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description",
    "formType": "wizard"
  }
}
```

Keep each page's fields in `properties`, not embedded in the page object. Every page child `propertyId` must match a property key.

## Matrix field

A matrix is a field definition with `type: "matrix"` and `widget: "matrix"`. Set `inputType` for the response control, use `matrixRows` for named row definitions and visible labels, and use `matrixOptions` for the shared column choices.

```json
{
  "version": "0.1.0",
  "properties": {
    "matrix": {
      "id": "matrix_1797061495342_887",
      "name": "matrix_192",
      "type": "matrix",
      "label": "Matrix",
      "widget": "matrix",
      "inputType": "radio",
      "matrixRows": [
        { "name": "row1", "label": "Row 1" },
        { "name": "row_2", "label": "Row 2" },
        { "name": "row_3", "label": "Row 3" }
      ],
      "matrixOptions": [
        "Column 1",
        "Column 2",
        "Column 3"
      ]
    }
  },
  "layout": [
    { "type": "field", "propertyId": "matrix" }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

The matrix is referenced like a field, using a regular `field` layout node. Keep row names unique within the matrix and ensure the `propertyId` matches its key in `properties`.

## Dynamic panel

A dynamic panel represents a repeatable set of fields. Define its property in `properties` with `type: "array"` and `widget: "dynamicPanel"`. In `layout`, add a node with `type: "dynamicPanel"` whose `propertyId` points to that property. Put the repeated fields in the node's `children`; each child field definition remains in root `properties`.

```json
{
  "version": "0.1.0",
  "properties": {
    "dynamicPanel": {
      "id": "dynamicPanel_1797061528622_276",
      "name": "dynamicPanel_109",
      "type": "array",
      "label": "Dynamic Panel",
      "widget": "dynamicPanel",
      "viewType": "list"
    },
    "emailAddress": {
      "id": "textbox_1797061544335_328",
      "name": "emailAddress",
      "type": "string",
      "label": "Email Address",
      "textboxType": "email",
      "required": true,
      "widget": "textbox"
    },
    "password": {
      "id": "textbox_1797061544335_66",
      "name": "password",
      "type": "string",
      "label": "Password",
      "textboxType": "password",
      "required": true,
      "minLength": 6,
      "widget": "textbox"
    },
    "rememberMe": {
      "id": "checkbox_1797061544335_714",
      "name": "remember",
      "type": "boolean",
      "label": "Remember Me",
      "widget": "checkbox"
    },
    "submit": {
      "id": "default-submit-button",
      "name": "defaultSubmit",
      "type": "button",
      "label": "Submit",
      "buttonType": "submit",
      "widget": "button"
    }
  },
  "layout": [
    {
      "type": "dynamicPanel",
      "propertyId": "dynamicPanel",
      "children": [
        { "type": "field", "propertyId": "emailAddress" },
        { "type": "field", "propertyId": "password" },
        { "type": "field", "propertyId": "rememberMe" }
      ]
    },
    { "type": "field", "propertyId": "submit" }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

In this example, the submit button is outside the repeated group so it is not part of each panel instance. Only place a field inside the dynamic panel's `children` when it belongs in every repeated item.

## Render the schema in React

Pass the complete schema to `FormRendererComponent`:

```tsx
<FormRendererComponent schema={schema} submit={onSubmit} />
```

Before rendering, verify that each page, matrix, and dynamic panel reference resolves to the corresponding schema property. For the general field inventory and standard layout containers, see [Form Schema](form-schema.md).
