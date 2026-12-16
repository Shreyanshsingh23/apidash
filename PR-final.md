Repo: foss42/apidash (base: main) <- Shreyanshsingh23:agent-call-timeouts
Title: Add timeouts to AI agent calls

## PR Description

`AIAgentService.callAgent` had no timeout, so a provider that hangs kept the spinner going forever, and the retry loop could stretch that further.

* Each LLM call has a per-call timeout (default 30s, `callTimeout`).
* The whole run, retries and backoff included, has a total timeout (default 120s, `totalTimeout`). The retry loop won't start a backoff it can't finish in time.
* On timeout it stops retrying, calls an optional `onTimeout` callback and returns null, as the issue suggests.
* `APIDashAgentCaller` uses the callback to throw `AGENT_TIMEOUT`, and Generate UI, Modify UI, Export Code and Generate API Tool show "Request timed out. The AI provider took too long to respond." instead of the generic failure.
* Known limit: Dart's `.timeout` stops waiting but doesn't cancel the underlying HTTP request.

## Related Issues

- Closes #1390

## Video Demo

[ATTACH apidash-1390-demo.mp4 here: recorded on the Linux desktop build. It shows DashBot's Generate UI against an AI provider that never answers. On main the spinner keeps loading; with this PR the call stops at the timeout with "Request timed out. The AI provider took too long to respond." and the app keeps working.]

### Checklist
- [x] I have gone through the [contributing guide](https://github.com/foss42/apidash/blob/main/CONTRIBUTING.md)
- [x] I have updated my branch and synced it with project `main` branch before making this PR
- [ ] I am using the latest Flutter stable branch (run `flutter upgrade` and verify)
- [ ] I have run the tests (`flutter test`) and all tests are passing

Flutter: I tested with 3.44.9, the version the current `pubspec.lock` resolves with; the latest stable failed version solving on `main`. Tests: `packages/genai` passes 110/110 and `flutter analyze` shows no new issues. In the root `flutter test`, the same tests fail on `main` and on this branch in my environment (they call outside hosts), none in files this PR changes.

## Added/updated tests?

- [x] Yes: three tests in `packages/genai/test/agentic_engine/agent_service_test.dart` (per-call timeout stops without retrying, total timeout ends the retry loop early, success path reports no timeout), using a local `/slow` test server path.
- [ ] No, and this is why: _please replace this line with details on why tests have not been included_

## OS on which you have developed and tested the feature?

- [ ] Windows
- [ ] macOS
- [x] Linux

This change was AI-assisted; I reviewed and tested every part of it.
