# Changelog

All notable changes to `yin-cert-verify` are documented here.

## v1.0.0

Initial release — offline verifier for YIN-AI CERTIFICATION ACR certificates.

- Reconstructs the exact issuer signing preimage
  `SHA-256("yin-ai-certification/v1/ACRCertificate" || 0x00 || canonical_cbor(body))`
  using RFC 8949 §4.2 canonical CBOR (length-first map-key ordering, minimal
  float16/32/64 encoding, minimal integers), byte-identical to the issuer's encoder.
- Verifies the Ed25519 signature (strict) against a pinned issuer key
  (`--issuer-key`) or the key embedded in the certificate (self-attested).
- Reports the framework citation DOIs and issuer identity.
- `--json` machine-readable output; reads a certificate from a file or stdin.
- Fully offline — no network access required.
- Binaries for Linux (x86_64) and macOS (x86_64, Apple Silicon), checksummed in
  `SHA256SUMS`.

Framework: Authority Confidence Rating standard, Zenodo DOI 10.5281/zenodo.19363193
(companion base standard DOI 10.5281/zenodo.19361421). ACR grades authorization
confidence; AQL quantifies residual liability. ACR-Zero (structural impossibility)
arrives in v1.1 with YIN KEYSTONE.
