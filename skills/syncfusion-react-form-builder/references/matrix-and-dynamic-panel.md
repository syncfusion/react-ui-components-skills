# Matrix and Dynamic Panel

Use this reference when a form needs a matrix question or a repeatable group of related fields. Both components are represented in the form schema, but their schema placement differs:

- A matrix is a field definition in `properties`, referenced by an ordinary `field` node in `layout`.
- A dynamic panel has a field definition in `properties` and a `dynamicPanel` container node in `layout`; its child field nodes define the fields repeated in each panel instance.

## Matrix

A matrix field uses `type: "matrix"` and `widget: "matrix"`. Set `inputType` for the response control, supply row objects in `matrixRows` (`name` and display `label`), and supply column labels in `matrixOptions`.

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
        {
          "name": "row1",
          "label": "Row 1"
        },
        {
          "name": "row_2",
          "label": "Row 2"
        },
        {
          "name": "row_3",
          "label": "Row 3"
        }
      ],
      "matrixOptions": [
        "Column 1",
        "Column 2",
        "Column 3"
      ]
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
      "type": "field",
      "propertyId": "matrix"
    },
    {
      "type": "field",
      "propertyId": "submit"
    }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

Configure rows and columns as separate lists: rows are objects with stable row `name` values and visible labels, while columns are strings. Keep the matrix's `propertyId` aligned with its key in `properties`.

The matrix property panel supports `radio`, `checkbox`, `multiselect`, `dropdown`, `text`, `number`, and `rating` as `inputType` choices.

## Dynamic panel

A dynamic panel is a repeatable group. Define the panel field in `properties` with `type: "array"` and `widget: "dynamicPanel"`. Place a `dynamicPanel` node in `layout`, point its `propertyId` to that property, and put the repeated field nodes in its `children`. Keep each child field definition in the root `properties` object and refer to it by key.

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
        {
          "type": "field",
          "propertyId": "emailAddress"
        },
        {
          "type": "field",
          "propertyId": "password"
        },
        {
          "type": "field",
          "propertyId": "rememberMe"
        }
      ]
    },
    {
      "type": "field",
      "propertyId": "submit"
    }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

`viewType` controls how repeated panels are presented; the supplied schema example uses `list`. Keep repeated children inside the dynamic panel layout node, and keep their definitions at the root of `properties`. Do not model a dynamic panel as a regular field layout node.

## React Form Builder usage

Bind the complete schema to `FormBuilderComponent`:

```tsx
<FormBuilderComponent schema={schema} />
```

For page-based forms and the design toolbar, see [Interactive Design Features](interactive-design-features.md). For the general schema shape and other layout containers, see [Form Schema](form-schema.md).
