# LuxOS — Witness System

LuxOS is an **in-development, Linux-based Witness / continuity architecture and collection of local-first tooling** intended to preserve records, provenance, continuity, and user control across devices and services.

It is **not currently a finished operating system, finished commercial product, or fully automated end-to-end system**.

## Purpose

LuxOS is being developed around:

- evidence and source preservation;
- integrity verification and provenance;
- long-term continuity across devices and services;
- local-first / offline-first workflows where practical;
- operator-controlled authority boundaries;
- reducing manual reconstruction and synchronization work.

## Core Principles

- User sovereignty
- Preserve originals
- Cryptographic verification where implemented
- Provenance tied to artifacts
- Historical records are preserved rather than silently rewritten
- AI interpretation is not source evidence
- Cloud convenience is not sovereign authority
- Planned capability must not be presented as deployed capability

## Current Architecture

Current canonical topology:

```text
PX9 -> PX5 -> NX1
```

- **PX9** — mobile Commander / field interface
- **PX5** — security gateway / SSH jump host
- **NX1** — primary Brain / compute / local Witness host
- **Google Drive** — cloud bridge / transport / search / relay surface
- **GitHub** — public design / documentation / version-history surface

See:

- [Current architecture source of truth — 2026-08-15](docs/CURRENT_ARCHITECTURE_2026-08-15.md)
- [Current implementation status — 2026-09-12](docs/CURRENT_STATUS_2026-09-12.md)

## Current Status

Active development.

Some narrow components and continuity paths are working and have been verified, including a revision-aware Google Drive -> NX1 intake path and an automatic revision-drift watcher for specifically configured continuity records.

The larger LuxOS vision remains incomplete. Generalized synchronization, full unattended automation, calendar integration, finished Android integration, reliable cloud-independent operation, and a finished commercial deployment are **not yet established**.

This repository is a **public provenance / design / publication surface**. It does not contain the complete live implementation, private source records, or the full NX1 evidence corpus.

## Historical Note

Earlier README versions and architecture descriptions remain preserved in Git history. They document real stages of the project and should not be silently rewritten as though those stages never existed.

## Author

Terry Michael Albertson  
Founder — Albertsons Mobile Mechanic LLC


---

## October 18, 2026 — Current Engineering & Career Showcase (append-only update)

**This dated section supersedes the earlier "Current Status" summary for recent milestones while preserving the September historical snapshot above.** For the latest public, evidence-bounded position, see:

- **[October 18 implementation status](docs/CURRENT_STATUS_2026-10-18.md)** — verified vs. lab-only vs. still unfinished.
- **[Engineering showcase](docs/ENGINEERING_SHOWCASE_2026-10-18.md)** — five practical, source-classified integration and verification case studies.
- **[Professional capabilities and collaboration](docs/PROFESSIONAL_PROFILE.md)** — operator experience, relevant tools, and roles/projects of interest.
- **[GitHub operator profile](https://github.com/TA8686)** — employment, project and collaboration introduction.

### Broader platform intent

LuxOS is not limited to Witness record storage or a Google Drive sync script. It is an in-development **contextual automation and software-workshop architecture** spanning Python/Linux workflows, revision-aware evidence and retrieval, mobile/network-edge interfaces, optional cloud and local models, and authorization-gated job handling. Its larger aim is a reusable environment for building other systems, with practical applications for small businesses and field service.

### Selected documented progress

- Configured Google Drive revision intake and local Witness retrieval have been demonstrated for selected registered documents.
- HP↔NX1 development/file exchange and bounded PX9↔NX1 messaging have separate recorded acceptance tests.
- An isolated Witness-to-R3 laboratory path verified evidence preparation, artifact reuse and duplicate-queue prevention; **not** unattended production worker execution.
- A synthetic, model-identified `llama3.2:1b` response packet was published to Google Drive and independently retrieved. The incomplete answer remains **pending human review**; the packet alone does not prove the whole inference/orchestration chain.
- In a human-supervised cross-model test, an architectural history error was detected and corrected against date-specific source records.

**Maturity boundary:** These are bounded demonstrations, not complete platform certification. Production customer deployment, comprehensive automation, security isolation of untrusted workloads and repeatable revenue remain future work.

The original content above remains here unchanged for historical provenance. Future corrections should likewise carry a date and source-backed test scope.

---

## November 8, 2026 — Independent open-source engineering

**[Read the November 8 open-source engineering record](docs/OPEN_SOURCE_ENGINEERING_2026-11-08.md)** for evidence-scoped Python regression work in two public projects:

- [watchdog PR #1417 review comment](https://github.com/gorakhargosh/watchdog/pull/1417#issuecomment-6724199052): a reproducible deleted-entrypoint case, an isolated locally tested guard, and a public review offering the finding to the existing PR author.
- [fsspec issue #2199](https://github.com/fsspec/filesystem_spec/issues/2199): two baseline-failing concurrent-handle tests that passed against the separately evaluated third-party [PR #2194](https://github.com/fsspec/filesystem_spec/pull/2194).

These are **external laboratory/testing and review results**, not new LuxOS production components, completed upstream merges, or claims of authorship over others' proposals. The upstream checkouts and private project evidence were kept separate from LuxOS production; sensitive local paths and records are not published.

---

## December 13, 2026 — Working Android-to-Linux AI application

**[Read the end-to-end engineering case study](docs/ANDROID_LINUX_INTEGRATION_2026-12-13.md).** A deployed native Android client now communicates with a Linux-hosted local AI backend through a rootless, authenticated relay. Scoped live acceptance demonstrated indexed historical retrieval, locally executed Llama inference, source excerpts, SHA-256 receipt verification and conversation retention after normal application reopening.

An initial response-contract defect was reproduced, corrected with a one-field source change, regression-tested and deployed with backup and rollback controls. The synthesis remains unverified and truncated; the receipt is not an independent Witness signature. General reliability, device autonomy and commercial readiness remain unverified. This is a functioning client/backend prototype, not completion of LuxOS.

---

## December 14, 2026 — From automotive diagnostics to distributed systems

Terry Michael Albertson is an automotive mechanic, founder of Albertson's Mobile Mechanic, LLC, and a self-taught systems developer using AI-assisted engineering. His approach transfers mechanical diagnostic principles to computing: establish a baseline, recognize patterns, isolate faults, test deterministically where practical, verify the repair and preserve evidence. See the [professional profile](docs/PROFESSIONAL_PROFILE.md).

**[New engineering case study: Android edge reliability and release verification](docs/EDGE_RELEASE_RELIABILITY_2026-12-14.md).** Following the December 13 prototype, scoped tests demonstrated supervised local inference, signed artifact delivery, independent expiration checks, process-crash recovery and autonomous updater reporting. Linux also independently verified the retained Android authorization. These results update the earlier December 13 supervision and release-discovery status; automatic installation, recurring central receipt ingestion, physical power-loss durability and full production readiness remain unverified.

### Platform direction: contextual information management

LuxOS is intended to associate files by content, subject, date, source identity, provenance and relationships rather than relying on filenames alone. A numbered screenshot, scanned document or PDF may belong to several contexts without duplicating the original. The objective is to integrate existing catalog, subject-classification and association capabilities into a policy-controlled retrieval workflow. Comprehensive historical classification and automatic indexing across all connected devices and services have not been established.

The wider project also includes a network gateway, a Wi-Fi relay that does not require a cellular subscription, and an operator thin-client development path. These are functional roles and development directions, not a claim of full mesh-wide operational acceptance. Cloud connectivity complements selected local capabilities rather than replacing them. AMM remains an intended practical small-business application; no customer deployment or revenue is implied.


## Public engineering milestones

See the [public engineering milestones](docs/PUBLIC_MILESTONES.md) for dated results, validation boundaries and proposed research.
