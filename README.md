# PreSubmitGate — BibTeX Hallucination, arXiv Venue Upgrade & Double-Blind LaTeX Gate

[![MCPShield: A+ VERIFIED](https://mcpshield.nodexi.org/api/badge/clean.svg)](https://presubmit.nodexi.org/?utm_campaign=gh_readme)

Catch **AI-hallucinated BibTeX references**, **stale arXiv preprints that already have published NeurIPS/ICML/ACL/CCS conference DOIs**, and **last-hour double-blind LaTeX leaks** (`\author`, `%` comments, personal GitHub links, grant IDs) before submitting to **ACL, ICML, CCS, USENIX Security, ICLR, or NeurIPS**.

- **Zero-Install Browser Split-Pane Workspace (Free up to 15 refs)**: [https://presubmit.nodexi.org](https://presubmit.nodexi.org/?utm_campaign=gh_readme)
- **Zero-Install Remote MCP Server**: `https://presubmit.nodexi.org/mcp`

## January 2027 CCF-A Submission Deadlines (SGT / UTC+8)

| Conference | Abstract Deadline | Full Paper Deadline | Desk-Reject Gate |
| :--- | :--- | :--- | :--- |
| **ACL 2027 (ARR Jan)** | — | 2027-01-05 19:59 SGT | Fake citations + double-blind GitHub/macro leaks |
| **IJCAI 2027** | 2027-01-05 19:59 SGT | 2027-01-12 19:59 SGT | Missing `.bib` keys + author metadata |
| **ACM CCS 2027 (Cycle 1)** | 2027-01-12 19:59 SGT | 2027-01-16 19:59 SGT | Strict anonymization + canonical DOI check |
| **ICML 2027** | 2027-01-15 19:59 SGT | 2027-01-23 19:59 SGT | Explicit Desk Reject policy on fabricated citations |
| **USENIX Security 2027** | 2027-01-20 19:59 SGT | 2027-01-27 19:59 SGT | Grant ID & PDF `/Author` metadata leaks |

## 1. Use as a Remote MCP Server (Claude Code / Cursor / Claude Desktop)

```json
{
  "mcpServers": {
    "presubmit-gate": {
      "type": "http",
      "url": "https://presubmit.nodexi.org/mcp"
    }
  }
}
```

## 2. Use in Overleaf Git-Bridge / GitHub Actions CI

```yaml
name: Pre-Submission Manuscript Gate
on: [push, pull_request]
jobs:
  presubmit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: nodexi-org/presubmit-gate@v1
        with:
          tex_file: main.tex
          bib_file: references.bib
```

## 3. Browser Workspace & Auto-Healed `patched.bib` Export

Paste or drag-and-drop your `.tex` and `.bib` directly at **[presubmit.nodexi.org](https://presubmit.nodexi.org/?utm_campaign=gh_readme)** to preview live Crossref + OpenAlex verification and download an auto-upgraded `patched.bib` + signed PI Pre-Submission Certificate.
