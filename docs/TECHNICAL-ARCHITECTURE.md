# Technical architecture

## Components

### Domain model

A versioned internal model represents companies, tax periods, transactions, invoices, tax classifications and submission drafts.

### Form registry

The form registry stores:

- form and data-type identifiers;
- tax year and version;
- field identifiers;
- labels and descriptions;
- data types and allowed values;
- required conditions;
- relationships to other fields;
- source and version metadata.

### Validation engine

Validation is separated into:

1. basic type and format validation;
2. deterministic business and calculation rules;
3. official ERiC validation after the adapter is available.

Each validation result includes a field identifier, severity, explanation and source rule.

### XML mapping layer

The mapping layer transforms the internal model into a version-specific XML representation. It is isolated so that a new tax year can be added without rewriting the user interface.

### ERiC adapter boundary

The adapter is the only component permitted to access ERiC. It will:

- receive a validated internal payload;
- select the correct data type and version;
- generate the official transfer structure;
- call validation functions;
- return structured errors and hints;
- perform transmission only after explicit approval;
- persist the official response and protocol.

## Local-first development

The first prototype should run with:

- synthetic fixtures;
- a mock ERiC adapter;
- deterministic tests;
- no network requirement for local validation;
- no production credentials.

This makes it possible to build the product before official developer materials are available.

## Release handling

Tax rules and schemas are versioned. A release must identify:

- supported tax year;
- supported data type;
- schema version;
- validation-rule version;
- mapping version;
- test-fixture version.

A submission draft must never silently change its interpretation after a version update.
