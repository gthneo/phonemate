# Versioned device audit reports

PhoneMate publishes redacted reports to answer a user question: **Are applications using my phone in ways I did not intend?** Observed activity, unnecessary energy use, sensitive access and data transfer are different findings and require different evidence.

## Publication and versioning policy

- Raw device evidence, full application inventories and private reports stay local. Public reports contain reviewed aggregates and redacted context only.
- Each published version has a new file. Do not overwrite or delete an older version. Correct an error by adding a new version that identifies what it supersedes.
- Report versions use `vMAJOR.MINOR.PATCH`. A patch corrects or clarifies the same measurement; a minor version adds evidence or analysis; a major version changes the report schema or interpretation in an incompatible way. These versions are independent of the PhoneMate software version.
- A Test ID identifies a measurement session; a Report Version identifies an interpretation of evidence. Reanalysis of the same session keeps its Test ID and receives a new Report Version. New sampling receives a new Test ID.
- Unknown is different from observed zero. Capability declarations, authorization, observed behavior and inferred purpose must be labeled separately.
- Removing identifiers does not make arbitrary raw data safe to publish. Review each release for device identifiers, personal names, local paths, precise activity times, messages, tokens, file names and location content.
- Git history supplements the immutable report files. Never force-push a report correction or remove its earlier published version.

## Report index

| Report Version | Test ID | Scope | Conclusion |
|---|---|---|---|
| [v0.1.0](device-audit-v0.1.0.md) | PM-TEST-0001 | Approximately 15 minutes of resource counters for seven target main processes | Activity observed; misuse, covert recording, unnecessary energy use and data exfiltration not established |

The first published report is retrospective. Its Test ID does not imply there were no earlier private measurements. Subsequent versions will identify whether they add a new measurement or revise an interpretation.
