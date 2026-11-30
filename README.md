# Me deben mi sueldo · I was not paid (Arizona)

A free, ad-free, zero-tracking, Spanish-first page (Spanish and English). One job: you were not paid, so what do you gather, where do you file, and what does Arizona law say. Rules are quoted from azleg.gov and the U.S. Department of Labor; our own plain-word lines are labeled. No build step: plain HTML, CSS and one small JS file.

Status: private draft. Planned address once shipped: https://brianallengit.github.io/me-deben-mi-sueldo-az/

Facts and how each was checked: [docs/SOURCES.md](docs/SOURCES.md). Spanish that needs a native read: [docs/NEEDS-NATIVE-READ.md](docs/NEEDS-NATIVE-READ.md). Check results: [docs/DEFINITION-OF-DONE.md](docs/DEFINITION-OF-DONE.md).

Privacy: no cookies, no storage, no analytics, no ads, no outside scripts or fonts; a strict Content Security Policy blocks outside requests. Language lives only in the address (`?lang=en`).

Audit: `tools/audit.js` runs in the Playwright Docker image (axe, overflow, screenshots, icons, og image). No dependencies are added to the repo.

License: MIT, see `LICENSE`.
