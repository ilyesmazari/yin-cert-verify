# yin-cert-verify

Offline verifier for **YIN-AI CERTIFICATION** ACR certificates.

YIN-AI CERTIFICATION issues cryptographic certificates that answer one question
about an AI decision: *was it made under verified human authority?* The answer is an
Authority Confidence Rating, `ACR = (V/D) × 100`. The certifier is API-only — the
evaluation mechanism stays on YIN's servers. **This verifier is the one artifact YIN
distributes**, so anyone can confirm a certificate's signature without calling YIN.

`yin-cert-verify` rebuilds the exact signing preimage

```
SHA-256( "yin-ai-certification/v1/ACRCertificate" || 0x00 || canonical_cbor(body) )
```

— where `body` is the certificate JSON with **both** signature fields (`signature` and
`ml_dsa_87_signature`) removed and `canonical_cbor` is RFC 8949 §4.2 canonical CBOR —
and checks the Ed25519 signature against an issuer public key. **No network access is
required.**

## Certificate schema versions

| Schema | Introduced | Signatures | Minimum verifier |
|---|---|---|---|
| v1.1 | initial | Ed25519 only | v1.0.0 |
| v1.2 | dual signing | Ed25519 + ML-DSA-87 | **v1.2.0** |
| v1.3 | nonce + issuer attribution | Ed25519 + ML-DSA-87 | **v1.2.0** |

Certificates issued today are **schema v1.3**. Relative to v1.2 they add:

- `nonce` — 32 bytes of CSPRNG entropy inside the signed body, so two certifications
  of identical inputs produce distinct preimages and distinct signatures.
- Extended `issuer_identity` — `organization`, `jurisdiction`, `contact`, `website`,
  `framework_doi`, `patent_portfolio`, alongside the existing DID and public keys.
  See [EULA-ATTRIBUTION-CLAUSE.md](EULA-ATTRIBUTION-CLAUSE.md).

Both additions sit inside the signed body, so no verifier change was needed to
support them — v1.3 certificates verify correctly on any verifier that already
handles v1.2 dual signatures.

> ### ⚠️ v1.0.0 cannot verify dual-signed certificates
>
> Verifier v1.0.0 rebuilds the preimage removing only the `signature` field. From
> schema v1.2 onward the issuer signs with **both** signature fields absent, so
> v1.0.0 computes a different preimage and reports `signature_valid: false` on
> genuine, unaltered certificates.
>
> **A `false` result from v1.0.0 on a current certificate does not mean the
> certificate is forged.** Use verifier v1.2.0 or later. If you must confirm with
> v1.0.0, remove the `ml_dsa_87_signature` field before verifying — the Ed25519
> signature then checks out — but treat that as a diagnostic, not as verification,
> since it skips the post-quantum signature entirely.

## Download

**Current builds are distributed from
[certification.yintechnologies.com/download/](https://certification.yintechnologies.com/download/),
not from GitHub Releases.**

| Platform | File |
|---|---|
| Linux (x86_64) | [`yin-cert-verify-linux`](https://certification.yintechnologies.com/download/yin-cert-verify-linux) — v1.2.0 |
| Checksums | [`sha256sums`](https://certification.yintechnologies.com/download/sha256sums) |

```sh
curl -sSLO https://certification.yintechnologies.com/download/yin-cert-verify-linux
curl -sSLO https://certification.yintechnologies.com/download/sha256sums
sha256sum -c sha256sums          # expect: yin-cert-verify-linux: OK
chmod +x yin-cert-verify-linux
```

macOS builds are not currently published.

### GitHub Releases (superseded)

The [Releases](https://github.com/ilyesmazari/yin-cert-verify/releases) page still
carries the v1.0.0 assets — `yin-cert-verify-v1.0.0-x86_64-linux`,
`-x86_64-macos`, and `-aarch64-macos`, checksummed in [`SHA256SUMS`](SHA256SUMS).

**Do not use them to verify current certificates.** v1.0.0 predates dual signing and
reports `signature_valid: false` on genuine schema v1.2/v1.3 certificates — see the
warning above. They remain available only for verifying older v1.1 certificates.

## Usage

```sh
# Verify against the key embedded in the certificate (self-attested):
yin-cert-verify certificate.json

# Verify against a pinned issuer key you trust (recommended):
yin-cert-verify --issuer-key <64-hex-chars> certificate.json

# From a pipe, machine-readable output:
cat certificate.json | yin-cert-verify --json -
```

Exit code `0` means the signature is valid; `1` means invalid or an input error.

**Pin the issuer key.** Verifying against the key embedded in the certificate only
proves the certificate is internally consistent. To establish trust, pass
`--issuer-key` with the YIN-AI CERTIFICATION issuer public key you obtained out of band.

## What a valid result means — and does not

A `VALID` verdict means the certificate's Ed25519 signature is consistent with the
supplied public key and the certificate content is unaltered. ACR measures
cryptographic authorization coverage — **not** the quality, accuracy, fairness, or
wisdom of the underlying AI decision.

`ACR` grades authorization confidence; `AQL` quantifies residual liability. ACR-Zero
(structural impossibility of unauthorized execution) is not part of this release — it
arrives in v1.1, dependent on YIN KEYSTONE hardware enforcement.

## Framework

Authority Confidence Rating standard, Zenodo DOI
[10.5281/zenodo.19363193](https://doi.org/10.5281/zenodo.19363193) (companion base
standard DOI [10.5281/zenodo.19361421](https://doi.org/10.5281/zenodo.19361421)).
Sole inventor: Ilyes Tarik Mazari. Y.I.N. Technologies LLC (Delaware, USA).

Learn more / get a free API key: https://certification.yintechnologies.com

## License

Proprietary — see [LICENSE](LICENSE). This is **not** open-source software. The
verifier is licensed for verifying YIN-AI CERTIFICATION certificates only.

Redistribution of certificates is subject to the attribution terms in
[EULA-ATTRIBUTION-CLAUSE.md](EULA-ATTRIBUTION-CLAUSE.md).
