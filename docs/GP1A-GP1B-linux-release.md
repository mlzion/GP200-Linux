# GP1A and GP1B — upstream Linux release and offline acceptance

**Candidate:** VLTN Tone Studio v1.0.0 x86-64 AppImage. **Target:** Ubuntu Studio x86-64. **Owner-reported pedal firmware:** stock V1.8.2. The owner acceptance run uses the simulator with the physical GP-200 disconnected.

## Package integrity and dependencies

| Official release asset | Size | SHA-256 |
|---|---:|---|
| [x86-64 AppImage](https://github.com/grzmol/VLTN-Tone-Studio/releases/download/v1.0.0/vltn-tone-studio-1.0.0-x86_64.AppImage) | 237,460,552 bytes | `a79b5460ca866e4ff77f4402e192a4b4e0bd6d7ecea50ef936eb13bf51ffcc30` |
| [amd64 DEB](https://github.com/grzmol/VLTN-Tone-Studio/releases/download/v1.0.0/vltn-tone-studio-1.0.0-amd64.deb) | 182,999,652 bytes | `272c55428bb1b005c5a3cdf304c3896ee188fcdb6f1c38821d0d17a766b69450` |

Downloaded bytes matched the GitHub release API SHA-256 and the release's `latest-linux.yml` SHA-512 and lengths for both packages. These checks establish agreement with the published release metadata. No separate code-signing identity was established. Both packages contain byte-identical `app.asar` and Electron executables. [Upstream release](https://github.com/grzmol/VLTN-Tone-Studio/releases/tag/v1.0.0) · [Linux update metadata](https://github.com/grzmol/VLTN-Tone-Studio/releases/download/v1.0.0/latest-linux.yml)

The AppImage is a single transferable file. Direct launch uses FUSE 2 and requires a usable `/dev/fuse`. This Debian test host lacked both `libfuse.so.2` and `/dev/fuse`. The built-in extract-and-run option bypasses FUSE and requires free space in a writable temporary directory. Both extracted Electron binaries resolved all direct shared-library dependencies on the host, including ALSA, NSS, graphics and X11 libraries. This does not establish availability on every Ubuntu Studio release. The DEB declares `libasound2` and recommends `libappindicator3-1`. Its system package dependencies would need to be present or staged for an offline install. [Upstream installation notes](https://github.com/grzmol/VLTN-Tone-Studio/tree/7248cba#install) · [AppImage FUSE guidance](https://docs.appimage.org/user-guide/troubleshooting/fuse.html)

## Offline runtime results

| Check | AppImage | DEB |
|---|---|---|
| Official package preparation | Built-in extract-and-run from the downloaded file passed. Direct FUSE launch was blocked by missing host FUSE 2. | Extracted with `dpkg-deb -x` and launched the packaged binary from its application directory. System-wide installation was outside the lab test. |
| Offline cold start | Passed with a fresh profile. | Passed with a fresh profile. |
| GP-200 simulator | Active preset `01-A Clean 01-A`, Rig signal chain, amp bypass and restoration, and the 256-slot Library were observed. | The same checks passed on the extracted payload. |

The host was Debian 13 x86-64. The test explicitly blocked non-Unix sockets in the app process and its children, confirmed IPv4 socket creation was denied, and exposed no ALSA sequencer or USB bus. The isolated headless Electron harness used a fresh profile for each package and disabled Electron's inner sandbox for the harness only. Owner instructions use the upstream launcher defaults. Offline update checks failed to reach the network while editing screens remained usable. TONE3000 and other network features were outside this test.

**Decision:** Offer the unmodified AppImage for USB-drive transfer. It passed from the original file using extract-and-run, with no system installation or custom build. Leave Ubuntu Studio desktop behavior, file dialogs and local preset export/import for owner acceptance. This is a simulated GP-200 result. Real USB MIDI and stock V1.8.2 behavior have yet to be tested.

## Copy and run

Download the AppImage on an online machine, copy it by USB drive to a folder in your Ubuntu Studio home directory, and open a terminal in that folder. Confirm `uname -m` reports `x86_64`. Keep the GP-200 unplugged and disable Wi-Fi and wired networking before first launch.

```sh
printf '%s  %s\n' 'a79b5460ca866e4ff77f4402e192a4b4e0bd6d7ecea50ef936eb13bf51ffcc30' 'vltn-tone-studio-1.0.0-x86_64.AppImage' | sha256sum -c -
chmod u+x vltn-tone-studio-1.0.0-x86_64.AppImage
./vltn-tone-studio-1.0.0-x86_64.AppImage
```

Proceed only if the checksum prints `OK`. If direct launch reports a FUSE error, use the package's built-in fallback from the same folder.

```sh
APPIMAGE_EXTRACT_AND_RUN=1 ./vltn-tone-studio-1.0.0-x86_64.AppImage
```

Allow extra time and disk space for extraction. Run as your normal desktop user. Record the exact error if both paths fail.

## Owner offline acceptance checklist

- [ ] Record Ubuntu Studio release, desktop session, launch route and package checksum result.
- [ ] Confirm the physical pedal stays unplugged and networking is disabled. Start Tone Studio and confirm version 1.0.0. An unavailable physical MIDI port is expected during this test.
- [ ] Open **Device**, choose **Simulate → GP-200**, and confirm the header says **GP-200 · Simulated** and shows an active preset.
- [ ] Open **Rig**. Turn the simulated amp off and on, change one parameter and return it to the original value.
- [ ] Open **Library**. Confirm the simulator shows the 256-slot bank and select a different simulated preset. Verify the active slot and name match in Rig.
- [ ] From **Rig → More save options → Export .prst…**, export a simulated preset to a local folder. In **Library**, import that file into the local library. Confirm the name appears there. Keep the test file local.
- [ ] Quit and relaunch while still offline. Confirm the local import remains visible. Note any launch, file-dialog, graphics or scaling issue.
- [ ] Record pass, fail or untested for each step, with the exact error if applicable. Stop and report the results for review while the pedal is still unplugged.

After this checklist, any physical connection, firmware operation, factory reset or editor development requires separate authorization. The [GP0 acceptance procedure](acceptance.md) records the deferred hardware gates.
