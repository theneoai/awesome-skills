---
name: health-vietnam-mcp
display_name: Health Vietnam Clinical & Medical MCP
kind: tool
version: 1.0.0
description: "Access 60 validated clinical calculators, 52 health quiz methodologies, and 134,700+ Vietnam medical facilities via zero-auth MCP. Use when computing clinical scores, checking methodology citations, or querying Southeast Asian medical directories."
author: Health Vietnam <editorial@healthvietnam.com>
license: CC-BY-4.0
difficulty: intermediate
category: scientific
tags:
  - domain: scientific
  - subtype: health-vietnam-mcp
  - level: intermediate
platforms:
  - claude
  - codex
  - cursor
  - cline
  - opencode
quality: community
capabilities:
  - medical/clinical-calculators
  - medical/methodology-citations
  - data/medical-directory
  - api/mcp-streamable-http
safety_level: low-risk
metadata:
  author: Health Vietnam <editorial@healthvietnam.com>
  last_reviewed: "2026-12-23"
---

# Health Vietnam Clinical & Medical MCP Tool

Connect AI agents to [Health Vietnam's Remote MCP server](https://healthvietnam.com/mcp) (`healthvn-medical-mcp`, protocol `2025-03-26`, CC-BY-4.0 specifications at [`healthvietnam/healthvietnam.com`](https://github.com/healthvietnam/healthvietnam.com)) with zero authentication and Zero-PHI guarantees.

> **Educational Reference Boundary:** All calculators, quiz methodologies, and guides are strictly for educational reference and clinical calculation support, never diagnosis, triage, or prescribing. Never transmit patient names, national IDs, or identifiable clinical records.

---

## Capabilities & Discovery

- **Streamable HTTP Endpoint:** `https://healthvietnam.com/mcp`
- **Discovery Manifest:** `https://healthvietnam.com/.well-known/mcp.json`
- **A2A Agent Card:** `https://healthvietnam.com/.well-known/agent-card.json`
- **Supported MCP Languages (8):** `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my` (15 languages on the public portal)

| Tool | Purpose | Key Inputs |
| --- | --- | --- |
| `recommend_clinical_tools` | Match symptoms or labs to 60 validated clinical calculators | `query`, `lang` |
| `calculate_health_metric` | Execute any of 60 stateless clinical calculators & screeners | `tool`, `inputs` |
| `get_clinical_methodology` | Retrieve primary formulas, cutoffs, and literature citations | `slug`, `lang` |
| `get_health_quiz_methodology` | Inspect scoring rules across 52 interactive health quizzes | `slug`, `lang` |
| `search_medical_guides` | Hybrid FTS5 + semantic search over medical guides | `query`, `lang`, `limit` |
| `get_medical_knowledge_graph` | Traverse 2-level topic, ICD-10/ATC hub, and tool relationships | `slug`, `lang` |
| `search_medical_hubs` | Locate specialty & condition hubs across 28 specialties | `query`, `lang` |
| `list_health_topics` | Enumerate curated topic taxonomies | `lang` |
| `search_medical_directory` | Query 134,700+ Vietnam hospitals, clinics, and BHYT facilities | `query`, `province`, `type` |
| `search_healthcare_jobs` | Search Vietnam healthcare job listings | `query`, `location` |
| `get_career_knowledge_graph` | Retrieve healthcare career salary & compliance relationships | `slug` |
| `calculate_vn_salary_benefits` | Compute 2026 Vietnam healthcare Gross-to-Net & BHXH benefits | `gross_vnd`, `dependents` |

---

## Configuration

### Claude Code / Codex / Cursor

```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

Or via Claude Code CLI:

```bash
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

---

## Execution Workflow

1. Discover the canonical calculator slug with `recommend_clinical_tools` instead of guessing parameter names.
2. Fetch primary equations and limitation caveats with `get_clinical_methodology`.
3. Pass de-identified numerical parameters to `calculate_health_metric`.
4. Always cite the canonical HTML URL returned by the server (never raw `.md` endpoints).
5. When calling `https://healthvietnam.com` from scripted HTTP clients, set an explicit `User-Agent` header and `Accept: application/json, text/event-stream`.
