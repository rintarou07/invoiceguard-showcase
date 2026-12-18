# InvoiceGuard — AI Accounts Payable Validation Portal

> **Private Source Showcase** — This public repository hosts the product overview, architecture, demo video, and screenshots. Source code is kept private.  
> **Contact me via email: [rintaroucodeforfun@gmail.com](mailto:rintaroucodeforfun@gmail.com) for more details, a live walkthrough, or custom integration.**

**Stop manual invoice data entry and catch billing discrepancies before money leaves the bank.**
InvoiceGuard extracts multi-page PDFs and scanned receipts with multimodal AI, verifies every line item, subtotal, tax, discount, and duplicate using **deterministic Python `Decimal` arithmetic**, and blocks erroneous or duplicate invoices from entering your accounting ledger.
Finance teams eliminate hours of manual AP reconciliation per batch while gaining a side-by-side Split-View audit trail, one-click Excel/CSV/Google Sheets exports, and instant Telegram alerts.

---

## Live Demo

![InvoiceGuard Interactive Walkthrough](docs/demo.gif)

> Full HD MP4 walkthrough: [docs/demo.mp4](docs/demo.mp4)

---

## Architecture & Data Flow

```mermaid
flowchart LR
    A["Web Drag & Drop<br/>(PDF, PNG, JPG, WEBP)"] --> C["Ingestion & Security<br/>(25 MB + Magic-Byte Check)"]
    B["Google Drive Watcher<br/>(01_Inbox Poll)"] --> C
    C --> D["Multi-Key AI Pool<br/>(Gemini Primary ↔ Groq Vision Fallback)"]
    D --> E["5-Layer Deterministic Validator<br/>(Pure Python Decimal)"]
    E -->|VERIFIED| F["SQLite (WAL) + Google Sheets<br/>Excel (.xlsx) & Accounting CSV"]
    E -->|FLAGGED| G["Hold in Review Queue<br/>Telegram HTML Alert + 03_Needs_Review"]
    G --> H["Split-View Inspector<br/>Fix / Re-extract → Re-validate & Approve"]
    H --> E
```

---

## Showcase Screenshots

| Dashboard Overview (Light Mode) | Split-View Inspector (Math Error Detection) |
| :---: | :---: |
| ![Dashboard Overview](docs/screenshots/01_dashboard_overview.png) | ![Math Error Inspector](docs/screenshots/02_inspector_math_error.png) |
| **Duplicate Invoice Detection** | **Dark Mode & Findings Analytics** |
| ![Duplicate Detection](docs/screenshots/03_duplicate_detection.png) | ![Dark Mode Findings](docs/screenshots/03b_dashboard_dark_mode.png) |
| **Architecture & Data Flow** | **Excel (.xlsx) & Telegram Alert Outputs** |
| ![Architecture Diagram](docs/screenshots/04_architecture_diagram.png) | ![Excel and Telegram Outputs](docs/screenshots/05_excel_and_telegram_output.png) |

---

## Key Capabilities

- **5-Layer Deterministic Validation (`Decimal` arithmetic — zero LLM math):**
  1. **Quality & Schema Guards:** Flags blurred/unreadable scans (`confidence_score < 0.85`), missing required identifiers, invalid `YYYY-MM-DD` calendar dates, invalid ISO 4217 currency codes, and negative totals/quantities.
  2. **Duplicate Invoice Blocker:** Case- and whitespace-normalized composite check (`vendor_name | invoice_number`) against verified records.
  3. **Line-Item Multiplication:** Verifies `quantity × unit_price == line_total` for every line item.
  4. **Subtotal Reconciliation:** Recomputes the sum of line items vs. printed subtotal.
  5. **Grand Total Reconciliation:** Checks `subtotal + tax - discount == grand_total` with currency-aware rounding tolerance (`1.0` for `VND`/`JPY`, `0.05` otherwise).
- **Resilient Multi-Key AI Failover:** Thread-safe round-robin key pool with automatic `429` cooldowns, permanent `401/403` invalidation, transparent **Gemini ↔ Groq Vision** failover, and strict `***xxxx` secret redaction.
- **Split-View Audit Inspector:** Side-by-side multi-page PDF/image viewer (zoom, 90° rotate, page navigation), live per-row math fix suggestions (`Apply`), one-click `Recalculate totals`, `Re-extract`, and exception overrides with audit notes.
- **Accounting Exports & Cloud Automations:** Formatted 2-tab Excel (`Invoices_Master` + `Line_Items`), accounting CSV, idempotent Google Sheets batch sync, background Google Drive inbox routing (`01_Inbox` → `02_Processed` / `03_Needs_Review`), and Telegram HTML alerts.
- **Containerized Deployment:** Ready for self-hosted deployment via `Dockerfile` and `docker-compose.yml`.

---

## Automated Verification Proof

![CLI Batch Runner & Pytest Proof](docs/screenshots/06_cli_and_pytest_proof.png)

---

## Contact

Source code for this project is private.  
**Contact me via email:** [rintaroucodeforfun@gmail.com](mailto:rintaroucodeforfun@gmail.com) for full source access, live demo credentials, or custom AP automation work.
