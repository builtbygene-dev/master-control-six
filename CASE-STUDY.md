# Master Control Six — Product Management Case Study

**Portfolio documentation draft | Prototype, not a production launch**

## 1. The challenge

A small fictional short-form newsroom is a useful setting for testing AI orchestration. Producing an episode repeatedly involves editorial planning, dialogue, assets, audio, captions, rendering, approvals and platform preparation. A founder performing every handoff manually cannot easily scale production while pursuing other projects. Unsupervised automation, however, can compromise quality, rights, costs or release control.

**Product objective:** reduce the amount of repetitive operational work a founder must perform while retaining responsibility for the creative outcome, financial commitments and publication decisions.

The users initially considered were a single product/creative owner, supporting AI-assisted engineering and operations workflows, and eventually a repeatable production process. This was a founder-led internal prototype, not a validated commercial product with external users. No revenue, adoption or retention claims are made.

## 2. Product role and scope

The Product Owner initiated the product concept, defined the fictional newsroom's creative direction, established its intended episode format, selected priorities, decided review gates and authorized risk-sensitive changes. AI assistants helped translate requirements into implementation plans, code, tests, research and evidence packages. AI implementation is attributed to the assisted engineering workflow rather than asserted as personally hand-written by the Product Owner.

| Responsibility | Product Owner | AI-assisted team |
| --- | --- | --- |
| Product vision and intended audience | Defined the concept, product goals and creative constraints | Structured proposals and tradeoffs |
| Prioritization and scope | Chose workflow priorities and deferred nonessential improvements | Produced bounded assignments and identified dependencies |
| Acceptance and risk | Defined approvals, spending limits, release and disclosure boundaries | Implemented and verified authorized work; reported gaps |
| Creative quality | Evaluated rehearsal, voices, timing, captions and presentation | Prepared rehearsal artifacts and proposed corrections |
| Engineering and QA | Reviewed evidence and made release/readiness decisions | Built prototype, exercised controlled tests, performed QA and recovery verification |

The Product Owner acted as the decision-maker, not merely a requester of code. The engineering assistants' role was to carry out authorized work, identify risks and bring back verifiable results. Independent review was deliberately treated as distinct from implementation and internal QA.

## 3. Requirements and design decisions

The product was approached as a series of small, verifiable work packages rather than an attempt to automate every part of a newsroom at once.

| Product requirement | Decision or tradeoff | Why it mattered |
| --- | --- | --- |
| Repeatable production | Organize script, creative assets, audio, captions, rendering and review into an explicit workflow | Reduces fragmented handoffs and missing context |
| Creative quality | Retain a human approval step and evaluate commentary against what appears on screen | A technically valid video can still be confusing, unfunny or mistimed |
| Controlled delivery | Stage local delivery packages only; do not make a valid UI label equivalent to permission to publish | Backend enforcement matters even if a frontend appears guarded |
| Asset provenance | Distinguish private retention, editing, public distribution and commercial permission | A stored or generated asset is not automatically cleared for publication |
| Cost control | Start with existing tools and offline validation; make spending approval explicit | Allows experimentation without treating budget estimates as actual costs |
| Recoverability | Maintain local recovery evidence and test a separately curated private source-only recovery snapshot | Protects progress while minimizing unnecessary transfer of restricted material |
| Auditability | Preserve checkpoints, report exact test scope and keep independent review separate | Makes acceptance evidence traceable and avoids broad unsupported security claims |

Conceptually, the prototype organizes creative inputs, production state, quality review, owner approval and local delivery staging. No private service topology, live credentials, underlying code or operational configuration is disclosed in this case study.

### Sanitized architecture and stack

The local application uses Python, FastAPI, Uvicorn and Pydantic for backend orchestration and validation; an HTML/JavaScript operator interface; and FFmpeg/Pillow for media preparation. Model and voice-service adapters are represented in the prototype, but actual production access and financial ceilings are not established. Python/JavaScript test suites plus Git and SHA-256 support reproducible verification and recovery. The diagram in the project README is a conceptual flow; the actual environment, service connections and code are intentionally private.

## 4. Delivery and governance

The workflow established a small-package operating model:

1. Define the objective, acceptance criteria, scope, constraints and estimated effort.
2. Identify dependencies, maintain a baseline and limit changes to authorized files or artifacts.
3. Implement or evaluate the bounded work using AI-assisted engineering.
4. Run deterministic verification where possible, use internal QA, and preserve evidence.
5. Return a result classified as complete, partial, held or failed, with unresolved requirements and the next approval.
6. Require a separate decision before expanding risk, transferring restricted material, incurring costs or releasing content.

This approach supported multiple workstreams without making the Product Owner perform routine navigation, copy tasks or individual QA checks. Estimates were kept distinct from observed execution. The value hypothesis is reduced manual effort; a before/after hours-per-episode study has not yet been performed and should not be represented as realized savings.

## 5. Prototype results and acceptance evidence

### Offline production rehearsal

A vertical audiovisual rehearsal was produced from synthetic test material and reviewed against creative and technical objectives. The owner identified issues in event-to-commentary alignment, delivery style and presentation. This led to concrete creative acceptance criteria, rather than treating successful rendering as complete editorial approval.

**Evidence status:** existing local rehearsal and technical validation records support the fact of a rehearsal. It was shorter than the intended public format and was not approved for public release. No audience or engagement results exist.

### Publishing guard remediation

An independent-review follow-up identified missing evidence around publishing-state enforcement. Controlled testing confirmed a narrow server-side validation defect, so the owner authorized focused remediation rather than expanding the project scope. Offline testing covered normal local staging, invalid state, and authorization/artifact rejection. The final 20-case harness reported no live dispatch and no rejected staging packet. Fault-injected scenarios were distinguished from genuine configuration behavior; interrupted-write recovery remains a separately documented limitation.

**Evidence status:** controlled local test records and internal QA substantiate the narrow remediation. The recorded final offline suite had 262 passing test identities and 17 documented exclusions; six permanent regression identities were added without removing previous tests. These are bounded offline results, not proof of production isolation, provider behavior, legal clearance, or independent security acceptance. A screened follow-up review package was prepared; external acceptance remains a separate action.

### Recovery protection

The team separated a curated source-only recovery snapshot from the original private project history and excluded restricted assets and sensitive operational artifacts. Integrity and reconstruction were checked locally; a separately authorized private synchronization was followed by a restore verification. This private recovery milestone is not evidence that the public documentation repository includes source code or can reconstruct a full production installation.

**Evidence status:** 69/69 file hashes and 78/78 reachable Git objects matched in the verified remote restore. Integrity and restore checks are recorded. Full runtime, media and historical backup require additional independent protection; a risk screen does not prove every secret, dependency or license has been cleared.

## 6. Decisions, lessons and tradeoffs

- **Automation is not the same as authorization.** The most useful initial automation removes repeated human handling while preserving clear decisions for publication, rights and money.
- **Deliverability includes quality and rights.** A file can pass a format test and still fail editorial, timing or rights acceptance.
- **A passing local test is not production assurance.** Internal evidence should state its boundaries; independent review and live-system acceptance remain separate.
- **Protect what has been built.** Recovery was prioritized without transferring complete history or restricted assets, and the source snapshot was kept separate from a public portfolio showcase.
- **Avoid a second engineering authority.** Recovery snapshots are derivatives, not competing development environments. Changes to development authority require a deliberate migration and verification plan.

## 7. Current state and roadmap

| Milestone | Status | Next acceptance step |
| --- | --- | --- |
| Prototype and offline rehearsal | Demonstrated | Accept an improved episode concept and creative cut |
| Explicit review and local staging | Demonstrated in controlled tests | Complete narrow independent verification |
| Private source recovery | Verified as a source-only restore | Establish separately authorized full backup and future update governance |
| First public episode | Not accepted | Clear actual final assets, complete quality review and obtain release approval |
| Commercial/paid production | Not accepted | Validate applicable financial controls, isolation and operating readiness |
| Public source-code release | Out of current scope | Independently clear code, dependencies, rights and disclosure if ever proposed |

The near-term priority is a rights-cleared, independently reviewed short-form episode prepared under controlled conditions, not a premature automated public release. Longer-term priorities include measuring human effort per episode, creative quality, rework, and the stability of production handoffs after launch.

## 8. Proposed portfolio demonstration

A future owner-approved demo should illustrate product reasoning, not expose internal tools or accounts:

1. A synthetic episode brief and review-ready timeline.
2. A mock or sanitized quality review interface showing an editorial issue, a correction and owner approval.
3. A local staging screen that clearly distinguishes an approved package from a blocked or unauthorized attempt.
4. A short written QA summary showing demonstrated behavior, exclusions and limitations.

Use synthetic text and owned or independently cleared visual/audio material. Do not use proprietary gameplay, private characters/assets, real account data, internal paths, source or operational identifiers. Label re-created mockups as such. No screenshots or demo artifacts accompany this draft; all require separate review and approval.

## 9. Success measurement plan

Following an approved launch, measure actual human intervention minutes per episode, time from accepted concept to review package, correction rate, proportion of handoffs completed without intervention, and percentage of episodes completing creative/rights acceptance on first review. Audience metrics would be measured separately from workflow efficiency. These are proposed KPIs, not achieved results.

This project demonstrates product ownership, decision-making under constraints, AI-assisted engineering coordination, evidence-based acceptance, operational governance and risk-aware recovery. It does not claim a launched business, commercial traction, full security acceptance or autonomous production.
