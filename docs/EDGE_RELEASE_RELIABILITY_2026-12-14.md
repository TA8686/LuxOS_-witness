# Android edge reliability and release verification — December 14, 2026

**Status:** Scoped live deployment and autonomous observation accepted; central evidence ingestion remains in development.

## Engineering problem

A local-first Android/Linux environment needs to maintain useful device-local capabilities while treating software delivery as a separate, explicitly authorized operation. Loss of connectivity, unavailable releases and expired authorization must not be confused with one another or silently grant permission to install software.

## Demonstrated results

| Capability | Observed evidence |
| --- | --- |
| Device-local AI | Rootless Gemma 2 2B CPU inference completed in an airplane-mode CLI test; a separate native client interaction returned and retained a local answer. Exact native offline transaction correlation remains open. |
| Local worker supervision | A bounded, supervised inference worker was deployed; startup checks, execution limits and process-failure controls were tested. |
| Signed release delivery | An explicitly authorized artifact transfer matched the expected SHA-256; the receipt was manually reconciled on Linux. No automatic installation. |
| Authorization expiration | Linux refused access to expired release metadata and artifacts; Android independently rejected the expired signed authorization. |
| Diagnostic classification | Isolated tests distinguished policy denial, generic release unavailability, SSH transport/session failure and unexpected exits. |
| Durable release evidence | Two-generation retention and atomic state publication were exercised with actual forced process termination at three commit boundaries using isolated test data. |
| Controlled deployment | Integrity-pinned updater components were deployed after operator approval, with verified rollback preparation. Other running services retained their process identities. |
| Autonomous operation | The deployed Android updater produced a second report exactly 120 seconds after the first cycle finished, under the same supervisor process. It reported unavailable retrieval and independently verified historical authorization expiration, with installation disabled and delivery state unchanged. |
| Independent server assessment | Linux collected the mobile status and retained evidence via authenticated SSH, checked identity consistency and independently verified the historical signature and expiration using previously pinned verification assets. Corrupted signature, manifest and trust-anchor controls were rejected. |

## Diagnostic method

The operator separated the transport result from the last verified authorization window rather than inferring the cause of a generic remote denial. A historical signature check is used only for reporting; it does not confer current operational authority. Verification ran on two devices using the same pinned implementation, not two independently developed cryptographic libraries.

Development proceeded through bounded inspection, isolated positive and negative controls, failure reproduction, candidate integration, process-crash tests, deployment preflight and operator-authorized activation. No source or service was replaced merely to make a test pass.

## Limitations and next work

- Live transport/session failure classification was exercised with simulated SSH exit codes, not by deliberately disconnecting the deployed updater.
- Actual process termination was tested; physical power-loss durability and Android reboot persistence are not established.
- A genuine signed successor eligible for unattended artifact download, recurring central receipt ingestion and installed-version reconciliation remain unfinished.
- Local AI output may be incomplete or inaccurate. Neither model output nor an authenticated report alone constitutes hardware attestation.
- This is not a claim of production readiness, comprehensive security certification or full cloud-independent operation.

## Professional context

Terry Michael Albertson is an automotive mechanic and founder of Albertson's Mobile Mechanic, LLC, applying diagnostic reasoning to cross-platform systems. The project is operator-directed and extensively AI-assisted, with implementation and testing performed collaboratively. These results are drawn from operator-supplied terminal evidence and retained private engineering records, not independently audited by a third party.

Internal addresses, credentials, source paths, personal records and the full implementation are intentionally excluded. See the [professional profile](PROFESSIONAL_PROFILE.md) and [previous Android/Linux case study](ANDROID_LINUX_INTEGRATION_2026-12-13.md).
