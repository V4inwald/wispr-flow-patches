# Wispr Flow 2.9.1 — what moved since 2.8.7

The patches were re-checked against **2.9.1** (versionCode 190, targetSdk 37). This note records
only the delta. The wider analysis stays in [`wispr-flow-2.6.2.md`](wispr-flow-2.6.2.md) and
[`wispr-flow-2.8.7.md`](wispr-flow-2.8.7.md) — their findings about the dictation chain, the
backend and the licensing design still hold.

**Artefact**: base APK of the 2.9.1 XAPK, SHA-256 `c93463d101a5c0995572b85b2220c49b085f7618bc3e4088e690902ee887dda8`
**Signing certificate**: `0f0f93d294c479ccd0ddce1bad232af5640c1faaa468612869c2208d7714c432` — unchanged.

---

## 1. The licence gate can now read the initiating package

`LicenseClient.performLocalInstallerCheck` grew a switch:

```
useInitiatingPackageForLocalCheck:Z   (field, never written in this build)
```

When set, the check reads `InstallSourceInfo.getInitiatingPackageName()` instead of
`getInstallingPackageName()`; the comparison against `com.android.vending` and the failure
messages are otherwise the same (`"wrong initiating package"` / `"wrong installer"`).

The field is declared but never assigned in 2.9.1, so the default (`false`) still takes the
installing-package branch. The patch answers both signatures anyway, so the gate holds whichever
branch is taken if a later PairIP build or a reflection sets the flag.

**Effect on the manifest**: `initiatingPackageName` now expects **two** call sites (AppsFlyer and
the PairIP gate) instead of one. Everything else is unchanged: 4 `getInstallerPackageName`,
4 `getInstallingPackageName`, 1 `getPackageSource`.

## 2. The word-limit classes moved dex

`WordLimitPolicy` and `WordLimitEngine` now live in `smali_classes4` (the XAPK gained a fourth
dex). The class names, the `computeState(Z I WeeklyWordLimits J)` signature, the `None` state and
`computeGate`'s `None → DictationGate$Allow` branch are unchanged, so both hooks apply as they
were.

## 3. Theme

`ColorKt` moved to `smali_classes3` and now holds 63 constants (60 before). `FlowAppTheme` is
still there with its two booleans, its `Composer` parameter renamed from `Lyo0;` to `Lmq0;` by
R8. No dark-theme patch ships, so none of this is hooked: the palette repaint was withdrawn after
crashing on device — see [`wispr-flow-2.8.7.md`](wispr-flow-2.8.7.md) §4.
