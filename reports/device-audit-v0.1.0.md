# Device audit report v0.1.0

- Report Version: **v0.1.0**
- Test ID: **PM-TEST-0001**
- Publication date: 2026-12-07
- Status: completed bounded measurement; attribution and misuse assessment remain open.
- Data handling: redacted aggregate report; raw evidence remains local. Prior report versions must be retained.

## User question and current answer

**Are apps using the phone unnecessarily while the user does not need them—for computation, energy consumption, microphone access or data collection?**

This measurement confirms resource activity in several application main processes. It does **not** establish unnecessary energy use, covert recording, unauthorized collection or data exfiltration. These possibilities have not been ruled out either. A recorded process counter is evidence of activity, not evidence of its purpose.

The user retrospectively reports no intentional Alipay interaction during the interval. The interval was not a controlled idle test: other normal phone interaction may have occurred, and foreground/lock state was not continuously recorded. That distinction prevents a claim of idle-time abuse.

## Comparison with claims in the motivating article

The motivating article is [Arnold's iOS-NOIR report](https://x.com/arnoldchow117/article/2118579224995123465). Its measurements are on another person's device; numerical results cannot be transferred to this phone.

| Claim to investigate | Evidence available in this test | Assessment and missing evidence |
|---|---|---|
| Apps perform work when the user is not intentionally using them | Alipay has one concentrated read/write interval; user reports no intentional Alipay use | Activity established; trigger and necessity unknown. Need task/notification/foreground context |
| Such work unnecessarily reduces battery life | Process CPU and read/write counters | CPU time is not energy. Need unplugged baseline and controlled comparison before claiming battery savings |
| Apps secretly access the microphone | No actual microphone-access evidence collected | Not established or excluded. Need system sensor-access records and comparison with intentional audio use |
| Apps collect or upload private information | No file-access events or transfer contents collected | Byte counters do not identify content or transfer. Need separately authorized attribution evidence |
| Declared privileges prove ongoing misuse | Metadata contains background capability declarations | Declaration is a capability, not proof of use or abuse |
| Blocking trackers has no functional cost | No settings or filtering changes were made | Not tested. Any mitigation requires function tests, recovery steps and repeat measurement |

## Method and scope

Device class: iPhone 15 Pro Max; iOS 27.2.1. Existing trusted wired connection; Developer Mode was already enabled. No new pairing, settings modification, uninstall, content extraction or cloud upload was performed. The separate resource collection channel is DVT Sysmontap (official expansion not verified here), through pymobiledevice3 11.70.0; this run did not use OsTrace.

The collector retained resource counters for seven named main executables. It did not cover every extension. Application identity was mapped using the existing collector's executable-name table; per-frame signing identity was not independently validated.

59 user-application metadata entries were returned. Full installed-app inventory is kept private. Six target versions: WeChat 8.0.80; Amap 17.03.1; Alipay 12.12.60; Lark 8.7.17; ChatGPT 1.2026.321; Gemini 1.2026.4570305.

Capture stopped automatically with exit code 0. There were 170 frames spanning 889.982509 seconds between first and last frames. Times below are relative to the first frame; personal activity timestamps and process identifiers are omitted.

## Measurements

CPU means Central Processing Unit. CPU time below is cumulative process CPU time, not foreground usage duration, elapsed execution duration or battery energy. MB and KB are decimal.

| Main process | Frames matched | CPU delta (s) | Read-counter delta | Write-counter delta |
|---|---:|---:|---:|---:|
| WeChat | 170 | 16.720349 | 539,287,552 B (539.29 MB) | 62,758,912 B (62.76 MB) |
| Lark | 170 | 8.221513 | 386,203,648 B (386.20 MB) | 26,726,400 B (26.73 MB) |
| Alipay | 170 | 0.641775 | 59,240,448 B (59.24 MB) | 24,576 B (24.58 KB) |
| Gemini | 170 | 0 observed | 0 observed | 0 observed |
| Apple Health | 170 | 0 observed | 0 observed | 0 observed |
| Amap | 0 | Unknown | Unknown | Unknown |
| ChatGPT | 0 | Unknown | Unknown | Unknown |

Each of the five visible processes had one stable observed lifetime identity, no counter decrease and no missing required counter values. Unmatched processes are unknown, not zero; their installation metadata was present.

### Alipay timing

All measured Alipay read/write increments occurred between relative **+79.970 s and +84.993 s**. That interval contributed 0.641113 CPU seconds, 59,240,448 read bytes and 24,576 written bytes. Fifteen of 169 adjacent intervals showed some CPU or read/write increment, but only one showed read or write increments; the other CPU increments were small.

This is a concentrated activity episode, not 15 minutes of continuous CPU use. Without task, file, sensor or network evidence, its purpose cannot be labeled advertising, recording, authentication or maintenance. The user's report of no intentional Alipay interaction is retrospective testimony, not a continuously observed device state.

### Sampling quality

Requested cadence: 5 seconds. Actual adjacent intervals: minimum 4.789949 s, median 5.002125 s, maximum 10.059656 s. Nine intervals were approximately 10 seconds, an approximate shortfall of nine cadence slots. This is not a measured loss count.

The existing summarizer reported zero skipped intervals because it excludes intervals only at 12.5 seconds or more. That output does **not** imply complete five-second coverage. Cumulative deltas remain measurable between valid stable-identity endpoints, but timing within longer intervals is unresolved. No malformed rows or truncated final line were found, and a normal end record was present.

## Interpretation limits and evidence correction

- Screen, foreground/background state, recent interactions, notifications and network conditions were not continuously recorded. Do not call this a controlled lock-screen experiment.
- The unchanged collector writes a historical fixed setup label stating the user reported a locked screen. That label lacks support for this session. The private manifest and this report explicitly correct its interpretation; raw evidence is retained unchanged.
- Reads may count repeat access to the same data; they are not unique private-file volume. Writes are not net storage growth. The precise logical/physical semantics of these DVT counters remain to be verified.
- No microphone access records, audio content, transfer contents, file activity events, location contents, health records or chat text were collected.
- Resource measurements while connected to a computer do not establish normal unplugged battery runtime or savings.
- Differences from earlier private tests cannot establish improvement because the conditions were not equivalent.

## Next test and mitigation goal

The intended outcome is **verified essential functionality with unnecessary activity reduced**. For Alipay, document essential payment and account functions, identify user-accessible advertising/recommendation/privacy/background settings, then propose individual changes with impacts and restoration steps. Do not call an episode advertising based on byte counts.

Before new process sampling, prioritize available system battery and sensor-access evidence. A later approved controlled test should separate intentional audio/navigation/payment use from idle periods and keep the relevant event timeline. Mitigation changes require a bounded approval and function checks, followed by comparable resource and unplugged battery tests. iOS does not provide an assumed universal per-app scheduled-execution control; actual supported controls must be verified.

## Evidence retention and reproduction

Private evidence includes the raw journal, metadata, collector hash, exact command, user authorization, stop result, independent quality checks and SHA-256 hashes. These files are not included in the public repository. The current public repository does not yet include the private analysis tooling or synthetic replay fixtures, so this publication is an aggregate evidence report, **not yet a self-contained reproducible benchmark**. Publishing redacted fixtures and analysis tools is a separate engineering step.

## Version history

- v0.1.0: first public aggregate report for PM-TEST-0001, incorporating retrospective interaction context, Alipay interval analysis, sampling-cadence limitations and explicit limits on misuse attribution. No prior public report is replaced.
