# Security Policy

## Supported distribution

The only approved download source is the **Releases** section of this repository:

- https://github.com/redabelyazid21-rgb/pharmadwa-releases/releases

Do not install APKs received through unofficial mirrors, direct messages, file-sharing links, or unverified posts. The application source code is not distributed in this repository.

## Verify every Android release

For each release:

1. Download `PharmaDwa-release.apk` and `manifest.json` from the same published release.
2. Compare the APK's SHA-256 digest with `artifacts.android_direct.sha256` in the manifest.
3. Run `apksigner verify --verbose --print-certs PharmaDwa-release.apk`.
4. Stop if the digest differs, signature verification fails, or the signing identity is unexpected.

SHA-256 detects changes relative to the published manifest. APK signature verification checks package signing integrity. Neither check makes an unofficial download source trustworthy.

## Report a vulnerability privately

Please do **not** publish exploit details, proof-of-concept code, personal information, or sensitive diagnostic data in a public issue.

Use GitHub's **Report a vulnerability** action on this repository's Security tab when private vulnerability reporting is enabled. Include:

- A concise impact summary.
- Affected release version and build, if known.
- Reproduction steps that do not expose real user data.
- Relevant logs or screenshots after removing identifiers, tokens, and health information.

Allow maintainers a reasonable opportunity to investigate and coordinate a fix before public disclosure. Do not test against real users or production data without explicit authorization.

If GitHub's private reporting action is unavailable, use the maintainer's private contact method listed on their GitHub profile. Do not fall back to a public issue for an unpatched vulnerability.

## Installation and support reports

For routine installation problems or non-sensitive bugs, use the structured **Bug report** issue form. Never include passwords, access tokens, private keys, patient details, prescriptions, or other personal/medical information.
