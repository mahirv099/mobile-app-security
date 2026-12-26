# Mobile app security assessment

A security assessment of an Android app done two ways: by hand with jadx and apktool, and automatically with MobSF, then comparing the two. The target is DIVA (Damn Insecure and Vulnerable App), a public training app, and every finding is mapped to the OWASP mobile standards (MASVS controls and MASTG tests). It started as a group project; this is my own write-up.

For the Android app I built to test GPS-spoofing defences, see [geocheck-location-spoofing](https://github.com/mahirv099/geocheck-location-spoofing).

## The toolkit

I surveyed the open-source mobile toolkit and settled on a working set:

| Tool | Use |
|---|---|
| MobSF | automated static + dynamic analysis, findings pre-mapped to MASVS |
| jadx | decompile an APK back to readable Java to confirm a finding in the code |
| apktool | unpack the APK to read the manifest and resources |
| Frida / Objection | runtime instrumentation — hooking functions and reading memory at runtime (also the core of iOS runtime testing) |
| Drozer | probe exported Android components |

**Recommendation (from the tool investigation).** The hands-on assessment here was on Android against DIVA; the iOS guidance below comes from surveying the tools, not from an iOS build. On Android: MobSF for the scan, plus jadx and apktool to confirm findings in the actual code and config. On iOS: MobSF for static analysis, plus Frida and Objection for runtime testing on a jailbroken device. Either way, automated scanning finds candidates fast and manual tools prove them.

## Method

```mermaid
flowchart LR
    A[DIVA APK] --> B[Manual: jadx + apktool]
    A --> C[Automated: MobSF on Docker]
    B --> D[Findings mapped to MASVS / MASTG]
    C --> D
    D --> E[Compare the two methods]
```

## Findings

Six issues across three MASVS control families, each confirmed in the app's own code or manifest:

| # | Finding | Found with | MASVS |
|---|---|---|---|
| 1 | Hard-coded secret key in source | jadx | STORAGE-1 |
| 2 | Username and password stored in cleartext | jadx | STORAGE-1 |
| 3 | Credit-card number written to the system log | jadx | STORAGE-2 |
| 4 | `debuggable = true` in the manifest | apktool | RESILIENCE-4 |
| 5 | `allowBackup = true` in the manifest | apktool | STORAGE-2 |
| 6 | Exported, unprotected content provider | apktool | PLATFORM-1 |

A few worth explaining:

- **Hard-coded secret.** The code checks user input against a key written straight into it. Any APK can be decompiled back to readable code (which is the whole point of jadx), so a secret shipped inside the app isn't secret.
- **Card number in the log.** A failed-payment path writes the card number to the system log, probably left over from debugging. Other apps can read the log, so the number leaks. This is a common real-world mistake, not a contrived one.
- **Insecure manifest.** Debug mode on lets someone attach to the running app and pull data out; backups on let the app's private data be copied off the phone, which makes findings 2 and 3 worse; the exported content provider lets other apps talk to it directly.

## Manual vs automated

MobSF (v4.5.4, in Docker, static plus dynamic on a rooted emulator) scored DIVA **39/100, high risk**. It confirmed every manual finding and added things the manual pass didn't reach: the binary is unsigned, no network-security config so cleartext traffic is allowed (MASVS-NETWORK-1), and APKiD showed the app was rebuilt with apktool's toolchain, a sign of repackaging (MASVS-RESILIENCE-2).

The takeaway: the automated scan is faster and wider, but the manual tools are what let you point at the exact line of code behind a finding. Used together they give a fuller, standards-based result than either alone, which is why the recommended set keeps both.

## What this shows

Reading an app's own code and configuration, mapping each issue to a recognised standard rather than just "this looks bad", and knowing where an automated scanner helps and where it needs a human to confirm.

## Techniques

The general static and dynamic analysis methodology behind this work — unpacking with jadx/apktool, reading the manifest and code, proxying traffic, inspecting local storage, and runtime instrumentation with Frida/Objection — is in [techniques/mobile-analysis-techniques.md](techniques/mobile-analysis-techniques.md).

**Mahir Vahora** · [github.com/mahirv099](https://github.com/mahirv099)

DIVA is a public app built to be analysed; no third-party or production app was touched.
