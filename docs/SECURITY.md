# Security and data protection

Tax data is highly sensitive. TaxBridge follows a security-first development approach.

## Repository rules

- no real taxpayer data;
- no certificates, passwords, tokens or private keys;
- synthetic fixtures only;
- dependency and secret scanning;
- clear separation of public documentation and private test environments.

## Application rules

- least-privilege access;
- encryption in transit and at rest;
- explicit user confirmation before transmission;
- immutable audit events for important changes;
- configurable retention and deletion;
- export of user-owned data;
- separate tenant boundaries for future professional workflows.

## ERiC boundary

Official ERiC libraries and restricted developer materials are not committed to this public repository. They will be installed only in controlled development or deployment environments in accordance with the applicable official conditions.

## Responsible disclosure

Please do not publish personal tax data or credentials in issues. Security reports should be sent privately to the repository owner before public disclosure.
