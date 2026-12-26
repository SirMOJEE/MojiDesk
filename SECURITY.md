# Security Policy

## Reporting a vulnerability

Please report security vulnerabilities **privately** through GitHub's
private vulnerability reporting for this repository
(**Security → Report a vulnerability**), if it is enabled. If that
option is not available, open an issue that only says you have a
security report and asks for a private channel — **do not** include
exploit details, personal data, screenshots, or crash dumps in a
public issue.

Please include, in the private report:

- the MojiDesk version and which side is affected (Server/Viewer),
- steps to reproduce, ideally on a local network you control,
- the impact you observed.

## Scope

MojiDesk is designed for use on a trusted home LAN with explicit
pairing confirmation on both devices. Reports about the pairing
flow, input injection, the update mechanism, or the network protocol
are especially welcome. Exposing MojiDesk to the internet (for
example through port forwarding) is not a supported configuration.

## What to expect

This is a small personal project, so response times are best-effort.
Valid reports will be acknowledged, fixed in a new release, and
credited in the release notes unless you prefer otherwise. Please
give a reasonable window to publish a fix before disclosing details
publicly.

## Supported versions

Until the first stable release, only the latest published version is
supported. After that, security fixes target the latest stable
release; beta builds receive fixes in the next beta.
