# Kinegram eMRTD Connector SDK iOS - Changelog

## 2.20.1 - 2026-12-21
* Fix: Documents without access control, such as some older passports, can now be read
* Changed: CocoaPods is no longer supported. CocoaPods Trunk accepts no new versions, so 2.19.0 is the last version there. Use Swift Package Manager

## 2.20.0 - 2026-12-08
* Improved: Updated the bundled OpenSSL to the latest long-term support release

## 2.19.0 - 2026-10-20
* Fix: Documents with large data groups, e.g. a high-resolution face image, are now read completely
* Improved: A lost chip connection is now reported with the `connectionLost` status in every phase of the read
* Improved: More reliable reading when the chip connection is briefly interrupted

## 2.18.0 - 2026-10-08
* New: `ValidationResult.revocation` gives the revocation status of the Document Signer Certificate, checked against the Certificate Revocation Lists (CRLs) of the DocVal Service. Needs DocVal Service 1.19.1 or newer
* Fix: `passiveAuthResult` now reports `FAILED` when the DocVal Service fails Passive Authentication because the Document Signer Certificate is revoked
* Fix: Results in which the DocVal Service could not run all Passive Authentication checks, e.g. without a trusted Country Certificate, no longer fail with an error

## 2.17.0 - 2026-09-28
* Improved: Updated the bundled OpenSSL to the latest long-term support release
* Changed: The minimum supported iOS version is now 15.0

## 2.16.0 - 2026-08-13
* New: `baggage` parameter on `EmrtdConnector` puts your own fields into every log line that the DocVal Service writes for the session. Needs DocVal Service 1.18.0 or newer, with the keys allowed through `BAGGAGE_ALLOWED_KEYS`
* Fix: Improved compatibility with certain eMRTD chips

## 2.15.0 - 2026-08-07
* New: Read only selected data groups, e.g. `DataGroupSet.minimal` for the MRZ alone or `DataGroupSet.minimalKYC` for MRZ and face image
* Improved: Files are read from the chip in larger blocks
* Improved: More reliable reading of documents that reject large data chunks
* Fix: A chip error reported inside an encrypted response is no longer surfaced as a success status

## 2.13.5 - 2026-07-14
* Improved: Updated the bundled OpenSSL version

## 2.13.2 - 2026-03-31
* Fix: Timeouts no longer produce a generic `SessionInvalidated` error. The SDK now reports the actual server close reason (e.g. `MAX_SESSION_TIME_EXCEEDED`) or `connectionTimeout`
* Improved: All NFC dialog error messages are now routable through the `nfcStatusLocalization` callback
* New: Typed `ReadingStep` cases for NFC dialog error localization:
  * `.connectionLost`, `.connectionTimedOut`, `.readingIncomplete`, `.operationCancelled`, `.incorrectAccessKey`, `.authenticationFailed`, `.fileReadFailed`.
  * Use these in `nfcStatusLocalization` instead of string matching

## 2.13.1 - 2026-03-20
* Fix: User cancel during NFC reading is now correctly reported as `UserInvalidatedSession` instead of `ConnectionLost`
* Fix: NFC timeout (no tag found within 60s) now returns `EmrtdConnectorError.nfcTimeout` instead of a raw `SessionInvalidated` error

## 2.13.0 - 2026-03-18
* Improved: Compatibility with certain Asian identity documents that don't tolerate redundant application selection
* Improved: Faster error recovery when NFC connection is lost during chip communication
* Fix: WebSocket connection is now properly closed when validation fails
* Improved: Logging in diagnostic sessions

## 2.12.0 - 2026-03-10
* Fix: Chip Authentication relay now works correctly for documents requiring server-side key agreement
* Fix: Face image parsing for passports with non-standard DG2 encoding
* Improved: Diagnostic logging for relay and access control flows

## 2.11.0 - 2026-02-04
* New: Add `connector(_:didClose:)` delegate callback that always fires when a session ends
  * Provides `CloseInfo` with `trigger`, `code`, `reason`, and `postConfirmed`
  * Use `info.postConfirmed` to check if the result was posted successfully
  * Eliminates ambiguity when WebSocket connections drop before server confirmation
  * Deprecates `connectorDidSuccessfullyPostToServer` (use `info.postConfirmed` instead)

## 2.10.8 - 2026-01-14
* Fix: more robust close handling and NFC logging

## 2.10.7 - 2025-12-23
* Bugfix: More stable NFC handling

## 2.10.6 - 2025-12-19
* Optimize MF/CardAccess flow (to avoid CoreNFC timeouts)
* Diagnostics: Log outbound APDU headers (no payload) for diagnostic sessions

## 2.10.5 - 2025-12-17

* Diagnostics: Added detailed APDU monitoring events
* Optimize MF/CardAccess flow

## 2.10.2 - 2025-12-02

* Diagnostics: Added monitoring events
* Compatibility: Improving read stability on sensitive IDs (e.g. VNM).

## 2.10.1 - 2025-12-01

* Fix: Connector validation result summary now correctly reports an error when Passive Authentication (SOD signature) is invalid.

## 2.10.0 - 2025-11-24

* Build: Simplify xcframework creation and set the connector binary to build for iOS 13+.
* Avoid redundant DG1 reads after CA by reusing DG1 provided by the DocVal server in the handback flow.
* Improve post‑CA behavior
* Improve NFC status reporting, surface clearer error messages

## 2.9.1 - 2025-11-20

* Fix: Chip Authentication on Russian passports
* Fix: Fixes an issue with reading DG1/DG2 on some Chinese passports
* Fix: Increases compatibility with Italian ID cards
* Build: Weak-link `CoreNFC` in the provided xcframework so consuming apps are not forced into a strong CoreNFC dependency.

## 2.9.0 - 2025-11-18

* Simplified distribution and usage: binary‑only Connector with a single XCFramework.
* No API changes required. Usage as before: Integrate via CocoaPods or SPM
* Note: Version jump comes from unification with the underlying core framework.

## 2.1.2 - 2025-11-11

* Fix: Stabilize fire-and-forget mode (`receiveResult=false`)
* Example: Hide result output when `receiveResult=false`

## 2.1.1 - 2025-11-11

* Fix: Remove NFC race‑guard and double‑cleanup; update KinegramEmrtd framework for stable async flow

## 2.1.0 - 2025-11-07

* New: Automatic PACE selection based on document info
  * New overloads: `validate(with:documentType:issuingCountry:)` and `startValidation(..., documentType:issuingCountry:)`
  * Enables PACE polling automatically for known PACE-enabled ID cards (currently FRA, OMN), keeps it off for passports
* New: `DocumentKind` enum and MRZ helper `DocumentKind.fromMRZDocumentCode(_:)`
* Fix: Improve robustness of WebSocket connect/teardown

## 2.0.15 - 2025-10-27

* **New Feature**: Add `usePACEPolling` parameter to support more documents
  * Required for reading French ID cards (FRA ID), Omani ID cards (OMN ID), etc.
  * Please be aware, that this requires changes to your app's entitlements (add `PACE` to `com.apple.developer.nfc.readersession.formats`) as described in the README

## 2.0.14 - 2025-10-14

* Added support for CocoaPods again (in addition to SPM)

_Notice: The recommended way is to integrate the SDK via SPM, as cocoapods is only in maintenance mode since 2024-09 (see [official announcement](https://blog.cocoapods.org/CocoaPods-Support-Plans/))_

## 2.0.13 - 2025-10-01

### Major Version Release - V2

This is a **major rewrite** of the eMRTD Connector SDK with significant architectural changes and breaking changes from V1.

**✨ Key Improvements:**
- Solves the iOS 20-second NFC timeout issue by moving APDU exchanges to the device
- Simple one-call validation API with `validate(with:)`
- Modern Swift concurrency with async/await
- Improved error handling and progress reporting

**⚠️ Breaking Changes:**
- **New WebSocket protocol** - Uses v2 protocol
- **Complete API redesign** - Async/await based, simplified interface
- **Minimum iOS version increased** from iOS 13.0 to iOS 15.0
- **Swift Package Manager only** - CocoaPods support removed
- **Binary dependency required** - Now includes `KinegramEmrtd.xcframework`

**📚 Migration:**
See [MIGRATION_V1_TO_V2.md](MIGRATION_V1_TO_V2.md) for detailed migration instructions from V1.

## 1.2.1 - 2025-04-14

* Add a flag `enableDiagnostics` to interface functions for enabling diagnostics in the DocVal server.

## 1.2.0 - 2025-03-29

* Add support for setting custom HTTP headers for the WebSocket connection. See `connect` method in `EmrtdConnector` class.

## 1.1.3 - 2025-03-26

* Seperate github build jobs (no functional change to framework)

## 1.1.2 - 2025-03-26

* Optimized github build action (no functional change)

## 1.1.1 - 2025-03-26

* Added also validationID to ObjC interface

## 1.1.0 - 2024-12-11

* Add a simplified and ObjectiveC compatible version, build as static framework. See folder `ObjCFramework` for more info.

## 1.0.0 - 2024-02-16

* Improve documentation
* Rename library module from `KTAKinegramEmrtdConnector` to `KinegramEmrtdConnector`!
Update your import statements accordingly.

## 0.0.9 - 2023-09-13

* Add instruction to set "Team" in signings config to Readme

## 0.0.8 - 2022-06-15

* Also parse the optional field "files_binary" in the EmrtdPassport Result JSON

## 0.0.4 - 2022-01-26

* Show Details if Passive Authentication not successful
* Enforce Document Number to be Upper Case
* Minor Improvements to the Documentation

## 0.0.3 - 2022-01-26

* Minor Improvements to the Documentation

## 0.0.2 - 2022-01-26

* Improvements to the API of `EmrtdConnector`
* Make Example App use revised EmrtdConnector API
* Additions to the Documentation

## 0.0.1 - 2022-01-18

* Everything begins
