# Resource Architecture

This document describes the public resource boundary for CS2-ESP. It does not document or expose proprietary application internals.

## Components

### Offset resources

Files under `offsets/` provide game-structure data consumed by compatible desktop builds. Counter-Strike 2 updates can change the values or the expected schema, so consumers must be prepared for updates and temporary incompatibility.

### Web Radar backup resources

Files under `webradar/` provide fallback resources for the browser-based radar. They support the hosted Web Radar experience described on the [CS2 Web Radar overview](https://cs2-esp.xyz/web-radar).

### Consuming applications

The proprietary launcher and related services retrieve the resources they require. The public repository does not contain authentication logic, customer information, license data, live radar sessions, or the application source.

## Data flow

```text
Maintained CS2 data
        |
        v
offsets/ and webradar/
        |
        +----> CS2-ESP desktop components
        |
        +----> Web Radar asset fallback
```

Setup and troubleshooting instructions belong in the [official documentation](https://cs2-esp.xyz/documentation), not in generated resource files.

## Stability expectations

- Directory purposes are intended to remain understandable.
- Individual generated file names and schemas may change.
- Automated commits are operational updates, not formal releases.
- Material format changes should be recorded in `CHANGELOG.md` and, when appropriate, a GitHub Release.

