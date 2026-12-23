[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **Jahseh** · Program: Cohort 2 (Legacy 2026-02) (`JUL-43`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Corporate Litigation & Arbitration Risk Tracker Skill

A corporate event-risk research skill designed to collect, structure, and assess litigation, arbitration, criminal proceedings, and regulatory enforcement actions involving global listed companies. Emphasizes strict source traceability, structured JSON schemas, and financial materiality frameworks.

## Key Highlights

- Structured legal-event schemas and Panda candidate schemas (`references/output_schema.json`, `panda_candidate_schema.json`).
- Formal materiality and risk-assessment framework (`references/risk_framework.md`, `legal_sources.md`, `analysis-guide.md`).
- Includes worked case-study examples (`examples/nvidia_example.md`, `tesla_example.md`, `pharma_patent_example.md`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `agents/`
- `examples/`
- `references/`
- `scripts/`
- `tests/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Public court dockets, exchange disclosures, regulatory enforcement notices, and optional PandaData corporate announcements (`references/legal_sources.md`).
- **Assumptions**: Public filings and official court/regulator notices represent authoritative event status as of the citation date.
- **Parameters**: Claim-amount materiality ratios, jurisdiction filters, case-stage weights, and time-window boundaries defined in `references/risk_framework.md`.
- **Limitations**: Coverage depends on public disclosure completeness; confidential arbitrations or unannounced investigations cannot be detected.
- **Risk Boundary**: For quantitative event-risk research and due diligence only; does not constitute legal advice or investment advice.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **Jahseh** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
