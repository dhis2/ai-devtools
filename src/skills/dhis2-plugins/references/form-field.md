# Capture form field plugins

A form field plugin is rendered **inside** a Capture data entry form: the registration/enrollment
form of a tracker program, a tracked entity type registration form, or a new/edit event form. It
gets read/write access to a set of fields mapped to it and can replace, augment, or compute their
values (ID generation, lookups against external registries, custom inputs, cross-field logic).

`d2.config.js`: `entryPoints.plugin: './src/Plugin.tsx'`, `pluginType: 'CAPTURE_FORM_FIELD'`.

## Props

Source of truth: `dhis2/capture-app`
`src/core_modules/capture-core/components/D2Form/FormFieldPlugin/FormFieldPlugin.types.ts`
(`ComponentProps`, `FormattedPluginFormFieldMetadata`) and `FormFieldPlugin.container.tsx`.

```ts
export type FieldValueOptions = {
    valid?: boolean
    touched?: boolean
    error?: string
}

export type FieldMetadata = {
    name: string
    shortName: string
    code: string
    formName: string
    compulsory: boolean
    description: string
    type: string // DHIS2 value type: 'TEXT', 'NUMBER', 'BOOLEAN', 'DATE', 'ORGANISATION_UNIT', ...
    disabled: boolean
    displayInForms: boolean
    displayInReports: boolean
    searchable?: boolean
    url?: string
    optionSet?: any
    icon?: any
    unique?: any
    attributes?: Record<string, any> // custom attributes mapped in the configurator, keyed by plugin-side name
}

export type FieldsMetadata = Record<string, FieldMetadata> // keyed by ALIAS

export type SetFieldValueProps = {
    fieldId: string // an alias configured for this plugin
    value: any // format depends on the value type, see table below
    options?: FieldValueOptions
}

export type SetContextFieldValueProps = {
    fieldId: 'geometry' | 'occurredAt' | 'enrolledAt'
    value: any
}

export type FormFieldPluginProps = {
    orgUnitId: string
    fieldsMetadata: FieldsMetadata
    values: Record<string, any> // keyed by alias
    errors: Record<string, string[]> // rules engine / validation output, keyed by alias
    warnings: Record<string, string[]>
    formSubmitted: boolean // true after the user has tried to save
    viewMode: boolean // true when the form is read-only
    setFieldValue: (props: SetFieldValueProps) => void
    setContextFieldValue: (props: SetContextFieldValueProps) => void
}
```

### Aliases, not IDs

Every key in `fieldsMetadata`, `values`, `errors`, `warnings` and every `fieldId` you pass to
`setFieldValue` is the **plugin-side alias** (`IdFromPlugin`) configured in the Tracker Plugin
Configurator's field mapping. It is not the data element or tracked entity attribute UID. The
metadata deliberately has no `id`. This keeps one plugin reusable across instances with
different metadata. Pick stable, descriptive aliases (`firstName`, `nationalId`) and document
them in the plugin's README so implementers know what to map.

`setFieldValue` with an alias that isn't mapped is **rejected** (console error, no update). Always
guard: `if (!fieldsMetadata[alias]) { /* render a "not configured" message */ }`.

### Value formats for `setFieldValue`

| Value type                                                                                            | Value                                                                | Example                                          |
| ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------ |
| `TEXT`, `LONG_TEXT`, `PHONE_NUMBER`, `EMAIL`, `URL`, `USERNAME`                                       | `string`                                                             | `'John Doe'`                                     |
| `MULTI_TEXT`                                                                                          | `string` (comma-separated option codes)                              | `'code1,code2'`                                  |
| `NUMBER`, `INTEGER`, `INTEGER_POSITIVE`, `INTEGER_NEGATIVE`, `INTEGER_ZERO_OR_POSITIVE`, `PERCENTAGE` | `string`                                                             | `'42'`                                           |
| `*_RANGE` numeric types                                                                               | `{ from: string, to: string }`                                       | `{ from: '10', to: '20' }`                       |
| `DATE`                                                                                                | `string` (`YYYY-MM-DD`)                                              | `'2024-01-15'`                                   |
| `DATE_RANGE`                                                                                          | `{ from: string, to: string }`                                       | `{ from: '2024-01-01', to: '2024-12-31' }`       |
| `DATETIME`                                                                                            | `{ date: string, time: string }`                                     | `{ date: '2024-01-15', time: '10:30' }`          |
| `DATETIME_RANGE`                                                                                      | `{ from: { date, time }, to: { date, time } }`                       |                                                  |
| `TIME`                                                                                                | `string` (`HH:mm`)                                                   | `'14:30'`                                        |
| `TIME_RANGE`                                                                                          | `{ from: string, to: string }`                                       | `{ from: '08:00', to: '14:30' }`                 |
| `BOOLEAN`                                                                                             | `'true' \| 'false'` (**string**)                                     | `'true'`                                         |
| `TRUE_ONLY`                                                                                           | `'true'` (**string**)                                                | `'true'`                                         |
| `AGE`                                                                                                 | `{ date: string }`                                                   | `{ date: '1990-05-15' }`                         |
| `COORDINATE`                                                                                          | `{ latitude: number, longitude: number }`                            | `{ latitude: 8.48, longitude: -13.23 }`          |
| `POLYGON`                                                                                             | `number[][][]`                                                       | `[[[30, 10], [40, 40], [20, 40], [30, 10]]]`     |
| `FILE_RESOURCE`                                                                                       | `{ value: string, name: string, url?: string }`                      | `{ value: 'fileResourceId', name: 'doc.pdf' }`   |
| `IMAGE`                                                                                               | `{ value: string, name: string, url?: string, previewUrl?: string }` | `{ value: 'fileResourceId', name: 'photo.jpg' }` |
| `ORGANISATION_UNIT`                                                                                   | `{ id: string }`                                                     | `{ id: 'DiszpKrYNg8' }`                          |

For option-set fields pass the option **code** (`fieldsMetadata[alias].optionSet` lists options).

Use `options` to drive validation display: `{ touched: true }` after user interaction,
`{ valid: false, error: 'Not found in registry' }` to flag the value as invalid in Capture.

### Context fields

`setContextFieldValue` sets form-level values that aren't data elements: `occurredAt` (event
date), `enrolledAt` (enrollment date), `geometry`. Only fields present in the current form work,
and the profile widget treats `occurredAt`/`enrolledAt` as read-only. Capture ignores any
`options` argument here.

## Example

```tsx
import i18n from '@dhis2/d2-i18n'
import { Button, InputField } from '@dhis2/ui'
import React, { FC } from 'react'
import type { FormFieldPluginProps } from './types/plugin'

const ALIAS = 'nationalId'

const Plugin: FC<FormFieldPluginProps> = ({
    fieldsMetadata,
    values,
    errors,
    formSubmitted,
    viewMode,
    setFieldValue,
}) => {
    const metadata = fieldsMetadata[ALIAS]
    if (!metadata) {
        return (
            <span>
                {i18n.t('Field "{{alias}}" is not configured', {
                    alias: ALIAS,
                })}
            </span>
        )
    }

    const fieldErrors = errors[ALIAS] ?? []
    const showError = formSubmitted && fieldErrors.length > 0
    const readOnly = viewMode || metadata.disabled

    return (
        <InputField
            label={metadata.formName || metadata.name}
            required={metadata.compulsory}
            value={values[ALIAS] ?? ''}
            disabled={readOnly}
            error={showError}
            validationText={showError ? fieldErrors.join(', ') : undefined}
            onChange={({ value }) =>
                setFieldValue({
                    fieldId: ALIAS,
                    value,
                    options: { touched: true },
                })
            }
        />
    )
}

export default Plugin
```

Respect `viewMode` and `metadata.disabled` (don't offer edit controls), show `errors` only after
`formSubmitted` or after the field was touched, and show `compulsory` as required. This makes
the plugin feel like a native field.

## Docs vs reality

- **`dhis2/reference-form-field-plugin`'s `Plugin.types.ts` is out of date.** It has `id` in
  field metadata (the host strips it), lacks `orgUnitId` and `viewMode`, and has `options` on
  `setContextFieldValue` (ignored by the host). Use the types above.
- `values` and `errors` only contain mapped aliases. You cannot read other form fields.
- The configuration is a **snapshot**. After program metadata changes, mappings can silently go
  stale until the program is re-saved in the Tracker Plugin Configurator.
