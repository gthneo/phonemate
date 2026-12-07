# Reusable components and designs v0.2.0

Research date: 2026-12-07. Incremental source review; no candidate installation, execution, phone connection or router access was performed. This new file preserves [v0.1.0](reuse-research-v0.1.0.md), which covers six other projects. No dependency or architecture is selected here.

## Findings

For iOS-NOIR, borrow its separation of offline analysis from collection, cross-application relationship views and synthetic fixtures. Its scores describe configured rules rather than a measured probability of misuse. Its default scan, redaction and failure handling need separate review before any PhoneMate integration.

DroidRun / Mobilerun remains an execution-framework candidate. Its platform documentation requires source and target-device verification before it can support PhoneMate capability claims. The implementation review is tracked below.

## iOS-NOIR: verified source snapshot

Reviewed revision: [`116c6d37c88e276c56fdaadf8a086152a72c0683`](https://github.com/arnold117/iOS-NOIR/tree/116c6d37c88e276c56fdaadf8a086152a72c0683). The locally retained source checksum matches its previously recorded value; this review did not independently re-download and compare the entire upstream source file.

### Reuse candidates

| Mechanism | Source evidence | PhoneMate use and limitation |
|---|---|---|
| Offline analysis and report regeneration | `analyze_app` accepts metadata; `--from-apps` analyzes offline input; `--from-json` rebuilds the report | Separate observation, interpretation and presentation; use synthetic data for shareable examples. Metadata does not prove runtime behavior |
| Cross-application relations | Groups applications by application groups, keychain groups and registered URL schemes | Preserve application identity and explain shared declarations. A shared group does not prove tracking |
| Diagnostic import | `parse_ips_directory` extracts resource-report details and ranks disk-write records by their own limit ratios | Keep original details and the relevant limit together. Historical diagnostic records need their own observation periods and are not current battery measurements |
| Synthetic fixtures | Four tests cover score stability, network-authentication classification, scheme collisions and disk-write ranking | Useful offline test structure. This review did not run the tests; fixed scores do not validate the risk model |

Sources: [analysis and collection functions](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L1374), [relations](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L1585), [diagnostic parser](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L278), [tests](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/test_ios_noir.py).

### Integration constraints found in code

1. **Heuristic score:** background-mode declarations add four points each; file-sharing declarations add fifteen; a score of eighty is used for the high-risk count. These constants and score-regression tests do not establish necessity, recording, transfer or energy use.
2. **Missing evidence:** several service/parse failures are caught without an explicit failure finding. An empty result can mean unavailable evidence. A successful `afc.stat` establishes path metadata access in that connection context, not a read of file contents or access without an existing trust relationship.
3. **Collection scope:** the default scan chooses a device through `create_using_usbmux()` without a supplied device identifier. It attempts crash-report collection even with `--no-sandbox`. Approval for application metadata alone must not silently expand into this scan.
4. **Redaction scope:** the command help describes device-name and exposed-filename redaction for screenshots. Application inventories, relationships, diagnostic details and pulled files need an independent publication policy; the flag is not a complete public-data allowlist.
5. **Preservation and stopping:** fixed output filenames use `write_text`, which can replace prior outputs. The live radar checks its duration only after another record arrives. PhoneMate needs preserved versions and independently bounded collection.
6. **Interpretation:** radar keyword matches do not classify permission outcomes, recording, upload or purpose. Shield files were not reviewed or tested here; static domain hints are not a validated safe-blocking policy.

Sources: [metadata scoring](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L1374), [path checks](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L1334), [diagnostic collection and report writes](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L1683), [radar](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L1757), [command options](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/ios_noir.py#L1803).

### License and reproducibility

The fixed revision's [LICENSE](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/LICENSE) is MIT, copyright 2026 Arnold. Copies or substantial portions require the copyright and permission notice. This does not relicense dependencies or establish every asset's provenance.

[requirements.txt](https://github.com/arnold117/iOS-NOIR/blob/116c6d37c88e276c56fdaadf8a086152a72c0683/requirements.txt) declares minimum versions for its iPhone service library (11.0.0) and `rich` (13.0.0); the dependency set is not locked by that file. The service library's GPLv3 requirements identified in v0.1.0 remain a separate integration/distribution consideration. The source credits two other projects as inspiration; code, assets and shield provenance have not received a complete audit.

## DroidRun / Mobilerun: framework and device component differ

The [official framework README](https://github.com/droidrun/mobilerun) declares MIT licensing, local Android devices, iPhones through `mobilerun-ios` over USB, iOS Simulator and separately hosted Cloud devices. It describes a local framework and a managed Cloud offering, with different interfaces. These are documentation claims; the actual framework LICENSE, fixed commit and execution-control source were not obtained because selected requests failed.

A material boundary is explicit in the linked [mobilerun-ios release repository](https://github.com/droidrun/mobilerun-ios-releases):

> This repository hosts the release binaries for the `mobilerun-ios` CLI (macOS and Linux, amd64/arm64).

That repository's README states that the source is developed in a private repository. Its visible root contains README.md and install-preview.sh; no license was shown in the retrieved page. It describes a local-iPhone connection over a websocket. It does not provide an iOS version range or complete pairing, signing and permission prerequisites. Its checksum-verified distribution is useful operational documentation, but checksums do not establish source availability or redistribution rights. No installer was run.

Consequently, the main framework's MIT declaration must not be extended to the iPhone connection component, Cloud backend or every device-side component. For an open-source iPhone-first product, this component needs its own license and distribution assessment before adoption. The release and framework references here are mutable pages, not fixed source revisions.

| Question | Finding | Implication |
|---|---|---|
| Local computer coordination | Framework README describes local execution through several interfaces | Candidate architecture to study; implementation and license text remain unverified |
| Personal physical iPhone | README names a USB adapter; linked repository distributes binaries and says its source is private | Do not describe the complete iPhone stack as verified open source or proven on the target phone |
| Simulator versus hosted devices | Separate components and Cloud offering are documented | Neither establishes the capabilities of a personal physical iPhone |
| Stop, pause, resume and human handover | Selected source requests and architecture-document fetch failed | No verified implementation or safe-stop guarantee; human handover would not by itself establish per-action approval |
| Energy/privacy optimization | No reviewed implementation establishes these outcomes | UI automation does not prove recording, transfer, necessity or battery savings |

The next useful source review is the execution loop and action boundary, with explicit treatment of in-flight actions, fresh observation after human interaction and approval bound to the proposed action. This remains an unresolved research task; this report does not present it as completed.

## Acceptance questions before adoption

- Which actions work on a personal physical iPhone, under which pairing, signing, developer-mode and operating-system requirements?
- Does a stop request prevent new actions, and what happens to an action already submitted?
- After human handover, does execution require explicit resumption and a fresh observation? Per-action approval is a separate requirement.
- Can collection report unavailable evidence explicitly, preserve previous outputs and publish only approved fields?
- Does an approved optimization preserve required functions and improve repeated comparable energy measurements?

These are evaluation criteria, not claims that any reviewed project implements them. This research does not establish covert-microphone detection, transferred contents, safe payment-preserving filtering or battery savings.
