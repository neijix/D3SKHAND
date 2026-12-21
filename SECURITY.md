# Security

## Reporting a vulnerability

Report it privately through GitHub: open the **Security** tab of this repository and choose
**Report a vulnerability**. Please do not open a public issue for it. You will get an answer within
a few days; a fix ships as a new release.

## Supported versions

Only the latest release is supported. The app checks for updates from this repository's releases.

## Verifying a download

Every release carries `SHA512SUMS` (the SHA-512 of every file) and `SHA512SUMS.sig`, an ML-DSA-87
(FIPS 204, post-quantum) signature over that file. The app verifies the signature against the public
key built into it before it installs an update. It refuses an update when the signature does not
verify or when the file is not listed.

To check a download by hand, compare its SHA-512 with the line in `SHA512SUMS`:

- Linux: `sha512sum -c SHA512SUMS --ignore-missing`
- Windows (PowerShell): `Get-FileHash -Algorithm SHA512 <file>`

During the transition, one release also carries `SHA256SUMS` and `SHA256SUMS.sig`, signed the old
way (ECDSA P-256), so that older installs can update to it. Later releases carry only the
`SHA512SUMS` pair. An older install that skipped that release cannot update by itself: download the
latest setup and run it.
