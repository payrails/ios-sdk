# Changelog

All notable changes to the Payrails iOS SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.5.0] - 2026-12-14

### Added
- `session.executePayment(encryptedCardData:saveInstrument:preferredScheme:presenter:onResult:)` pays with a card that your app collected in its own fields and encrypted with `PayrailsCSEClient.encryptCardData(card:)`. The SDK runs the authorization and 3D Secure, and calls `onResult` once, on the main thread. It matches `PayrailsPaymentLauncher.authorize(encryptedCardData:saveInstrument:)` on Android. An `async` variant takes the same parameters.
- `saveInstrument` defaults to `false` and `preferredScheme` to `nil`. An empty `encryptedCardData` reports `.authorizationFailed` with `rawError == PayrailsError.missingData("encryptedCardData")`.

### Upgrade notes
- No breaking changes.

## [3.4.0] - 2026-11-25

### Added
- Deep-link return for generic redirect payments, behind the backend flag `featureConfig.flags.deepLinkReturn`. The flag is off by default, and Payrails turns it on per merchant. With the flag on, the provider page opens in an ephemeral `ASWebAuthenticationSession` and returns to the app through `payrailssdk://return/<bundle ID>`. The SDK checks the payment status only when the deep link arrives, the shopper closes the sheet or the app comes back to the foreground, or after 15 minutes with no return. Merchants do not change their code. With the flag off, the provider page opens in `SFSafariViewController`, as before.

## [3.3.0] - 2026-11-13

### Changed
- **The minimum deployment target is now iOS 15.0** (was iOS 14.0). Apps that still support iOS 14 must stay on an earlier SDK version or raise their own deployment target to iOS 15. (ONB-1777)
- Requires PayrailsCSE (`ios-cse`) 2.0.1 or later, which also declares iOS 15 as its minimum. (ONB-1777)

### Fixed
- The SDK builds on Xcode 27. Before, Xcode 27 failed with `compiling for iOS 14.0, but module 'Module___PayrailsCSE' has a minimum deployment target of iOS 15.0`, because the xcframework's `.swiftinterface` targeted iOS 14 while its `PayrailsCSE` dependency requires iOS 15. (ONB-1777)
- **Card tokenization works on tokenization-only sessions.** Before, `Payrails.createSession` failed with `PayrailsError.unknown` (`DecodingError.keyNotFound(amount)`) when `merchant/client/init` was called with `type: tokenization` and no amount, so a `CardForm` could not be created and `tokenize(.card(form))` could not save the card. The SDK now accepts an init without `amount`, and decodes the placeholder `execution` that such an init returns (`status: null`, no `authorize` or `execution` links). `tokenize(.card(form))` then returns the saved instrument. (ONB-1612)
- On a session without an amount, `Payrails.query(.amount)`, `Payrails.query(.executionId)` and `RequestStartContext.executionId` return `nil`. (ONB-1612)
- Payments on a session without an amount (`executePayment(with:)`, `executePayment(withStoredInstrument:)`) report `.authorizationFailed` with code `.unknownError` and `rawError == PayrailsError.missingData("amount")`. They fail before the `onRequestStart` gate, so the gate is not called. Setting the amount with `update()` and retrying from inside that callback works, and the retry's result is delivered. (ONB-1612)
- `tokenize(.applePay(presenter:))` on a session without an amount throws `PayrailsError.missingData("amount")`, because the Apple Pay sheet needs an amount to display. Use `tokenize(.card(form))` on tokenization-only sessions. (ONB-1612)

## [3.2.0] - 2026-11-03

### Changed
- Generic redirect payment methods (e.g. Klarna) open the provider's hosted page in `SFSafariViewController` instead of an embedded `WKWebView`. Provider pages that need the camera (Klarna ID scan), pop-ups, or a handover to a bank or provider app now work. The SDK resolves the payment by polling its status and closes the browser when it is final. If the shopper closes the browser first, the SDK checks the status briefly and reports `.authorizationFailed(.userCancelled)` only when the payment did not complete. Card 3DS still uses the embedded WebView. Apps that let shoppers use the camera on a provider page still need `NSCameraUsageDescription` in their Info.plist.
- While a generic-redirect page is open, the SDK keeps polling the payment status past the single long poll's ~310 s limit, for up to about 15 minutes, and checks the status again as soon as the app returns to the foreground (for example from the provider's or bank's app). If the page is still open at the limit, the SDK closes it and reports `.authorizationFailed` with `.unknownError` ("The payment status could not be confirmed in time") and refreshes the session through `onSessionExpired`. Retries back off from 2 s to 30 s, and only cover a missing final status or a network failure; an expired session token ends polling at once with `.authenticationError` and a session refresh. Card 3DS polling is unchanged.

### Fixed
- A generic redirect resolved by the background status poll now closes the provider page. Before, the WebView stayed on screen because the redirect handler did not implement `dismissPresentedView()`.

## [3.1.0] - 2026-10-09

### Added
- `StoredInstrument.expiryMonth` and `StoredInstrument.expiryYear` (`String?`) — the expiry of a stored card, read from `data.expiryMonth` / `data.expiryYear` in the session init data. `nil` for PayPal instruments and for cards without expiry. Protocol-extension defaults keep existing conforming types compiling. Values are returned as the server sends them. By default expired cards are still listed; see `docs/public/how-to-handle-expired-stored-cards.md`. (ONB-1538)
- `includeExpired: Bool = true` on `Payrails.getStoredInstruments(includeExpired:)` and `getStoredInstruments(for:includeExpired:)` — with `false`, leave out cards whose expiry month has passed. A card is valid through the last day of its expiry month; cards without a usable expiry (missing, non-numeric, or month outside 1–12) and non-card instruments are kept. The rule uses the Gregorian calendar regardless of the device's calendar setting. The default keeps today's behaviour, so existing `getStoredInstruments()` / `getStoredInstruments(for:)` calls compile and behave as before (rebuild against this version: the parameter is added to the existing functions). (ONB-1538)
- `StoredInstrument.details` (`StoredInstrumentDetails?`) — the stored instrument with the same fields the Web SDK types (`StoredPaymentInstrument`): status, display name, default flag, timestamps, holder ID, fingerprint, future usage, and the card's `data` (BIN, suffix, network, expiry, issuer country) or the PayPal email. All properties optional and decoded independently, so a bad field is `nil` and never drops the list. (ONB-1538)

### Fixed
- Stored instruments decode one at a time: an instrument that cannot be decoded is skipped (and logged) and the holder's other saved instruments are still returned. Previously one malformed instrument emptied the whole card or PayPal list. (ONB-1538)

### Documentation
- New how-to for hiding or flagging expired stored cards (`docs/public/how-to-handle-expired-stored-cards.md`), a Concepts section on stored card expiry, and API reference entries for the new stored-instrument members. (ONB-1538)
- New how-to for co-branded cards (`docs/public/how-to-support-co-branded-cards.md`), with a Concepts section and API reference entries for the co-branded surface shipped in ONB-862. (ONB-1439)

## [3.0.0] - 2026-09-14

### Added
- Optional pre-authorization gate: `Payrails.createSession(with:onSessionExpired:onRequestStart:)` accepts a `RequestStartHandler` the SDK awaits before every authorization request and before any provider UI is presented. Answering `.refuse` skips the authorize call entirely, returns the initiating element to idle, and reports `.validationFailed`. Covers every payment method — card, PayPal, Apple Pay, generic redirect and stored instruments — because all of them route through `Session`. Opt-in: sessions without a handler keep a fully synchronous payment path. (ONB-1384)
- `Payrails.RequestStartDecision` — the enum a `RequestStartHandler` answers with: `.proceed`, or `.refuse(message:)` where the optional message becomes `AuthorizationFailure.message` on the delivered `.validationFailed`. An enum rather than a `Bool` so a merchant refusing for a specific reason can say so, instead of the SDK substituting a generic string. The SDK does not pass its own diagnostics through this channel: a silent handler yields the generic description, since a timeout describes an integration fault. `AuthorizationFailure.validationFailed` is correspondingly a function with a defaulted `message:` parameter rather than a static property. (ONB-1384)
- `Payrails.RequestStartContext` — the payload handed to a `RequestStartHandler`, carrying `executionId`, `paymentMethodCode` and `action`. Gate one payment method without gating the rest by branching on `paymentMethodCode`. `Action.tokenize` is reserved; `action` is always `.authorize` in this version. (ONB-1384)
- `AuthorizationFailureReason.validationFailed` ("VALIDATION_FAILED") — reports that a merchant's `onRequestStart` handler stopped the payment before it started. Matches the Web SDK's code. Distinct from `.authorizationError` so a merchant's own decision is never recorded as an issuer decline. (ONB-1384)
- `onAuthorizeFailed(_:failure:)` on `PayrailsPayPalButtonDelegate` and `PayrailsApplePayButtonDelegate`, bringing them in line with the four delegates that already carried the failure payload. (ONB-1384)
- `PrivacyInfo.xcprivacy` privacy manifest inside the framework, so the SDK's data use is declared in the merchant's privacy report. (ONB-1391)
- `Payrails.dSYMs.zip` built for every release, for symbolicating Payrails frames in merchant crash reports. Available to merchants through support. (ONB-1391)
- A published Swift Package Manager checksum for every release. Clients verify the downloaded framework against it on resolve. Published zips are never re-uploaded, so a mismatch means a stale cache or a tampered download. (ONB-1391)

### Changed
- A `RequestStartHandler` that throws, or that never calls its completion within 10 seconds, blocks the payment rather than allowing it. This diverges deliberately from the Web SDK, whose event emitter isolates a throwing handler and authorizes anyway; the timeout also prevents an unreachable merchant endpoint from stranding an element in its loading state. (ONB-1384)
- **Breaking:** the SDK is distributed as a prebuilt, signed `Payrails.xcframework` from a public Swift Package Manager distribution repo instead of as source from this repository. Swift Package Manager downloads the framework and verifies it against a checksum committed in the distribution repo's `Package.swift`. No public API changes: `import Payrails` and every public symbol resolve unchanged, so integration code does not move. (ONB-1391)
- **Breaking:** merchants re-resolve their packages once. `Package.resolved` pins the revision resolved against the old source target, and this release replaces that target with a binary target. In Xcode: **File → Packages → Reset Package Caches**, then resolve again. (ONB-1391)

### Deprecated
- `onAuthorizeFailed(_ button:)` with no payload on `PayrailsPayPalButtonDelegate` and `PayrailsApplePayButtonDelegate`. A protocol-extension default forwards to it, so existing integrations continue to receive failures unchanged, but only the `failure:` variant carries the code needed to tell a gate block from a decline. (ONB-1384)

### Removed
- **Breaking:** CocoaPods support. `Payrails.podspec` is deleted and there is no podspec on CocoaPods trunk to install from. The documented `pod 'Payrails/Checkout', '~> 2.1'` never resolved: trunk only ever carried 1.0.0, from 2023. Merchants on CocoaPods move to Swift Package Manager. (ONB-1391)

> ⚠️ **Breaking change:** This release changes how the SDK is fetched, not what it exposes. Merchants on Swift Package Manager re-resolve once against the distribution repo URL. Merchants on CocoaPods migrate to Swift Package Manager. See `docs/public/quick-start.md` for the install steps.

### Fixed
- Bundled image assets no longer fail to load under Swift Package Manager. `PayPalButton` looked its icon up in the app's main bundle instead of the SDK's, which resolved only when the SDK was compiled into the app target. Every asset lookup now goes through a single `Bundle.payrails` accessor, which returns `Bundle.module` for the source target and `Bundle(for:)` for the framework build. (ONB-1391)

### Documentation
- New how-to guide for running a merchant check before authorization, plus an explanation of the gate in Concepts, full API reference entries, and troubleshooting for the block and timeout cases. Documented `PayrailsPayPalButtonDelegate` and `PayrailsApplePayButtonDelegate`, which were previously reference placeholders. (ONB-1384)
- Rewrote `docs/internal/releasing.md` for the binary release pipeline: one version source (`Payrails/Classes/Public/Version.swift`), the four release scripts, the per-repo tag formats, the toolchain contract, and artifact immutability. Removed CocoaPods install and troubleshooting content from the quick start, README, API reference, troubleshooting guide, architecture doc, and merchant usage guide. (ONB-1391)

### Upgrade notes
- `AuthorizationFailureReason` gains a case. Exhaustive `switch` statements over it without a `default` will need the new case added.

## [2.1.0] - 2026-06-08

### Added
- Unified `Payrails.Session.tokenize(_:options:)` API for saving card and Apple Pay instruments without charging. `Payrails.TokenizationRequest` selects `.card(CardForm)` or `.applePay(presenter:)`, and both paths return `SaveInstrumentResponse`. (ONB-768)
- Callback-based tokenization with distinct `onSuccess`, `onFailed`, and `onCancelled` outcomes for integrations that do not use async/await. (ONB-768)

### Changed
- `CardForm.tokenize(options:)` now routes through the unified session tokenization path, keeping card and Apple Pay instrument creation on the same backend contract. (ONB-768)

### Fixed
- Empty required card fields now apply the configured invalid underline or border styling instead of falling back to the base style. (ONB-856)
- Card field style updates now write `requiredAstrisk` configuration to the correct style slot. (ONB-856)

### Documentation
- Added unified card and Apple Pay tokenization examples and updated the public API reference, concepts, architecture, and merchant usage guides. (ONB-768)

## [2.0.0] - 2026-06-02

### Added
- `AuthorizationFailure` struct — payload passed to `onAuthorizeFailed(_:failure:)` on every delegate protocol. Carries `code: AuthorizationFailureReason` (discriminator), `message: String` (backend detail or generic fallback — never nil), and `rawError: Error?` (the underlying error when one exists). Flat `{ code, message, rawError }` shape, matching the Web SDK's `onFailed` payload. (ONB-739)
- `AuthorizationFailureReason` enum — string-raw-valued discriminator on `AuthorizationFailure.code`. Four cases mirror the Web SDK 1:1: `.authorizationError` ("AUTHORIZATION_ERROR"), `.authenticationError` ("AUTHENTICATION_ERROR"), `.userCancelled` ("USER_CANCELLED"), `.unknownError` ("UNKNOWN_ERROR"). Web's `VALIDATION_FAILED` is intentionally absent — input validation runs client-side before submission. (ONB-739)
- `SessionExpiredHandler` closure type and a new `onSessionExpired:` parameter on `Payrails.createSession(...)` (both callback and `async` overloads). The merchant supplies a closure that fetches a fresh `InitData` from their backend; the SDK invokes it when it detects the current Payrails execution is no longer reusable and swaps its internal config in place — the merchant's cached `Session` reference and any buttons / forms keep working unchanged. (ONB-739, see ADR-001)
- `OnPayResult.pending` case for the backend-pending-execution path. Surfaced when the backend returns `pending` with `actionRequired: nil` (no 3DS, no redirect — execution still live and may settle later). Routed to merchants via `onAuthorizePending(_:)`. (ONB-739)
- Concurrent backend polling during 3DS — a background poll task now runs alongside the WebView so the SDK can resolve payments even when the WebView's redirect chain stalls. A single-shot `claimTerminal()` NSLock arbitrates between WebView URL signals and polling signals so exactly one path reports the outcome. (ONB-739)
- User-dismiss detection on the 3DS WebView via `UIAdaptivePresentationControllerDelegate.presentationControllerDidDismiss(_:)`. After a 3-attempt × 1s confirmation poll for a real backend terminal, an unresolved dismiss surfaces as `OnPayResult.authorizationFailed(.userCancelled)` and triggers the `onSessionExpired` refresh. (ONB-739)

### Changed
- **Breaking:** `onAuthorizeFailed(_:)` is now `onAuthorizeFailed(_:failure:)` on every delegate protocol (`PayrailsCardPaymentButtonDelegate`, `PayrailsCardPaymentFormDelegate`, `PayrailsStoredInstrumentPaymentButtonDelegate`, `GenericRedirectPaymentButtonDelegate`). The new `failure: AuthorizationFailure` parameter carries the discriminating code, the backend message, and the raw error. Merchants switch on `failure.code` and read `failure.message` / `failure.rawError`. (ONB-739)
- **Breaking:** `OnPayResult` collapsed to three cases: `.success`, `.authorizationFailed(AuthorizationFailure)`, `.pending`. The previous `.authorizationFailed`, `.failure`, `.error(_:)`, and `.cancelledByUser` cases are merged into `.authorizationFailed(_)` — the carried `AuthorizationFailure` discriminates via `.code`. User-cancel surfaces as `.authorizationFailed(.userCancelled)` (not a top-level case). Callers of `session.executePayment(..., onResult:)` must update their switch statements. (ONB-739)
- When the backend returns `pending(executionResult)`, the SDK now branches on `executionResult.actionRequired`: if nil, surface `OnPayResult.pending` to the caller immediately (no 3DS challenge presented); if present, perform the action and start the background poll as before. (ONB-739)
- Sessions left in `authorizePending` after the user abandons a 3DS challenge are now refreshed automatically by the SDK via the merchant's `onSessionExpired` closure. The merchant's `Session` reference and cached buttons / forms keep working — only the underlying execution changes. If no closure was supplied at `createSession`, the SDK logs a warning at init and the next payment attempt fails naturally against the dead execution. (ONB-739)

### Removed
- **Breaking:** `onSessionExpired(_:)` delegate method on `PayrailsCardPaymentButtonDelegate`, `PayrailsCardPaymentFormDelegate`, `PayrailsStoredInstrumentPaymentButtonDelegate`, and `GenericRedirectPaymentButtonDelegate` is gone. Session refresh moved from a per-button delegate callback to a Session-init closure (see Added). Merchants who implemented the delegate method should remove it and supply the closure to `createSession` instead. (ONB-739, see ADR-001 — driven by review feedback from @kumaraksi on PR #78)

> ⚠️ **Breaking change:** Existing merchants who conform to any of the four card/redirect delegate protocols must update their `onAuthorizeFailed` signature to take `failure: AuthorizationFailure` instead of no payload. See `docs/public/quick-start.md` for the new switch pattern.

### Fixed
- Apple Pay payments no longer fail silently after a successful authorization. The dismissal callback was treated as a user cancellation, which aborted the in-flight `makePayment`. `ApplePayHandler` now latches a `didAuthorize` flag and only emits `.canceled` when no authorization happened. (ONB-766)
- App no longer crashes with "continuation resumed more than once" after an Apple Pay payment. The `.canceled` branch in `Session.paymentHandlerDidFinish` now nils `onResult` and `paymentHandler`, matching the other terminal paths. (ONB-767)
- `ApplePayHandler.didAuthorizePayment` now emits `.error(nil)` when `payment.token.paymentData` fails to parse as JSON, instead of leaving the merchant's continuation hanging. (ONB-766)
- 3DS WebView no longer hangs indefinitely when the backend redirect chain stalls on `/redirect/wait/workflow/…` or lands on an unrecognized URL — the concurrent backend poll surfaces the real terminal status. (ONB-739)
- User dismissing the 3DS sheet (swipe-down) now fires `onAuthorizeFailed(_:failure:)` with `failure.code == .userCancelled` instead of leaving the merchant app in "Processing payment…" indefinitely. (ONB-739)
- Backend's `errors[0].reason.result` is now threaded through to `AuthorizationFailure.message` instead of being dropped. Merchants get actionable backend copy ("ParamsError", "Insufficient funds", etc.) on the failure callback. (ONB-739)
- Sessions left in `authorizePending` after a 3DS dismissal are now refreshed automatically by the SDK (via the `onSessionExpired` closure supplied at `createSession`). Previously, merchants had to detect this externally and rebuild the `Session` themselves, which was error-prone across cached button / form references. (ONB-739)
- The 3-second fixed `Task.sleep` previously used as the user-dismiss grace window has been replaced with a 3-attempt × 1s confirmation-poll loop, eliminating false user-cancel reports when the backend reaches a real terminal within the window. (ONB-739)

### Documentation
- `docs/public/sdk-api-reference.md` no longer publicly documents `OnPayResult`; the public surface is the `createSession(with:onSessionExpired:)` constructor plus the delegate API (`onAuthorizeSuccess`, `onAuthorizeFailed(_:failure:)`, `onAuthorizePending`). `AuthorizationFailure` and `AuthorizationFailureReason` are documented as the failure payload and discriminator. (ONB-739)
- ADR-001 captures the design rationale for moving from a per-button `onSessionExpired` delegate to the refresh-closure pattern. (ONB-739)

## [1.28.0] - 2026-04-22

### Added
- `Payrails.Session` methods are now public: `executePayment(...)` (all variants), `deleteInstrument(instrumentId:)`, `updateInstrument(instrumentId:body:)`, `query(_:)`, `isApplePayAvailable`, and `update(_:)`. Headless merchants can now drive the full payment lifecycle and instrument management from their own UI with compile-time safety. Session data reads (stored instruments, payment method config, amount, execution id, etc.) go through `session.query(_:)` as the single read accessor — matches the Android SDK convention. (ONB-521)
- `session.getPaymentMethodConfig(_:)` — typed getter returning `[PayrailsPaymentOption]` filtered by `.all`, `.redirect`, or `.specific(code)`. Mirrors the web SDK's `getPaymentMethodConfig(paymentMethod)` API. (ONB-521)

### Changed
- `Session.isApplePayAvailable` is now a pure device-capability check (`PKPaymentAuthorizationController.canMakePayments()`), matching the web SDK. It no longer inspects the session configuration. For the combined "configured and device capable" signal, compose: `session.isApplePayAvailable && !session.getPaymentMethodConfig(.specific("apple_pay")).isEmpty`. (ONB-521)

> ⚠️ **Behaviour change:** `isApplePayAvailable` now returns `true` on any Apple-Pay-capable device regardless of whether Apple Pay is configured for the session. Merchants previously relying on the property as a combined check must explicitly verify configuration via `getPaymentMethodConfig(.specific("apple_pay"))`.

### Removed
- `Payrails.api(_:_:_:)` and the `InstrumentAPIResponse` enum have been removed. Use the typed session methods `session.deleteInstrument(instrumentId:)` and `session.updateInstrument(instrumentId:body:)` instead. They return `DeleteInstrumentResponse` and `UpdateInstrumentResponse` directly, with compile-time safety against typos and internal renames. (ONB-521)
- Internal-only `Session.isPaymentAvailable(type:)` and `Session.isPaymentCodeAvailable(paymentMethodCode:)` have been deleted. Both were unreachable from merchant code (internal access, no external callers) and had zero internal callers. Use `session.getPaymentMethodConfig(.specific(code))` or `session.query(.paymentMethodConfig(...))` instead. (ONB-521)

> ⚠️ **Breaking change:** Callers of `Payrails.api("deleteInstrument", ...)` / `Payrails.api("updateInstrument", ...)` must migrate to the session methods. See the README for the new pattern.

### Fixed
- `ComposableContainer` no longer applies `fieldSpacing` (row spacing) above the first row or below the last row of the card form. The first row now pins flush to the parent top, and the parent bottom uses a small 5pt padding below the last error label instead of `rowSpacing`. Merchants previously compensating with negative `wrapperStyle.padding` insets can remove that workaround. (ONB-517)

## [1.27.0] - 2026-04-08

### Added
- `fieldInsets` property on `Style` struct for controlling field-to-container spacing (ONB-324)
- `UIEdgeInsets.fieldInsets(top:left:bottom:right:)` convenience factory with 6pt default (ONB-324)
- Per-field `fieldInsets` overrides via `inputFieldStyles` (ONB-324)
- Unit tests for `fieldInsets` property, convenience extension, and constraints (ONB-324)

### Changed
- `ComposableContainer` now uses `fieldInsets` for field-to-container spacing instead of hardcoded values (ONB-492)
- Centralised shared Semgrep rules and reusable CI workflow (PS-293)
- Replaced Trivy with Semgrep for security scanning (PS-281)

## [1.26.1] - 2026-03-23

### Changed
- `Payrails.Env` cases renamed: `.prod` → `.production` and `.dev` → `.test` for clearer environment naming (ONB-427)

> ⚠️ **Breaking change:** Update all references to `.prod` → `.production` and `.dev` → `.test` in your integration.

## [1.26.0] - 2026-03-23

### Added
- `Payrails.api(...)` is now public — merchants can call `deleteInstrument` and `updateInstrument` directly
- `onThreeDSecureChallenge` callback now fires on `PayrailsCardPaymentButtonDelegate` during 3DS flows
- Structured documentation: `docs/public/` (8 merchant-facing docs) and `docs/internal/` (7 contributor docs) following the Divio documentation system
- `/release-sdk` Claude skill for automated release preparation
- `CHANGELOG.md` following Keep a Changelog format

### Changed
- `Payrails.api(_:_:_:)` access level changed from `internal` to `public`, aligning with Android SDK pattern

### Fixed
- `CardPaymentButton` delegate now receives 3DS challenge notifications — previously the `onThreeDSecureChallenge` protocol method was declared but never invoked

## [1.25.3] - 2026-03-03

### Added
- `PayrailsQueryKey.paymentMethodConfig(PaymentMethodFilter)` with `.all`, `.redirect`, `.specific(String)` filter enum
- `PayrailsQueryKey.paymentMethodInstruments(type:)` for querying stored instruments by payment type

### Changed
- Use generic card icons and update base URL
- Consolidated `UpdateOptions.Amount` into `PayrailsAmount`
- Tightened `paymentMethodConfig` with `PaymentMethodFilter` enum

### Fixed
- PayPal `isDefault` decoding from server response
- Field focus correction
- SDK color guarding

## [1.25.2] - 2026-02-26

### Added
- Stored instrument binding via `StoredInstruments.bindCardPaymentButton(_:)`
- `CardPaymentButton` mode switching: `setStoredInstrument(_:)` / `clearStoredInstrument()`
- `onStoredInstrumentChanged(_:instrument:)` delegate callback
- `StoredInstrument.isDefault` property decoded from server response

### Changed
- Customization iterations and layout modifications
- Card icon and number enhancements

## [1.25.1] - 2026-02-13

### Added
- `CardForm.tokenize(options:)` for card vaulting without payment
- `TokenizeOptions` with `storeInstrument` and `futureUsage` configuration
- `SaveInstrumentResponse` with instrument metadata (ID, BIN, suffix, network, expiry, fingerprint)
- Exposed initialization data

### Changed
- Documentation updates
- Improved ISO8601 date decoding

## [1.2.0] - 2025-12-09

### Changed
- Removed hardcoded values from the SDK

### Added
- Generic redirect payment method support via `GenericRedirectButton`
- `Payrails.createGenericRedirectButton(buttonStyle:translations:paymentMethodCode:)`

## [1.1.3] - 2025-11-20

### Fixed
- SPM related compilation errors

## [1.1.2] - 2025-11-18

### Fixed
- Swift Package Manager issues

### Changed
- Documentation refinements

## [1.1.1] - 2025-06-20

### Changed
- Instrument updates

## [1.1.0] - 2025-06-06

### Added
- Apple Pay support
- Generic redirect buttons
- Saved instruments functionality

## [1.0.0] - 2025-04-30

### Added
- Initial release
- Secure fields and payment executor
- Customizable card forms
- PayPal integration
- CocoaPods and Swift Package Manager distribution
