# Inera's FHIR repositories

Inera's FHIR content is split into three layers, each with its own IGs:

| Layer | What it describes | Repository | Implementation Guide (CI build) |
|:---|:---|:---|:---|
| **Service** | What an implementer of a service needs: supported profiles, mapping to service contracts, how the service applies the regulatory framework | [1177-on-FHIR](https://github.com/Inera-AB/1177-on-fhir) | [CI build](https://inera-ab.github.io/1177-on-fhir/) |
| | | [Formulärtjänsten](https://github.com/Inera-AB/ig-formular-r5) | [CI build](https://inera-ab.github.io/ig-formular-r5/) |
| **Clinical domain** | Clinical profiles and mapping to the information model | [JoL-on-FHIR](https://github.com/Inera-AB/jol-on-fhir) | [CI build](https://inera-ab.github.io/jol-on-fhir/) |
| **Common** | Base data (Patient, Practitioner, PractitionerRole, Organization, HealthcareService) | [Inera Core](https://github.com/Inera-AB/inera-core) | [CI build](https://inera-ab.github.io/inera-core/) |
| | Regulatory layer for PDL and SVOD (Provenance, meta, log) | [Inera PDL och SVOD](https://github.com/Inera-AB/inera-pdl-svod) | [CI build](https://inera-ab.github.io/inera-pdl-svod/) |

Cross-cutting components such as federation, block control and common API patterns are described once on the [landing page](https://github.com/Inera-AB/Inera-FHIR-landingpage) at [fhir.inera.se](https://fhir.inera.se).

## Two examples

**Formulärtjänsten: an Inera API.** Inera runs the service and exposes a FHIR API that care systems connect to. The IG describes the API: form templates (`Questionnaire`), form requests (`ServiceRequest`) and form responses (`QuestionnaireResponse`). It replaces the service contract `infrastructure:eservicesupply:forminteraction`.

**1177-on-FHIR: a FHIR consumer.** 1177 consumes information that care systems provide through their own FHIR APIs. The IG tells those producers which profiles 1177 supports, picked from JoL-on-FHIR and Inera Core, and how 1177 applies the regulatory framework. The first information set is fasta kontakter, which replaces the service contract `GetCareManagers`.

## Other repositories

| Repository | What it is |
|:---|:---|
| [Inera-FHIR-landingpage](https://github.com/Inera-AB/Inera-FHIR-landingpage) | Source for [fhir.inera.se](https://fhir.inera.se) |
| [EI-on-FHIR](https://github.com/Inera-AB/EI-on-FHIR) | FHIR pointer API on top of the engagement index (support service) |
| [EHDS-TK](https://github.com/Inera-AB/EHDS-TK) | Inera EHDS |
| [IneraFHIRTemplate](https://github.com/Inera-AB/IneraFHIRTemplate) | Template that every IG repository is created from |
| [fhir-ig-workflows](https://github.com/Inera-AB/fhir-ig-workflows) | Shared build and release workflows |

## How an IG gets published

Every IG repo is created from [IneraFHIRTemplate](https://github.com/Inera-AB/IneraFHIRTemplate) and calls the shared workflows in [Inera-AB/fhir-ig-workflows](https://github.com/Inera-AB/fhir-ig-workflows). There is no custom publish script per repo, and no release-please — releases are published with **IG Publisher's own `-go-publish` mode**, and versions are bumped by hand.

```
  ┌───────────────────┐
  │ IneraFHIRTemplate │
  └───────────────────┘
            │  Use this template
            ▼
  ┌──────────────────────────┐
  │ new IG repo (FSH source) │
  └──────────────────────────┘
                │  push: main / develop / feature/** / support/**
                ▼
  ┌────────────────────────────────┐
  │ build.yml                      │
  │ FSH --> SUSHI --> IG Publisher │
  └────────────────────────────────┘
                   │
                   ▼
  ┌──────────────────────────────────────────────┐
  │ own GitHub Pages: inera-ab.github.io/<repo>/ │
  │ + dispatch ig-deployed --> updates the       │
  │   fhir-portal catalog row (no version yet)   │
  └──────────────────────────────────────────────┘
                          │
                          ▼
    tag "1.2.0" (no "v")   --or--   manual run on a branch
                          │
                          ▼
  ┌───────────────────────────┐
  │ release.yml               │
  │ publisher.jar -go-publish │
  └───────────────────────────┘
                │
                ▼
  ┌──────────────────────────────────────────────────┐
  │ tag     --> inera-ab/fhir-portal                 │
  │             (fhir.inera.se/ig/<name>/<version>/) │
  │ manual  --> inera-ab/fhir-portal-test            │
  │             (test only -- never fhir.inera.se)   │
  └──────────────────────────────────────────────────┘
                            │
                            ▼
  ┌────────────────────────────────────────┐
  │ fhir.inera.se/ig/                      │
  │ catalog of every IG -- a row can exist │
  │ before the IG has its first release    │
  └────────────────────────────────────────┘
                       │
                       ▼
  ┌──────────────────────┐
  │ package-feed.xml /   │
  │ publication-feed.xml │
  └──────────────────────┘
              │  diff saved as a build artifact
              ▼
  ┌───────────────────────────────────┐
  │ HL7 FHIR/ig-registry              │
  │ (PR not sent yet -- IGs aren't on │
  │  packages.fhir.org until it is)   │
  └───────────────────────────────────┘
```

A few things worth knowing that aren't obvious from the diagram:

- **The catalog on `fhir.inera.se/ig/` updates on every push, not just releases.** `build.yml` fires the same `ig-deployed` event as `release.yml`, just with no version attached — the same way HL7's own IGs show a rolling CI build alongside their releases. That's why some rows there have no version tag yet.
- **Releases are real IG Publisher releases**, not a hand-rolled copy of the output folder: `-go-publish` owns `package-list.json`, `history.html`, the version banners on every page, and the package/publication feeds.
- **A manual run of `release.yml` on a branch is a test publication** to `inera-ab/fhir-portal-test` — it never touches `fhir.inera.se`.
- **The package/publication feeds already exist**, but Inera hasn't opened the PR to [`FHIR/ig-registry`](https://github.com/FHIR/ig-registry) yet, so published IGs don't show up on [packages.fhir.org](https://packages.fhir.org) yet either.


