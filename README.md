# HSO Browser Automation Bridge

Independent FLOSS engineering component for HSO. HACP remains the sole execution authority for Action identity, policy, approval, grants, evidence, verification, and closure.

## Status

- Component: bootstrap implementation; not production accepted.
- HSAR lifecycle: `CANDIDATE_INACTIVE`.
- Browser agent: Browser Use OSS 1.0.9 (optional, proposal-only until separately accepted).
- Browser engine: Playwright 1.65.2 (pinned).
- Container target: Linux AMD64 and ARM64.
- No credentials, cloud resources, or production HACP keys are included.

## Security model

The bridge verifies short-lived HACP EdDSA grants bound to Action ID/revision, tenant/session, host/path, operation, HTTP method, effect, scope digest, expiry, jti and nonce. The bridge cannot mint grants or change HACP state. Page content is untrusted. Password, OTP, token and payment fields require human handoff. Network egress restrictions remain mandatory to defeat DNS rebinding, metadata SSRF and non-HTTP egress.

## Local validation

The local bootstrap suite has 59 passing tests on Python 3.13.5 / x86_64 with the host's Playwright 1.57.0 and system Chromium. This is not CI evidence for pinned Playwright 1.65.2, nor native ARM64/AMD64 image evidence.

See:
- [Acceptance matrix](docs/ACCEPTANCE_MATRIX.md)
- [HACP grant contract](docs/HACP_GRANT_CONTRACT.md)
- [Threat model](docs/THREAT_MODEL.md)
- [Deployment runbook](docs/DEPLOYMENT_RUNBOOK.md)
- [Test evidence](docs/TEST_EVIDENCE.md)

## License

MIT. Review third-party notices and generate a release SBOM before distribution.
