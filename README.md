# Personal Health Records Retriever

A personal-use application that retrieves the developer's own medical records from his healthcare providers through their standard patient-access FHIR APIs, as provided for under HIPAA's right of access and the 21st Century Cures Act.

The application is used by one person, for his own records only. It is not offered to or used by anyone else.

## How it works

- **Standard:** SMART App Launch (standalone launch) with FHIR R4.
- **Client type:** Confidential client authenticating with signed JWTs (RS384). The private keys never leave the user's computer.
- **Access:** Read-only. The application never creates, changes, or deletes data in a provider's system.
- **Data scope:** USCDI data elements made available through each provider's patient-access API.
- **Storage:** Retrieved records are stored only on the user's own computer. There is no server, cloud storage, analytics, or third-party sharing.
- **Revocation:** Access can be revoked at any time from each provider's patient portal.

## Public keys

This repository publishes only the application's **public** signing keys:

- Production: [`jwks.json`](https://c0missar.github.io/epic-jwks/jwks.json)
- Non-production: [`jwks-nonprod.json`](https://c0missar.github.io/epic-jwks/jwks-nonprod.json)

## Privacy

See the [privacy policy](https://c0missar.github.io/epic-jwks/privacy.html).

## Contact

GitHub: [C0missar](https://github.com/C0missar)
