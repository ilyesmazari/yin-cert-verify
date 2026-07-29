# EULA clause — certificate attribution and redistribution

This clause forms part of the End User License Agreement for `yin-cert-verify` and for
certificates issued by YIN-AI CERTIFICATION. See [LICENSE](LICENSE).

## Certificate attribution and redistribution

Every certificate issued by YIN-AI CERTIFICATION carries an `issuer_identity` block
inside its cryptographically signed body. That block records the issuing
organization, its jurisdiction, contact address, website, the governing framework
DOI, and the associated patent portfolio:

```json
"issuer_identity": {
  "organization": "Y.I.N. Technologies LLC",
  "jurisdiction": "Delaware, USA",
  "contact": "ilyesmazari@yintechnologies.com",
  "website": "https://certification.yintechnologies.com",
  "framework_doi": "10.5281/zenodo.19363193",
  "patent_portfolio": "41 USPTO filings, priority November 23, 2025"
}
```

Both the Ed25519 and the ML-DSA-87 signatures cover these fields. Altering any of
them changes the canonical-CBOR signing preimage, and `yin-cert-verify` will report
the certificate as **INVALID**. Attribution is therefore not merely a licensing
requirement but a cryptographic property of the certificate.

You may redistribute unmodified certificates freely.

You may **not**:

1. Modify, remove, obscure, or replace any field of `issuer_identity` in a
   certificate you redistribute.
2. Present a certificate as issued by, endorsed by, or originating from any party
   other than Y.I.N. Technologies LLC.
3. Distribute a tool, wrapper, integration, or service that strips or rewrites
   issuer attribution before showing a certificate to an end user.

If you wrap, resell, embed, or otherwise surface YIN-AI certificates in your own
product, you **must** display the issuer attribution to the end user — at minimum the
`organization` field and the `framework_doi` — wherever the certificate or its
verification result is shown.

Verification is the authority. A certificate that fails `yin-cert-verify` is not a
YIN-AI certificate, regardless of how it is labelled or who distributed it.

---

*Y.I.N. Technologies LLC, Delaware, USA — ilyesmazari@yintechnologies.com*
*Framework DOI [10.5281/zenodo.19363193](https://doi.org/10.5281/zenodo.19363193)*
*Sole inventor: Ilyes Tarik Mazari*
