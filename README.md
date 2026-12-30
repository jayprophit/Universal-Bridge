# Universal Hardware Session Bridge

> **AI assistance disclosure:** This project was built with the assistance of AI coding assistants under the direction and review of Jonathan Powell. AI tools are not authors or copyright holders. See [AI_ASSISTANCE.md](AI_ASSISTANCE.md) and [LICENSE](LICENSE) for details.


> **v0.5 pre-release production foundation.** Owner-controlled Universal Bridge code is now licensed under AGPL-3.0 for consolidation into Aetherius OS. Earlier CC0 grants and third-party licence obligations remain intact. See [LICENSE](LICENSE), the legacy boundary in [licenses/LEGACY-LICENSING.md](licenses/LEGACY-LICENSING.md), and the exact implementation status in [docs/PRODUCTION_STATUS.md](docs/PRODUCTION_STATUS.md).

**Version:** 0.5.0 pre-release production foundation
**Reference workflow:** Akai MPC Sample → Windows → Cubase or Reason  
**Hard-coded platform profiles:** Windows, macOS, Linux, Android, ChromeOS, iPadOS, and iOS  
**Design posture:** local-first, source-project safe, capability-aware

Universal Hardware Session Bridge is the beginning of a cross-manufacturer bridge between music hardware and DAWs. It is deliberately **not** presented as a finished MPC controller, stem recorder, DAW-project writer, or live two-way synchronizer. The working prototype combines safe project intake with an experimental Windows hardware slice: read-only MPC XPJ translation, device/MIDI/audio diagnostics, canonical hardware/DAW branch plans, and bounded physical test tools. Every capability remains tied to its exact evidence level.

> The bridge never writes into the selected source project folder. It writes outputs, backups, manifests, and exchange files only to the destination folder you choose.

## What this prototype does

The `ubridge` command accepts a complete project folder and a target of **Cubase** or **Reason**. It discovers recognized project, audio, and MIDI files; creates a stable project fingerprint; records the effective MPC Sample profile; copies supported audio/MIDI assets into a separate exchange package; and generates a report that tells the producer what was found, copied, limited, or not yet supported.

| Capability | Prototype status |
|---|---|
| Non-destructive project-folder intake | Implemented |
| Recognized project, audio, and MIDI inventory | Implemented |
| Versioned neutral-session manifest (`.ubridge.json`) | Implemented |
| Asset fingerprinting and exchange-package copying | Implemented |
| Separate backup copy outside the source tree | Implemented by default |
| Cubase and Reason exchange guides | Implemented |
| Source-safety guard against output inside the source folder | Implemented |
| Hard-coded operating-system capability profiles | Implemented for Windows, macOS, Linux, Android, ChromeOS, iPadOS, and iOS |
| Canonical tracks, pads, clips, arrangement, mix/FX, routing, automation, and performance model | Implemented and fixture-tested |
| Project health, missing/duplicate/unused asset analysis, and portable archive manifest | Implemented and fixture-tested |
| Timing/drift calculations, stem validation, MIDI route checks, controller scaling, mixer/automation plans | Implemented and fixture-tested |
| Profile validation, compatibility report, workflow/archive/report serialization, and local service safe mode | Implemented and fixture-tested |
| Direct Cubase/Reason project-file generation | Intentionally unavailable |
| MPC XPJ project parsing | Partial, read-only working-copy importer; tested against one real certification project; no writer or lossless claim |
| Read-only Windows USB identity discovery | Experimental inventory for observed MPC Sample `VID 09E8` / `PID 205C`, grouped by shared container/interface records |
| Windows MIDI | Experimental WinMM endpoint enumeration, receive, bounded standard send and semantic decoding; exact recorded MPC directions have hardware evidence |
| Windows audio | Endpoint enumeration, bounded receive-only probes, and experimental event-driven shared-mode WASAPI capture into a fixed real-time queue; recording/placement is unavailable |
| MPC/DAW branches and merge | In-memory merge planning plus a crash-recoverable versioned canonical-session snapshot store; this is not yet a distributed commit graph |
| Desired/observed state, acknowledgement, clocks, recording selection and Hardware Learn | Core contracts plus qualified-mapping validation and write-intent planning; no real MPC mapping or DAW relay is enabled |
| Background service | Persistent per-user named-pipe service with current-user ACL, DPAPI-protected credential, protocol negotiation, bounded frames, durable status and clean/unclean restart evidence |
| Windows MIDI mediation core | Fixed-capacity routing queues, explicit clock/transport authorities, direction gates, echo suppression, rate limiting, queue saturation and synthetic concurrent stress coverage |
| Experimental VST3 client | Optional audio-transparent component/controller target; passes the Steinberg 3.8.1 validator but is unsigned and has no live service or host-certified integration |
| Hardware project write-back and live two-way parameter synchronization | Intentionally unavailable until their separate qualification gates pass |

The prototype uses a transparent exchange-package fallback because VST3 is a plug-in interface for real-time audio components rather than a universal permission to create proprietary DAW project files. The repository now contains an optional thin VST3 client and a pinned-SDK CI route, but each host integration must still be verified before it is enabled.[1] Reason supports VST3 plug-ins in its standalone music-making software, making the shared client a practical evaluation path, but that does not by itself establish project-writing or full session-control capability.[2]

## Repository layout

```text
universal-bridge/
├── CMakeLists.txt                 # Portable C++20 build
├── src/main.cpp                   # Safe preflight and exchange-bundle implementation
├── src/plugins/vst3/              # Optional experimental, audio-transparent VST3 client
├── profiles/                      # Device and DAW capability declarations
├── release/release-gates.json     # Machine-checked commercial release decision record
├── evidence/                      # Scope-limited physical/toolchain observations
├── research/                      # Abstract-only research intake and local catalog schema
├── fixtures/mpc_sample_demo/      # Sanitized regression fixture; not a real MPC project
├── tests/validate_outputs.py      # Deterministic safety/output checks
├── examples/Run-UniversalBridge.ps1
└── docs/                          # Architecture, capability, and roadmap documents
```

## Windows build and run

The primary reference operating system is Windows. Install a supported Visual Studio Build Tools or Visual Studio Community installation with the **Desktop development with C++** workload and CMake support. The checked-in MSVC presets target Visual Studio 2026. The PowerShell launcher automatically selects Visual Studio 2026 when present and falls back to Visual Studio 2022, then configures, builds, and executes the reference preflight.

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\examples\Run-UniversalBridge.ps1 `
  -ProjectFolder "D:\Music\MPC Projects\My Beat" `
  -Daw cubase `
  -TargetOs windows `
  -OutputFolder "D:\Music\Bridge Output\My Beat"
```

For Reason, change `-Daw cubase` to `-Daw reason`. The `-TargetOs` argument accepts `windows`, `macos`, `linux`, `android`, `chromeos`, `ipados`, or `ios`. Select **Windows** for the qualified reference workflow. The other identifiers create a hard-coded capability record for that target but do not claim a native app, hardware route, or DAW integration is ready on that platform. The output folder must be different from, and outside, the project folder. Before working with an irreplaceable project, keep an independent backup and run the tool on a copy first. The prototype creates a second copy inside the chosen output folder unless `-NoBackup` is supplied.

You can also build and test with the checked-in CMake presets. Install CMake, Ninja, and either Visual Studio C++ Build Tools, LLVM/Clang, or a current MinGW-w64 GCC toolchain, then run:

```powershell
cmake --preset dev
cmake --build --preset dev
ctest --preset dev

cmake --preset release
cmake --build --preset release
ctest --preset release
cmake --build --preset release --target package

.\build\release\bin\ubridge.exe devices
.\build\release\bin\ubridge.exe preflight `
  --project "D:\Music\MPC Projects\My Beat" `
  --daw cubase `
  --target-os windows `
  --output "D:\Music\Bridge Output\My Beat"
```

The standard ZIP and optional WiX MSI are pre-release artifacts. The MSI route is per-user and its
install/repair/uninstall lifecycle has been exercised locally, but it is not code-signed and is not
approved for commercial distribution. See [`packaging/windows/README.md`](packaging/windows/README.md).

The VST3 client is deliberately excluded from normal builds. Obtain and review the Steinberg SDK
separately, keep it outside tracked source, then explicitly configure the experimental target. The
validated reference revision is `v3.8.1_build_84`; this is a build/validator gate, not host certification.

```powershell
git clone --branch v3.8.1_build_84 --depth 1 --recurse-submodules --shallow-submodules `
  https://github.com/steinbergmedia/vst3sdk.git build/vendor/vst3sdk
cmake -S . -B build/vst3-msvc -G "Visual Studio 18 2026" -A x64 `
  -DUBRIDGE_BUILD_VST3_CLIENT=ON `
  -DUBRIDGE_VST3_SDK_ROOT="$pwd/build/vendor/vst3sdk" `
  -DUBRIDGE_WARNINGS_AS_ERRORS=ON
cmake --build build/vst3-msvc --config Release --target UniversalBridgeVST3 --parallel 4
```

On macOS or Linux, the portable command-line core can be built using CMake and a C++20 compiler. That establishes developer portability only; it does **not** certify hardware, DAW, audio, MIDI, plug-in, or packaging support on those platforms.

```bash
cmake --preset dev
cmake --build --preset dev
ctest --preset dev
./build/dev/bin/ubridge preflight \
  --project ./fixtures/mpc_sample_demo \
  --daw cubase \
  --output ./examples/output-cubase
```

## Generated package

A successful run creates the following structure in the selected output folder.

| Generated item | Purpose |
|---|---|
| `session.ubridge.json` | Neutral session record: version, project fingerprint, target route, capabilities, inventory, and findings |
| `diagnostics.json` | Machine-readable safety and preflight information |
| `preflight-report.md` | Human-readable summary of inventory, capabilities, warnings, and import route |
| `Backup/<source-project>/` | Separate copy of the input project, unless backup was disabled |
| `Exchange/Audio/` | Copied recognized audio assets, retaining relative folders |
| `Exchange/MIDI/` | Copied recognized MIDI assets, retaining relative folders |
| `Exchange/IMPORT_CUBASE.md` or `Exchange/IMPORT_REASON.md` | Target-specific safe import procedure |

The `.ubridge` session is not a substitute for the original hardware project. It is a versioned, local record of what the bridge read, what it exported, and what it could not yet translate. Its declared capabilities are intentionally conservative: **project read is true**, while **project write, native DAW-project generation, sequential stem capture, and bidirectional parameters are false**.

## Capability model

The long-term product determines an effective feature set from four independent inputs rather than presenting a vague global compatibility claim.

| Dimension | Prototype example | Why it matters |
|---|---|---|
| Device | MPC Sample | Determines available project, MIDI, audio, storage, and control functions |
| Operating system | Windows | Determines USB, audio/MIDI backend, local process, and plug-in requirements |
| DAW/host | Cubase or Reason | Determines which import, parameter, plug-in, and state-persistence routes are permitted |
| Connection | Project folder / future USB MIDI / future stereo audio | Determines what can actually be read, routed, or captured |

This model now has hard-coded profiles for Windows, macOS, Linux, Android, ChromeOS, iPadOS, and iOS. It provides a safe expansion path but does not equate portability of the source code with equivalence of runtime features. The command reports each profile as `reference_desktop`, `portable_core_target`, or `future_mobile_host`, and disables unqualified hardware/host routes rather than pretending they are available. On mobile and tablet platforms, the future bridge will support three separately qualified modes: **direct bridge host**, **DAW integration through the available audio/MIDI/plug-in route**, and **companion control of a desktop host**.

## Safety model

The bridge is designed to earn trust before it attempts deeper synchronization. The source project folder is treated as immutable. The command refuses an output folder inside the source directory, prevents accidental recursive backups, creates an external backup by default, and records whether backup creation succeeded. It does not use undocumented device protocols, does not send commands to hardware, and does not modify DAW project files.

Some current fingerprints and the durable-session envelope use FNV-1a 64-bit values to detect ordinary fixture/file corruption efficiently. They are **not cryptographic integrity or authenticity proofs**. Authenticated service credentials use Windows cryptographic randomness and DPAPI instead. Before production synchronization, content identity must move to a cryptographic hash (such as SHA-256 or BLAKE3), with source/destination revision vectors, cancellation recovery, and independently testable conflict-resolution policies.

## Testing

The fixture directory contains simple sanitized placeholder files and must never be confused with a valid proprietary MPC project. It verifies inventory, copy behavior, JSON validity, Cubase/Reason output generation, backup creation, invalid-DAW rejection, output-in-source rejection, and byte-for-byte source preservation.

```bash
cmake --preset dev
cmake --build --preset dev
ctest --preset dev
./build/dev/bin/ubridge_test_lab
UBRIDGE_BINARY=./build/dev/bin/ubridge python3 tests/validate_outputs.py
```

Visual Studio Community/Build Tools 2026 users can independently validate the Microsoft compiler and Windows SDK path with the multi-configuration presets:

```powershell
cmake --preset msvc-dev
cmake --build --preset msvc-dev
ctest --preset msvc-dev

cmake --preset msvc-release
cmake --build --preset msvc-release
ctest --preset msvc-release
cmake --build --preset msvc-release --target package
```

VS Code uses `CMakePresets.json` through the recommended Microsoft CMake Tools and C/C++ extensions. Select `msvc-dev` when validating the Microsoft toolchain, or `dev` for the portable Ninja developer path. The repository does not require SQL Server or SQL Server Management Studio.

A passing test suite confirms prototype behavior only. The deterministic stress target covers two million concurrent queue transfers and 250,000 synthetic mediated MIDI messages, but it is not a physical endpoint or long-duration soak. The optional VST3 target separately passes Steinberg's validator. None of this proves compatibility with a particular MPC firmware, Cubase or Reason edition, audio interface, USB hub, operating-system driver, or complete DAW session.

## Operating-system profiles

| Target OS | Hard-coded state | Current behavior |
|---|---|---|
| Windows | `reference_desktop` | Preflight/exchange, partial XPJ intake, experimental WinMM/WASAPI streaming, authenticated local IPC, and an optional validator-passing VST3 client; complete live mediation remains disabled |
| macOS, Linux | `portable_core_target` | Preflight/exchange capability record; hardware, audio/MIDI, plug-in, and DAW routes remain unqualified |
| Android, ChromeOS, iPadOS, iOS | `future_mobile_host` | Mobile/tablet bridge and companion pathway recorded; no native mobile executable or direct DAW/hardware integration is enabled |

See [`docs/PLATFORM_CONTRACT.md`](docs/PLATFORM_CONTRACT.md) for the full platform contract and [`docs/CAPABILITY_MATRIX.md`](docs/CAPABILITY_MATRIX.md) for the release gates.

The ten commercial release gates, exact current evidence and remaining exit criteria are maintained in
[`docs/COMMERCIAL_RELEASE_GATES.md`](docs/COMMERCIAL_RELEASE_GATES.md) and machine-checked from
[`release/release-gates.json`](release/release-gates.json). `python tools/check_release_readiness.py
--release` intentionally fails while any gate is not `ready`.

## Complete specification coverage

The complete supplied specification is converted into a buildable program of work. The safely implementable offline modules began in v0.4.0; see [`docs/V0_4_IMPLEMENTED_FOUNDATION.md`](docs/V0_4_IMPLEMENTED_FOUNDATION.md) for that historical boundary and [`docs/PRODUCTION_STATUS.md`](docs/PRODUCTION_STATUS.md) for current truth. Read [`docs/MASTER_REQUIREMENTS_MATRIX.md`](docs/MASTER_REQUIREMENTS_MATRIX.md) for all **100 requirements**, including the responsible engine, delivery stage, current coverage, dependency, and acceptance gate. Read [`docs/POIETEK_PROJECT_ABSTRACTION.md`](docs/POIETEK_PROJECT_ABSTRACTION.md) for the additive Poietek Project intake, [`docs/BUILDABLE_ARCHITECTURE.md`](docs/BUILDABLE_ARCHITECTURE.md) for the shared C++ core and adapter structure, and [`docs/DELIVERY_ROADMAP_AND_GATES.md`](docs/DELIVERY_ROADMAP_AND_GATES.md) for the release order and v1.0 acceptance scenario.

The repository now compiles a `ubridge_test_lab` executable. It exercises the universal device, DAW, and operating-system profile catalogs; conservative capability negotiation; mobile/desktop safeguards; workflow planning; transaction transitions; and virtual-device disconnect/reconnect behavior without contacting real hardware.

## Next implementation milestones

| Milestone | Outcome | Release gate |
|---|---|---|
| MPC XPJ importer hardening | Expand the partial read-only adapter without enabling write-back | Fuzzing, versioned golden projects and semantic reopen comparison pass |
| Windows hardware service | Connect the authenticated service to service-owned physical endpoints and durable live sessions | Tested reconnect, multi-client mediation and permission behavior on the reference MPC Sample |
| Audio/timing engine | Calibrated stereo capture, offset correction, tail handling, and failure detection | Measured alignment and no real-time audio-thread blocking |
| Cubase/Reason host adapters | Connect the validator-passing VST3 client to authenticated non-real-time IPC | Verified per-host automation, crash isolation, capability matrix and reopen persistence |
| Conflict-aware synchronization | Revision vectors, explicit authority rules, backups, rollback, and user-visible diffs | No silent overwrite across disconnection and cancellation scenarios |
| macOS/Linux desktop ports | Qualified platform backends and packaging | Platform-specific hardware/DAW regression matrices pass |
| Android, ChromeOS, iPadOS, and iOS | Companion first, then direct host capabilities where feasible | Device × OS × DAW × connection route is certified separately |

## References

[1]: https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Index.html "Steinberg — VST 3 Technical Documentation"
[2]: https://www.reasonstudios.com/press/vst3-support-for-the-reason-music-making-software "Reason Studios — VST3 Support for Reason"
[3]: https://www.steinberg.net/developers/vstsdk/ "Steinberg — About the VST SDK"
[4]: https://developer.reasonstudios.com/documentation/rack-extension-sdk/4.3.0/rack-extension-dev-guide "Reason Studios — Rack Extension Developer Guide"
