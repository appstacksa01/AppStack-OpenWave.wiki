# Research home

AppStack is investigating an open-source mobile frequency generator. This notebook records source claims, current implementation evidence, open questions and the decisions/verification required before each later stage.

Updated: 22 October 2026. Stage: uncommitted desktop waveform-player prototype. The [desktop increment](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Desktop-Player) reuses the engine/UI, adds explicit local/live audio playback and has 64 independent WAV cases plus frontend/backend/process checks. Physical output, mobile adapters and independent release reproduction remain unverified. The [earlier audit](https://github.com/appstacksa01/AppStack-OpenWave/blob/main/docs/Mobile-Research-Audit.md) is a planning-stage snapshot, superseded for desktop status by the new guide. Backend-process synthesis remains controlling; the desktop request explicitly extends the original file-only scope.

Latest concept review, 23 October 2026: [Portable hardware concept v0.2](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Portable-Concept#concept-v02-functional-specification) proposes standard USB Audio Class DAC playback without a controller, optional power hardware and an unspecified future output module. All six engineering questions remain open; size/mass targets are aspirations. This is documentation under review, not a hardware validation.

## Contents

Start with [research progress and answered questions](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Research-Progress) for the current status and next steps.

1. [Project scope](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Project-Scope)
2. [Historical research](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Historical-Research)
3. [Source library](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Source-Library)
4. [Findings and uncertainties](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Findings-and-Uncertainties)
5. [Existing machine investigation](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Existing-Machine-Investigation)
6. [Mobile capabilities](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Mobile-Capabilities)
7. [Hardware and electrical safety](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Hardware-and-Electrical-Safety)
8. [Development readiness and backlog](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Development-Readiness)
9. [Audio sample analysis](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Audio-Sample-Analysis)
10. [Software and supplier research](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Software-and-Supplier-Research)
11. [Test equipment research](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Test-Equipment-Research)
12. [First prototype signal specification](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Signal-Specification)
13. [Repeatable signal verification plan](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Signal-Verification-Plan)
14. [Frequency-list review](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Frequency-List-Review)
15. [Audio-format research](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Audio-Format-Research)
16. [OpenWave Portable concept](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Portable-Concept)
17. [Mobile question and evidence register](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Mobile-Question-Register)
18. [Mobile POC and acceptance matrix](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Mobile-POC)
19. [Desktop player, results and lab plan](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Desktop-Player)
20. [Frequency, amplitude and amplification](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Frequency-and-Amplitude)
21. [ESP32-S3 portable architecture investigation](https://github.com/appstacksa01/AppStack-OpenWave/wiki/ESP32-S3-Investigation)

Latest hardware review: [audit, decisions and evidence limits](https://github.com/appstacksa01/AppStack-OpenWave/blob/main/docs/Portable-Hardware-Research-Review.md). Next milestone: [OpenWave Analog Output Characterisation](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Hardware-and-Electrical-Safety#openwave-analog-output-characterisation). No hardware output is verified; the ESP32-S3 remains a candidate.

Mobile architecture: [ADR-002 direction and diagram](https://github.com/appstacksa01/AppStack-OpenWave/blob/main/docs/ADR-002-Mobile-Playback.md). The maintainer's direction is one shared engine, one principal TypeScript UI and separate web/Android/iOS audio adapters. Framework selection and native implementation await capability validation; on-phone synthesis is not authorized.

Implementation references: [coding and testing standards](https://github.com/appstacksa01/AppStack-OpenWave/blob/main/docs/Coding-Standards.md) and [backend architecture](https://github.com/appstacksa01/AppStack-OpenWave/blob/main/docs/Architecture.md).

Use the [research entry template](https://github.com/appstacksa01/AppStack-OpenWave/wiki/Research-Entry-Template). Reference sources by ID, preserve disagreements, and update requirements when evidence changes.

The files in `docs/wiki/` are the version-controlled source for the [published wiki](https://github.com/appstacksa01/AppStack-OpenWave/wiki). Submit changes through repository pull requests, then synchronize approved pages. The repository copy remains available for review and offline reading.
