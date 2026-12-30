# Product scope

## User groups

### Freiberufler and Einzelunternehmen

- structured income and expense capture;
- invoice and transaction import;
- EÜR-oriented preparation;
- UStVA preparation;
- understandable validation messages.

### Small and medium-sized businesses

- multiple users and approval roles;
- reusable company master data;
- accounting-system imports;
- period closing;
- audit trails;
- later expansion to corporate tax workflows.

### Steuerkanzleien and service providers

- multiple clients;
- separation of client data;
- review queues;
- handover and protocol management;
- controlled permissions.

### Payroll and finance departments

- future payroll-related tax workflows;
- data exports and ERP integration;
- versioned submission history.

## First milestone: UStVA

The first milestone is not an attempt to implement every German tax form. It is a controlled end-to-end workflow for one concrete data family:

```text
Business transactions
  -> tax classification
  -> UStVA data model
  -> field mapping
  -> consistency checks
  -> review report
  -> XML boundary
  -> official adapter later
```

## Non-goals

The first milestone will not:

- provide individual tax advice;
- promise legally binding tax calculations;
- submit data without explicit confirmation;
- store ELSTER credentials;
- copy or redistribute restricted ERiC materials;
- pretend that a mock validator is an official ELSTER validator.
