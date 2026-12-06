# Changelog

All notable changes to **SentryRadio** (`dev.fzer0x.imsicatcherdetector2`) are documented in this file.

---

## [v1.0.0] (versionCode 100) – 2026-12-06

### Xposed API 102 & Hook Architecture
- **Upgraded to libxposed API 102.0.0 (`io.github.libxposed:api:102.0.0` & `io.github.libxposed:service:102.0.0`):**
  - Added required libxposed descriptors `META-INF/xposed/java_init.list` and `META-INF/xposed/module.prop` (`minApiVersion=101`, `targetApiVersion=102`, `staticScope=false`, `exceptionMode=protective`, `autoHotReload=false`) and updated `xposedminversion=102` in `AndroidManifest.xml`.
  - Added the explicit API 102 `system` virtual scope (for `system_server`) and `com.android.stk` to `scope.list`, `arrays.xml`, and `LsposedScopeManager`.
  - Migrated `SentryHook` to the modern lifecycle callbacks `onModuleLoaded`, `onSystemServerStarting` (`TelephonyRegistry`), and `onPackageReady` (API 28+ compatible), delegating cleanly without code duplication to `PhoneCallHookDelegate`, `ServiceStateHookDelegate`, `StealthHookDelegate`, and `StkHookDelegate`.
- **Fixed Dynamic Scope Request in Settings:**
  - Replaced the non-functional `org.lsposed.manager.action.REQUEST_SCOPE` broadcast with the official `io.github.libxposed:service:102.0.0` binder API (`XposedServiceHelper.registerListener` -> `XposedService.requestScope(missingPackages, OnScopeEventListener)`).
  - Initialized `LsposedScopeManager.initialize()` in `SentryApplication.onCreate()` and wired live approval/error Toast feedback + status refresh into the **REQUEST SCOPE** button in the Settings tab (with automatic LSPosed Manager fallback if `XposedService` is not yet bound).
- **Critical Hook Fixes:**
  - Fixed `NullPointerException` in `PhoneApp.onCreate` and `ForensicService.onCreate` (`chain.thisObject as? Context` instead of `chain.proceed() as Context` on `void` methods).
  - Switched all hooks from module `Class.forName(...)` to target `param.classLoader.loadClass(...)` with superclass-hierarchy field lookup (`mContext`, `mPhone`, `mCi`, `mSS`).
  - **Silent SMS Fix (3GPP TS 23.040):** `InboundSmsHandler` now blocks only Type-0 Silent SMS (`TP-PID 0x40`) and allows normal SMS (`TP-PID 0x00`) through.
  - **5G NR Metrics & 3GPP TS 38.104:** Added `CellSignalStrengthNr` and `CellSignalStrengthWcdma` signal extraction and corrected NR-ARFCN band (`n1`, `n3`, `n5`, `n7`, `n8`, `n20`, `n28`, `n41`, `n66`, `n71`, `n77`, `n78`, `n79`, `n257`–`n261`) and FDD/TDD duplex mapping.
  - **Android 13+ Stealth Support:** Updated `StealthHookDelegate` to hook both legacy `Int` flags and Android 13+ `PackageInfoFlags`/`ApplicationInfoFlags`/`ResolveInfoFlags` overloads while safely handling unmodifiable lists.
  - **SIM Toolkit (STK):** Wired `StkHookDelegate` into `SentryHook` and added `EventType.STK_PROACTIVE_COMMAND` handling in `ForensicEvent` and `ForensicReceiver`.

### IPC & App Security
- **Fixed Cross-Process IPC:**
  - Registered `SETTINGS_CHANGED` and `PING_XPOSED_HOOK` receivers in `com.android.phone` with `RECEIVER_EXPORTED`, signature-level `CONTROL_HOOK` sender permission, and constant-time HMAC-SHA256 verification (`MessageDigest.isEqual`).
  - Removed erroneous `receiverPermission` from `BroadcastSecurityManager.sendSecureSettingsBroadcast` and added future-timestamp replay rejection.
  - Corrected `ForensicViewModel.isXposedModuleActive()` (`PING_XPOSED_HOOK`) and `SentryHook.hookAppStartup` (`ACTION_REQUEST_UPDATE`) to target `com.android.phone`.
  - Added HMAC-SHA256 verification for incoming `PONG_XPOSED_HOOK` broadcasts in `ForensicReceiver`.
- **Android Compatibility & Lint:**
  - Replaced API-33-only `registerReceiver` calls in `ForensicService` with `ContextCompat.registerReceiver` (API 28–36 safe).
  - Removed default `WorkManagerInitializer` via `tools:node="remove"` in `AndroidManifest.xml` (`lintVitalRelease`: 0 errors).

### UI & Version Management
- **Interactive In-App FAQ & Technical Manual (`TacticalFaqDialog.kt` & `FAQ.md`):**
  - Added a searchable, categorized 24-topic power-user FAQ dialog (`BASICS`, `RF & 3GPP`, `SECURITY`, `XPOSED`, `MAPS & DB`, `EXPORT`) with expand/collapse all, accessible from both the TopAppBar info button and the Settings tab, plus a matching `FAQ.md` reference in the repository root.
- **Security Tab End-to-End Audit & Hardening Fixes (`MainActivity.kt`, `ForensicViewModel.kt`, `ForensicService.kt`, `sentry-ctl`):**
  - Fixed critical parameter-swap bug in `updateRejectA50()` where `syncRemotePreferences()` overwrote `blockGsm` with `rejectA50`.
  - Fixed `updateAppEnabled()` to use HMAC-SHA256 `BroadcastSecurityManager.sendSecureSettingsBroadcast()` + `syncRemotePreferences()` instead of an unsigned broadcast.
  - Added unified `executeSentryCtl()` PATH + `/data/adb/modules/sentry_radio_hardening/system/bin/sentry-ctl` fallback across all Security Tab controls (`updateBlockGsm`, `updateRejectA50`, `updateForceLte`, `updateZeroDayProtection`, `updateGeoFencingProtection`, `resetRadio`, `triggerPanic`, `recoverFromPanic`, `validatePanicMode`, `triggerForensicDump`, `syncCveDatabase`).
  - Added Android 11–16 `cmd connectivity airplane-mode enable/disable`, `start telephony`, `mobile_data 1`, and `rfkill` restore to `triggerPanic()`, `recoverFromPanic()`, and `sentry-ctl --recover`, plus Android 12+ `cmd phone set-allowed-network-types-for-users` LTE-only bitmask enforcement to `updateForceLte()` and `sentry-ctl --force-lte`.
  - Wired `syncCveDatabase()` to run the real `refreshCveDatabase()` NVD sync, `triggerForensicDump()` to verify exit status and report the dump path, `updateExtendedPanicMode()` to notify `ForensicService` immediately, `ForensicService.triggerAutoMitigation()` to support Root-only fallback without the Magisk module, `TacticalMapScreen` to honor `settings.markFakeCells`, and added a confirmation dialog for `PANIC MODE` plus a `VALIDATE PANIC & FIREWALL STATE` button in the Security Tab.
  - Added **Active Blacklist-Cell Watchdog** in `ForensicService` & `ForensicViewModel.toggleBlockCell()`: live Room observation of blocked cell IDs triggers an immediate severity-10 rogue-tower alert, records a `BLACKLIST_CELL_DETACH` event, and automatically executes a modem reset to detach when `Automatic Threat Mitigation` is enabled (with 60s per-cell cooldown to prevent reset loops).
- **Power-User RF Analytics Dashboard (`TacticalAnalyticsScreen.kt`):**
  - Replaced the long single-scroll Analytics tab with a compact SIM 1/SIM 2 & time-window (`1H`/`24H`/`7D`/`ALL`) tactical workspace split into 4 operational sub-tabs: **`RF & LIVE`** (live RF signal waveform Canvas with Min/Avg/Max/Jitter σ, 3GPP RF Decoder, RAT Exposure Distribution with 2G alert, Live Neighbor Matrix), **`THREATS`** (Forensic Threat Vector Matrix across A5/0, Silent SMS, 2G Downgrade, STK, TA/Loc, IMSI/Hybrid + active blocks, Top Anomalous Cells ranked by max severity & frequency, Live Handover Timeline), **`CONSOLE`** (Live Radio Logcat Console + Modem Hardware Telemetry), and **`EXPORT & DB`** (1-tap GeoJSON/JSON+SHA256/CSV/GSMTAP export, Offline OpenCellID `.csv`/`.csv.gz` importer, and Database Inventory).
- **Power-User Forensic Audit Console (`TacticalAuditScreen.kt`):**
  - Replaced the basic audit list with a full tactical audit console featuring live KPIs (`SHOWN`, `CRIT`, `WARN`, `FAKE`, `BLK`), instant search across CID/carrier/PCI/RAT/raw logcat, SIM slot selector (`ALL`/`SIM 1`/`SIM 2`), time window selector (`ALL`/`1H`/`24H`/`7D`), sort modes (`TIME ↓`/`SEV ↓`/`DBM ↓`), 9 category filter chips (`ALL`, `CRIT ≥8`, `A5/0`, `SILENT SMS`, `2G/3G`, `STK`, `FAKE BTS`, `BLOCKED`, `METRICS`), inline decoded 3GPP RF strips, 1-tap `CSV`/`JSON+SHA`/`GSMTAP` export, and a SHA-256 signed event dossier copy action in `ForensicDetailView`.
- **Power-User Tactical RF Maps Tab (`TacticalMapScreen.kt`):**
  - Unified all towers from both `CellTower` and `LocalCellTower` databases with live SIM 0/SIM 1 serving-cell matching, Haversine GPS distance & compass bearing, Timing Advance (TA) RF distance estimation, and TA-vs-GPS spoofing anomaly detection.
  - Added 3 map styles (`DARK` Tactical, `STD` Mapnik, `TOPO` OpenTopoMap), toggleable coverage range circles, live Serving Cell RF vector lines, and Timing Advance RF distance rings.
  - Added Top Telemetry HUD (`TOWERS`, `5G/4G`, `2G/3G`, `VER`, `ALERTS`, live Serving Cell quick-jump bar), live search (CID/PCI/LAC/MCC/MNC/RAT), 9 filter chips (`ALL`, `SERVING`, `5G NR`, `LTE`, `3G`, `2G`, `VERIFIED`, `ALERTS`, `BLOCKED`), `FIT ALL` auto-zoom, sortable All-Towers drawer (`DIST`, `DBM`, `RECENT`, `RISK`), and a full Forensic Tower Inspector panel with `BLOCK/UNBLOCK`, `COPY DOSSIER`, and external map deep-link.
- **Power-User RF Analytics, Forensic Export & Xposed API 102 Telemetry:**
  - Added `RfTelemetryDecoder` for 3GPP TS 36.101/38.104 decoding: LTE `eNodeB/Sector` (`ci >> 8`, `ci & 0xFF`), 5G NR `gNodeB/Sector`, EARFCN/NR-ARFCN band & exact downlink MHz frequency, and PLMN-to-Carrier resolution (integrated in Analytics, Tactical Map Inspector, and Forensic Dossier).
  - Added **Live Neighbor Cells Matrix** (PCI, ARFCN, Band/MHz, dBm, RSRQ, SINR) and **Live Cell Handover Tracker** with automatic 2G/3G Downgrade and Ping-Pong handover detection.
  - Upgraded `PcapHelper` to write Wireshark-native **GSMTAPv2-over-UDP PCAP** (`DLT_RAW`, valid IPv4 checksum, UDP port `4729`) and added `ForensicExporter` with 1-tap `FileProvider` sharing for **GeoJSON** (QGIS/ATAK), **SHA-256 signed JSON report**, **CSV audit log**, and **GSMTAP PCAP**.
  - Integrated `XposedService.getRunningTargets()` (live hooked PID/UID list in Settings) and `XposedService.getRemotePreferences()` atomic hook settings sync in `LsposedScopeManager` and `SentryHook`.
  - Added **Offline OpenCellID CSV / `.csv.gz` Importer** (`OfflineCellDbImporter.kt`) with GZIP auto-detection and selectable radius filtering (`25 km`, `50 km`, `ALL`) for 100% air-gapped rogue tower detection.
  - Added **Live Radio Logcat Console (`logcat -b radio`)** (`LiveRadioLogcatConsoleCard`) with live streaming, color-coded forensic highlighting (`CIPHER`, `REJECT`, `SMS`, `RRC/NAS`, `HANDOVER`), keyword filter, and 1-tap log export.
- **Live Security Diagnostics Runner (replaced fake Attack Simulator):** Replaced `simulateFullAttackSimulation()` (which previously injected hardcoded fake cell IDs into the live database/map) with `runLiveSecurityDiagnostics()` — a real in-memory self-test suite checking Xposed IPC / `XposedService`, HMAC-SHA256 tamper & replay rejection, `AnalyzeCellInconsistencyUseCase`, `InputValidator`, TEE Hardware Attestation, and `sentry-ctl --status` with per-check `PASS/WARN/FAIL` badges and latency measurements.
- **Dynamic Version from `build.gradle.kts`:** Enabled `buildFeatures { buildConfig = true }` (`versionName = "1.0.0"`, `versionCode = 100`), wired `VersionUtils` directly to `BuildConfig`, and updated the Settings tab (`MainActivity`) to display `Developer: fzer0x | Version: v1.0.0 (Code 100)` instead of a hardcoded version string.

### Magisk / KernelSU / APatch Module (`sentry_radio_hardening` v1.0.0)
- **Modernized Module Layout & Repackaged Archive:** Moved `service.sh` from `common/service.sh` to the module root, added `customize.sh`, included `sepolicy.rule` in the in-app installer (`ForensicViewModel.installHardeningModule`), bumped `module.prop` to `version=v1.0.0` (`versionCode=100`), and repackaged the flashable archive `sentry_radio_hardening-v1.0.0.zip`.
- **Fixed `sentry-ctl` & `service.sh` (POSIX `sh -n` verified):**
  - Added missing `-A INPUT` to `iptables`/`ip6tables -m bpf` rules.
  - Fixed invalid top-level `local`/`return` statements in `--telemetry`.
  - Replaced non-existent `/tmp` paths with `/data/local/tmp/sentry_cache` and replaced `bc` with POSIX shell arithmetic.
  - Fixed database path (`forensic_database`), 3GPP mmWave ARFCN range (`2016667..2279165`), KernelSU `ksud sepolicy patch` support, LF line endings, and `--status` output (`v1.0.0`).

### Dependencies & Verification
- **Upgraded Stack:** libxposed API & Service `102.0.0`, Kotlin `2.1.21`, KSP `2.1.21-2.0.2`, Compose BOM `2026.02.00` (+ `material-icons-core`), Room `2.8.5`, Koin `4.1.1`, Security-Crypto `1.1.0`, OkHttp `4.12.1`, WorkManager `2.11.0`, Coroutines `1.10.2`; removed deprecated `enableJetifier`.
- **Automated Verification:** Added `SentryHookVerificationTest` (libxposed API 102 test harness) and `CoreFunctionsVerificationTest` with Robolectric & MockK — all unit tests, Debug/Release APK builds, and `lintVitalRelease` pass with 0 errors.

---

## [v0.9.0] (versionCode 20) – 2026-09-15

### Security Audit & Hardening (CRIT-01 to MED-02)
- Introduced signature-level `CONTROL_HOOK` permission and HMAC-SHA256 signed IPC broadcasts.
- Added `RootFrameworkIntegrityChecker` and `HardwareAttestationManager` (TEE/StrongBox attestation).
- Expanded CVE intelligence engine (`NvdCveService` & `VulnerabilityMatcher`) with sub-month ISO-8601 patch-level resolution.
- Integrated `BiometricAuthManager` (`BIOMETRIC_STRONG`) for sensitive security actions.
- Added dual-interface legacy Xposed support (`SentryLegacyHook` + `XposedCheck`) and UI improvements in the Security and Settings tabs.


## 📝 Changelog
**v0.4.5**
- **Enhanced Chipset Recognition System:**
    - Added comprehensive codename-to-technical-name mapping for all major chipset families.
- **Optimized CVE Database System:**
    - Added intelligent keyword generation based on device chipset (Tensor, Snapdragon, MediaTek, Exynos, UNISOC).
    - Enhanced filtering for chipset-relevant vulnerabilities only.
- **Improved Performance:**
    - Faster loading times with targeted vulnerability fetching.
    - Better scalability for multiple users with device-specific optimizations.
- **Enhanced User Experience:**
    - Better error handling and recovery for API failures.

**v0.4.4-beta**
    - Perform Reboot after Module Update/Install via SU

**v0.4.3-beta**
    - Temporary fast Fix Crash by pressing Reboot after Module Update/Install

**v0.4.2-beta**
- **Enhanced CVE Detection & Chipset Compatibility:**
    - Added codename-to-technical-name mapping for Qualcomm chipsets (e.g., "LAHAINA" → "SM8350").
    - Expanded VulnerabilityMatcher with additional chipset aliases for better matching.
    - Enhanced NVD API rate limiting handling with intelligent delays.
    - Implemented consistent test CVE fallback system for reliable detection.
- **Improved Cache Management:**
    - Added detailed logging for cache refresh decisions and API operations.
    - Fixed cache clearing issues that caused inconsistent CVE counts.
- **System Stability Fixes:**
    - Resolved coroutine scope issues in MainActivity for proper async operations.
    - Fixed import references and compilation errors.
    - Enhanced error handling throughout the vulnerability detection pipeline.
- **Map Tab Optimization:**
    - Improved cell tower radius circles visibility by removing fill color and using only outline strokes.
    - Increased line thickness for better visibility (4px normal, 8px for missing towers).
    - Fixed overlapping circle visibility issues in high-density cell tower areas.
- **Improved Module Updates**
    - Added Module Update Notification in Status Tab.
    - Added Module Reboot Dialog after Install/Update in Settings Tab.

- **v0.4.1-beta**
   - Improve blocking GSM/2G Downgrade Attack
   - improve blocking A5/0 Cipher Attack

**v0.4.0-beta**
- **Advanced Panic Mode & Recovery System:**
   - Implemented Extended Panic Mode with full system lockdown and hardware radio disable.
   - Added automated recovery procedures with panic validation for post-incident analysis.
   - Enhanced panic controls with hardware shutdown commands and validation feedback.
   - Persistent panic state management across device reboots with automatic restoration.
   - Multi-layer network isolation using Android APIs, iptables, and hardware-level controls.
- **Improved Hardening Module Integration:**
   - Updated Sentry Radio Hardening Module to v0.4.0 with enhanced system integration.
   - Improved command execution reliability with fallback path handling for all operations.
   - Added comprehensive recovery and validation commands with enhanced error handling.
   - Enhanced boot service with automatic panic state restoration and symlink management.
   - Improved hardware radio control with multiple reset methods and service management.
- **App Update Management System:**
   - Implemented automatic app update detection via GitHub API integration.
   - Added secure overlay notifications for new releases with version comparison.
   - Enhanced version parsing to support GitHub's "versionCode-versionName" format.
   - Integrated update manager with callback system for real-time update notifications.
   - Added automatic module version checking and update availability indicators.
- **Enhanced Security Controls:**
   - Improved root command execution with better error handling and fallback mechanisms.
   - Added comprehensive logging for panic and recovery operations with detailed status reporting.
   - Enhanced system integrity monitoring with detailed telemetry and validation procedures.
   - Implemented persistent configuration storage for panic states and security settings.
   - Added hardware-level radio controls with Qualcomm-specific interface support.
- **UI/UX Improvements:**
   - Updated Security Tab with new panic, recovery management controls.
   - Enhanced Settings Tab with app update notification preferences and module management.
   - Improved error messaging and user feedback throughout the application.
   - Added real-time validation feedback and status indicators for all security operations.
   - Streamlined button layout with improved accessibility and visual hierarchy.
- **Network & Connectivity Enhancements:**
   - Advanced network isolation with multiple fallback mechanisms for maximum compatibility.
   - Enhanced mobile data recovery with forced reconnection procedures and service restart.
   - Improved WiFi management with automated enable/disable sequences and state validation.
   - Added comprehensive network interface monitoring and control across all radio technologies.
- **System Resilience Features:**
   - Automatic service recovery and restart capabilities for telephony and radio services.
   - Enhanced error recovery with multiple fallback strategies for different device configurations.
   - Improved system state validation with comprehensive health checks and status reporting.
   - Added forensic data collection and analysis capabilities for incident investigation.

**v0.3.0-beta**
- **Deep System Hardening (Magisk/KSU Module):**
   - Introduced the Sentry Radio Hardening Module for Magisk and KernelSU.
   - Enforces secure modem parameters at the system level (e.g., disables insecure network fallbacks).
   - Provides a low-level interface (`sentry-ctl`) for direct modem interaction.
- **Dynamic CVE Vulnerability Management:**
   - Replaced static vulnerability list with live NVD API v2.0 fetching for up-to-the-minute modem CVEs.
   - Implemented intelligent matching for device chipsets (Qualcomm, MediaTek, Exynos) against the CVE database.
   - Added a local Room cache for offline vulnerability scanning.
- **Enhanced Forensic Mapping Experience:**
   - Map state (position and zoom) is now saved and restored automatically.
   - The map now intelligently centers on the user's location on first launch or when no state is saved.
   - UI-Fix: Fixed a bug causing empty pop-up bubbles; info windows now only appear for cell tower markers.
- **System Integrity Dashboard Upgrade:**
   - Added Android Security Patch level to the System Integrity Scan card.
   - Added the timestamp of the last CVE database sync for transparency.
- **Stability & API Fixes:**
   - Repaired and optimized API communication for OpenCellID and BeaconDB.
   - Enhanced Xposed module hooks for better compatibility with modern Android versions.

**v0.2.1-beta**
   - Added security hardening (8 new security modules)
   - Full-screen Overlay Alarms (requires SYSTEM_ALERT_WINDOW permission)
   - Certificate pinning for all APIs
   - AES-256-GCM encryption for API keys in Keystore
   - Input validation framework
   - Comprehensive audit logging
   - Memory leak prevention
   - Thread-safe operations
   - New Security Tab with active threat blocking:
   - Block GSM Registrations (prevents 2G downgrade attacks)
   - Reject A5/0 Cipher (blocks unencrypted connections)
   - Threats Blocked Dashboard (real-time blocking statistics)
   - Blocking Events Log (detailed forensic history)
