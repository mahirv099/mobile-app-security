# Mobile application security techniques

Methodology notes from hands-on Android app assessment in my own lab,
against deliberately vulnerable apps I installed myself. General process
and tooling, not the answers to any specific exercise. The worked
assessment it builds on is in this repo's main write-up.

Scope note: only ever against apps you own or are authorised to test,
on your own device or emulator.

## Setting up

- An Android emulator or a test device, the target APK, and a way to
  proxy traffic (an intercepting proxy with its CA trusted on the device)
  so you can see what the app sends.

## Static analysis — the app without running it

- **Unpacking.** `apktool` decodes an APK to its resources,
  `AndroidManifest.xml` and smali; `jadx` decompiles the DEX back to
  readable Java.
- **What to read for.** The manifest shows permissions, exported
  components (activities/services/receivers reachable by other apps) and
  whether backup and cleartext traffic are allowed. The code and
  resources get grepped for hardcoded secrets — API keys, passwords,
  endpoints — and for weak crypto or insecure storage calls.
- **Automated pass.** `MobSF` runs a static scan and produces a findings
  report quickly. It's a strong first sweep, but it misses logic issues
  and flags things that aren't real in context, so its output is a
  starting list to verify by hand, not a verdict.

## Dynamic analysis — the app while it runs

- **Traffic.** Route the app through the proxy to see API calls,
  tokens and data in transit, and to test whether it validates TLS
  properly or can be MITM'd.
- **Local storage.** After exercising the app, inspect its data
  directory — shared preferences, SQLite databases, files — for data
  stored in clear that shouldn't be.
- **Runtime instrumentation (Frida / Objection).** Hook methods at
  runtime to watch arguments and return values, and to bypass client-side
  controls such as root detection or certificate pinning — which shows why
  security decisions can't be trusted to the client. Objection wraps
  common Frida tasks (storage inspection, pinning bypass) behind simpler
  commands.

## Mapping findings

I map what I find to the **OWASP MASVS/MSTG** categories — storage,
crypto, network, platform interaction, code quality, resilience — so the
assessment is structured against a recognised standard instead of an ad
hoc list, and so each finding comes with the control that should have been
there.

## The recurring lesson

Most mobile findings come down to trusting the client: secrets shipped in
the app, controls enforced only on-device, data left in clear on storage
or in transit. Anything the user's device can reach, the user (or an
attacker with the device) can reach too.
