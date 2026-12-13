# Android-to-Linux local AI integration — December 13, 2026

**Status:** Deployed prototype; scoped end-to-end functional acceptance.

## Demonstrated capability

A native Android client submitted a natural-language question through an existing rootless Termux mailbox relay and authenticated SSH transport to a Linux-hosted operator service. The backend retrieved an indexed historical engineering record, performed local inference with Ollama and `llama3.2:1b`, and returned an explicitly unverified AI synthesis, source excerpts and a SHA-256-verifiable retrieval receipt. The answer remained visible after the operator closed and reopened the application normally.

The system did not require Android root, a new application, a new model download, a new external service, or external AI inference for the demonstrated transaction.

## Engineering case study

The initial native request returned UNKNOWN despite successful backend retrieval. Boundary-by-boundary diagnosis established that the existing SSH identity still authenticated, the mailbox had consumed the request, and the backend had generated a valid retrieval receipt. An uncertainty-response branch omitted a required list field, causing the strict response validator to reject the response.

The repair added an empty `verified_source_excerpts` list to that branch rather than relaxing the consumer's validation. Seven offline checks verified the pinned sources, exact single change, reproduction of the original defect, corrected response acceptance, and rejection of tampered receipts, incorrect request binding and unsupported answers. The operator then authorized a one-file deployment, with a private backup, pre-restart state snapshot and rollback procedure. Authenticated state access and unauthenticated denial passed after the existing service restarted.

## Observed acceptance

| Boundary | Result |
| --- | --- |
| Native Android request and rootless relay | Pass |
| Authenticated Linux transport | Pass |
| Local indexed retrieval | Pass |
| Structured uncertainty response | Pass |
| Grounded answer and source excerpts | Pass |
| Retrieval receipt SHA-256 comparison against backend bytes | Pass |
| Local model execution | Corroborated by loopback Ollama HTTP 200 log |
| Native result retention after normal app reopen | Pass |

The successful exact-title query selected one historical engineering record with eleven claim-to-evidence links and displayed three source excerpts. The matching local Ollama request completed in 45.26 seconds; runner startup was 1.77 seconds.

## Scope and limitations

- The returned synthesis ended mid-sentence; its output quality is not fully accepted.
- The retrieval receipt verifies the referenced retrieval artifact; it is not an independently signed Witness attestation or a cryptographic binding to the inference execution.
- Normal application reopening was tested, not force-stop or device reboot persistence.
- General retrieval accuracy, sustained reliability, unattended on-device inference, and commercial deployment remain unverified. See the later on-device prototype results below.
- This is a working scoped client/backend capability within LuxOS, not a claim that the entire platform is feature-complete.

## Engineering approach

Operator-directed diagnostics, AI-assisted development, exact-source verification, regression testing, controlled deployment and actual native application acceptance. The private engineering records retain detailed evidence and source hashes; this public case study intentionally excludes internal addresses, credentials, file paths and private corpus contents.

## Same-day extension: on-device inference and signed Android updates

The same Android client was extended with a distinct local inference lane using a rootless Termux runtime and a previously held Gemma 2 2B quantized model transferred from the Linux node. Local CPU inference was demonstrated with airplane mode enabled and Wi-Fi disabled in an earlier CLI test. The native client subsequently submitted a question to the on-device worker, validated the returned response against its request, and displayed the saved model answer and explicit unverified-AI and truncation labels. Local responses do not claim Linux retrieval receipts or Witness attestation.

A deterministic mobile health projection was also integrated into the existing Linux fleet heartbeat, with freshness and schema checks. Health is not a substitute for application-level functional acceptance.

### Controlled software delivery

- Mobile-side development and AI-assisted review were followed by hash-verified source transfer to Linux for compilation.
- The version 12 Android candidate passed all 20 reported build checks, including four JVM regression suites, same-signer verification and original permission/manifest checks. Tests rejected altered request bindings, fabricated receipt fields, invalid response types and duplicate JSON keys.
- A same-signed version 13 recovery candidate was built and staged, without installing it. Its actual recovery behavior remains untested.
- The verified version 12 APK was transferred through authenticated SSH and installed manually using the Android file manager. The existing application package and visible prior conversation history were retained.
- A stale native request returned a typed expiration response; a fresh request generated a local model answer that was readable in the saved conversation view.

### Remaining work

The native worker is currently manually started and bounded to a laboratory transaction. The main conversation panel has insufficient visible answer space, the generation limit can truncate text, and hard memory enforcement, crash-surviving supervision and mailbox starvation/capacity handling remain open. An airplane-mode screenshot and a subsequent saved native answer provide partial evidence of native offline use, but the exact disconnected inference interval has not been correlated; full native offline acceptance remains open. Continuous coordinated node operation and automatic update discovery/download are design objectives, not deployed capabilities. This work does not establish production or commercial readiness.
