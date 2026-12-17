# PharmaDwa Releases

Official release artifacts, integrity metadata, and installation guidance for PharmaDwa.

<p>
  <a href="https://github.com/redabelyazid21-rgb/pharmadwa-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/redabelyazid21-rgb/pharmadwa-releases?display_name=tag&style=flat-square&color=0F172A"></a>
  <img alt="Platforms Android and PWA" src="https://img.shields.io/badge/platform-Android%20%7C%20PWA-0F172A?style=flat-square">
  <img alt="Checksum SHA-256" src="https://img.shields.io/badge/checksum-SHA--256-065F46?style=flat-square">
  <img alt="Privacy local-first" src="https://img.shields.io/badge/privacy-local--first-0F172A?style=flat-square">
</p>

<p>
  <a href="#download">Download</a> ·
  <a href="#verify">Verify</a> ·
  <a href="./CHANGELOG.md">Changelog</a> ·
  <a href="./SECURITY.md">Security</a> ·
  <a href="#fr">FR</a> ·
  <a href="#ar">AR</a>
</p>

---

## Download

Use assets published in the **Releases** section of this repository. The links below resolve to the latest published release.

| File | Purpose | Download |
|---|---|---|
| `PharmaDwa-release.apk` | Signed Android application | [APK](https://github.com/redabelyazid21-rgb/pharmadwa-releases/releases/latest/download/PharmaDwa-release.apk) |
| `manifest.json` | Version, build, channel, artifact names, and SHA-256 values | [Manifest](https://github.com/redabelyazid21-rgb/pharmadwa-releases/releases/latest/download/manifest.json) |
| `metadata.sha256` | SHA-256 checksums for release metadata files | [Metadata checksums](https://github.com/redabelyazid21-rgb/pharmadwa-releases/releases/latest/download/metadata.sha256) |

> The public release channel is being prepared. A file is available only after it appears as an asset on a published release. A missing download is not an invitation to use an unofficial mirror.

For version history and all published assets, open [Releases](https://github.com/redabelyazid21-rgb/pharmadwa-releases/releases).

## Verify

Download the APK and its matching `manifest.json` from the same published release. Compare the local SHA-256 digest with `artifacts.android_direct.sha256` in the manifest before installation.

**PowerShell**

```powershell
Get-FileHash .\PharmaDwa-release.apk -Algorithm SHA256
```

**Linux**

```bash
sha256sum PharmaDwa-release.apk
```

**macOS**

```bash
shasum -a 256 PharmaDwa-release.apk
```

The checksum must match the manifest exactly. Then verify the Android package signature with Android SDK Build-Tools:

```bash
apksigner verify --verbose --print-certs PharmaDwa-release.apk
```

A matching SHA-256 value checks that the file has not changed relative to the published manifest. `apksigner` checks APK signing integrity and reports the signing certificate. Do not install an APK with a checksum mismatch, a failed signature check, or an unexpected signing identity.

## Channels

| Channel | Intended use | Distribution |
|---|---|---|
| `production` | Signed stable releases; staged rollout may increase after validation | Public release assets, subject to the rollout policy |
| `beta` | Pre-release testing and feedback | Clearly marked pre-release assets |

Production availability can be staged. A version appearing on the Releases page does not mean every installation is immediately eligible for the update.

**One-time transition from debug to production:** Android can reject an in-place update when the installed debug APK and the production APK use different signing certificates. Back up any local data first and verify that the production signing identity is the intended one. Do not uninstall the existing app or clear its data until any required data export has been completed and checked.

## Security

Only assets published in this repository's official [Releases](https://github.com/redabelyazid21-rgb/pharmadwa-releases/releases) are approved for distribution. Verify both the published SHA-256 value and the APK signature. See [SECURITY.md](./SECURITY.md) for reporting guidance.

## FR

PharmaDwa fournit des informations générales et des outils de consultation. L’application ne remplace ni un médecin ni un pharmacien, ne pose pas de diagnostic et ne remplace pas un avis médical. Le code source de l’application n’est pas distribué dans ce dépôt.

Au Maroc, en cas d’urgence, appelez le **SAMU 141** ou le **Centre Antipoison 0801 000 180**. N’attendez pas une réponse dans l’application.

## AR

يوفّر PharmaDwa معلومات عامة وأدوات للاستعلام، ولا يعوّض الطبيب أو الصيدلي، ولا يشخّص الحالات أو يستبدل الاستشارة الطبية. الشيفرة المصدرية للتطبيق غير موزّعة في هذا المستودع.

في حالة الطوارئ بالمغرب، اتصل بـ **SAMU 141** أو **مركز محاربة التسمم 0801 000 180**. لا تنتظر رداً من التطبيق في الحالات المستعجلة.

---

<sub>Release integrity matters. Install only verified builds from the official release channel.</sub>
