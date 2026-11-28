# Chromium Parasite

An experimental Android Chromium instrumentation laboratory
powered by Frida Gadget.

## Target

- Android ARM64 (`arm64-v8a`)
- Chromium-based browsers
- Frida Gadget
- GitHub Actions
- No root required for embedded Gadget
- `android:debuggable=false`

## Objective

Experiment with runtime instrumentation of Chromium on Android.

The project aims to provide:

- Native function instrumentation.
- Java runtime inspection.
- Process and module inspection.
- Network activity monitoring.
- TCP and UDP socket instrumentation.
- DNS and TLS diagnostics.
- Runtime script management.
- Memory inspection.
- A custom browser control dashboard.
- Automated APK preparation and signing.

## APK source

Put a direct HTTPS URL to an ARM64-compatible APK in:

`apk/source.url`

The workflow reads this file automatically.

Initially, only a single APK is supported.
Split APK packages and Android App Bundles require
additional handling.

## Build

1. Push the repository to GitHub.
2. Open the Actions tab.
3. Select Chromium Parasite ARM64.
4. Run the workflow.
5. Download the generated artifact.

No local Android SDK or build environment is required.

## Experiments

The planned injection approaches are:

- Java/Smali startup loading.
- Native library loading.
- Alternative startup entry points.
- Per-process instrumentation.
- Different Frida Gadget configurations.

Each experiment should produce independent diagnostics
so that injection success and process coverage can be compared.

## Diagnostics

The build reports:

- APK package information.
- Native library inventory.
- ARM64 architecture.
- Frida Gadget version.
- Gadget binary checksum.
- Build environment.
- Experiment results.

A Gadget library being present in an APK does not
prove that it was loaded successfully.

Likewise, loading Gadget into the browser process does
not automatically instrument Chromium renderer or
utility processes.

## Security

Use only with applications and devices you own
or have authorization to test.

Gadget's control interface must not be exposed
to untrusted networks or arbitrary webpages.

The dashboard must use a trusted native bridge
for privileged instrumentation operations.

## Current status

Experimental scaffolding.

The initial workflow downloads and inspects the APK,
obtains the ARM64 Gadget binary and prepares experiment
artifacts.

Actual injection variants, runtime verification,
and APK signing are subsequent implementation steps.
