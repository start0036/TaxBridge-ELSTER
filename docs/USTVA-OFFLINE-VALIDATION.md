# UStVA offline validation concept

## Objective

Provide a local preparation and validation workflow for Umsatzsteuer-Voranmeldung data without sending anything to the tax administration.

## Validation layers

### Layer 1: structural validation

- XML or internal object shape;
- field type;
- date and number format;
- required nodes;
- allowed values;
- version compatibility.

### Layer 2: business validation

- arithmetic consistency;
- tax-rate consistency;
- required-field conditions;
- mutually exclusive fields;
- dependent fields;
- period and correction logic;
- cross-field warnings.

### Layer 3: official validation

After official ERiC access is available, the generated dataset is passed to the official adapter for the final validation result.

## User workflow

1. User imports or enters business data.
2. TaxBridge classifies transactions.
3. The application maps data to the UStVA model.
4. Local validation runs immediately.
5. Errors and warnings are shown with field-level explanations.
6. The user corrects the draft.
7. The draft can be revalidated without transmission.
8. Transmission is a separate, explicit action.

## Example result

```json
{
  "valid": false,
  "errors": [
    {
      "field": "Kz66",
      "severity": "error",
      "message": "The declared amount is not consistent with the calculated amount."
    }
  ],
  "warnings": []
}
```

The example is synthetic and does not represent an official ELSTER result.

## Important boundary

A local validator built before ERiC access is a pre-validator. It must not be presented as an official ELSTER validation result. The official adapter becomes the authoritative final validation step once the project is approved and integrated.
