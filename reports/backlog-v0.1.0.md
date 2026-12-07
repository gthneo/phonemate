# PhoneMate evidence and app optimization backlog v0.1.0

Status date: 2026-12-07. Append a new version for substantive revisions; retain this file. This backlog contains public-safe project decisions, not private device evidence. Checkboxes describe verified completion, not intention.

## Settled direction

PhoneMate is a computer-hosted AI-native companion helping people use their phones for work, life and learning. The phone provides operating-system-protected capabilities. iPhone first, Android second; a phone-side unified entry is a longer-term possibility. Product coding follows agreed scenarios, architecture, acceptance criteria and delivery preparation.

Core user question: **Is my phone being used against my intentions, and can I preserve essential functions while reducing unnecessary energy use and data exposure?** Energy savings must be measured before being advertised as achieved.

## Current evidence

- [x] Read the four public planning documents and reconcile the later computer-hosted direction.
- [x] Run the existing private analysis entry point and seven boundary/replay checks offline. These are not full product acceptance tests.
- [x] Complete one bounded read-only measurement: 59 user-app metadata entries, 170 resource frames, normal automatic stop.
- [x] Independently disclose nine approximately ten-second intervals despite a requested five-second cadence.
- [x] Analyze Alipay: one read/write episode; no intentional interaction reported by the user; cause unknown.
- [x] Prepare redacted report [v0.1.0](device-audit-v0.1.0.md), separating activity from misuse conclusions.

## P1 — Answer the misuse question

- [ ] Define user-intended essential functions and unwanted behaviors for the first application scenario.
- [ ] Obtain approved system microphone/sensor-access and battery evidence; record if absent or not enabled rather than inferring no access.
- [ ] Correlate permission requests, authorization decisions, actual access and transfer separately.
- [ ] Compare known intentional use with controlled idle conditions, retaining user-action timestamps and measurement limitations.
- [ ] Investigate Alipay's resource episode using event context; do not label it advertising from counters alone.
- [ ] Distinguish application extensions from main processes with verifiable identity.
- [ ] Measure unplugged battery behavior separately from wired diagnostics. Use comparable conditions and report uncertainty.
- [ ] Reproduce and attribute observed WeChat activity without inferring content or upload from cumulative reads.

## P2 — Preserve functions and reduce unwanted behavior

- [ ] Alipay scenario: list supported advertising, recommendation, privacy, notification and background controls; determine exactly which functions the user needs.
- [ ] For each proposed Action, define Parameters, Validation, Submission Criteria, Effects and Audit; preserve prior values and recovery instructions.
- [ ] Apply only approved changes, verify essential functions, and measure comparable before/after behavior.
- [ ] Evaluate periodic availability using actual supported controls; do not assume iOS supports universal per-app execution schedules.
- [ ] Extend the method to other retained applications only after the first scenario is verified.

## P3 — Network evidence option, not a decision

- [ ] Research optional integration with an owner-managed OpenWrt router running OpenClash. Do not assume this is the selected architecture.
- [ ] Verify routing coverage, connection/resolver data, time alignment, encrypted traffic limitations and application attribution.
- [ ] Correlate router observations with phone-side evidence. Domain contact and byte counts do not establish transferred content; not all application activity uses the network.
- [ ] Propose exact collection scope and impacts before any router access or configuration change. No interception or blocking is approved by this backlog.

## P4 — Product design, tests and delivery

- [ ] Research existing open-source implementations against the product north star; verify primary sources, licenses, platform limitations and reusable designs before selecting dependencies.
- [ ] Synchronize public architecture with the computer-hosted companion direction.
- [ ] Use Superpowers brainstorming to choose one scenario, its user outcome and acceptance criteria, one decision at a time.
- [ ] Define stable Device, Application, Observation, Test Session, Recommendation and Action identities only where justified; select canonical English names before implementation.
- [ ] Agree platform permissions, stop/resume, unknown-data handling and audit behavior before implementation planning.
- [ ] Publish synthetic fixtures and analysis tools so future public reports can be independently replayed; current aggregate report is not self-contained reproduction.
- [ ] Test missing fields, zero versus unknown, process restarts, counter rollback, long intervals, disconnects, truncated records and revoked authorization.
- [ ] Plan installation, diagnostics, version identity, recovery and audience-specific delivery documents as product capabilities.

## P5 — Retained longer-term goals

- [ ] Storage optimization with verified data preservation and restoration; app inventory is not a data backup.
- [ ] Usage rankings across devices and applications, with actual coverage indicated.
- [ ] Work/life/learning/sleep/focus modes with task pause/resume and human authentication handover.
- [ ] Explicitly authorized location-based recording and actions; research before development.
- [ ] Android capability research after first iPhone scenario acceptance.
- [ ] X read-only information-source integration: verify service, authentication, costs and permission scope before installation.
- [ ] Clarify whether user control of compute/data includes voluntary exchange or monetization. No automatic sharing, sale or marketplace is approved.

## Versioned publication rules

- Reports and backlog snapshots have explicit independent versions; Test IDs distinguish new measurements from report revisions.
- Retain older files. Add corrections as new versions with change descriptions; no force-push or history rewrite.
- Raw evidence, complete private inventories, personal identifiers, internal addresses, precise personal activity times and local paths remain private.
- GitHub Issues are the discussion and execution record. An unchecked item is not authorization to access a phone/router, change settings, transmit personal data or publish raw evidence.
