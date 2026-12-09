# Changelog

## [2.0.0-beta.1]

### Added

- `resendNusukSessionExchangeOTP(challengeId:)` on `NusukProvider` sends a new OTP through `session/exchange/resend`. The challenge keeps its id and only the latest code is valid. Async, callback, and no-options variants.
- `TrustlessPinning` chooses whether to pin the public keys of the `baseUrl` server. `.pinned(TrustlessPublicKeyPins)` requires a pinned RSA, EC P-256, or EC P-384 key in the server's validated certificate chain; `.unpinned` uses system certificate validation only.
- `TrustlessPublicKeyPins(_:)` accepts base64-encoded SHA-256 hashes of DER-encoded SubjectPublicKeyInfo structures. It throws `TrustlessPublicKeyPinsError.invalidHash` for an invalid hash and `.missingBackupPin` for fewer than two distinct pins.
- `TrustlessError.cannotConnectToServer` for host lookup, connection, and TLS failures, including rejected certificates.
- `TrustlessCardPinEncryption` selects the card PIN format: `.rsaOAEPSHA256` wraps the raw 32-byte session key with RSA-OAEP SHA-256 (MGF1-SHA256) and uses a 12-byte Set PIN IV; `.legacyRSAOAEPSHA1` preserves RSA-OAEP SHA-1 over the Base64-encoded key and a 16-byte Set PIN IV.
- `TrustlessError.encryptionFailed` replaces `unexpected` for failures to encrypt top-up card details, encrypt or wrap a card PIN, or decrypt the PIN returned by `getPinCode`.
- `TrustlessSDK.appPasscode` provides `state()`, `setUp(_:)`, `verify(_:)` and `remove()` for a six-ASCII-digit app passcode. It stores a salted verifier, never the passcode. Verification returns `AppPasscodeVerification`; the other calls throw `AppPasscodeError`.
- Five wrong passcodes exhaust the attempt limit without a network call or a `didSessionInvalidated()` callback. Lockout ends only the session checked; replacement or deinitialization before cleanup can leave a session present. The count survives restarts, with no delay between attempts. A correct passcode and `setUp(_:)` reset it, but a failed reset after a correct passcode still returns `.match` and leaves the attempt counted.
- `AppPasscodeState.lost` distinguishes a missing verifier from a passcode that was never set up, for example after the device passcode was turned off.
- `TrustlessSessionProtection` selects `.biometricBinding` or `.standard`. `TrustlessSDK.biometricSession` provides `state()`, `bind()`, `unlock(context:)` and `unbind()`, with `BiometricSessionError` errors. States are `.notBound`, `.locked`, `.unlocked` and `.bindingLost`. A bound session stores its refresh token behind Face ID and keeps its access token in memory only.
- The session-binding APIs do not initiate Face ID prompts: the app evaluates Face ID and passes its evaluated `LAContext` to `unlock(context:)`. This does not apply to consumer secure-storage operations, which can trigger a system biometric prompt. A locked session rejects authenticated requests and `refreshSession(forUsername:)` with `localAuthenticationRequired`; after unlock, the first request refreshes the access token. The session locks again after process termination or `deinitialize()`, and can lose its binding if enrollment changes.
- `BiometricChoice` and `biometricSession.choice()` report `.off`, `.on` or `.confirmationRequired`. `bind()` turns the choice on; `unbind()` turns it off. Lost bindings change `.on` to `.confirmationRequired`, which survives restarts until the user confirms or declines. Without a session, or under `.standard`, the choice is always `.off`.
- `BiometricSession.recordEarlierChoice(isOn:)` imports an app-owned Face ID flag once. It does nothing without a session or when the SDK already has a choice.
- `AuthenticationProvider.storedSessionBelongs(to:)` checks a stored username, ignoring case, without reading the Keychain or exposing that username. It returns `false` before initialization. For an older SDK session, a matching username alone does not guarantee that a new sign-in will preserve its local-authentication values.
- `TrustlessError.deviceLocked` distinguishes temporarily inaccessible tokens from a missing session. It preserves the session and does not call `didSessionInvalidated()`. Bound sessions also check storage availability before refreshing and send no refresh request while the device is locked.
- `TrustlessError.devicePasscodeNotSet` prevents sign-in, two-factor sign-in, `complete2FARegistration` and Nusuk session exchange when no device passcode is set: no request is sent and the existing session is kept. It also reports a device passcode removed before new tokens could be stored.
- `AppPasscodeError.noSession` prevents setup without a user session and setup/removal against a session that ended or was replaced. Removal started without a session also fails if a session starts before deletion.
- App-passcode and biometric-session calls made before `initialize(with:)` or after `deinitialize()` fail without crashing: `.notInitialized` for app passcodes (`verify(_:)` returns it) and `.notAvailable` for biometrics.

### Changed

- Breaking: `TrustlessNetworkConfig.init` requires `pinning:` after `baseUrl:`. `TrustlessConfig.init` requires `cardPinEncryption:` after `networkConfig:`, followed by `sessionProtection:`. None has a default.
- `sendTopUpRequest` now uses RSA-OAEP SHA-256 over the raw session key and a 12-byte IV instead of SHA-1 over the Base64-encoded key and a 16-byte IV. Backend support is required; there is no SHA-1 fallback. `getPinCode` and `setPinCode` instead follow `cardPinEncryption`, whose legacy option preserves their previous wire format.
- Host lookup, connection and certificate-related `URLError` failures now map to `cannotConnectToServer` instead of `unexpected`: `.cannotFindHost`, `.cannotConnectToHost`, `.dnsLookupFailed`, `.secureConnectionFailed`, `.serverCertificateUntrusted`, `.serverCertificateHasBadDate`, `.serverCertificateHasUnknownRoot` and `.serverCertificateNotYetValid`. `.dataNotAllowed` and `.internationalRoamingOff` now map to `notConnectedToInternet`.
- `logout` now ends the local session even when its server request fails or is cancelled, then throws the error. Precondition and refresh errors can leave the session intact; the migration notes distinguish those cases. Cleanup includes tokens, user data, app passcode, Face ID binding and choice, and caches.
- Standard sessions on a locked device now return `deviceLocked`, not `notLoggedIn`, from requests, `refreshSession(forUsername:)` and `logout`. They remain signed in, including while refreshed tokens wait in memory for storage. A genuinely missing session still returns `notLoggedIn`.
- User-session refresh is attempted once, with no automatic retry. Only server code `400001` (session not active) invalidates the session. Connectivity failures, 5xx responses, unknown server codes, `invalidServerResponse`, `invalidEmptyServerResponse`, `unexpected` and cancellation preserve it and reach the caller without `didSessionInvalidated()`. A later request can refresh again.
- If refreshed tokens cannot be stored, including when the device locks during refresh, the SDK keeps the new pair in memory and completes the waiting request instead of retrying the spent refresh token. Later token reads retry storage; any next refresh uses the new token. Until storage succeeds, standard sessions reject new requests and logout with `deviceLocked`; unlocked bound sessions can serve requests that need no refresh. Changed or unreadable biometric enrollment can still end a bound session's unlock. Process termination loses the held pair: a later refresh can invalidate the session, or a missing bound item can produce `.bindingLost`.
- Requests needing the same user-session or App-token refresh share one refresh. A request whose token was already replaced uses the current token instead of refreshing again. Cancelling a waiting request does not cancel the shared refresh; `cancelRequest(taskId:)` does not reach it. That caller receives `canceled` only after the refresh finishes, even if the refresh fails.
- Session end deletes the app passcode, attempt count and Face ID choice. A replacement session preserves them only for the same username, ignoring case, and the same Keychain owner record. An older SDK session acquires that record when its refresh token is read, including through refresh, `refreshSession(forUsername:)`, `bind()` or `unlock(context:)`; a new session before that deletes the values even for the same username.
- Leftover local-authentication values, including those surviving an app reinstall, are not used without a session. App-passcode state is `.absent` and the Face ID choice is `.off`; initialization does not delete these values. A new session deletes leftovers first and fails with `unexpected` if cleanup fails. A new session that cannot be stored also deletes the previous local-authentication values, even for the same username.
- A replacement session for the same user is automatically bound and unlocked only under `.biometricBinding`, with choice `.on` and an intact previous binding. Otherwise it is stored unbound. An enabled choice becomes `.confirmationRequired` if the previous session was unbound, its binding was lost, enrollment is unreadable or changes during binding, or the bound item cannot be added. A locked device instead fails this binding path with `unexpected`. `confirmEnable2FARequest` preserves the current session's binding.
- `login2FA` now replaces the previous session only after receiving new tokens. An OTP challenge or failed request preserves the session and its app passcode.
- A session's recipient is the `baseUrl` scheme, host and effective port, plus client id. Scheme and host are case-insensitive, default ports are equivalent to omitted ports, and URL paths are ignored. Reinitializing for the same recipient preserves services, tokens and a bound session's unlocked state while updating other configuration; a different recipient starts a new initialization.
- A stored session for another recipient is hidden, not deleted: requests return `notLoggedIn`, ownership checks return `false`, app-passcode state is `.absent`, biometric state is `.notBound`, and choice is `.off`. Returning to its recipient restores access, locked if bound. A new sign-in for another recipient deletes the old session and its local-authentication values, even for the same username. `AppPasscode.remove()` at the other recipient deletes those values but leaves the tokens. Older sessions without a recipient adopt the first recipient that reads them; this association alone does not sign users out.
- Each `initialize(with:)` creates a new `URLSession` with its own pinning and client-certificate configuration. Reinitialization or deinitialization lets already-sent requests finish, but sends nothing more on the old network session and never reuses its connections under the new configuration.
- `CardsProvider.getHiddenData(params:options:)` as a `ResultStream` now sends a request, yields one fresh answer and finishes. PAN and CVV are no longer cached for up to two minutes. Like the async variant, the stream refreshes expired access tokens and retries expired-token responses.
- Session end also clears cached card MCC lists.
- `Paginator` is `@MainActor`. User-token pages, including `getAllMCC`, stay with the first page's session: later fetches for an ended session fail with `notLoggedIn`, and late responses are not published. `fetch(refresh: true)` starts again for the current session. App-token pages do not have this session check.
- The completion of `NusukProvider.sendKYCRequest(params:options:completion:)` and its no-options variant now runs on the main actor.
- `TrustlessNetworkDelegate.logTaskCreated(_:)` now runs on the `URLSession` delegate queue before the task's other callbacks, not on the task-creation thread.
- The binary now reports its release version and build number through `CFBundleShortVersionString` and `CFBundleVersion`, instead of always reporting `1.0 (1)`.
- Credential and personal-data fields in the types below appear as `<redacted>` in `print`, interpolation, `String(describing:)`, `String(reflecting:)`, `dump` and debugger `po`. Their encoding and wire values are unchanged. LLDB `v` and `p` still expose stored values.
- Redacted types gain `CustomStringConvertible`, `CustomDebugStringConvertible` and `CustomReflectable`: `ClientKeys`, `ClientCertificate`, `TrustlessConfig`; sign-in, registration, 2FA, password-change, password-reset-confirmation, mobile-number-change-confirmation, OTP-verification and Nusuk-exchange parameters; `RequestCardPasswordResetParams`, `RemindUsernameParams`, `AccountTopUpParams.CardDetails`, `CardHiddenData`, `Card`, `MultiCurrencyCard`, `AccountApplePayTopUpParams`, `LocalRequestResponse` and `LocalKYCUpgradeResponse`. Card PANs, cardholder names and mobile numbers are hidden, but `CardBalance` account numbers, IBANs and refund IBANs remain visible. Other personal-data types, including `UserProfile`, `Beneficiary` and `KYCInfo`, are not redacted: do not print them.

### Removed

- dSYMs are no longer included in `TrustlessSDK.xcframework`. To symbolicate TrustlessSDK frames in a crash report, send the report to Staq.
- Breaking: the local-authentication API. `AuthenticationProvider` no longer has `isPasscodeEnabled`, `isBiometryEnabled`, `isLocalAuthEnabled`, `getAppPassCode()`, `getLocalAuthType()`, `saveBiometryAuth(isEnabled:)`, `savePasscodeAuth(code:)`, `canEvaluateBiometryAuth()`, `evaluateBiometryAuth(reason:)` or `removeLocalAuth()`. `TrustlessDelegate.didReceiveLocalAuthorizationChallenge(type:completion:)`, `TrustlessLocalAuthConfig`, the `localAuthConfig` parameter of `TrustlessConfig.init`, `LocalAuthType`, `LocalAuthChallengeType` and `BiometryLocalAuthError` are gone too. Requests and `refreshSession(forUsername:)` no longer wait for a local-authentication challenge.
- Breaking: `TrustlessError.localAuthorizationFailed`. Nothing threw it. Remove it from any `switch` over `TrustlessError`.
- The plain-text passcode and biometry flag the old local-authentication API stored are deleted at `initialize(with:)` after the upgrade. They are not migrated.

### Fixed

- A `Paginator` whose request cannot be built now fails with that error and can fetch again instead of remaining stuck with `alreadyLoading`. Failed fetches preserve `pageNumber` and `results`; retries request the same page, and refresh retains old results until the first page arrives.
- TLS connections now validate the certificate chain and hostname even when the host app relaxes App Transport Security, for example with `NSAllowsArbitraryLoads`. Rejected certificates produce `cannotConnectToServer`.
- User-token requests, refreshes, `confirmEnable2FARequest` and `logout` operate only on their original session. Replacing or ending that session prevents further sends and stale token writes; unsent requests fail with `notLoggedIn`, and a failed refresh or completed logout cannot end a newer session. Refreshing tokens within the same session does not invalidate its requests. Logout interrupted by `deinitialize()` ends no session.
- A sign-in or Nusuk exchange completed after `deinitialize()` no longer restores a session: it stores nothing, ends no session and fails with `notInitialized`, even after reinitialization. Expired-token retries, user-data loading, and follow-up requests in `getPinCode`, `setPinCode`, `sendTopUpRequest` and `logDeviceId` also stop with `notInitialized` when their initialization is retired. Earlier-initialization App tokens and tokenless requests have the limitations stated in the migration notes.
- User-data loading after sign-in, Nusuk exchange, `confirmEnable2FARequest` and `refreshSession(forUsername:)`, KYC `createRequest`/`getKYCStatus` and the Nusuk calls using them, and the key-request stages of `getPinCode` and `setPinCode` no longer read tokens or write ids into a replacement session. Stale loads and PIN calls fail with `notLoggedIn` or `notInitialized`; an already-accepted KYC request can complete without storing its id. `refreshSession(forUsername:)` refreshes only the session checked for that username.
- `TrustlessSDK.userId`, `customerId`, `kycId`, `isUser`, `isCustomer` and `isKycFinished` are safe to read from any thread; ids are cleared at session end.
- Previously obtained providers now use the services of the next initialization. Calls before initialization or after deinitialization fail with `notInitialized` instead of crashing and send no request. `getAllMCC` returns an empty paginator whose first fetch fails with that error, without reading or clearing its cache. `TrustlessError.notInitialized == .notInitialized` is now `true`.

### Migration notes

#### Configuration and removed APIs

- Remove the local-authentication members listed under Removed, the `localAuthConfig:` argument and `didReceiveLocalAuthorizationChallenge(type:completion:)`. They have no one-for-one replacements. The old SDK passcode and biometric flag are deleted, not imported; plan for passcode setup after upgrade.
- Remove `TrustlessError.localAuthorizationFailed` from exhaustive switches. Add `devicePasscodeNotSet`, `deviceLocked`, `cannotConnectToServer` and `encryptionFailed`.
- Pass `pinning:` after `baseUrl:`: use `.pinned(try TrustlessPublicKeyPins([currentPin, backupPin]))` or `.unpinned` for system certificate validation only. Pinning an issuing or root CA key survives renewals using that CA.
- Every server must present a certificate trusted by the device. Relaxed App Transport Security no longer permits invalid or self-signed certificates. For a debugging proxy, trust its CA on the device and use `.unpinned` or include its CA pin.
- Pass `cardPinEncryption:` after `networkConfig:`. Use `.rsaOAEPSHA256` unless the card PIN backend still requires `.legacyRSAOAEPSHA1`; a mismatch makes it reject `getPinCode` and `setPinCode`. Independently, the top-up backend must accept SHA-256 over the raw key and a 12-byte IV: `sendTopUpRequest` has no legacy fallback.
- Pass `sessionProtection:` after `cardPinEncryption:`. Use `.biometricBinding` to allow binding or `.standard` to forbid new bindings; `bind()` then throws `.notAvailable`. Selecting `.standard` does not remove an existing binding.
- Add `storedSessionBelongs(to:)` to app-owned `AuthenticationProvider` conformers, including test doubles.

#### App passcode

- Call `setUp(_:)` only after a user session exists, and `verify(_:)` at the app lock. Convert input to six ASCII digits; other input throws or returns `.invalidInput` without counting an attempt. Delete the app's plain-text copy only after successful setup.
- Handle verification results as follows:

  | Result | App action |
  | --- | --- |
  | `.match` | Accept the passcode. A failed attempt-count reset can still leave attempts counted. |
  | `.mismatch(remainingAttempts:)` | Show the remaining attempts; do not unlock. |
  | `.exhausted` | Start a new sign-in and ask for a new app passcode. Do not assume cleanup already removed the session: replacement or deinitialization can prevent it. A same-user session can retain the exhausted count and return `.exhausted` again until reset. |
  | `.absent` | Read `state()` before offering setup. The checked session may have ended or been replaced while a same-user replacement kept the passcode. For a lost verifier (`.lost`), set up a new passcode or call `remove()` to forget it. |
  | `.corrupt` | Ask for a new passcode. |
  | `.unavailable` / `.failed` | Do not unlock; retry later. A failed check may already have counted the attempt. |
  | `.invalidInput` | Require six ASCII digits. |
  | `.notInitialized` | Initialize the SDK first. |

- Without a session, `state()` and `verify(_:)` return `.absent`, and setup throws `.noSession`. A session change before verification starts counts nothing; a change during derivation returns `.absent` but keeps the attempt counted. Setup/removal can throw `.noSession` if the session changes before the write. State, setup and removal can also throw `.unavailable` or `.failed`.
- For a forgotten passcode, call `AppPasscode.remove()`. It deletes the Face ID choice first, making it `.off`; if that deletion fails, nothing is deleted. A bound session stays bound until `unbind()` or a new session, so removal does not make a locked session usable.

#### Face ID

- Add `NSFaceIDUsageDescription` to the app's Info.plist when using `.biometricBinding`. The app owns Face ID evaluation; call `bind()` after the user enables it and the app evaluates Face ID.
- Replace the app-owned Face ID flag with `choice()`. After upgrade, import that flag once with `recordEarlierChoice(isOn:)`, then delete it. If it was on and the session is not bound, call `bind()` after evaluation.
- At launch, read `state()` and then `choice()`:

  | State and choice | App action |
  | --- | --- |
  | `.locked`, choice `.on` | Evaluate Face ID, pass the evaluated context to `unlock(context:)`, then call `refreshSession(forUsername:)`. If evaluation fails, do not call unlock. |
  | `.locked`, choice `.off` or `.confirmationRequired` | Do not prompt automatically; start a new session. Logout cannot discard an intact locked session: it throws `localAuthenticationRequired` and leaves it unchanged. This also applies under `.standard`, where choice is always `.off`. |
  | `.bindingLost` | Start a new session through sign-in or Nusuk exchange, or call `logout(options:)` to end it locally without unlocking. |

- Do not call `bind()` unconditionally after sign-in or Nusuk exchange: the SDK preserves eligible same-user bindings automatically. On `.confirmationRequired`, ask once after the new session; evaluate and call `bind()` if accepted, or call `unbind()` if declined. This includes a previously enabled but never-bound session.
- At each Face ID app unlock, pass the evaluated context to `unlock(context:)` even when the session is already `.unlocked`; that path checks enrollment without reading a Keychain item. The app no longer needs its own `evaluatedPolicyDomainState` comparison.
- Treat `.authenticationFailed` or `.authenticationCanceled` as an unsuccessful unlock, not a lost session; a locked session stays locked. Unevaluated or expired contexts, a locked device, and unreadable enrollment on a locked session can produce `.authenticationFailed`. Unlock never prompts: evaluate again, or retry after the device unlocks.
- Treat `.bindingLost`, including from `bind()`, `unlock(context:)` or `unbind()`, as requiring a new session. At an app lock, do not admit the user with Face ID; ask for the app passcode, then sign in or exchange a Nusuk session, which may require an OTP. Binding loss can follow changed enrollment, device-passcode removal, or a major iOS update that changes the reported enrollment state.
- Enrollment checks differ by operation. On an unlocked session, `state()`, `choice()` (while choice is on) and `unlock(context:)` detect changed enrollment but tolerate temporarily unreadable enrollment. Refresh and unbind instead end the unlock for either changed or unreadable enrollment, including biometric lockout. The SDK drops the bound tokens from memory and deletes the bound item. The session remains present as `.bindingLost`, choice `.on` becomes `.confirmationRequired`, and authenticated requests fail with `localAuthenticationRequired`. An in-flight refresh then stores nothing, even if the server reports an inactive session.
- `bind()` throws `.noSession` without a session, `.unavailable` when Keychain access is unavailable, and `.authenticationFailed` without changing the session or choice when enrollment cannot be read. Enrollment changes during binding leave a previously unbound session unbound with `.authenticationFailed`, or end an unlocked binding with `.bindingLost`. If cleanup of standard token copies fails, binding throws before enabling the choice; retry it.
- Call `unbind()` when the user disables Face ID. A bound session must be unlocked with readable, unchanged enrollment. On an unbound session it only turns the choice off. Failure to delete an old bound slot after moving tokens does not fail unbinding; later binding or session cleanup retries deletion. Both bind and unbind first retry storage of held refreshed tokens and can report `.bindingLost` if that ends the unlock.

#### Requests, sessions and logout

- Handle `cannotConnectToServer` with connectivity errors, and `encryptionFailed` in top-up and card PIN error handling. Errors previously reported as `unexpected` can now arrive through these cases or `notConnectedToInternet`.
- On `devicePasscodeNotSet`, ask the user to set a device passcode in Settings, then retry sign-in or session exchange.
- On `deviceLocked`, keep the user signed in and retry after device unlock, including for background work. On `localAuthenticationRequired`, inspect biometric state and follow the locked/lost-binding flow above; neither error means the user is signed out.
- Other failed refreshes also preserve the session. Let the user retry; do not wait for `didSessionInvalidated()` or `sessionInvalidated` unless the server actually invalidated the session.
- After a failed or cancelled logout server request, show the signed-out state unless one of these exceptions applies:
  - `notLoggedIn` or `notInitialized` ends no session.
  - `deviceLocked` or `localAuthenticationRequired` leaves the session intact, including when raised by refresh before logout or after an expired-token response. Retry after device unlock or session unlock. If binding was lost during refresh, the next logout ends the session locally.
  - A replacement session remains signed in; deinitialization during logout prevents cleanup. Do not treat the old operation's completion as logout of the new session.
- After changing recipient through `initialize(with:)`, expect the previous session to be hidden and a new sign-in to delete it and its local-authentication values. Call `storedSessionBelongs(to:)` after initialization, not before.
- Known isolation limitation: an expired App token from an earlier initialization can be replaced with the current initialization's token before issuer validation, allowing the original request and body to run under the new configuration rather than fail with `notInitialized`. Nonexpired earlier-initialization App tokens are rejected. Tokenless requests from earlier work can also reach a newer configuration. Do not rely on initialization changes alone to reject all earlier work.
- Clear app-owned secure storage on logout with `secureStorage.removeAll()` or specific keys; SDK session cleanup never deletes consumer-owned values.
- Use `Paginator` from the main actor, awaiting calls from other executors. After a later page fails with `notLoggedIn`, call `fetch(refresh: true)` to start for the current user.

## [1.2.0]

### Added

- Nusuk session exchange through `NusukProvider.exchangeNusukSession`, accepting an external ID token and returning either an established session or an OTP challenge. Complete the challenge with `confirmNusukSessionExchange`; both methods support async and callback APIs.
- Both exchange params take a `username`: the local key the session is stored under, never sent to the backend. Restore the session with `refreshSession(forUsername:)` and the same username; a different username gets `notLoggedIn`. A new session replaces the previous one, including its customer/KYC data.
- Automatic refresh of exchanged Nusuk sessions through `session/refresh`, replacing both access and refresh tokens with the returned pair.
- `confirmEnable2FARequest(phone:otp:options:)`, a password-less overload for sessions with no native credentials to send (e.g. Nusuk session-exchange) — authenticates via the current access token and keeps the current session's username/origin, same as the existing params-based overload.

### Changed

- `ClientKeys.clientSecret` is optional and defaults to `nil`, for integrations with no secret, such as one that only uses Nusuk session exchange. Without it, the app-token, username/password login and user-token refresh requests on `tppa/token` are sent without the client `Authorization` header.
- The default `TrustlessDelegate.didSessionInvalidated()` no longer prints a message.
- Shared customer/KYC loading between legacy login and Nusuk session exchange, using the current access token before each request.
- `confirmEnable2FARequest` keeps the current session's origin, so an exchanged Nusuk session keeps refreshing through `session/refresh` after 2FA is enabled.

### Fixed

- Prevented a crash when legacy login receives an empty customer list.
- `confirmNusukSessionExchange` now sends `Scope` on `session/exchange/confirm`, the same single-string field every other 2FA/token request already sends — the confirm call was missing it entirely.
- Stopped logging request headers and bodies, which exposed access/refresh tokens, the client secret, ID tokens, OTPs, passwords and user data. Request logging (method, path, status, duration) now runs in Debug builds only, and the remaining debug `print`s are removed.
- `confirmEnable2FARequest(params:options:)` no longer sends `Password` for an exchanged Nusuk session, which the backend rejected with "Invalid user credentials". Legacy sessions still send it.

## [1.1.0]

### Added

- Credit card application flow through `CreditCardsProvider`, including salary-data verification, eligibility assessment, previews, and request confirmation.
- `BillPaymentsProvider` for listing, creating, updating, validating, paying, and deleting bills.
- Beneficiary contact upload and beneficiary pagination through `BeneficiariesProvider`.
- Transfer support for CliQ payments, payment requests, billers, and transfer-purpose and currency dictionaries.
- Identity APIs for card-based password reset, username reminders, mobile-number changes, profile pictures, customer information, and user preferences.
- CliQ alias deletion.
- Public `userId`, `customerId`, and `kycId` properties on `TrustlessSDK`.
- Dedicated `notConnectedToInternet` and `networkConnectionLost` errors.

### Changed

- Updated transfer parameters and response models for domestic and international transfers, including expanded beneficiary details.
- Made client certificates optional; configure mTLS only when required by the backend.
- Switched card-limit updates to the v3 API with `SetCardLimitParams` and `setLimit`.
- Improved token refresh, session invalidation, request retry safety, and URL/form percent encoding.
- Added and refined project documentation, contribution guidance, ADRs, and release instructions.

### Fixed

- Corrected KYC meta-step decoding and credit-card eligibility required-document decoding.
- Made a salary slip optional when creating a credit-card preview.
- Omitted `TransferType` from CliQ transfer payloads.
- Preserved debug symbols when creating the XCFramework.

### Migration notes

- `AccountDetails` has been replaced by `Account` across `AccountsProvider`.
- Bill APIs moved from `TransfersProvider` to `BillPaymentsProvider`.
- Replace `CardsProvider.setLimits` and `SetCardSpendingLimitParams` with `setLimit` and `SetCardLimitParams`.
- Update transfer integrations for the revised parameter and response models; `createInternal` now accepts `CreateInternalTransferParams`, while CliQ creation returns `TransferDetails`.
- `TrustlessError.sessionExpired` was removed; handle session invalidation through the SDK delegate and server errors.
