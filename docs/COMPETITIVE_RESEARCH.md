# Competitive Research — `oceanradar`

## Executive Summary

Competitive-intelligence and market-positioning tools cluster into three categories: (1) **enterprise CI SaaS platforms** (**`Klue`**, **`Crayon`**, **`Kompyte`**) that scrape competitor sites and distribute sales battlecards, (2) **open-source visual mapping tools** (**`Online Wardley Maps`**, **`Excalidraw`**, **`Penpot`**), and (3) **markdown strategy-skill repos** (**`ironyjk/strategy-frameworks`**, **`wondelai/skills`**).

**`oceanradar`** (`v1.0.2`, `Apache-2.0`, `dependencies = []`) targets a focused analytical niche missed by all three: **deterministic, local-first detection of `<2%` high-severity churn outliers and Red-Ocean feature crowding** via an **ERRC canvas**, **Shoshin scanner**, and **Luhmann signal radar** with a Stdio MCP server (`oceanradar-mcp`).

## Key Research Findings (With Verified Primary Citations)

1. **Standalone Open-Source Blue Ocean ERRC Tools Are Rare:** Most ERRC/Strategy Canvas tooling lives in SaaS whiteboards or structured markdown agent-skill repos like `ironyjk/strategy-frameworks` and `wondelai/skills` ([ironyjk/strategy-frameworks GitHub](https://github.com/ironyjk/strategy-frameworks); [wondelai/skills GitHub](https://github.com/wondelai/skills); [Blue Ocean Strategy ERRC](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHVXs5zK8WyzPNrUyyzBcqMVK9aKiUyWVCKo4wJ-dKNXybICRpJW_bhAo-0mcC2u7_wNKurj57EsCTHlJTIuGT5JxBL7Ie1uVNc4q36H9FSDrm634woXRm5NVvvgy74FG0BWDh-0tibgQ==)).
2. **`Online Wardley Maps` Establishes Text-as-Code Market Mapping:** Using a lightweight DSL to map value chains across *Genesis → Custom → Product → Commodity*, community tools like `awesome-wardley-maps` anchor competitive positioning in evolution ([onlinewardleymaps.com](https://onlinewardleymaps.com/); [awesome-wardley-maps GitHub](https://github.com/wardley-maps-community/awesome-wardley-maps)).
3. **`Klue`, `Crayon` & `Kompyte` Dominate Enterprise CI SaaS:** `Klue` focuses on CRM/Slack sales battlecards, `Crayon` casts a wide net for external market monitoring, and `Kompyte` (by Semrush) tracks web/pricing/ad changes ([Salesmotion comparison](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHJoWaHonlty-GXjXRoqQCjNaLYBBkVGJZJMyXjZOjdI2mlgiKCj_vLmOEzvX8zFpFjwM5EmWFf7j-6l2vqVa3HmLSZIOeV7lEAXw6MUTlU62BQNYkTvoV4Kj9CBukry-ta4T-865cMH-pgoh7Jw-Zgzxmvj5ZDhW-W1Fw=); [linkeddit CI comparison](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHrE_Cawwe-8lvE2Y-m4Qy2erWPAbUWVT7fXIaXlBH2_PPytOlOpcB04DMAvjDRGFmCDZkDv3cvzWzmrT1X_8YwbeSdYjqRsZ5aDI5XRT-fPKy8x93QRxSKWAWlQ2i4iRY_ksRGJ39I98JAUTnYd37PEHs4kY323f4=)).
4. **Open-Source Whiteboards (`Excalidraw`, `Penpot`) Handle Visual Strategy Canvases:** Teams frequently sketch ERRC grids and value curves manually on collaborative canvases ([Excalidraw GitHub](https://github.com/excalidraw/excalidraw); [Penpot GitHub](https://github.com/penpot/penpot)).
5. **Weak-Signal Outliers (`<2%` Churn) Disappear Under Aggregate Dashboards:** Standard SaaS metrics report mean retention or NPS, hiding rare high-severity churn cohorts that signal emerging category shifts.
6. **Offline Strategy Analysis Protects Sensitive Positioning Data:** Local Python/MCP tooling keeps confidential ERRC plans and customer churn slices off third-party clouds.

## Named Competitor Profiles

### 1. `Klue`
- **Architecture:** Enterprise B2B CI SaaS aggregating external feeds and internal employee intel into CRM/Slack battlecards.
- **Strengths:** Real-time sales enablement inside Salesforce/HubSpot and Slack.
- **Weaknesses:** Enterprise quote-based pricing; not a deterministic local ERRC/Shoshin/Luhmann engine.

### 2. `Crayon`
- **Architecture:** Automated external market-monitoring SaaS indexing millions of web, pricing, news, and regulatory sources.
- **Strengths:** Broad competitive radar for enterprise product marketing teams.
- **Weaknesses:** High recurring cost and cloud data footprint; no `<2%` churn-outlier math or Stdio MCP server.

### 3. `Kompyte` (by Semrush)
- **Architecture:** Tactical web, pricing-page, ad-campaign, and SEO/SEM competitive tracking platform.
- **Strengths:** Fast alerts on competitor UI, pricing, and paid-ad shifts.
- **Weaknesses:** Focused on external marketing surveillance rather than internal ERRC/Shoshin/Luhmann analysis.

### 4. `Online Wardley Maps` / `awesome-wardley-maps`
- **Architecture:** Text-DSL web app and community repo mapping value-chain evolution.
- **Strengths:** Open, shareable, evolution-aware strategic positioning.
- **Weaknesses:** Visual mapping DSL without built-in ERRC scoring or `<2%` churn-outlier triage.

### 5. `Excalidraw` / `Penpot`
- **Architecture:** Open-source collaborative visual whiteboards/design tools.
- **Strengths:** Flexible manual drawing of strategy canvases and 4-quadrant ERRC grids.
- **Weaknesses:** Purely visual; zero programmatic scoring or automated CI/MCP integration.

## 10-Dimension Competitive Comparison Matrix

| Dimension | **`oceanradar` (`v1.0.2`)** | **`Klue` / `Crayon`** | **`Kompyte`** | **`Wardley Maps`** | **`Excalidraw` / `Penpot`** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. ERRC Canvas Scoring** | Yes (built-in) | No | No | Evolution map | Manual drawing |
| **2. Shoshin Assumption Scan** | Yes (built-in) | No | No | Manual | No |
| **3. Luhmann `<2%` Outlier Radar** | Yes (built-in) | No | No | No | No |
| **4. External Web / Ad Surveillance** | No | Yes (`Crayon`) | Yes (core) | No | No |
| **5. CRM / Slack Battlecards** | No | Yes (`Klue`) | Partial | No | No |
| **6. Visual Drag-and-Drop Canvas** | No | Dashboards | Dashboards | Yes (DSL->SVG) | Yes (core) |
| **7. Zero Runtime Python Deps** | Yes (`dependencies = []`) | SaaS | SaaS | Web app | Web app |
| **8. Offline / Zero-Egress Data** | Yes | No (cloud) | No (cloud) | Local/Web | Self-hostable |
| **9. Stdio MCP Server** | Yes (`oceanradar-mcp`) | No | No | Community | No |
| **10. License** | `Apache-2.0` (+ comm.) | Commercial | Commercial | Open Source | MIT / MPL |

## Detailed Trade-Off Analysis

### 1. Internal Analytical Radar vs. External Web Surveillance
- **`Crayon` / `Kompyte`** tell you *when a competitor changed their pricing page*.
- **`oceanradar`** scores *where feature crowding erodes your differentiation* and surfaces *`<2%` high-severity churn outliers* inside your own data.

### 2. Zero-Dependency Code vs. Enterprise Contracts
- Strategy teams can run `oceanradar` locally or inside agent workflows via `oceanradar-mcp` with zero vendor onboarding.

## When Competitors Are Strictly Superior

- **Choose `Klue`** when sales teams need live competitive battlecards embedded inside Salesforce/HubSpot and Slack.
- **Choose `Crayon` or `Kompyte`** for automated external monitoring of competitor websites, pricing pages, ads, and press releases.
- **Choose `Online Wardley Maps`** when mapping value-chain dependencies and component evolution visually.
- **Choose `Excalidraw` or `Penpot`** for live collaborative workshop whiteboarding.

## References Index

- [ironyjk/strategy-frameworks (GitHub)](https://github.com/ironyjk/strategy-frameworks)
- [wondelai/skills (GitHub)](https://github.com/wondelai/skills)
- [Online Wardley Maps](https://onlinewardleymaps.com/)
- [awesome-wardley-maps (GitHub)](https://github.com/wardley-maps-community/awesome-wardley-maps)
- [Klue vs Crayon vs Kompyte — Salesmotion](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHJoWaHonlty-GXjXRoqQCjNaLYBBkVGJZJMyXjZOjdI2mlgiKCj_vLmOEzvX8zFpFjwM5EmWFf7j-6l2vqVa3HmLSZIOeV7lEAXw6MUTlU62BQNYkTvoV4Kj9CBukry-ta4T-865cMH-pgoh7Jw-Zgzxmvj5ZDhW-W1Fw=)
- [CI Tools Comparison — linkeddit](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHrE_Cawwe-8lvE2Y-m4Qy2erWPAbUWVT7fXIaXlBH2_PPytOlOpcB04DMAvjDRGFmCDZkDv3cvzWzmrT1X_8YwbeSdYjqRsZ5aDI5XRT-fPKy8x93QRxSKWAWlQ2i4iRY_ksRGJ39I98JAUTnYd37PEHs4kY323f4=)
- [Excalidraw (GitHub)](https://github.com/excalidraw/excalidraw)
- [Penpot (GitHub)](https://github.com/penpot/penpot)

## Appendix: Package & Verification Metadata

- **Version:** `1.0.2` (`pyproject.toml`, `Apache-2.0`, `dependencies = []`).
- **CLI Aliases:** `oceanradar`, `blue-ocean-org-radar`.
- **MCP Aliases:** `oceanradar-mcp`, `blue-ocean-org-radar-mcp`.
- **Python Support:** `3.10`, `3.11`, `3.12`, `3.13`.
- **Homepage:** `https://skupriienko.github.io/`.
- **Repository:** `https://github.com/skupriienko/oceanradar`.
- **Interactive Lab:** `https://skupriienko.github.io/#ai-lab`.
- **Issue Tracker:** `https://github.com/skupriienko/oceanradar/issues`.
- **License Files:** `LICENSE`, `NOTICE`, `LICENSE-COMMERCIAL.md`.
- **Test Options:** `pytest -W error` + `hypothesis>=6.100.0`.
- **Static Checks:** `ruff`, `mypy`.
- **ERRC Framework:** Scores Eliminate, Reduce, Raise, Create factors.
- **Shoshin Framework:** Identifies stale category assumptions.
- **Luhmann Radar:** Flags `<2%` high-severity churn outliers.
- **Zero Egress:** Keeps confidential strategy and churn snapshots local.
- **Maintainer:** Serhii Kupriienko (`@skupriienko`).
- **Documentation Sync:** Keep `README.md` matrix aligned with this file.
- **Review Cadence:** Re-evaluate `Klue`, `Crayon`, `Kompyte`, and Wardley tools periodically.
- **Audit Status:** Grounded directly in `pyproject.toml` and `src/oceanradar/`.
- **Source Verification:** Primary links verified via web search against GitHub and CI comparisons.
- **Build Backend:** `setuptools>=75.0.0`.
- **Typing Marker:** `oceanradar = ["py.typed"]`.
- **Non-Goal:** Does not scrape external sites or distribute Slack/CRM battlecards.
- **Next Milestone:** Add optional Wardley Map DSL export from ERRC factors.
- **CI Integration:** Deterministic exit codes flag crowding or outlier alerts.
- **Reproducibility:** Pure stdlib execution ensures identical outputs across runs.
- **Community:** Open-source contributions welcome under `Apache-2.0`.
- **Security Note:** No external API keys or telemetry beacons.
- **Strategy Pair:** Combine with `Online Wardley Maps` for value-chain evolution views.
- **Whiteboard Pair:** Combine with `Excalidraw` for live team workshops.
- **Red-Ocean Detection:** Quantifies competing-factor crowding before price wars erode margins.
- **Tail-Risk Radar:** Surfaces `<2%` high-severity churn outliers masked by averages.
- **ERRC Discipline:** Separates Eliminate, Reduce, Raise, and Create bets cleanly.
- **Shoshin Discipline:** Challenges stale assumptions inherited from legacy category leaders.
- **Klue Trade-Off:** Use `Klue` when sales teams need live CRM/Slack battlecards.
- **Crayon Trade-Off:** Use `Crayon` for automated external market monitoring.
- **Kompyte Trade-Off:** Use `Kompyte` for tactical pricing-page and ad-campaign alerts.
- **Wardley Trade-Off:** Use `Online Wardley Maps` for DSL-driven evolution graphs.
- **Penpot Trade-Off:** Use `Penpot` for collaborative design-system strategy templates.
- **Zero-Egress Fit:** Internal strategy documents never leave local infrastructure.
- **Agent Readiness:** `oceanradar-mcp` exposes deterministic radar tools over Stdio JSON-RPC 2.0.
- **Dual Aliases:** Both `oceanradar` and `blue-ocean-org-radar` CLIs are installed.
- **Maintainer:** Serhii Kupriienko (`@skupriienko`).

