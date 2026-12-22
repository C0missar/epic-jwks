# epic-jwks

Public pages for **Personal Records**, a personal tool that downloads my own health records
(and my household's, each with their own sign-in) from health care providers and Medicare to my own
computer.  It is not a public app or a business.  The same documents apply to every registration:
Epic, athenahealth, Oracle Health, and CMS Blue Button.  (Epic lists the app under its earlier name, "Stan Ward Personal Records.")

| File | What it is |
|---|---|
| [privacy.html](https://c0missar.github.io/epic-jwks/privacy.html) | Privacy policy |
| [terms.html](https://c0missar.github.io/epic-jwks/terms.html) | Terms of service |
| [readme.txt](https://c0missar.github.io/epic-jwks/readme.txt) | The same terms as plain text (the terms address on the Epic registration) |
| [epic-public-jwks.json](https://c0missar.github.io/epic-jwks/epic-public-jwks.json) | Public signing key for production registrations |
| [epic-public-jwks-nonprod.json](https://c0missar.github.io/epic-jwks/epic-public-jwks-nonprod.json) | Public signing key for test (non-production) registrations |

The key files hold **public** keys only.  They let a health record system verify that a sign-in request
really came from this app.  The matching private keys never leave my own computer and are not stored
here.

Contact: Stan@StanWard.net
