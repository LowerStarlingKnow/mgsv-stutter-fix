# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

This project is a local file configuration utility. It does not establish network connections, does not collect telemetry, and does not modify system-level binaries.

If you believe you have found a security vulnerability in the file processing logic, please open an issue with the label `security`. We will respond within 48 hours to coordinate a fix and disclosure.

## Scope

- **In Scope**: Arbitrary file write, path traversal, or privilege escalation via the installer.
- **Out of Scope**: False positive antivirus detections (see README Antivirus Notice).
