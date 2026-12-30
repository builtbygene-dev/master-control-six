# Master Control Six (MC6)

**A human-governed, AI-assisted production control system for a fictional short-form newsroom.**

MC6 is a portfolio project exploring how a small creative operation can turn an episode concept into an organized, reviewable production package. It addresses a practical problem: coordinating scripts, reusable creative assets, audio, captions, rendering, approvals and delivery without relying on a person to manually reassemble the workflow every day.

> **Project status:** Prototype and controlled offline evaluation. This repository is a documentation-only portfolio showcase. It contains no application source, private assets, account configuration, executable release, or production deployment. It does not claim public launch, monetization, production security acceptance, or unattended live publishing.

## Product goals

- Reduce repetitive handoffs and repetitive status checks without removing creative ownership.
- Make production state and human approval explicit and auditable.
- Keep content provenance, creative quality, rights and safe delivery visible before release.
- Create a repeatable short-form production process that can expand incrementally.

## What has been demonstrated

- An offline prototype rehearsal produced a vertical video with audio and captions using synthetic test material. It was a technical rehearsal, not a public-ready episode.
- Isolated workflow tests exercised local scheduling, staging, approval and error handling. A targeted remediation addressed unsafe interpretation of publishing state; regression evidence was recorded. Live publishing was not exercised.
- A selected source-only recovery snapshot was restored and checked for integrity. This is separate from the public documentation showcase and does not represent an executable release.

The project remains **under development**. Media rights clearance, final creative review, production boundary verification and independent acceptance are separate requirements.

## Conceptual workflow

```mermaid
flowchart LR
    A[Episode brief] --> B[Script and timing plan]
    B --> C[Asset and audio preparation]
    C --> D[Render and quality review]
    D --> E{Owner approval}
    E -->|Revise| B
    E -->|Approve| F[Local dry-run delivery package]
    F -. Separate release authorization .-> G[Future publication]
```

This diagram shows conceptual product responsibilities rather than implementation topology or private service connections. The final publication step is intentionally shown as a future, separately authorized stage.

## Technology stack and architecture

| Layer | Verified development stack | Role |
| --- | --- | --- |
| Local application | Python, FastAPI, Uvicorn and Pydantic | API, workflow state, validation and orchestration |
| User interface | HTML and JavaScript | Episode preparation, review and operator controls |
| Media processing | FFmpeg and Pillow | Local audiovisual rendering and image preparation |
| AI/provider adapters | Python SDK integrations for model and voice services | Assist with script and audio workflows; production access is not validated |
| Verification and recovery | Python and JavaScript test suites, Git, SHA-256 | Controlled regression checks and integrity-verified checkpoints |

Development uses a local Windows environment. The prototype's conceptual architecture separates the operator interface, backend workflow/state and approval checks, media processing, and delivery staging. These are technology choices verified from the development evidence, not a claim of a deployed cloud architecture.

## Engineering evidence at the latest local checkpoint

- **262 passing regression test identities; 17 documented exclusions.** Controlled offline suite, not production assurance.
- **20 targeted publishing-guard test cases.** Confirmed rejected requests created no staged delivery packets; the exercise used controlled mocks with zero live dispatch.
- **69 of 69 files matched** by SHA-256 in an authorized restore of a separately screened private source-only recovery snapshot; all 78 Git objects matched.

These counts are checkpoint-specific, not a claim of full test coverage, independent security certification, public availability or application adoption.

## Product management case study

Read [the case study](CASE-STUDY.md) for the problem, scope, product-owner decisions, governance, validation and next milestones. Evidence is summarized to avoid exposing implementation details or private creative assets.

## Proposed public demo (not yet produced)

- A synthetic, anonymized workflow storyboard showing the brief-to-approval path.
- Three redacted interface stills showing a fictional episode, a review screen and a blocked delivery state.
- A short synthetic demo illustrating approval and local staging, with no actual account, provider, gameplay or production data.

Screenshots or demo files will be included only after their assets, rights and disclosure scope are separately reviewed and approved.

## Usage and licensing

The repository is intended for portfolio review, not installation or use as software. Application code, private materials and operational records are not included. Documentation rights retained by Eugene Dyson. No open-source license or software rights are granted.
