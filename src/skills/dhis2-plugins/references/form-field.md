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

export type Icon = { name?: string; color?: string }

export type Option = {
    code: string
    value: string | number | boolean
    text: string
    description?: string
    icon?: Icon
    attributes?: Record<string, any>
}

export type OptionSet = {
    options: Option[]
    inputType: 'dropdown' | 'verticalRadiobuttons' | 'horizontalRadiobuttons'
    viewType?: 'ICON' | 'ICON_WITH_COLOR'
    emptyText?: string
    attributes?: Record<string, any>
}

export type Unique = {
    generatable: boolean
    scope: 'entireSystem' | 'organisationUnit'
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
    optionSet?: OptionSet
    icon?: Icon
    unique?: Unique
    attributes?: Record<string, any> // custom attributes mapped in the configurator, keyed by plugin-side name
    inherit?: boolean
    minCharactersToSearch?: number
    searchOperator?:
        | 'LIKE'
        | 'SW'
        | 'EW'
        | 'EQ'
        | 'RANGE'
        | 'GE'
        | 'LE'
        | 'NULL'
        | '!NULL'
    allowFutureDate?: boolean
}

export type FieldsMetadata = Record<string, FieldMetadata> // keyed by ALIAS

export type SetFieldValueProps = {
    fieldId: string // an alias configured for this plugin
    value: any // format depends on the value type, see table below
    options?: FieldValueOptions
}

// orgUnit and scheduledAt: Capture 107.10.1 and later
export type ContextFieldId =
    | 'orgUnit'
    | 'enrolledAt'
    | 'occurredAt'
    | 'scheduledAt'
    | 'geometry'

export type SetContextFieldValueProps = {
    fieldId: ContextFieldId
    value: any
}

export type OrgUnitValue = { id: string; name: string; path?: string } // an object, not an id

export type FormFieldValues = {
    orgUnit?: OrgUnitValue // the org unit set in the form: the one the record is saved under
    [alias: string]: any // mapped aliases, plus the context values the form has
}

// Ids of the record being edited, Capture 107.10.1 and later. Which are set depends on the page.
export type FormFieldPluginContextIds = {
    ownerOrgUnitId?: string // enrollment owner; undefined on event programs and before enrollment
    programId?: string
    programStageId?: string
    enrollmentId?: string
    eventId?: string
    teiId?: string
}

export type FormFieldPluginProps = FormFieldPluginContextIds & {
    /** @deprecated The top bar org unit; can be undefined. Use `values.orgUnit?.id` or `ownerOrgUnitId`. */
    orgUnitId?: string
    fieldsMetadata: FieldsMetadata
    values: FormFieldValues // keyed by alias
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

`setContextFieldValue` sets form-level values that aren't data elements: `orgUnit`,
`occurredAt` (event date), `enrolledAt` (enrollment date), `scheduledAt`, `geometry`. Only fields
present in the current form work, and the profile widget treats `occurredAt`/`enrolledAt` as
read-only. Capture ignores any `options` argument here. `orgUnit` takes an object
(`{ id, name, path? }`), not an id. Capture 107.10.1 also passes the current context values in
`values` (`values.orgUnit`, `values.occurredAt`, …) next to the mapped aliases.

### Org unit and record ids

`orgUnitId` is deprecated and will be removed in a future major version of Capture. It is the org
unit selected in Capture's top bar: the user's working context, not a form value, and undefined
when no org unit is selected. Use one of these instead:

- **`values.orgUnit?.id`**: the org unit set in the form, the one the record is saved under. It is
  present on every page, so this is the usual replacement.
- **`ownerOrgUnitId`**: the enrollment owner, where the tracked entity currently belongs (changes
  on transfer). Undefined on event programs and before an enrollment exists.

|                             | `orgUnitId` (deprecated) | `values.orgUnit`             |
| --------------------------- | ------------------------ | ---------------------------- |
| What it is                  | The top bar org unit     | The org unit set in the form |
| Shape                       | An id                    | `{ id, name, path? }`        |
| Follows the form's org unit | No                       | Yes                          |
| Where the record is saved   | Not necessarily          | Yes                          |
| Can be undefined            | Yes, when none selected  | Yes, until the user sets one |

Capture before 107.10.1 has no `values.orgUnit`, so to support those versions fall back to the old
prop: `values.orgUnit?.id ?? orgUnitId`.

The same release added the record ids `programId`, `programStageId`, `enrollmentId`, `eventId`
and `teiId`. Which are set depends on the page: Capture's form field plugin docs have a table
("What each page exposes"). None are set when registering a tracked entity without a program.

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

- `values` contains mapped aliases and context values; `errors` and `warnings` only mapped
  aliases. You cannot read other form fields.
- The configuration is a **snapshot**. After program metadata changes, mappings can silently go
  stale until the program is re-saved in the Tracker Plugin Configurator.
