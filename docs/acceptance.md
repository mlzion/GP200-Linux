# Installation and acceptance procedure

**Deferred hardware acceptance.** For the currently authorized owner run, follow the [GP1A/GP1B offline-only checklist](GP1A-GP1B-linux-release.md#owner-offline-acceptance-checklist). Target Ubuntu Studio x86-64, on a Valeton GP-200 with owner-reported stock firmware V1.8.2. Candidate release is [VLTN Tone Studio v1.0.0](https://github.com/grzmol/VLTN-Tone-Studio/releases/tag/v1.0.0).

1. Record the operating system release, exact pedal model, firmware, USB mode and candidate package SHA-256. Install the amd64 DEB or run the x86-64 AppImage. Keep the GP-200 disconnected for local startup, preset import/export, display scaling and offline checks. Use the simulator for timeouts and interrupted writes.
2. After approval for connection, preserve an independent preset backup and the original IR/NAM files. Use one editor in Normal USB mode. Check model, firmware and current slot, then read and validate all 256 backup slots. Stop on mismatched identity or state. If technically enforced read-only operation is required, establish it before attaching the pedal.
3. With approval for temporary changes, use an expendable patch at low monitoring level. Check editor-to-device and device-to-editor updates for selection, parameters, bypass and chain order. Check the owner's required assignment, tuner and tempo workflows. Revert and verify.
4. With separate approval for persistent writes, capture the before image of one scratch slot. Save, reread after reconnect, restore the before image and reread again. Test actual disconnection during idle or reads, and simulated disconnection during writes. Review IR or bulk writes separately.
5. Record pass, fail or untested for each required workflow alongside the version, firmware, logs and backup location. Keep device data and logs outside the public repository.

See [GP0 hardware safety](GP0-feasibility-report.md#7-hardware-safety) and the [detailed acceptance procedure](GP0-feasibility-report.md#14-owner-authorized-installation-and-acceptance).
