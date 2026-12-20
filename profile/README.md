# Inera's FHIR repositories

Inera is moving its national e-health services from SOAP/RIV-TA to REST/FHIR R5. The specifications are published as Implementation Guides (IGs) at [fhir.inera.se](https://fhir.inera.se), and their source lives here.

## How the IGs are structured

The content is split into three layers. An IG only describes what belongs to its own layer and refers to the others.

| Layer | What it describes | Repository | Implementation Guide (CI build) |
|:---|:---|:---|:---|
| **Service** | Service IG for 1177 in FHIR R5: supported profiles, mapping to service contracts, and the service’s implementation of applicable regulations. The first information domain to be covered is Permanent Care Contacts. | [1177-on-FHIR](https://github.com/Inera-AB/1177-on-fhir) | [CI build](https://inera-ab.github.io/1177-on-fhir/) |
| **Service** | 1177 formulärhantering (Formulärtjänsten) — FHIR R5 Implementation Guide | [Formulärtjänsten](https://github.com/Inera-AB/ig-formular-r5) | [CI build](https://inera-ab.github.io/ig-formular-r5/) |
| **Clinical domain** | Patient journal and medications domain. Clinical profiles and mapping to the information model. Currently supporting Permanent Care Contacts | [JoL-on-FHIR](https://github.com/Inera-AB/jol-on-fhir) | [CI build](https://inera-ab.github.io/jol-on-fhir/) |
| **Common** | Base data: Patient, Practitioner, PractitionerRole, Organization, HealthcareService | [Inera Core](https://github.com/Inera-AB/inera-core) | [CI build](https://inera-ab.github.io/inera-core/) |
| | Regulatory layer for PDL and SVOD: Provenance, meta and log | [Inera PDL och SVOD](https://github.com/Inera-AB/inera-pdl-svod) | [CI build](https://inera-ab.github.io/inera-pdl-svod/) |

- A **service IG** picks the clinical profiles it supports and applies all or parts of the regulatory layer.
- A **clinical domain IG** refers to the base data in Inera Core.
- **Inera Core** builds on HL7 Sweden's base profiles. Other IGs inherit from Inera Core, not directly from the base profiles.

Cross-cutting components such as federation and token service, block and consent control, common API patterns and the SOAP ↔ FHIR adapter are described once on the [landing page](https://github.com/Inera-AB/Inera-FHIR-landingpage) at [fhir.inera.se](https://fhir.inera.se). A service IG states its choices and deviations and links there.

## Two examples

### Formulärtjänsten: an Inera API

Inera runs the service and exposes a FHIR API that care systems connect to. Care systems are the clients; Inera is the server.

- **IG:** [ig-formular-r5](https://github.com/Inera-AB/ig-formular-r5)
- **Resources:** form templates (`Questionnaire`), form requests (`ServiceRequest`) and form responses (`QuestionnaireResponse`)
- **Replaces:** the service contract `infrastructure:eservicesupply:forminteraction` 2.1

### 1177-on-FHIR: a FHIR consumer

1177 consumes information that care systems provide through their own FHIR APIs. Care systems are the servers; 1177 is the client. The IG tells producers what 1177 needs. The first information set is fasta kontakter, which replaces the service contract `GetCareManagers`:

| Layer | What 1177 uses for a fast vårdkontakt |
|:---|:---|
| Clinical content ([JoL-on-FHIR](https://github.com/Inera-AB/jol-on-fhir)) | `CareTeam` (profile `IneraCareManager`): `identifier` for the record's id, `subject` for the patient, `category` = `fast-kontakt`, `participant.role` = fast vårdkontakt, `participant.member` → `PractitionerRole` with position and unit |
| Base data ([Inera Core](https://github.com/Inera-AB/inera-core)) | `Patient`, `PractitionerRole`, `Practitioner`, `Organization` with personnummer and HSA-id |
| Regulatory layer ([Inera PDL och SVOD](https://github.com/Inera-AB/inera-pdl-svod)) | `meta.source` = the source system's `Endpoint` in the service catalogue; `meta.security` = `NOPAT` if the record must not be shown to the patient; a `Provenance` "delivery note" with `target` = the `CareTeam`, `custodian` = the care unit (HSA-id) and `onBehalfOf` = the care provider (HSA-id) |

The search 1177 makes against each producer:

```
GET [base]/CareTeam?subject:identifier=http://electronichealth.se/identifier/personnummer|191212121212
    &category=fast-kontakt
    &_revinclude=Provenance:target
```

Block control, the purpose of access (taken from the access token) and logging are done by the producer that discloses the information. Aggregation across producers, based on an index, is done in the infrastructure.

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


