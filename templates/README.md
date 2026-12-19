# Report Templates

Reusable templates for documenting authorized web application and API security assessments.

| Template | Format | Purpose |
| :--- | :--- | :--- |
| [web-api-assessment-report.md](web-api-assessment-report.md) | Markdown | Full 21-section web or API assessment report |
| [pdf-ready-report.html](pdf-ready-report.html) | HTML / Print CSS | PDF-ready 21-section report (open in any browser and use **Print → Save as PDF**) |
| [vulnerability-finding.md](vulnerability-finding.md) | Markdown | Standalone single-finding write-up |
| [executive-summary.md](executive-summary.md) | Markdown | Concise management-facing summary |

## Exporting `pdf-ready-report.html` to PDF

1. Copy `pdf-ready-report.html` to your local working folder and fill in verified, sanitized assessment details.
2. Open the HTML file in Chrome, Edge, or Firefox.
3. Press `Ctrl+P` (or `Cmd+P` on macOS), select **Save as PDF**, enable **Background graphics**, and set margins to **Default** (or **Minimum** — page padding is already styled with `@page`).
4. Double-check the generated PDF before sharing to confirm no placeholder text or sensitive tokens remain.
