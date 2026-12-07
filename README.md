# FacturKite — EU E-Invoice Validator CLI & GitHub Action

Deterministic EN 16931, German XRechnung 3.0 (Jan 2027 B2B mandate), ZUGFeRD 2.3–2.5, French 2026 Factur-X (SIREN + 4 mandatory disclosures), and Peppol BIS Billing 3.0 validation and conversion for CI pipelines and developers.

- **Web Workbench (No Signup)**: https://facturkite.cairnkithq.com/
- **PDF to XRechnung 3.0**: https://facturkite.cairnkithq.com/pdf-to-xrechnung
- **PDF to ZUGFeRD**: https://facturkite.cairnkithq.com/pdf-to-zugferd
- **PDF to Factur-X**: https://facturkite.cairnkithq.com/pdf-to-factur-x
- **54 EN 16931 & Country Rule Guides**: https://facturkite.cairnkithq.com/rules
- **npm Package**: https://www.npmjs.com/package/@cairnkithq/facturkite-cli

## Quick Start (Zero-Dependency CLI)

```bash
npx --yes @cairnkithq/facturkite-cli validate invoice.xml --profile xrechnung --format sarif
npx --yes @cairnkithq/facturkite-cli validate invoice.pdf --profile facturx --format json
npx --yes @cairnkithq/facturkite-cli convert invoice.csv --to facturx-pdf --out factur-x.pdf
```

## GitHub Action Usage

```yaml
name: E-Invoice Validation
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate XRechnung / Factur-X / Peppol
        uses: chikuwa-ai/facturkite@v1
        with:
          file: invoices/invoice.xml
          profile: xrechnung
          format: sarif
          sarif-file: facturkite.sarif
```

## Action Inputs & Outputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `file` | Yes | — | Path to XML or hybrid Factur-X/ZUGFeRD PDF invoice |
| `profile` | No | auto | `xrechnung`, `xrechnung-ubl`, `xrechnung-cii`, `facturx`, `zugferd-en16931`, `peppol` |
| `format` | No | `text` | Output format: `text`, `json`, or `sarif` (SARIF 2.1.0) |
| `sarif-file` | No | `` | Optional path to write SARIF or JSON report output |
| `cli-version` | No | `1.0.0` | npm version of `@cairnkithq/facturkite-cli` |

## Data Handling & Data Paths

FacturKite processes invoice data through three distinct paths depending on the tool you run:

1. **Offline npm CLI & GitHub Action (Strictly Local):** `@cairnkithq/facturkite-cli` validates XML and hybrid Factur-X / ZUGFeRD PDF invoices strictly locally on your device or CI runner with no external upload.
2. **Web XML Validator (Stateless Server-Side):** Submitting an XML invoice in the web workbench POSTs the XML payload to `/api/validate` for stateless server-side validation; validated XML files are not stored in a database.
3. **Optional AI PDF/CSV Conversion (Gemini API):** Using the optional AI PDF or CSV conversion workflow sends your invoice data to the Gemini API for structured field extraction and e-invoice conversion.

## Scope & Limitations

- **Deterministic validation scope:** Checks EN 16931, German XRechnung 3.0, ZUGFeRD 2.3–2.5, French Factur-X (SIREN + 4 mandatory disclosures), and Peppol BIS Billing 3.0 structural and business rules.
- **AI extraction review required:** Optional AI PDF/CSV conversion is probabilistic; always verify extracted fields and integer-cent totals in the discrepancy review before issuing production e-invoices.
- **Not legal or tax advice:** FacturKite is a technical validation and conversion tool. Confirm country-specific e-invoicing mandates, Peppol Access Point routing, and tax authority filing requirements with your advisor.

## Plans & Hosted Web Workbench

- **Free ($0)**: Unlimited deterministic XML/hybrid-PDF validation, A4 preview, CLI, and 3 AI PDF/CSV conversions.
- **Starter 25-Pack ($29 one-time, no auto-renewal)**: 25 AI PDF/CSV-to-e-invoice conversions with zero-hallucination integer-cent discrepancy review.
- **Pro Annual ($99/year)**: Unlimited AI conversions, Batch ZIP export, CLI & REST API, up to 5 seats.

Secure checkout & 14-day money-back guarantee handled by Freemius, Inc. (Official Merchant of Record). CairnKit never sees or stores your payment card details.

## Support

- Support: `support@cairnkithq.com`
