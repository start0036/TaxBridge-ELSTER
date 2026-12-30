# TaxBridge ELSTER

**German tax data, forms, validation and future ELSTER/ERiC integration**

TaxBridge ELSTER is an independent software project for preparing, explaining and validating German tax data. The product is designed for freelancers, sole traders, small and medium-sized businesses, tax offices and payroll/accounting service providers.

> **Project status:** active product development / pre-ERiC integration  
> **Important:** TaxBridge is not an official ELSTER product and does not currently claim access to ERiC or the ELSTER production system.

## Product vision

Tax software should not force users to copy the same information into several complicated forms. TaxBridge is designed as a structured workflow:

1. Capture business and accounting data once.
2. Map the data to the relevant German tax forms.
3. Explain dependencies between fields and forms.
4. Validate the data before submission.
5. Show the user every blocking error and warning.
6. Let the user approve the final dataset.
7. Use the official ELSTER/ERiC integration for final validation and transmission once access is approved.

## Initial product scope

The first product milestone focuses on:

- Umsatzsteuer-Voranmeldung (UStVA)
- Einnahmenüberschussrechnung (EÜR)
- structured invoice and transaction data
- field and form dependency modelling
- year-specific tax data versions
- offline pre-validation
- review reports and audit trails
- XML generation behind a versioned adapter boundary

The platform is designed to expand later to Einkommensteuer, Gewerbesteuer, Körperschaftsteuer, Lohnsteuer and professional multi-client workflows. The roadmap is deliberately staged; the project does not claim that every form is already implemented.

## Architecture

```text
User interface
      |
TaxBridge domain model
      |
Form knowledge graph and validation engine
      |
Versioned XML mapping layer
      |
Offline pre-validator / mock ERiC adapter
      |
Official ERiC adapter (developer access required)
      |
ELSTER validation and transmission
```

The product-specific user interface, data model, explanations and workflow are independent from ERiC. ERiC is planned as the official validation and transmission adapter, not as the whole product.

## Offline validation strategy

Before official ERiC access is available, TaxBridge can develop:

- a versioned form and field registry;
- XML schema-aware data structures;
- field dependency rules;
- calculation and consistency checks;
- user-friendly error explanations;
- synthetic test cases;
- a mock transmission boundary.

After official developer access is granted, the ERiC release documentation, schemas and plausibility rules can be integrated into the official adapter. No ERiC binaries, credentials or restricted materials are committed to this public repository.

## Intended users

- Freiberufler
- Einzelunternehmen
- small and medium-sized businesses
- finance departments
- Steuerkanzleien
- bookkeeping and payroll service providers
- software vendors integrating German tax workflows

## Development roadmap

- [x] Define product vision and user groups
- [x] Define ERiC-independent architecture
- [x] Define UStVA-first scope
- [x] Create ELSTER developer application documentation
- [ ] Implement the internal tax data model
- [ ] Implement a first UStVA form registry
- [ ] Implement offline pre-validation with synthetic data
- [ ] Add XML mapping and schema tests
- [ ] Register as an ELSTER software manufacturer/developer
- [ ] Request access to the official Developer Test Kit / ERiC release
- [ ] Integrate the official ERiC adapter
- [ ] Complete official test and approval steps
- [ ] Release a production-ready version

## Security and compliance principles

- no real taxpayer data in this repository;
- synthetic fixtures only;
- no ELSTER passwords, certificates or API keys in source control;
- explicit user approval before transmission;
- separate development, test and production environments;
- audit logging for imports, changes, validation and transmission;
- data minimisation and user-controlled deletion/export;
- no reverse engineering of ELSTER;
- no claim of official ELSTER affiliation.

## Documents

- [Product scope](docs/PRODUCT-SCOPE.md)
- [Technical architecture](docs/TECHNICAL-ARCHITECTURE.md)
- [ELSTER developer registration statement](docs/ELSTER-REGISTRATION.md)
- [UStVA offline validation concept](docs/USTVA-OFFLINE-VALIDATION.md)
- [Security and data protection](docs/SECURITY.md)
- [Roadmap](ROADMAP.md)

## Disclaimer

TaxBridge ELSTER is software under development. It is not tax, legal or financial advice and does not replace a qualified tax adviser. Official transmission capability depends on successful registration, technical integration and approval through the ELSTER developer process.
