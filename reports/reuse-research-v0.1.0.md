# Reusable components and designs v0.1.0

Research date: 2026-12-07. Status: shortlist for evaluation, not an approved architecture or installation instruction. This is a new versioned research report; existing audit and backlog versions remain unchanged.

## Recommendation

Evaluate the already-used **pymobiledevice3** as the first iPhone host adapter and borrow **Home Assistant Companion's explicit sensor and destination controls** as a design reference. Keep libimobiledevice as an alternative rather than introducing a second connection stack immediately. Consider MobSF for static evidence and PCAPdroid/Exodus for the later Android phase.

The reviewed sources do not establish a complete open-source implementation of PhoneMate's intended workflow: user purpose, evidence, approved change, essential-function checks, and comparable energy measurements. None establishes detection of all covert microphone access. Existing tests, documentation and release processes are maturity signals, not evidence of success on the target device.

## Shortlist

| Project | Concrete reuse candidate | Limits | License findings from source review |
|---|---|---|---|
| [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) | Host-side iPhone services, capability detection, bounded process sampling; evaluate network capture metadata | Resource counters are not energy or content evidence. Packet ownership can involve delegated system processes. New services require separate device validation | GNU General Public License version 3 (GPLv3); verify applicable source/distribution obligations before integration |
| [Home Assistant Companion for Apple platforms](https://github.com/home-assistant/iOS) | Per-sensor permission, per-server destination and stop-sending controls | An ordinary iPhone client is not a universal audit of other apps. macOS-only sensors must not be presented as iPhone features | Apache License 2.0; preserve required notices, identify modifications and separately review assets/dependencies |
| [libimobiledevice](https://github.com/libimobiledevice/libimobiledevice) | Alternative lower-level pairing and diagnostic service implementation | Overlaps the first candidate; service access is not unrestricted filesystem access. Keep write operations outside a read-only adapter | Checked library/tool headers specify GNU Lesser General Public License version 2.1 or later; check selected files, not only root license text |
| [Mobile Security Framework (MobSF)](https://github.com/MobSF/Mobile-Security-Framework-MobSF) | Static application metadata, component/domain findings and evidence-backed reports | Package acquisition, binary encryption and dynamic-analysis prerequisites differ. Static strings do not prove execution. Review outbound integrations | GPLv3; selected dataset/dependency obligations require separate review |
| [PCAPdroid](https://github.com/emanuele-f/PCAPdroid) | Android per-app connection observations, user-controlled capture sessions and report import | Local VPN (Virtual Private Network) can replace an existing VPN. Encrypted contents and certificate pinning restrict visibility; some capabilities are paid | Checked code header: GPL version 3 or later. Generated app icon has a separate Creative Commons Attribution-NonCommercial 3.0 license; do not reuse it as commercial artwork |
| [Exodus Privacy](https://github.com/Exodus-Privacy/exodus) | Android tracker-signature matching, rule-version provenance and careful finding language | Signature presence does not establish actual use. No iPhone capability follows from Android scanning | Code: GNU Affero General Public License version 3. README declares separate database/API-result and content licenses; full data-license scope remains unresolved |

## Designs worth borrowing

1. **Explicit collection control:** show which source is read, which data is sent, to which receiver and how to stop it. Home Assistant's per-server sensor controls are a useful reference, not a commitment to its server architecture.
2. **Service-specific capability detection:** distinguish ordinary paired-device services from developer diagnostics and interactive screen control. Treat unsupported or missing values as unknown.
3. **Versioned findings:** keep application version, rule version, original evidence and interpretation separate. Follow Exodus's explicit warning that a signature match does not prove use.
4. **Bounded capture sessions:** start, stop, interruptions and actual coverage should be visible. A collection mechanism can alter behavior, network routing or energy use and needs its own measurement.
5. **Preserve essential functions:** do not optimize connection count alone. For the first app scenario, approve individual changes, retain prior values and verify needed functions before claiming benefit.

## Network evidence option

An owner-managed OpenWrt/OpenClash integration remains an optional research idea, not a selected dependency. Router observations generally identify a device more reliably than an individual application. Cellular traffic and other networks may be absent; shared destinations and encryption limit interpretation. Phone-side network metadata may provide stronger application-attribution clues, but that claim requires target-version validation. Neither source alone establishes audio contents, purpose or misuse. No capture, router access or rule changes were performed for this research.

## Source references and verification scope

The research subtask read project documentation, code and license files. No downloaded project was installed or executed. A later independent fetch of selected pages failed, so these findings remain source-review results, not independent build/device acceptance. License summaries are integration checks, not a complete legal compatibility determination; process boundaries do not automatically remove copyleft obligations.

- [pymobiledevice3 packet capture guide, pinned commit](https://github.com/doronz88/pymobiledevice3/blob/1debbf23f98796dba9bc67c5f3f435d99570927c/docs/guides/packet-capture.md): owner/effective-process distinction and filtering.
- [pymobiledevice3 license](https://github.com/doronz88/pymobiledevice3/blob/1debbf23f98796dba9bc67c5f3f435d99570927c/LICENSE).
- [Home Assistant sensor documentation](https://companion.home-assistant.io/docs/core/sensors/) and [Apple-client license](https://github.com/home-assistant/iOS/blob/9b45b6cf309ae91b98806fe8a1acf0199758779a/LICENSE.md).
- [libimobiledevice diagnostic service header](https://github.com/libimobiledevice/libimobiledevice/blob/a7c6a134fec64be56bf689032d0487f728e22d84/src/diagnostics_relay.c) and [library license](https://github.com/libimobiledevice/libimobiledevice/blob/a7c6a134fec64be56bf689032d0487f728e22d84/COPYING.LESSER).
- [MobSF iOS analysis implementation](https://github.com/MobSF/Mobile-Security-Framework-MobSF/blob/master/mobsf/StaticAnalyzer/views/ios/ipa.py) and [license](https://github.com/MobSF/Mobile-Security-Framework-MobSF/blob/master/LICENSE). Fixed revision was not resolved in this review.
- [PCAPdroid integration interface](https://github.com/emanuele-f/PCAPdroid/blob/8f8f2480e2a014708a8fc9da9efc3cfaf2a8c943/docs/app_api.md), [code header](https://github.com/emanuele-f/PCAPdroid/blob/8f8f2480e2a014708a8fc9da9efc3cfaf2a8c943/app/src/main/java/com/emanuelef/remote_capture/CaptureService.java), [icon license](https://github.com/emanuele-f/PCAPdroid/blob/8f8f2480e2a014708a8fc9da9efc3cfaf2a8c943/ICONS_LICENSE/app_icon/LICENSE.txt), and [Android VPN contract](https://developer.android.com/develop/connectivity/vpn).
- [Exodus FAQ](https://github.com/Exodus-Privacy/exodus/blob/2b2a10aa8db0797c3498959f36ca186233c1f1e0/doc/faq.md), [README with separate data-license declarations](https://github.com/Exodus-Privacy/exodus/blob/2b2a10aa8db0797c3498959f36ca186233c1f1e0/README.md), and [code license](https://github.com/Exodus-Privacy/exodus/blob/2b2a10aa8db0797c3498959f36ca186233c1f1e0/LICENSE).

## Unresolved before adoption

Target-device service coverage; sampling overhead; exact license compatibility for chosen distribution; dataset/asset rights; safe stop/recovery; synthetic replay fixtures; and functionality/energy acceptance for an actual optimization. No architecture or phone-setting decision is made by this report.
