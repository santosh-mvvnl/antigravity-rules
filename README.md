# Antigravity Global Rules & Development Standards

Central repository for managing and distributing universal operational rules, behavioral guardrails, and engineering standards for Google Antigravity across all development environments and workstations under **santosh.mvvnl@gmail.com** (`santosh-mvvnl`).

---

## 🚀 Quick Setup on Any New Computer

When setting up Antigravity on a new desktop, laptop, or virtual machine, run **one** of the following commands in **PowerShell** (Windows) or **Terminal** (Linux/macOS).

### Option 1: Git Clone Method (Recommended — Enables Easy Updates)
Clones this repository directly into Antigravity's global configuration folder:

```powershell
git clone https://github.com/santosh-mvvnl/antigravity-rules.git "$HOME\.gemini\config\rules"
```

*For Linux / macOS:*
```bash
git clone https://github.com/santosh-mvvnl/antigravity-rules.git ~/.gemini/config/rules
```

---

### Option 2: Direct Single-File Download (Zero Git Dependency)
If Git is not configured or you prefer a direct file download without repository tracking, run this single PowerShell command:

```powershell
New-Item -ItemType Directory -Path "$HOME\.gemini\config\rules" -Force; Invoke-WebRequest -Uri "https://raw.githubusercontent.com/santosh-mvvnl/antigravity-rules/main/global.md" -OutFile "$HOME\.gemini\config\rules\global.md"
```

*For Linux / macOS:*
```bash
mkdir -p ~/.gemini/config/rules && curl -fsSL https://raw.githubusercontent.com/santosh-mvvnl/antigravity-rules/main/global.md -o ~/.gemini/config/rules/global.md
```

---

## 🔄 How to Pull the Latest Rules on Any Machine

Whenever you update `global.md` in this GitHub repository, update any machine with:

```powershell
cd "$HOME\.gemini\config\rules"
git pull
```

---

## 📁 Repository Structure
```text
antigravity-rules/
├── README.md        # This setup guide and reference manual
└── global.md        # The unified master rule specification (always_on)
```

---

## 📋 Summary of Enforced Standards in `global.md`

### Part 1: Universal Operational Rules
1. **Mandatory Confirmation Before Codebase Changes:**  
   The agent must ask for explicit user confirmation before creating, modifying, or deleting any file in the codebase.
2. **Automatic Git Add, Commit & Push:**  
   Immediately stages (`git add -A`), commits with a concise descriptive message, and pushes to remote whenever changes are applied.
3. **Mandatory 6-Section Structured Responses:**  
   Every response addressing user prompts or implementations must output:
   1. *Assumptions Made*
   2. *Root Cause of Issue(s)*
   3. *Corrective Measures Taken*
   4. *Commands Executed*
   5. *Important Functions, Packages, and Drivers Used*
   6. *Important Instructions for the User*
4. **Strict Zero Synthetic Data Policy (Pure Authentic Portal Data):**  
   Zero tolerance for mock, synthetic, fake, or formula-generated data across all layers, controllers, scrapers, and dashboards. 100% summary-to-list count parity must be preserved from authoritative source reports.
5. **Automatic Synchronization of Global Rules to `antigravity-rules` GitHub Repository:**  
   Whenever any rule is created, updated, or removed in `global.md`, it is immediately synchronized to the central GitHub repository (`https://github.com/santosh-mvvnl/antigravity-rules.git`) along with an updated `README.md`.

### Part 2: Global Development & Data Standards
6. **Summary Hyperlinks and Strict 1:1 Data Parity:**  
   Every numerical summary cell or KPI count must be clickable, downloading strictly that exact subset of records with 1:1 row count parity (excluding header).
7. **Contextual Dropdown Filters with Checkboxes Above Summaries (Excel AutoFilter Semantics):**  
   Dynamic multi-select dropdown filters featuring individual checkboxes immediately adjacent to each option in the list. By default, all options are checked (`value=True`) upon loading. Features a permanent top search input box with pure Microsoft Excel AutoFilter semantics: manual search selection with explicit Add-to-Filter branching (search results unchecked by default, isolating to selected search items when 'Add current selection' is unchecked, or merging with prior search results when checked), persistent pre-search base snapshot (`committed_base`) ensuring reliable multi-search accumulation, dynamic `(Select All)` checkbox when search is empty, full omni-directional & universal cross-filtering across all administrative (DISCOM, Zone, Circle, Division) and consumer attribute (Load Category, Supply Type, Connection Status) dimensions, and persistent user choice memory without push buttons inside dropdowns. Bulk selection is driven purely via master checkboxes with independent filter state isolation, reserving global reset exclusively for the dedicated "Reset All Filters" button.
8. **Indian Number Formatting:**  
   Standard `en-IN` comma grouping (`1,00,000`, `1,00,00,000`) across all user-facing displays without converting underlying numeric types.
9. **Avoid Hard-Coding & Build Generalized, Configurable Solutions:**  
   Modular, configuration-driven code with externalized settings and parameterized queries.
10. **Validation, Testing, and Regression Prevention:**  
    Mandatory 8-point checklist verifying count parity, filter consistency, boundary cases, and automated regression tests.
11. **Mandatory Working Procedure & Scope/Priority:**  
    Formal pre-modification inspection and post-implementation validation workflow across all projects.
12. **High-Performance Omnidirectional Cascading Filters on Large Datasets:**  
    Implement omnidirectional cascading filters without compromising performance on large datasets. Mandates filter architecture inspection, preserving Excel AutoFilter behaviors, server-side filtering and parameterized indexing for large datasets, independent exclusion recalculation, search debouncing, structured caching with invalidation rules, state separation & synchronization, strict 1:1 count/export parity, benchmarking on realistic scale datasets (10k to 1M records), and fixing root-cause bottlenecks.
13. **Standalone CMD Execution, Portability and Export Functionality:**  
    Every project **must mandatorily include a standalone Python script using the `_standalone.py` suffix** (e.g. `billing_analysis_standalone.py` alongside `billing_analysis.py`), created separately without overwriting original project files and kept synchronized whenever core project logic changes. Each `_standalone.py` script must be self-contained and portable for direct Windows CMD execution, validate required libraries, and **must automatically export both Summary Files and detailed List Files** (`.xlsx` preferred, `.csv` supported for large datasets) into a configurable `output` folder alongside the script (auto-created) with Indian number formatting, exact filter parity, and printed export paths/status. For **large datasets** (Rule 13.9), enforce configurable row and cell-count thresholds for `--format auto` (switching to `.csv` above e.g. `1,00,000` rows or `50,00,000` cells), use multi-threaded native DuckDB `COPY` for `.csv`/`.csv.gz` disk exports, apply tiered Excel export (styled `openpyxl` for small reports `<= 10,000` rows; low-memory `write_only=True` streaming with on-demand `IllegalCharacterError` sanitization and progress logs for large explicit `--format xlsx` exports), validate 1:1 row parity, and report elapsed export duration.
14. **DuckDB as the Mandatory Default Database for All Projects:**  
    **Mandates DuckDB** as the default database and SQL query engine across all existing and future projects unless another database is explicitly specified by the user (`CSV / Excel / Parquet → DuckDB (.duckdb / Parquet) → Python / Pandas → Streamlit Dashboard`). Prohibits substituting SQLite, Pandas-only storage, or flat-file full-table scans unless explicitly specified; uses persistent `.duckdb` / ZSTD Parquet where beneficial; reserves server databases (Oracle/PostgreSQL/MySQL) strictly for explicit user requests or pre-existing transactional systems. Also enforces **dynamic, host-aware resource sizing, disk spilling, and RAM-scaled batched execution** (Rule 14.12): compute `memory_limit`, `threads`, and `max_temp_directory_size` dynamically from actual host RAM, CPU cores, and free disk space (with env/CLI overrides), configure an explicit auto-created `temp_directory` with `enable_external_file_cache = false`, avoid unconditional `union_by_name=true` unless schemas mismatch, and pre-aggregate additive metrics (`SUM`, `COUNT`, `MIN`, `MAX`, exact `AVG` via `SUM`/`COUNT`) across RAM-scaled file batches with verified single-pass vs. batched parity.
15. **Mandatory Interactive Input Selection and Optional Parquet Cache Management for All Projects:**  
    Unified requirement covering interactive source selection and optional DuckDB Parquet cache lifecycle across dashboards, pipelines, and `_standalone.py` scripts. Requires explicit user selection/confirmation for every external folder or file (never silently auto-importing hard-coded paths; native `tkinter.filedialog` with CMD fallback and CLI flag support). Immediately after source validation in every DuckDB-based application, mandates presenting **three ordered choices**: **Option 1: Continue Without Parquet (Use Original Source Data)** *(first & default-highlighted, never auto-selected)*, **Option 2: Build / Refresh Parquet Files** (DuckDB ZSTD/Snappy conversion with atomic temp-file replacement and incremental refresh), and **Option 3: Use Existing Parquet Files** (manifest-validated against `(path, size, mtime)` and optional SHA-256; never silently falling back to Option 1). Enforces placing the `Parquet/` folder inside the same parent directory as the original source data (without touching source files), session-consistent DuckDB data source, `--no-cache` / `--build-cache` / `--use-cache` CLI flags, separate Cancel action, audit/storage transparency, and main-project/`_standalone.py` parity.
