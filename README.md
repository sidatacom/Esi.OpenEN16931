# Esi.OpenEN16931

> **Open source foundation for European e-invoicing across EN 16931, XRechnung, Factur-X, ZUGFeRD, UBL, CII and PEPPOL.**

---

## What is this project?

**Esi.OpenEN16931** is an open-source foundation and reference platform for European electronic invoicing based on the EN 16931 standard and its related national and international profiles, including:

- **EN 16931** – European standard for the semantic data model of the core elements of an electronic invoice
- **XRechnung** – German national profile for public-sector e-invoicing (CIUS DE)
- **Factur-X / ZUGFeRD** – Franco-German hybrid PDF/A-3 e-invoice format
- **UBL** – Universal Business Language (OASIS)
- **CII** – Cross-Industry Invoice (UN/CEFACT)
- **PEPPOL BIS** – Pan-European Public Procurement Online Business Interoperability Specifications

This repository consolidates upstream reference implementations, validators, generators, and tooling for these standards into a single, coherent, multi-language open-source platform.

---

## Why does this project exist?

Esi.OpenEN16931 is a community-driven collection of implementations, validators, generators, and tools for European e-invoicing standards (EN 16931, XRechnung, Factur‑X / ZUGFeRD, UBL, CII, PEPPOL). Its goal is to provide a central, open reference platform that:

- provides developers, integrators, and public authorities with ready reference implementations, validation tools, and test data;
- promotes interoperability through shared mappings, rules, and examples;
- keeps the upstream implementations and test data required by this repository available as targeted git submodules under `origins/`.

The repository tracks only the upstream submodules used for runtime implementation, source provenance, or validation fixtures.

## Retained Submodules - 4 projects

The repository keeps only submodules that provide runtime implementation, source provenance, or validation fixtures.

| Submodule | Role |
|---|---|
| `origins/sashokfestival/DAXon` | Runtime XSLT/Schematron implementation referenced by `Esi.OpenEN16931` and solution projects. |
| `origins/stephanstapel/ZUGFeRD-csharp` | Source-basis reference for the incorporated ZUGFeRD model and writer implementation. |
| `origins/itplr-kosit/xrechnung-testsuite` | Official KoSIT invoice fixtures used by Germany validation tests. |
| `origins/itplr-kosit/validator-configuration-xrechnung` | KoSIT CEN mutation-test configuration used by Germany validation tests. |

## Validation

The validation model separates the EN 16931 semantic model, the invoice syntax, profile-specific rules, containers and transport. These layers must not be treated as interchangeable invoice types.

| Layer | Meaning | Examples |
|-------|---------|----------|
| Semantic model | Business terms, groups, cardinalities and core rules | EN 16931, `BT-*` |
| Syntax | XML or EDI representation of the invoice | UBL 2.1, UN/CEFACT CII 16B/D16B |
| Profile and rules | Constraints applied to the semantic model and syntax | XRechnung, Peppol BIS Billing 3.0, CIUS |
| Container | Packaging of readable and structured invoice data | PDF/A-3 with embedded CII, Factur-X/ZUGFeRD |
| Transport and exchange | Delivery, reporting or clearance channel | Peppol eDelivery, SDI, KSeF, FACe, national portals |

A Peppol BIS invoice is an EN 16931 invoice serialized as UBL and validated with Peppol rules. Factur-X and ZUGFeRD are PDF/A-3 containers with embedded CII; they are not additional XML syntaxes. `UBL` and `CII` therefore identify the syntax, while the selected profile determines the applicable rules.

### Syntax families and country qualification

| Syntax family | Countries or documented use | Project API status |
|---------------|----------------------------|--------------------|
| **UBL 2.1** | Austria, Belgium, Bulgaria, Croatia, Cyprus, Czechia, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Ireland, Latvia, Lithuania, Luxembourg, Malta, Netherlands, Poland, Portugal, Romania, Slovakia, Slovenia and Sweden | Exposed as `UBL` |
| **UN/CEFACT CII 16B/D16B** | Bulgaria, Croatia, Finland, France, Germany, Ireland, Luxembourg, Portugal, Romania and Slovakia | Exposed as `CII` |
| **ebInterface** | Austria | Not exposed as a separate syntax |
| **Finvoice 3.0 / TEAPPSXML 3.0** | Finland | Not exposed as separate syntaxes |
| **ISDOC** | Czechia | Not exposed as a separate syntax |
| **EDIFACT** | Czechia and legacy/interoperability scenarios | Not exposed as a separate syntax |
| **FatturaPA** | Italy | Not exposed as a separate syntax |
| **Facturae** | Spain | Not exposed as a separate syntax |
| **e-SLOG 2.0** | Slovenia | Not exposed as a separate syntax |
| **Estonian national XML** | Estonia; the cited inventory does not name one single vocabulary | Not exposed as a separate syntax |

The following are profiles or rule layers, not additional syntax families: Peppol BIS Billing 3.0, OIOUBL, XRechnung, French CIUS, Croatian CIUS, NLCIUS, UBL-OHNL, SI-UBL, CIUS-PT, RO_CIUS and Polish Peppol extensions. `NAV XML` and `KSeF XML` are reporting or platform schemas. Factur-X/ZUGFeRD is a PDF/A-3 container with embedded CII.

### Validation evidence and scope

The detailed validation evidence, country-specific qualification and validation pipeline are maintained in [VALIDATION.md](VALIDATION.md).



## License

This project is licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for the full license text.

The upstream projects referenced via submodules in `origins/` retain their own separate licenses. See [NOTICE.md](NOTICE.md) for details.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to this project.

---

## Contact

This project is maintained by [sidatacom](https://github.com/sidatacom).
