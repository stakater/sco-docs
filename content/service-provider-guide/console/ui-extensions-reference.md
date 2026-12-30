# Console UI Extensions Reference

<!-- Synced from the cloud-orchestrator-console repository (docs/openapi-ui-extensions-contract.md). Do not edit here: change the source, and its next release opens a pull request. -->

The SCO console is schema-driven: it builds resource lists, detail pages, and create and edit forms directly from each resource's OpenAPI schema. The `x-sco-ui-*` extensions documented here let a platform provider control that rendering by annotating the schema, with no change to the console.

Add the extensions to your Crossplane Composition's OpenAPI schema. Resources without `x-sco-ui-*` extensions still render, using defaults inferred from the schema type.

> These extensions are still evolving. Expect new tags and values over time, and treat this reference as the current state, not the final set.

---

## Dynamic Views Overview

The console has three dynamic, schema-driven views for resources. Each view parses the OpenAPI schema differently:

| View | Parses From | Visibility Control | Notes |
|------|-------------|-------------------|-------|
| **List** | `x-sco-ui.listFields` | Declared per column | Table columns for resource listing — **interim mechanism, see below** |
| **Detail** | Root of schema | Backend via `x-sco-ui-visibility` | Read-only display of all resource data |
| **Form** | `spec` only | Frontend hides envelope | Create/Edit forms for user input |

> **`x-sco-ui.listFields` is temporary.** Alone among the three views, the list view is
> configured by a hand-written array of columns rather than by the property-level tags
> every other view reads. A column repeats a `label` the property may already declare,
> and a property cannot say "show me in the table" the way it says
> `x-sco-ui-detail-component`. The `list` view now exists in the resolution chain
> (`x-sco-ui-list-*`, added for `project-visibility`), so the planned successor lets
> properties opt into the table themselves. Until then `listFields` stays the only way
> to define columns (see [`listFields`](#listfields)), and property-level
> `x-sco-ui-list-*` tags are not read.

### Promoted Fields

Certain fields are displayed separately in the UI (header, breadcrumbs) and should be marked `x-sco-ui-visibility: hidden` in the schema to avoid duplication:

| Field | Displayed In |
|-------|--------------|
| `apiVersion` | Not shown (internal) |
| `kind` | Not shown (internal) |
| `metadata.name` | Page header, breadcrumbs |
| `metadata.namespace` | Page header, breadcrumbs |
| `metadata.creationTimestamp` | Can be shown in detail sections |
| `metadata.uid` | Can be shown in detail sections |

### View-Specific Behavior

**List View:**

- Columns defined by the schema's `x-sco-ui.listFields` array, or generic defaults when absent (interim — to be replaced by property-level `x-sco-ui-list-*` tags)
- Typically shows: Name (link), Project, Namespace, Status, Created

**Detail View:**

- Parses from root of the resource schema
- Shows all fields from `spec` and `status` (unless hidden)
- Backend controls visibility via `x-sco-ui-visibility: hidden`
- Uses `x-sco-ui-detail-*` extensions for detail-specific overrides

**Form View (Create):**

- Parses only from `spec` path
- The Kubernetes envelope (`apiVersion`, `kind`, `metadata`, `status`) is hidden automatically
- Standard Crossplane fields, such as `compositionRef` and `writeConnectionSecretToRef`, arrive already tagged `x-sco-ui-visibility: hidden` in the schema the platform serves, so you only hide your own internal fields
- User provides configuration values

**Form View (Edit):**

- Parses from `spec` path for editable fields
- `status` fields should be shown as `readonly` (future enhancement)
- `metadata` fields (except promoted ones) can be shown as `readonly`

---

## Extension Overview

All extensions are **string values**, except the schema-level `x-sco-ui` object and the
two relation tags. Most are added to OpenAPI property definitions and are listed below;
two other levels exist and are documented in their own sections:

| Level | Placed on | Section |
|-------|-----------|---------|
| Property | An individual schema property | This section |
| Schema | The resource schema root | [Schema-Level Extensions](#schema-level-extensions) — `x-sco-ui`, `x-sco-status-cel`, `x-sco-ui-project-visibility` |
| Property (relation) | The property that names another resource | [Relation Extensions](#relation-extensions) — `x-sco-parent-ref`, `x-sco-related-ref` |
| Path | An operation inside a path item | [Path-Level Extensions](#path-level-extensions) — `x-sco-op-subresource` |

### Shared Extensions (Form + Detail)

| Extension | Values | Purpose |
|-----------|--------|---------|
| `x-sco-ui-visibility` | `hidden`, `inline`, `readonly`, `hide-if-null` | Control visibility and rendering mode |
| `x-sco-ui-label` | any string | Custom field label. Defaults to the property name split into words (`instanceType` renders as "Instance Type") |
| `x-sco-ui-order` | numeric string | Field ordering (lower = first). See [Grouping and Sections](#grouping-and-sections) for fields with no order |
| `x-sco-ui-group` | any string | Group fields into sections |
| `x-sco-ui-component` | `select`, `radio`, `select-detail`, `select-table`, `number`, `switch`, `checkbox`, `textarea`, `input`, `text`, `boolean`, plus the detail display values | Component type, validated against the view that reads it |
| `x-sco-ui-complexity` | `advanced` | Hide field in Standard mode (form + detail fallback) |
| `x-sco-value-encoding` | `base64` | Wire encoding of the value — see below |
| `x-sco-value-type` | `enum`, `status`, `secret` | What the value *is* (e.g. an EnumContext-backed enum) — see below |

#### Value Encoding

`x-sco-value-encoding` is a wire encoding, not a cosmetic hint: the stored value is encoded,
and ignoring it would display or submit corrupted data. It is view-independent (applies to
both form and detail) and has no `x-sco-ui-detail-*` override.

| Value | Meaning |
|-------|---------|
| `base64` | The field's value is base64-encoded on the wire. Forms accept plain text and encode on submit; the detail view decodes for display. |

```json
{
  "kubeconfig": {
    "type": "string",
    "x-sco-ui-component": "textarea",
    "x-sco-value-encoding": "base64"
  }
}
```

#### Value Type

`x-sco-value-type` describes **what the value is**, as opposed to `x-sco-ui-component`, which
controls **how it is shown**. It lives in the `x-sco-value-*` namespace alongside
`x-sco-value-encoding` because it states a fact about the data, not a presentation hint.
Native JSON Schema (`type`, `format`, `enum`) already expresses most value facts and is
read directly; `x-sco-value-type` carries only what the schema vocabulary can't.

| Value | Meaning |
|-------|---------|
| `enum` | The value set is an enum sourced from an **EnumContext** (by GVK + field path), not from a CRD `enum`. The field renders as a `select` and its options are supplied by the matching EnumContext at render time. |
| `secret` | The value is a credential (e.g. a one-time initial password). The detail view masks it, reveals it on request, and copies it decoded. |
| `status` | The value is the resource's human-readable status text. The field renders as a status badge wherever it appears — list column, detail field, detail hero — with its **text** taken from the field and its **colour** from the schema-level `x-sco-status-cel`. |

##### `secret`

`x-sco-value-type: secret` marks a value that must not sit on screen in the clear, such as a
generated initial password returned in `status`. On the detail view the field renders masked
(`••••••••`) with a reveal toggle and a copy button. Combined with `x-sco-value-encoding`, both
the revealed text and the copied value are decoded: the wire encoding is never shown. A value
that does not decode is reported as not readable instead of being shown raw. The tag wins over
`x-sco-ui-component`, so a component hint cannot unmask it. Put the "what to do with it" text
(e.g. "temporary, change it at first login") in the field's `description`.

```json
{
  "initialPassword": {
    "type": "string",
    "description": "Temporary password for the first login; the user must change it then.",
    "x-sco-value-encoding": "base64",
    "x-sco-value-type": "secret"
  }
}
```

##### `status`

`x-sco-value-type: status` splits the two halves of a status: the tagged field owns the text,
and the root-level `x-sco-status-cel` owns the colour. The tag marks *which* field carries the
status, so no view is told separately — a list column at that path becomes a badge, as do the
detail field and the hero pill. It is the **only** way to get a status badge in a list: columns
have no `"display": "status"` value of their own.

```json
{
  "printableStatus": {
    "type": "string",
    "x-sco-value-type": "status"
  }
}
```

Resolution, given a schema-level `x-sco-status-cel`:

- **Tagged field present** → badge text is the field's value (e.g. `Running`), colour from the CEL result.
- **No tagged field** → badge text falls back to the output of the expression (`ready` renders as `Ready`), colour from the same result.
- **No CEL** → the field still renders as a badge, coloured by the name convention (`running`/`ready` → green, `pending` → yellow, `failed`/`error` → red).

Only the first tagged field in schema order is used, and only inlined properties are searched
(`$ref`'d subtrees are not followed). It has no effect on **form** views: `status` is a K8s
envelope field and is auto-hidden there, so a status-typed field never reaches a form input.

`x-sco-value-type: enum` exists for fields whose valid values are dynamic, environment-specific
data that lives **outside** the schema (e.g. VM `instanceType` after sizing moved to an
`EnvironmentConfig`). Without it such a field has no `enum` and would fall back to a free-text
input. The tag is the always-loaded signal that a field depends on an EnumContext, so the
console can lazy-load only the contexts it needs rather than fetching all of them up front.

It drives the default presentation (`select`); `x-sco-ui-component` overrides the specific widget
(`select-detail` / `select-table`). Resolution against a CRD `enum`:

- **CRD `enum` present** → the CRD is authoritative; the EnumContext only enriches the existing
  options (label / summary / specs). No value outside the CRD `enum` is ever shown.
- **No CRD `enum` + `x-sco-value-type: enum` + matching EnumContext** → options are sourced from the
  EnumContext.
- **No tag / no matching EnumContext** → text input (unchanged).

```json
{
  "instanceType": {
    "type": "string",
    "x-sco-value-type": "enum",
    "x-sco-ui-component": "select-detail"
  }
}
```

### Detail-Specific Extensions

Detail page supports overrides that shadow the shared extensions:

| Extension | Fallback | Purpose |
|-----------|----------|---------|
| `x-sco-ui-detail-visibility` | `x-sco-ui-visibility` | Detail-specific visibility (`hidden`/`inline`/`hide-if-null`/`visible`) |
| `x-sco-ui-detail-component` | `x-sco-ui-component` | Detail-specific render type |
| `x-sco-ui-detail-label` | `x-sco-ui-label` | Detail-specific label |
| `x-sco-ui-detail-order` | `x-sco-ui-order` | Detail-specific ordering |
| `x-sco-ui-detail-group` | `x-sco-ui-group` | Detail-specific grouping |
| `x-sco-ui-detail-complexity` | `x-sco-ui-complexity` | Hide field in Standard mode (detail only) |

### Form-Specific Extensions

The form (create/edit) mirror of the detail overrides. Rarely needed: the shared tag
already drives forms; use one only to override a shared value on the form view.

| Extension | Fallback | Purpose |
|-----------|----------|---------|
| `x-sco-ui-form-visibility` | `x-sco-ui-visibility` | Form-specific visibility (`hidden`/`inline`/`readonly`/`hide-if-null`/`visible`) |
| `x-sco-ui-form-component` | `x-sco-ui-component` | Form-specific input component |
| `x-sco-ui-form-label` | `x-sco-ui-label` | Form-specific label |
| `x-sco-ui-form-order` | `x-sco-ui-order` | Form-specific ordering |
| `x-sco-ui-form-group` | `x-sco-ui-group` | Form-specific grouping |
| `x-sco-ui-form-complexity` | `x-sco-ui-complexity` | Hide field in Standard mode (form only) |

---

## Resolution Order

Every extension resolves by one rule, where `<view>` is `form`, `detail`, or `list`:

```text
x-sco-ui-<view>-* → x-sco-ui-* → schema type inference
```

The view-specific prefix is probed first, then the shared `x-sco-ui-*` tag. Substituting `<view>`:

- **Form context** (create/edit pages): `x-sco-ui-form-* → x-sco-ui-* → schema type inference`
- **Detail context** (detail page): `x-sco-ui-detail-* → x-sco-ui-* → schema type inference`
- **List context** (table view): `x-sco-ui-list-* → x-sco-ui-* → schema type inference`

In practice the shared tag is sufficient for forms, so `x-sco-ui-form-*` is rarely
needed — it exists as an escape hatch to override a shared value on the form view
only (the mirror of `x-sco-ui-detail-*`). Either prefix still validates against the
same per-view token set.

Not every concept publishes a variant for every view. The property-level concepts
(`label`, `order`, `component`, …) resolve in `form` and `detail` only, because a
table's columns are declared wholesale by the interim `x-sco-ui.listFields` array
rather than read off each property. `list` currently applies to the resource-level
`project-visibility` concept below; extending it to the property-level concepts is a
planned follow-up. Only the tags this reference lists are part of the contract: a tag
that merely fits the naming rule, such as `x-sco-ui-list-label`, is not read.

### CEL-valued tags (`-cel`)

Every `x-sco-ui-*` concept tag also accepts a `-cel` suffix whose string is a CEL
expression evaluated against the resource in view, bound as `self`. This makes four
candidates per concept, probed in order — **view specificity outranks mechanism**, so a
detail-context author keeps control of the detail view:

```text
x-sco-ui-<view>-<concept>-cel → x-sco-ui-<view>-<concept> → x-sco-ui-<concept>-cel → x-sco-ui-<concept>
```

The full set:

| Concept | Shared | Form override | Detail override |
|---|---|---|---|
| label | `x-sco-ui-label-cel` | `x-sco-ui-form-label-cel` | `x-sco-ui-detail-label-cel` |
| order | `x-sco-ui-order-cel` | `x-sco-ui-form-order-cel` | `x-sco-ui-detail-order-cel` |
| group | `x-sco-ui-group-cel` | `x-sco-ui-form-group-cel` | `x-sco-ui-detail-group-cel` |
| complexity | `x-sco-ui-complexity-cel` | `x-sco-ui-form-complexity-cel` | `x-sco-ui-detail-complexity-cel` |
| visibility | `x-sco-ui-visibility-cel` | `x-sco-ui-form-visibility-cel` | `x-sco-ui-detail-visibility-cel` |
| component | `x-sco-ui-component-cel` | `x-sco-ui-form-component-cel` | `x-sco-ui-detail-component-cel` |

An expression's result is validated against exactly the set of values that the naked tag
it shadows would accept.

A `-cel` candidate is **skipped, falling through to the next tag**, when it:

- fails to parse, or throws during evaluation (e.g. reads a field that isn't there)
- returns a value the concept rejects — a `label-cel` returning `42`, or a
  `component-cel` returning a token outside the view's set
- returns `''` (see below)
- has no `self` to evaluate against

That last case is why behavior is unchanged for callers that resolve tags from a schema
alone: with no resource, only the naked tags participate.

**Declining to answer.** `''` means "no opinion" and falls through silently, without a
warning. It exists because several concepts have no token for the absent case —
`visibility` expresses "visible" by the *absence* of a tag, so there is nothing for an
else-branch to return:

```json
{
  "tuning": {
    "type": "string",
    "x-sco-ui-visibility-cel": "self.spec.mode == 'basic' ? 'hidden' : ''"
  }
}
```

The sentinel is `''` and **not `null`**: CEL is strictly typed and rejects a ternary
whose branches disagree, so `cond ? 'hidden' : null` fails to compile with
`Ternary branches must have the same type, got 'string' and 'null'`.

**Hidden by default, with `visible`.** Because `''` falls through, it cannot mean "shown"
when a naked tag supplies the default — it would land on that same naked value. The
`visible` token exists for this: a no-op on a naked tag (absence already means visible),
but on `-cel` it lets an author be hidden-by-default and opt fields back in.

```json
{
  "tuning": {
    "type": "string",
    "x-sco-ui-visibility": "hidden",
    "x-sco-ui-visibility-cel": "self.spec.parameters.network.mode == 'udn' ? 'visible' : 'hidden'"
  }
}
```

This is also the robust shape for an expression that traverses a path the draft has not
filled in yet. Reading through an unset parent **throws**, and a throw falls back to the
naked tag — so with `x-sco-ui-visibility: hidden` the field stays hidden until the path
exists. Omit the naked tag and the same throw falls back to *absence*, leaving the field
visible: expressions fail **open** unless you give them a default to fail onto.

**Types.** An expression may return a real number where the concept expects one — an
`order-cel` returning `3` is accepted, no string needed. A CEL integer arrives as a
`bigint` and is normalized, so `'3'`, `'1 + 2'` and `'size(self.spec.disks)'` all resolve.
A non-integer number is rejected.

**On forms, `self` is the live draft**, so expressions re-resolve as the user types;
this is how a radio selection shows and hides sibling fields. Because `visibility`
governs structure (`hidden` drops a field, `inline` flattens its children into the
parent), the form schema is re-parsed per draft change rather than patched in place.

**A hidden field's value is not submitted.** An expression can hide a field the user has
already typed into, so the draft outlives the field. Create and edit both drop exactly the
paths a `-cel` hid — compared against the same schema parsed with no `self` — so one schema
behaves the same way on both. On edit, the field keeps whatever value it already had on the
server: the form does not speak for what it does not show, in either direction. A field
hidden by a *naked* `x-sco-ui-visibility: hidden` is untouched by this, which is what lets
an edit preserve spec data the form never renders.

**Scope.** Only the six `x-sco-ui-*` concepts (`label`, `order`, `group`, `complexity`,
`visibility`, `component`) take `-cel`. `x-sco-value-encoding` deliberately does not: it
is a wire encoding, and a failed expression there would corrupt field data rather than
merely mis-render it. `x-sco-status-cel` predates this mechanism and keeps its own
resolution — notably, it yields `unknown` on failure instead of falling back. The
resource-level `project-visibility` concept takes no `-cel` either: its readers resolve
from the schema alone, with no `self` for an expression to read.

---

## Standard / Advanced Mode

A global **Standard / Advanced** toggle allows users to hide fields intended for power users.

### Complexity Extensions

| Extension | Values | Purpose |
|---|---|---|
| `x-sco-ui-complexity` | `"advanced"` | Mark field as advanced — hidden in Standard mode |
| `x-sco-ui-detail-complexity` | `"advanced"` | Detail-specific override of `x-sco-ui-complexity` |

### Resolution

**Form context:** `x-sco-ui-complexity → show (default)`

**Detail context:** `x-sco-ui-detail-complexity → x-sco-ui-complexity → show (default)`

Fields without either extension are always shown regardless of mode.

### Example

```json
{
  "compositionUpdatePolicy": {
    "type": "string",
    "x-sco-ui-label": "Composition Update Policy",
    "x-sco-ui-complexity": "advanced"
  },
  "networkInterface": {
    "type": "string",
    "x-sco-ui-label": "Network Interface",
    "x-sco-ui-complexity": "advanced",
    "x-sco-ui-detail-complexity": "advanced"
  }
}
```

- `compositionUpdatePolicy` — hidden in Standard mode on forms; also hidden in detail (fallback applies)
- `networkInterface` — hidden in Standard mode on both form and detail

---

## Display Values

### Shared Display Values

| Value | Form Behavior | Detail Behavior |
|-------|---------------|-----------------|
| `hidden` | Field not rendered | Field not rendered |
| `inline` | Object children flattened to parent level | Object children flattened to parent level |
| `hide-if-null` | Not supported | Field hidden if value is falsy or empty |
| `readonly` | Rendered as plain text (not editable) | N/A (detail is always read-only) |

### Detail-Only Display Values

These values are only valid for `x-sco-ui-detail-component`:

| Value | Renders As |
|-------|------------|
| `text` | Plain text |
| `status` | Colored badge |
| `time` | Formatted timestamp |
| `code` | Code block in a monospace font |
| `link` | Clickable URL |
| `json` | Pretty-printed JSON |
| `boolean` | Check/X icon with label |

### hide-if-null Behavior

When `x-sco-ui-visibility: hide-if-null` (or `x-sco-ui-detail-visibility: hide-if-null`) is set, the field is hidden from the detail view if its value is considered "empty":

| Field Type | Hidden When |
|------------|-------------|
| Simple fields | Value is `null`, `undefined`, `""`, `0`, or `false` |
| Arrays | Array is empty (`[]`) |
| Objects/Maps | Object has no keys (`{}`) |

This is useful for optional fields that clutter the UI when not set.

---

## Component Values

Form values for `x-sco-ui-component` (or its `x-sco-ui-form-component` override):

| Value | Renders As |
|-------|------------|
| `select` | Auto-selects a renderer: card grid if ≤4 options; comparison table dialog if >4 options with EnumContext tabular data; plain dropdown otherwise |
| `radio` | Radio button group |
| `select-detail` | Dropdown select with inline detail panel for the selected option |
| `select-table` | Click-to-open comparison table dialog (dropdown-styled trigger) with inline detail panel for the selected option |
| `number` | Number input |
| `switch` | Toggle switch |
| `checkbox` | Checkbox |
| `textarea` | Multi-line text area |
| `input` | Single-line text input |
| `text` | Single-line text input |
| `boolean` | Labeled checkbox |

Select/radio options come from OpenAPI `enum` values with auto-generated title-case labels.

On the detail view, `x-sco-ui-component` (as the fallback of the detail chain) may instead
carry a display value: `text`, `status`, `time`, `code`, `link`, `json`, `boolean`.

### Enriched Select Variants

`select-detail` and `select-table` are designed for fields with many enum options (>4) that have rich metadata via EnumContext (specs, pricing, descriptions). They always render as a dropdown regardless of option count.

- **`select-detail`**: Renders a standard dropdown. After selecting an option, its EnumContext metadata (tabular specs, pricing, description) is shown in an inline panel below the dropdown.
- **`select-table`**: Renders a dropdown-styled trigger that, when clicked, opens a dialog showing all options side-by-side in a comparison table. Selecting a row closes the dialog and shows the chosen option's details in an inline panel below the trigger.

Both variants require the field to have EnumContext data to show meaningful detail. Without EnumContext, they behave like a plain `select`.

#### Example

```json
{
  "instanceType": {
    "type": "string",
    "enum": ["Micro", "Small", "Medium", "Large", "U1.2xlarge", "U1.4xlarge"],
    "x-sco-ui-label": "Instance Type",
    "x-sco-ui-component": "select-table",
    "x-sco-ui-order": "5",
    "x-sco-ui-group": "Configuration"
  }
}
```

---

## Display Type Inference

When no display extension is set, the UI infers from schema:

### Form Context

| Schema | Inferred Type |
|--------|---------------|
| `enum` present | `select` |
| `x-sco-value-type: enum` (no CRD `enum`) | `select` (options from EnumContext) |
| `type: string` | `text` |
| `type: string` + `maxLength > 200` | `textarea` |
| `type: integer/number` | `number` |
| `type: boolean` | `boolean` |
| `type: object` | `object` (nested fields) |
| `type: array` | `array` (list editor) |

#### Field descriptions

A property's `description` is the field's help text. The schema carries one `description` per
property, so the form splits it: the **first sentence** renders inline under the label as the
summary, and the full description sits behind a help icon next to the label, shown in a
tooltip on hover, keyboard focus or click. A description that is one short sentence renders
whole, with no icon.

**Write the first sentence to stand alone.** It is all most users read, so it must say what the
field is without the sentences after it, and fit in 120 characters. Put conditions, formats and
cross-references in the sentences that follow.

```yaml
# Good: the summary is complete on its own.
description: >-
  Path to your answer file in your organization's OpenBao. Relative to your project's own
  area: `win/standard` reads stakater/projects/<project>/win/standard.

# Poor: the first sentence runs past 250 characters and is cut mid-clause.
description: >-
  Path, relative to your project's own area of your organization's OpenBao, of an entry
  holding your answer file under the property autounattend.xml: `win/standard` reads ...
```

The split follows these rules:

- A sentence ends at a period, `?` or `!` followed by a space and a capital letter, or at the
  end of the text. A period inside a name (`autounattend.xml`, `status.sysprep.secretPath`) or
  before a lower-case word does not end it.
- A period after `e.g.`, `i.e.`, `etc.`, `vs.`, `approx.`, `cf.`, `incl.` or `excl.` does not
  end a sentence, so `e.g. Windows Server` stays whole. When one of them does close a sentence,
  the summary runs on to the next sentence end.
- A first sentence over 120 characters is cut at a word boundary and ends with `…`.
- Line breaks read as spaces, in the summary and in the tooltip.
- A checkbox uses the summary as its label, or the field label when it has no description.
- A `readonly` field follows the same rules.
- An editable select shows no description; its options carry their own.
- The description is never used as an input placeholder. A text, number or `textarea` input
  shows `Enter <label>...` instead.

### Detail Context

| Schema | Condition | Inferred Display |
|--------|-----------|------------------|
| `type: boolean` | - | `boolean` |
| `type: string` | `format: date-time` | `time` |
| `type: string` | `format: uri` or `format: url` | `link` |
| `type: string` | name matches `status`, `state`, `phase`, `condition` | `status` |
| `type: string` | - | `text` |
| `type: integer/number` | - | `text` |
| `type: object` | has `properties` | recurse into fields |
| `type: object` | no `properties` (opaque) | `json` |
| `type: array` | primitives | list |
| `type: array` | simple objects | table |
| `type: array` | complex nested | `json` |

---

## Grouping and Sections

The `x-sco-ui-group` extension (or `x-sco-ui-detail-group` for detail page) groups fields into sections:

- Fields with the same group value appear in the same section
- Fields without a group go into a default section: `General` on forms, `Details` on the detail page
- On the detail page, an array with no group gets a section of its own, named by its label
- Within a section, fields sort by `x-sco-ui-order`, lowest first

A field with no `x-sco-ui-order` sorts after every ordered field. Among themselves, such fields keep the order the served schema lists them in, which is alphabetical in practice: the property order of your source file is not carried through. Tag every field whose position matters.

Section position differs between the two views:

- **Forms:** `General` always comes first, whatever its fields are numbered. Named sections follow, ordered by their lowest-numbered field.
- **Detail page:** every section, `Details` included, is ordered by its lowest-numbered field.

So number across groups, not from one again within each group.

### Example

```yaml
properties:
  name:
    type: string
    x-sco-ui-group: "Basic Info"
    x-sco-ui-order: "1"
  region:
    type: string
    x-sco-ui-group: "Configuration"
    x-sco-ui-order: "10"
  replicas:
    type: integer
    x-sco-ui-group: "Configuration"
    x-sco-ui-order: "11"
```

Renders as:

- **Basic Info** section (order 1): Name
- **Configuration** section (order 10): Region, Replicas

---

## Inline Flattening

When `x-sco-ui-visibility: inline` is set on an object:

- The object itself is not rendered as a distinct section
- Its child properties are promoted to the parent level visually
- Data paths are preserved (e.g., `spec.crossplane.region` remains `spec.crossplane.region`)
- Children can have their own `x-sco-ui-group` to control section placement

### Example

```yaml
spec:
  type: object
  x-sco-ui-visibility: inline
  properties:
    crossplane:
      type: object
      x-sco-ui-visibility: inline
      properties:
        region:
          type: string
          x-sco-ui-label: "Region"
```

The `region` field renders at the top level with path `spec.crossplane.region`.

---

## Status Badge Colors

For fields with `x-sco-ui-detail-component: status`, colors are assigned by convention:

| Color | Status Values |
|-------|---------------|
| Success (green) | Running, Ready, Active, Available, Healthy, Succeeded, Bound |
| Warning (yellow) | Pending, Provisioning, Waiting, Unknown |
| Error (red) | Failed, Error, Terminated, CrashLoopBackOff |
| Default (gray) | Any other value |

---

## Nested Structure Rendering (Detail Page)

The detail page renders nested structures based on complexity:

| Structure | Rendering |
|-----------|-----------|
| Object with `inline` | Flatten children to parent |
| Object with `properties` | Recurse into fields with grouping |
| Object without `properties` | JSON |
| Array of primitives | Responsive 2-column list |
| Array of simple objects* | Table |
| Array of objects with nested arrays of simple objects | Tabbed tables |
| Deeper nesting | JSON fallback |

*Simple object: all properties are primitives (string, number, boolean)

---

## Complete Example

```yaml
components:
  schemas:
    VirtualMachine:
      type: object
      properties:
        apiVersion:
          type: string
          x-sco-ui-visibility: hidden
        kind:
          type: string
          x-sco-ui-visibility: hidden
        metadata:
          type: object
          x-sco-ui-visibility: hidden
        spec:
          type: object
          x-sco-ui-visibility: inline
          properties:
            name:
              type: string
              x-sco-ui-label: "VM Name"
              x-sco-ui-group: "Basic"
              x-sco-ui-order: "1"
            region:
              type: string
              enum: [us-east-1, eu-west-1, ap-southeast-1]
              x-sco-ui-label: "Region"
              x-sco-ui-component: select
              x-sco-ui-group: "Basic"
              x-sco-ui-order: "2"
            instanceType:
              type: string
              x-sco-ui-label: "Instance Type"
              x-sco-ui-group: "Configuration"
              x-sco-ui-order: "10"
            replicas:
              type: integer
              x-sco-ui-label: "Replicas"
              x-sco-ui-group: "Configuration"
              x-sco-ui-order: "11"
            config:
              type: object
              x-sco-ui-detail-component: json
              x-sco-ui-group: "Advanced"
            tags:
              type: array
              items:
                type: string
              x-sco-ui-group: "Metadata"
        status:
          type: object
          x-sco-ui-visibility: inline
          properties:
            phase:
              type: string
              x-sco-ui-detail-component: status
              x-sco-ui-group: "Status"
            message:
              type: string
              x-sco-ui-group: "Status"
```

---

## Schema-Level Extensions

These extensions are placed on the **resource schema definition** (not on individual properties).

### The `x-sco-ui` Object

`x-sco-ui` is the one extension whose value is an object, not a string. It shapes the resource as a whole: its name, its table columns, and its detail page beyond the field list.

| Key | Purpose |
|-----|---------|
| `label`, `labelPlural` | Display name of the resource. Default to the kind split into words, and to its plural |
| `description` | Description of the resource. Defaults to the schema's own `description` |
| `listFields` | Columns of the list view |
| `detailSummaryFields` | A strip of key facts above the detail content |
| `detailTabs` | Extra tabs on the detail page |
| `relations` | Related-list definitions that tabs reference by `id` |
| `childTabOverrides` | Rename, reorder or hide the tabs that the [relation extensions](#relation-extensions) create |

#### `listFields`

```json
"x-sco-ui": {
  "listFields": [
    { "path": "metadata.name", "label": "Name", "display": "link" },
    { "path": "spec.parameters.instanceType", "label": "Instance Type" },
    { "path": "status.vm.printableStatus", "label": "Status" },
    { "path": "metadata.creationTimestamp", "label": "Created", "display": "time", "hideOnMobile": true }
  ]
}
```

| Key | Purpose |
|-----|---------|
| `path` | Dot path into the resource. Required |
| `label` | Column header. Required |
| `display` | `link` (link to the detail page), `time` (relative time), `badge`, or `copy` (monospaced). Plain text when absent |
| `hideOnMobile` | Hide the column on narrow screens |

- Without `listFields`, the table shows Name and Created.
- A Project column is always added after the name; see [Project Visibility](#project-visibility) to hide it.
- A column whose `path` is the field tagged `x-sco-value-type: status` renders as a status badge. No `display` value does that.
- A `path` listed twice renders once.

This array is interim: see the note in [Dynamic Views Overview](#dynamic-views-overview).

#### `detailSummaryFields`

```json
"detailSummaryFields": [
  { "label": "Instance type", "path": "spec.parameters.instanceType" },
  { "label": "Status", "path": "status.vm.printableStatus" }
]
```

Each entry is a `label` and a dot `path` into the resource.

#### `detailTabs` and `relations`

Every tab needs an `id`, a `label` and a `type`. `description` and `order` (a number, lower first, default 50) are optional.

| `type` | Renders | Keys |
|--------|---------|------|
| `details` | A subset of the resource's own fields | `startPath` (for example `status`) limits the tab to that subtree; `groups` keeps only the named sections |
| `relatedList` | A table of objects of another kind | `relation` (the `id` of a `relations` entry), or the same keys inline |

A `relations` entry, and a `relatedList` tab that declares the keys inline, takes:

| Key | Purpose |
|-----|---------|
| `id` | Name that a tab's `relation` refers to. Required on a `relations` entry |
| `columns` | `[{ label, path }]`, with `path` read from each listed object. Required: a tab that resolves no columns is dropped |
| `resource` | `{ kind, apiGroup, apiVersion }` of the kind to list. Without it the tab lists nothing |
| `query` | `{ labelSelector, fieldSelector }`. `{{path}}` is replaced by that value from the resource in view |
| `summaryFields` | `[{ label, path }]` read from the resource in view, shown as cards above the table |
| `emptyState` | `{ title, description }` shown when the list is empty |

```json
"detailTabs": [
  { "id": "conditions", "label": "Conditions", "type": "details", "startPath": "status", "order": 10 },
  { "id": "storage", "label": "Storage", "type": "relatedList", "relation": "volumes" }
],
"relations": [
  {
    "id": "volumes",
    "resource": { "kind": "VirtualMachineVolume", "apiGroup": "compute.cloud.stakater.com", "apiVersion": "v1" },
    "query": { "labelSelector": "vm={{metadata.name}}" },
    "columns": [
      { "label": "Volume", "path": "metadata.name" },
      { "label": "Size", "path": "spec.parameters.size" }
    ],
    "emptyState": { "title": "No volumes", "description": "This virtual machine has no volumes." }
  }
]
```

Declared tabs and relation tabs sort together by `order`. Console and metrics tabs, which come from [`x-sco-op-subresource`](#path-level-extensions), always come last.

When one resource names another, prefer the [relation extensions](#relation-extensions) to a `relatedList` tab: they need no selector and no column list.

#### `childTabOverrides`

```json
"childTabOverrides": {
  "VirtualMachineBackup": { "label": "Backups", "order": 10 },
  "velero.io/v1/Backup": { "hidden": true }
}
```

Each key addresses the tabs that the relation extensions create: a tab id, a `group/version/kind`, or a bare kind, looked up in that order. Only the tab id addresses one tab when a resource names the same kind from several fields. Each value takes `label`, `order` (default 100) and `hidden`.

### Resource Status via CEL

| Extension | Level | Value |
|-----------|-------|-------|
| `x-sco-status-cel` | Schema | CEL expression returning a status string |

The `x-sco-status-cel` extension allows API providers to define a [CEL](https://github.com/google/cel-spec) expression that the frontend evaluates against each resource instance to determine its status. The expression must return one of: `ready`, `error`, `warning`, `unknown`, `progressing`. It is not under the `x-sco-ui-` namespace because it is view-independent — there is no per-view (`-detail-` / `-form-`) variant of it.

The returned value maps to a visual indicator (icon and color) in list and detail views.

| Value | Indicator |
|-------|-----------|
| `ready` | Success (green) |
| `error` | Error (red) |
| `warning` | Warning (yellow) |
| `progressing` | In progress (blue) |
| `unknown` | Unknown (gray) |

**Behavior:**

- No `x-sco-status-cel` on the schema means no indicator is rendered.
- The extension is schema-level only (the resource root); it has no meaning on individual properties.
- A parse error, an evaluation error (e.g. a referenced field is absent), or a return value outside the five allowed strings resolves to `unknown`. The cause is logged to the browser console but never surfaced to the user as an error.
- **`progressing` should cover the not-yet-reconciled case**, including a resource whose `status` is absent entirely. It is not only a badge colour: the detail page polls fast (a few seconds) while an expression reports `progressing` and slowly (a minute) for every other result, because `progressing` is the one status that says a change is actually coming. Returning `progressing` for a resting state, such as a stopped VM, polls it forever for a change that will never come.

  The cadence does not *depend* on getting this right. The detail page also polls fast for any resource that carries no `status` block and was created recently, whatever the expression says and whether or not the schema declares one — a controller writes `status`, so its absence is evidence in its own right. An expression that drops the absent-`status` case into a catch-all `unknown` therefore costs a slower first poll once that grace period passes, not a broken one. It is still worth guarding explicitly, because the badge has no such fallback and will read **Unknown** for a resource that is plainly still starting:

```text
!has(self.status) || !has(self.status.phase)
  ? 'progressing'
  : self.status.phase == 'Running' ? 'ready'
  : self.status.phase == 'Pending' ? 'progressing'
  : 'unknown'
```

### Project Visibility

| Extension | Level | Value |
|-----------|-------|-------|
| `x-sco-ui-project-visibility` | Schema | `"visible"` \| `"hide-if-single"` |
| `x-sco-ui-form-project-visibility` | Schema | `"visible"` \| `"hide-if-single"` |
| `x-sco-ui-list-project-visibility` | Schema | `"visible"` \| `"hide-if-single"` |
| `x-sco-ui-detail-project-visibility` | Schema | `"visible"` \| `"hide-if-single"` |

Every view says which project a resource belongs to: the create form renders a Project dropdown above the schema-driven fields, the list view a Project column, the detail page the project under the resource name. For an organization-scoped resource there is only ever one project, so each of those is a control or a column carrying no information. This extension lets the author opt the resource out, per view.

```yaml
# all three views
x-sco-ui-project-visibility: hide-if-single

# …or bring one of them back
x-sco-ui-list-project-visibility: visible
```

**Behavior:**

- Schema-level (the resource root), not property-level: the project is a property of the resource, not of any one field. It has no meaning on an individual property.
- It resolves through the standard chain — `x-sco-ui-<view>-project-visibility → x-sco-ui-project-visibility` — so a shared tag can set all three views and a view tag can override one. A tag scoped to one view has no effect on the others.
- **There is no absolute `hidden`.** Hiding is conditional on the project carrying no information, never on the author's say-so alone: a schema may not take away a create form's only way to choose between projects the user can genuinely create in. `hide-if-single` is therefore the strongest thing an author can write, and `hidden` is not part of the contract — it logs a development warning and resolves as absent, leaving the project shown.
- `hide-if-single` hides when at most one project is in play — "in play" always meaning the projects the resource could live in, per that view's verb, never the projects visible on screen. A detail page names one project, but that name is worth printing exactly when there was another it could have been:

  | View | Projects in play |
  |---|---|
  | `form` | the projects the bundle allows `create` in |
  | `list` | the projects the bundle allows `list` in |
  | `detail` | the projects the bundle allows `get` in |

- `visible` is the explicit default. Absent means the same thing; it is worth writing only to override a shared `hide-if-single` on one view.
- All three counts read the bundle's flat `allowed` index — `allowed.resources["<group>|<plural>|"].<verb>.projects`, filtered to the entries granting the verb. The gateway builds that index per project against that project's own discovery, dropping rules for resources it does not serve, so an entry already means "served here **and** permitted here" and the frontend needs no second discovery pass. Note the question it answers is "where may I use this?", not "where does this API exist?" — the latter still needs the discovery scan.
- The counts come from the permissions bundle, not from the rows on screen. Counting distinct `projectId` values in the response would read the current page rather than the result set — hiding the column on page one and restoring it on page two — and would not be known until rows arrive. Zero counts as "at most one": there is nothing to tell apart, so a tagged resource hides the column.
- The create form additionally requires the current selection to *be* that single creatable project. Otherwise the dropdown renders, so a permissions refresh cannot pull the control out from under a different choice.
- The condition is derived rather than stored, so it re-evaluates as the permissions bundle refreshes and as rows load. A second project appearing brings the control or column back on its own.
- An unrecognised value logs a console warning in development and is treated as absent — including on a view tag, which then falls back to a valid shared tag.
- Hiding never relaxes permissions. Submit remains gated on `create` access to the resolved project and namespace.

`projectId` is injected by the gateway at the resource root rather than declared as a schema property, so the property-level `x-sco-ui-visibility` has no property to attach to. That is why this is a schema-level concept with its own name instead of a `visibility` tag on a field.

It *is* inside the `x-sco-ui-` namespace, unlike `x-sco-status-cel`, because it has a genuine per-view resolution chain — the thing every flat `x-sco-ui-<name>` tag is expected to have.

The value names its condition rather than the author's intent, mirroring `x-sco-ui-visibility: hide-if-null`. The frontend can observe how many projects are in play; it cannot verify a claim that a resource is organization-scoped.

### Example

```json
{
  "components": {
    "schemas": {
      "VirtualMachine": {
        "type": "object",
        "x-sco-ui-project-visibility": "hide-if-single",
        "x-sco-status-cel": "self.status.phase == 'Running' ? 'ready' : self.status.phase == 'Pending' ? 'progressing' : 'unknown'",
        "properties": { ... }
      }
    }
  }
}
```

The `self` variable refers to the full resource instance. Use dot notation to access nested fields (e.g., `self.status.phase`, `self.spec.replicas`).

---

## Relation Extensions

Two tags declare that one kind should be listed on another kind's detail page. They are
mirrors: the difference is which side holds the pointer.

| Extension | Level | Sits on | Value |
|-----------|-------|---------|-------|
| `x-sco-parent-ref` | Property | the **child**, on the field naming its parent | `{ parentKinds: [{ apiVersion, kind }], selector?, statusPath? }` |
| `x-sco-related-ref` | Property | the **core resource**, on the field naming the target | `{ relatedKinds: [{ apiVersion, kind }], selector?: { name?, targetName?, namespace? } }` |

```yaml
# child: VirtualMachineBackup points back at the VM it backs up
vmRef:
  type: object
  x-sco-parent-ref:
    parentKinds:
      - { apiVersion: compute.cloud.stakater.com/v1, kind: VirtualMachine }
      - { apiVersion: compute.cloud.stakater.com/v1, kind: WindowsVirtualMachine }
    statusPath: status.vmRef

# related: VirtualMachine names volumes that carry no reference back
additionalVolumes:
  type: array
  items:
    properties:
      volume:
        type: string
        x-sco-related-ref:
          relatedKinds:
            - { apiVersion: compute.cloud.stakater.com/v1, kind: VirtualMachineVolume }
```

### Resolution

One walk over every schema collects **all** ref tags (a schema may declare several) into a
single registry keyed by *the GVK whose detail page shows the tab*:

| Direction | Registry key | Tab target |
|---|---|---|
| child | each `parentKinds` entry | the schema that holds the tag |
| related | the schema that holds the tag | each `relatedKinds` entry |

Rows are matched client-side in both directions, never with a server `fieldSelector`: the
multi-cluster gateway can merge a downstream rejection into a `200` with empty items, which
would silently hide every row. A child matches when its ref path equals the parent's name; a
related resource matches when its `metadata.name` is among the names the core resource holds.

### Name paths

Derived from where the tag sits, not declared:

1. `<tag path>` when the tagged node is `type: string` or an array of strings — the property holds the name or names.
1. `<tag path>.name` otherwise — the `storageRef: { name }` shape.

Keyed on `string` rather than `object` because `type` is so often absent from CRD schemas.
Reading an untyped object ref as a bare name produces a path pointing at an object, no names,
and a tab that disappears with no trace; the reverse produces a visibly empty tab.

`selector.name` overrides the path on either tag.

### Namespaces

Namespaced targets are looked up in the resource's own namespace unless `selector.namespace`
says otherwise. Its path sits on a different side per tag:

- **parent-ref:** a path on the child holding the parent's namespace, read as a plain path (no
  array hops). A child whose value differs, or is absent, is dropped.
- **related-ref:** a path on the core resource holding each target's namespace, paired per array
  entry with the name (`refs: [{ name, namespace }]`), and may point at another namespace in the
  project. An absent or empty namespace means the resource's own. A namespace that sits beside a
  list of names (`members: [a, b]` plus `membersNamespace`) applies to every name in it; two
  parallel lists are not paired.

```yaml
volumeRefs:
  type: array
  items:
    properties: { name: { type: string }, namespace: { type: string } }
  x-sco-related-ref:
    relatedKinds: [{ apiVersion: compute.cloud.stakater.com/v1, kind: VirtualMachineVolume }]
    selector: { namespace: spec.volumeRefs.namespace }
```

Rows match on namespace and name together. While every name points at the resource's own
namespace only that namespace is listed; one pointing elsewhere lists the target kind across the
project, and the tab then shows a Namespace column. A path that resolves nothing reads as "own
namespace" on a related ref and as a mismatch on a parent-ref, so check it against the schema.
Cluster scoped targets match on name alone.

### Target identity

Rows match on the target's `metadata.name`, unless `x-sco-related-ref` declares
`selector.targetName`, a path on the **target** carrying the identity the names refer to:

```yaml
members:                                  # holds user emails
  x-sco-related-ref:
    relatedKinds: [{ apiVersion: iam.cloud.stakater.com/v1, kind: User }]
    selector: { targetName: spec.parameters.email }
```

Needed whenever a resource is referenced by something other than its object name, which is
the common case: user emails, mesh group names, display names. Without it the tab renders and
lists nothing.

Array hops carry no index and no wildcard: `additionalVolumes.volume` addresses the property
inside every item. Entries lacking the key contribute no name, and names matching no object
match no row, so a heterogeneous array needs no filter expression in the tag.

### Tabs

One tab per relation. The id is `<direction>-<kind>.<group>.<version>` for a child, and
`<direction>-<kind>.<group>.<version>.<field>` for a related ref: GVK and direction are not
unique there, since one schema may name the same kind from several fields (a MeshPolicy rule
names MeshGroups as both source and destination) and each is its own tab. Such tabs are
labelled by field ("Source Group Names"), because the kind would label both the same; a lone
reference to a kind keeps the plain plural label. Two refs on one schema that yield the same id
(related fields sharing a last segment under different parents) keep only the first.
Labels, order and hiding come from [`x-sco-ui.childTabOverrides`](#childtaboverrides) on the
resource in view. The related direction offers no create action: creating the target would
not attach it to the resource in view.

A tab is shown whether or not the resource in view names anything, so every resource of a kind
offers the same tabs; an empty relation renders the panel's empty state. A related tab whose
resource names nothing makes no request, since the names are read off the resource itself.

A **related** relation is dropped entirely when its target kind is absent from the served spec,
or when the viewer has no `list` permission for it. So a tag may be written
ahead of the backend that serves the kind it names, and a cross-group target the viewer cannot
read shows nothing rather than a 403 panel that re-fires on every poll.

Child relations are never dropped for either reason. Discovery is path-based while the registry
is schema-based, so they disagree for a kind served only namespaced, and the "resource type not
found" panel is the only trace that remains.

A related tab also offers neither create nor delete: creating the target would not attach it,
and deleting it would destroy an object other resources still name.

### Not covered

- Reverse lookup ("which VirtualMachines use this volume") — needs an instance scan.
- A condition expression on the ref.

---

## Path-Level Extensions

This extension is placed on an **operation** inside a path item (as a sibling of
`operationId`), not on a schema or a property.

| Extension | Level | Value |
|-----------|-------|-------|
| `x-sco-op-subresource` | Operation | One of `console`, `vnc`, `metrics`, `action` |

### The `x-sco-op-*` family

**Every operation-level tag is prefixed `x-sco-op-`.** The prefix names the
*placement*, the way `x-sco-ui-` names the property-level family — so a CRD author
can see from the name alone where a tag belongs, and tooling can reject an
`x-sco-op-*` tag found on a property without consulting a table. Future
operation-level concepts (label, order, icon, confirm) go here, not under
`x-sco-ui-`, which carries a view-resolution chain that means nothing on an
operation.

This applies to operation-level tags only. The property- and schema-level tags
predate the convention and are deliberately unchanged: renaming them breaks CRD
authors and the backend, so it waits for one coordinated pass.

Consequences of that split, worth stating plainly:

- `x-sco-op-*` tags have no `-detail-` / `-form-` variants and no resolution chain.
  The [resolution order](#resolution-order) applies to `x-sco-ui-*` only.
- **A tag on the wrong level is silently ignored, not rejected.**
  `x-sco-op-subresource` on a property does nothing; `x-sco-ui-label` on an
  operation does nothing. The prefix is the warning.

`x-sco-op-subresource` declares what a subresource endpoint *is*, so the console
can render it without hardcoding paths or kinds:

| Token | Meaning | Rendered as |
|-------|---------|-------------|
| `console` | Serial console over WebSocket | Console tab on the detail page |
| `vnc` | Graphical console over WebSocket (noVNC) | "VNC Console" tab on the detail page, after "Console" |
| `metrics` | Time-series metrics endpoint | Metrics tab on the detail page |
| `action` | An imperative verb on the resource | Entry in the detail page's Actions dropdown |

The verb is taken from the operation the tag sits on, which is why the tag belongs
on the operation rather than the path item — `PUT …/start` stays one fact in one
place.

```json
{
  "/projects/apis/compute.cloud.stakater.com/v1/namespaces/{namespace}/virtualmachines/{name}/start": {
    "put": {
      "operationId": "v1Start",
      "x-sco-op-subresource": "action"
    }
  },
  "/projects/apis/compute.cloud.stakater.com/v1/namespaces/{namespace}/virtualmachines/{name}/console": {
    "get": {
      "operationId": "v1Console",
      "x-sco-op-subresource": "console"
    }
  }
}
```

**Untagged operations are invisible to the console.** This is deliberate: it keeps
the `/status` subresource, present on every resource, out of the UI without a
denylist. Tagging is opt-in.

**Do not infer meaning from the path segment.** The paths follow KubeVirt —
`/console` serves the serial console and `/vnc` the graphical one — but only the
tag says which is which. Because placement lives in the spec, moving a console
endpoint is a one-line spec change with no frontend release.

### Actions and What They Carry

An `action`-tagged operation produces a dropdown entry whose id is the path segment
and whose label is that segment humanized (`start` → "Start"). It carries no icon,
confirmation dialog, ordering, or enablement predicate — a path tag cannot express
those today.

---

## What's Next?

- [Controlling Console UI Rendering](../../how-to-guides/provider/control-ui-rendering.md) — Task-oriented guide to the most used tags
- [Modelling Child Resources](../solutions/modeling-child-resources.md) — List a claim's children on its detail page with `x-sco-parent-ref`
- [Modelling Related Resources](../solutions/modeling-related-resources.md) — List the claims a claim names with `x-sco-related-ref`
- [Console Overview](../../console/overview.md) — How consumers experience the console
