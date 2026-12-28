# Architecture — `oceanradar`

**`oceanradar`** (`v1.0.2`, `Apache-2.0`, `requires-python = ">=3.10"`, `dependencies = []`) spots **`<2%` high-severity churn outliers** and **Red-Ocean feature crowding** before aggregate metrics hide them. It combines an **ERRC canvas** (`Eliminate-Reduce-Raise-Create`), a **Shoshin scanner**, and a **Luhmann signal radar**, packaged with dual CLI aliases (`oceanradar`, `blue-ocean-org-radar`) and Stdio MCP servers (`oceanradar-mcp`, `blue-ocean-org-radar-mcp`).

## Dual-Plane System Topology

```text
+------------------------------------------------------------------------------+
|                       Client & Agent Entrypoints                             |
|   CLI: oceanradar | blue-ocean-org-radar (oceanradar.cli:main)               |
|   MCP: oceanradar-mcp | blue-ocean-org-radar-mcp (oceanradar.mcp_server:main)|
+--------------------------------------+---------------------------------------+
                                       |
                                       v
+------------------------------------------------------------------------------+
|                  Python Strategy Plane (src/oceanradar/)                     |
|   ERRC Canvas              — Eliminate / Reduce / Raise / Create scoring     |
|   Shoshin Scanner          — beginner-mind blind-spot & crowding detection   |
|   Luhmann Signal Radar     — weak-signal & <2% high-severity outlier triage  |
|   Zero-Dependency Engine   — pure Python stdlib, deterministic outputs       |
+--------------------+----------------------------------+----------------------+
                     |                                  |
                     v                                  v
+------------------------------------+  +--------------------------------------+
|   Factor & Signal Snapshots        |  |   Structured Radar & ERRC Report     |
|   Competitor feature curves        |  |   Highlights Red-Ocean crowding &    |
|   Low-frequency high-severity tail |  |   differentiated Blue-Ocean space    |
+--------------------+---------------+  +------------------+-------------------+
                     |                                     |
                     +------------------+------------------+
                                        v
+------------------------------------------------------------------------------+
|             Actionable Positioning & Outlier Alert Output (CLI / MCP)        |
|   Zero cloud egress | No enterprise CI SaaS or whiteboard subscription       |
+------------------------------------------------------------------------------+
```

## Core Subsystems

### 1. ERRC Canvas (`Eliminate–Reduce–Raise–Create`)
- Evaluates competing product factors across the four Blue Ocean quadrants to expose Red-Ocean feature parity and high-leverage differentiation opportunities.

### 2. Shoshin Scanner
- Systematically questions inherited category assumptions ("beginner's mind") so teams notice stale competing factors before over-investing in crowded parity features.

### 3. Luhmann Signal Radar (`<2%` Churn Outlier Triage)
- Surfaces low-frequency (`<2%`) high-severity churn outliers and weak signals that aggregate averages silently mask.

### 4. Dual CLI & Stdio MCP Entrypoints
- CLI aliases: `oceanradar` and `blue-ocean-org-radar` (`oceanradar.cli:main`).
- MCP aliases: `oceanradar-mcp` and `blue-ocean-org-radar-mcp` (`oceanradar.mcp_server:main`).
- Ships with `dependencies = []` (`requires-python = ">=3.10"`) and `py.typed`.

## Key Source Modules & Symbols

| Module / Path | Primary Responsibility | Key Symbols / Contracts |
| :--- | :--- | :--- |
| `src/oceanradar/` | ERRC canvas, Shoshin scanner & Luhmann radar | Pure Python stdlib |
| `src/oceanradar/cli.py` | CLI entrypoint | `oceanradar.cli:main` (`oceanradar`, `blue-ocean-org-radar`) |
| `src/oceanradar/mcp_server.py` | Stdio MCP server entrypoint | `oceanradar.mcp_server:main` (`oceanradar-mcp`, `blue-ocean-org-radar-mcp`) |
| `src/oceanradar/py.typed` | PEP 561 typing marker | `mypy` (`python_version = "3.10"`) |
| `tests/` | Unit & property test suites | `pytest -W error`, `hypothesis>=6.100.0` |

## AIAG-VDA FMEA Failure Mode Matrix

| Failure Mode | Potential Effect | Severity | Occurrence | Detection | Mitigation |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Aggregate metrics hide `<2%` churn tail | Silent high-value account loss | High | High | High | Luhmann weak-signal outlier radar |
| Red-Ocean feature crowding unchecked | Commodity pricing pressure | High | Medium | High | ERRC canvas parity scoring |
| Blind adherence to category norms | Missed disruption opportunity | Medium | Medium | Medium | Shoshin assumption scanner |
| Expecting automated web scraping | Missing live competitor pricing diffs | Medium | Low | High | Pair with `Crayon` or `Kompyte` for web surveillance |
| Expecting visual whiteboard editor | No drag-and-drop canvas UI | Low | Low | High | Pair with `Excalidraw` or `Penpot` |
| Non-deterministic ranking ties | Noisy diff outputs in CI | Low | Low | High | Deterministic sorting in stdlib output |
| Warning regressions in tests | Silent Python deprecation break | Low | Low | High | `pytest` with `addopts = "-W error"` |
| Sensitive strategy doc leakage | Exposure of internal positioning | High | Low | High | Offline local execution with zero cloud egress |

## Verification & Quality Gates

- **Tests:** `pytest` (`testpaths = ["tests"]`, `python_files = ["test_*.py"]`, `addopts = "-W error"`, `pythonpath = ["src"]`, `hypothesis>=6.100.0`).
- **Static Checks:** `ruff` (`line-length = 100`, `target-version = "py310"`), `mypy` (`python_version = "3.10"`, `warn_return_any = true`).
- **License Files:** `LICENSE`, `NOTICE`, `LICENSE-COMMERCIAL.md` (`Apache-2.0`).

## Operational & Scope Boundaries

- `oceanradar` is a **local-first, zero-dependency strategic positioning and weak-signal outlier engine**.
- It does **not** perform automated web scraping or CRM battlecard distribution (pair with `Klue`, `Crayon`, or `Kompyte`) or provide collaborative visual whiteboarding (pair with `Excalidraw` / `Online Wardley Maps`).

## Appendix: Package Metadata

- **Version:** `1.0.2` (`Development Status :: 4 - Beta`).
- **Python Support:** `3.10`, `3.11`, `3.12`, `3.13` (`dependencies = []`).
- **Homepage:** `https://skupriienko.github.io/`.
- **Repository:** `https://github.com/skupriienko/oceanradar`.
- **Interactive Lab:** `https://skupriienko.github.io/#ai-lab`.
- **Issue Tracker:** `https://github.com/skupriienko/oceanradar/issues`.
- **CLI Aliases:** `oceanradar`, `blue-ocean-org-radar`.
- **MCP Aliases:** `oceanradar-mcp`, `blue-ocean-org-radar-mcp`.
- **Build Backend:** `setuptools>=75.0.0`.
- **Typing Marker:** `oceanradar = ["py.typed"]`.
- **Zero Egress:** Processes internal strategy and churn snapshots offline.
- **Topic Classification:** `Software Development :: Quality Assurance`.
- **ERRC Scope:** Eliminate, Reduce, Raise, Create factor evaluation.
- **Shoshin Scope:** Questions inherited category assumptions.
- **Luhmann Scope:** Surfaces `<2%` high-severity churn outliers.
- **Maintainer:** Serhii Kupriienko (`@skupriienko`).
- **Documentation Sync:** Keep `README.md` matrix aligned with `docs/COMPETITIVE_RESEARCH.md`.
- **Review Cadence:** Re-evaluate Wardley/Blue Ocean tooling on release.
- **License Note:** `Apache-2.0` with `NOTICE` and `LICENSE-COMMERCIAL.md`.
- **Strategy Pair:** Combine with `Online Wardley Maps` for value-chain evolution views.
- **CI Integration:** Deterministic exit codes flag crowding or outlier alerts.
- **Python Support:** `3.10`, `3.11`, `3.12`, and `3.13`.

