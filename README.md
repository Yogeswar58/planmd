# MCP Unified Architecture: Connecting the MetaSensing Product Portfolio

## The Vision

MCP becomes the **universal interface layer** that connects your three products — **MetaSpectraBot**, **Vision Bot**, and **Autonomous Experiments** — into a seamless workflow:

1. **Control sensor software** (desktop/browser) via MCP Host → take scans, save files
2. **Analyze data** → use existing 57+ analysis tools in MetaSpectraBot
3. **Organize results** → write to Excel, PPT, structured reports

---

## Current State: Three Siloed Systems

```mermaid
graph TB
    subgraph MetaSpectraBot["MetaSpectraBot (Web App)"]
        UI[Frontend UI]
        BE[FastAPI Backend]
        ORC[Orchestrator + 39 Agents]
        UTILS["57 Analysis Utilities"]
    end

    subgraph HostMCP["Host MCP (Desktop)"]
        HC[Host Controller]
        PW["Playwright + UI Automation"]
        CLAUDE[Claude LLM]
    end

    subgraph Vendor["Sensor Vendor Software"]
        VS_DESK["Desktop App (e.g., WiRE, OPUS)"]
        VS_WEB["Browser App"]
    end

    UI --> BE --> ORC --> UTILS
    BE -.->|"WebSocket"| HC --> PW
    PW -.->|"Clicks/Types"| VS_DESK
    PW -.->|"Playwright"| VS_WEB

    style MetaSpectraBot fill:#1a1a2e,stroke:#16213e,color:#e0e0e0
    style HostMCP fill:#0f3460,stroke:#16213e,color:#e0e0e0
    style Vendor fill:#533483,stroke:#16213e,color:#e0e0e0
```

**Current problems:**
- Host MCP and MetaSpectraBot are separate — no automated handoff from scan to analysis
- Manual file upload step after saving from sensor software
- No automated report generation from analysis results
- Third parties can't build on your capabilities

---

## Target Architecture: MCP as the Glue

```mermaid
graph TB
    subgraph Clients["MCP Clients"]
        APP["MetaSensing App"]
        CLAUDE_D["Claude Desktop"]
        API["Customer API / SDK"]
        JUPYTER["Jupyter Notebooks"]
    end

    subgraph Gateway["MCP Gateway"]
        ROUTER["Auth + Rate Limiting + Routing"]
    end

    subgraph Servers["MCP Servers"]
        subgraph HostServer["🖥️ Host MCP Server (Existing)"]
            H_SCAN["automate_scan<br/>(controls vendor software)"]
            H_SAVE["save_file<br/>(grab file from software)"]
            H_CLICK["click / type / navigate"]
        end

        subgraph AnalysisServer["📊 Analysis MCP Server"]
            A_SMOOTH["smooth_spectrum"]
            A_PEAKS["identify_peaks"]
            A_PCA["run_pca"]
            A_MORE["... 50+ tools"]
        end

        subgraph OutputServer["📝 Output MCP Server"]
            O_EXCEL["write_excel"]
            O_PPT["create_presentation"]
            O_REPORT["generate_pdf_report"]
        end

        subgraph DataServer["💾 Data MCP Server"]
            D_UPLOAD["upload_data"]
            D_FETCH["fetch_data"]
            D_LIST["list_datasets"]
        end
    end

    Clients --> Gateway --> Servers

    style HostServer fill:#0f3460,stroke:#16213e,color:#e0e0e0
    style AnalysisServer fill:#533483,stroke:#16213e,color:#e0e0e0
    style OutputServer fill:#1a8c5e,stroke:#16213e,color:#e0e0e0
    style DataServer fill:#d4a017,stroke:#16213e,color:#e0e0e0
```

---

## The Key Workflow: Scan → Analyze → Report

```mermaid
sequenceDiagram
    participant User
    participant LLM as LLM (Claude / GPT-4)
    participant Host as 🖥️ Host MCP<br/>(UI Automation)
    participant Sensor as Vendor Software<br/>(Desktop/Browser)
    participant Data as 💾 Data MCP
    participant Analysis as 📊 Analysis MCP
    participant Output as 📝 Output MCP

    User->>LLM: "Take 3 scans, analyze them, make an Excel report"

    rect rgb(15, 52, 96)
        Note over Host,Sensor: Phase 3 — Sensor Workflow
        LLM->>Host: open_application("WiRE Raman Software")
        Host->>Sensor: Launches app via UI automation
        
        loop 3 scans
            LLM->>Host: click("Scan Button")
            Host->>Sensor: Takes scan
            Sensor-->>Host: Scan complete
            LLM->>Host: click("Save As") → type(filename) → click("Save")
            Host-->>LLM: {saved: "scan_001.csv", path: "C:/Scans/..."}
        end
    end

    rect rgb(83, 52, 131)
        Note over Data,Analysis: Phase 1+2 — Analyze
        LLM->>Data: upload_data(files=["scan_001.csv", "scan_002.csv", "scan_003.csv"])
        Data-->>LLM: {dataset_id: "ds_abc123"}

        LLM->>Analysis: smooth_spectrum(dataset_id)
        Analysis-->>LLM: {plot_url, summary}

        LLM->>Analysis: identify_peaks(dataset_id)
        Analysis-->>LLM: {peaks: [...], plot_url}

        LLM->>Analysis: compare_spectra(dataset_id, normalize=true)
        Analysis-->>LLM: {comparison_plot_url}
    end

    rect rgb(26, 140, 94)
        Note over Output: Phase 2 — Report
        LLM->>Output: write_excel(peaks, plots, comparison)
        Output-->>LLM: {download_url: "report.xlsx"}
    end

    LLM->>User: "Done! 3 scans analyzed. Download report ↓"
```

---

## Phased Implementation

### Phase 1: Analysis MCP Server (Weeks To be estimated)
> Expose existing 57 analysis utilities as MCP tools — **zero rewrite of analysis code**

| Tool | Wraps | Priority |
|:-----|:------|:---------|
| `smooth_spectrum` | [smoothening_data_util.py](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/helper_functions/smoothening_data_util.py) | P0 |
| [remove_baseline](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/Agents/base_line_removal_agent.py#285-311) | [baseline_removal_utils.py](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/helper_functions/baseline_removal_utils.py) | P0 |
| [identify_peaks](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/Agents/peak_area_identifyier_agent.py#275-298) | Peak detection in [plot_utils.py](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/helper_functions/plot_utils.py) | P0 |
| [plot_spectrum](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/Agents/plot_agent.py#63-242) | [plot_graph.py](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/helper_functions/plot_graph.py) | P0 |
| [compare_spectra](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/helper_functions/spectra_comparison_utils.py#775-940) | [spectra_comparison_utils.py](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/helper_functions/spectra_comparison_utils.py) | P0 |
| `run_pca` | [PCA_analysis_utils.py](file:///c:/Users/yoges/OneDrive/Desktop/local-fastapi/MetaSensing-backend-1.0/app/ML/chat_bot/helper_functions/PCA_analysis_utils.py) | P1 |
| `run_svm`, `run_knn` | Classification utils | P1 |
| `run_nmf`, `run_mcr` | Decomposition utils | P1 |
| `run_umap`, `run_tsne` | Dimensionality reduction | P2 |
| `run_anova`, `run_t_test` | Statistical tests | P2 |

**Pattern:** Each MCP tool is a thin wrapper:
```python
@mcp_server.tool("smooth_spectrum")
async def smooth_spectrum(user_id, conversation_id, method="savgol", ...):
    data = await fetch_latest_spectrum_data(user_id, conversation_id)
    result = smooth_data(data, method, ...)  # existing utility — unchanged!
    url = await upload_plot_to_s3(result.plot, ...)
    return {"status": "success", "plot_url": url, "summary": result.narrative}
```

---

### Phase 2: Data + Output MCP Servers (Weeks To be estimated)
> Upload/fetch data + write results to Excel, PPT, PDF

**Data MCP:**
| Tool | Description |
|:-----|:------------|
| `upload_data` | Upload CSV/Excel spectrum files (or receive from Host MCP) |
| `fetch_data` | Get latest or specific dataset |
| `list_datasets` | List all datasets for user/thread |

**Output MCP:**
| Tool | Description |
|:-----|:------------|
| `write_excel` | Write analysis results to Excel with embedded plots |
| `create_presentation` | Generate PPT slides with plots + summaries |
| `generate_pdf_report` | Full analysis report PDF |
| `export_csv` | Export processed data as CSV |

**Example — Excel output:**
```python
@mcp_server.tool("write_excel")
async def write_excel(
    user_id, conversation_id,
    sheet_name="Analysis Results",
    data=None,            # {column: [values]}
    include_plots=True,   # embed plot images
    template="standard",  # standard | detailed | comparison
):
    wb = create_workbook(template)
    # ... populate with data + plots using openpyxl
    url = await upload_to_s3(wb, ...)
    return {"download_url": url, "filename": f"{sheet_name}.xlsx"}
```

---

### Phase 3: Sensor Workflow via Host MCP (Weeks To be estimated)
> **Key insight:** The Host MCP already does UI automation. We just need to add **workflow recipes** for common sensor software.

This is NOT building new hardware integration. It's creating **pre-built automation sequences** that the LLM can execute through the existing Host MCP tools:

#### Sensor Software Recipes

| Recipe | Software | What Host MCP Does |
|:-------|:---------|:-------------------|
| `raman_scan_wire` | WiRE (Renishaw) | Open → Set params → Scan → Save → Return file path |
| `ftir_scan_opus` | OPUS (Bruker) | Open → Configure → Measure → Export → Return file |
| `uv_vis_scan` | UV-Vis software | Navigate → Set wavelength range → Scan → Save |
| `generic_scan` | Any software | User describes UI → LLM figures out the clicks |

#### What's New (vs Current Host MCP)

| Existing | New in Phase 3 |
|:---------|:---------------|
| Host MCP takes one-off commands | **Chained workflow:** scan → save → auto-upload to Data MCP |
| Manual file handling after scan | **Auto-handoff:** saved file → `upload_data()` → ready for analysis |
| No scan-aware prompting | **Sensor-aware context:** LLM knows about common Raman/FTIR software UIs |

#### The Glue: File Handoff

```python
# After Host MCP saves a file from the sensor software...
@mcp_server.tool("scan_and_upload")
async def scan_and_upload(
    user_id, conversation_id,
    software: str,        # "wire", "opus", "generic"
    scan_params: dict,    # {exposure: 5000, laser_power: 50, ...}
    save_path: str = None,
):
    # 1. Host MCP automates the sensor software
    file_path = await host_mcp.execute_scan_recipe(software, scan_params)
    
    # 2. Host MCP reads the saved file
    file_content = await host_mcp.read_file(file_path)
    
    # 3. Auto-upload to Data MCP
    dataset_id = await data_mcp.upload_data(
        user_id, conversation_id, file_content, source="sensor_scan"
    )
    
    return {"dataset_id": dataset_id, "file_name": file_path, "status": "ready_for_analysis"}
```

> [!WARNING]
> **Safety for autonomous experiments:** Add confirmation prompts and max-scan limits. A runaway LLM loop operating sensor hardware could be costly. Consider a `max_scans_per_session` config.

---

### Phase 4: Vision MCP + Gateway + Public API (Weeks To be estimated)

**Vision MCP** — wrap existing CNN/material ID:
| Tool | Description |
|:-----|:------------|
| `classify_material` | CNN-based material identification |
| `compare_to_library` | Match spectrum against reference library |

**MCP Gateway** — unified auth, rate limiting, routing:
```mermaid
graph LR
    Clients --> AUTH["Auth<br/>(JWT + API Key)"] --> RATE["Rate Limit"] --> ROUTE["Router"]
    ROUTE --> S1["Host MCP"]
    ROUTE --> S2["Analysis MCP"]
    ROUTE --> S3["Output MCP"]
    ROUTE --> S4["Vision MCP"]
    ROUTE --> S5["Data MCP"]
```

**Customer SDK:**
```python
from metasensing import MetaSensingClient
client = MetaSensingClient(api_key="sk-...")

# Analyze spectrum
peaks = client.analysis.identify_peaks(file="sample.csv", prominence=0.1)

# Generate report
report = client.output.write_excel(data=peaks, include_plots=True)
print(report.download_url)
```

---

### Phase 5: Frontend Migration (Weeks To be estimated)

Replace LlamaIndex Orchestrator + 39 agents with MCP client in FastAPI backend:
1. Feature flag: `USE_MCP_PIPELINE=true`
2. A/B test with users
3. Gradually deprecate agent files

---

## Summary: What Each Phase Unlocks

| Phase | Unlocks | Business Value |
|:------|:--------|:---------------|
| **1** Analysis MCP | Claude Desktop / Cursor can use your analysis tools | Developer adoption |
| **2** Data + Output | "Analyze and make me an Excel" workflow | User productivity |
| **3** Sensor Workflow | "Take scans and analyze" — autonomous experiments | Core product differentiator |
| **4** Gateway + API | Third-party integrations, API billing | Revenue stream |
| **5** Frontend cutover | Simpler codebase (drop 39 agent files) | Engineering velocity |

> [!TIP]
> **Start with Phase 1** as a parallel experiment alongside existing pipeline. Zero risk, high learning value.
