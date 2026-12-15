# SILENT-STROKE — Endpoint Telemetry Research

A controlled cybersecurity research project exploring endpoint event telemetry, tamper-evident local records and forensic reporting.

## Safety boundary

This repository must only be used on systems the operator owns or is explicitly authorized to assess, with clear user consent and visible notice.

The project must not be developed or deployed for:
- covert or hidden keystroke capture;
- collection of passwords, authentication tokens, payment details or private messages;
- persistence, evasion, stealth, or disabling security controls;
- remote exfiltration or surveillance of another person's activity.

Any future input-event testing should use an explicit, foreground test harness with synthetic test strings, a visible recording indicator, local-only storage, and a clear stop/delete control. Do not run the current code on a personal or third-party device until its behavior and data handling have been independently reviewed.

## Current repository contents

- `src/`: TypeScript/React dashboard
- `backend/`: Python service and logging/reporting components
- `build/`, `dist/`: generated frontend output

The presence of these components does not by itself establish that the application is safe, production-ready, or suitable for deployment. A code and dependency audit is required before any operational use.

## Development status

**Audit required before feature expansion.** Next work should verify event sources, consent enforcement, data minimization, local storage protections, deletion behavior, dependency health and test coverage. Do not add stealth or credential-capture functionality.

## License

MIT License.
