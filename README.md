# Fabric Real-Time Telemetry Pipeline (DP-700 Lab)

![Real-Time Telemetry Pipeline Flowchart](assets/Real-Time%20Telemetry%20Pipeline%20Flowchart.png)
End-to-end real-time telemetry ingestion, stream transformation, and KQL
querying lab built with **Microsoft Fabric Real-Time Intelligence** for
**DP-700 (Fabric Data Engineer)** preparation and portfolio
documentation.

A Python producer developed in VS Code streams simulated JSON telemetry
containing nested `temperature_readings` arrays into a **Fabric
Eventstream Custom Endpoint**. Inside Eventstream, the payload is
flattened, curated, transformed, and published (`Live` within the tenant
workspace) to an **Eventhouse (KQL Database)** table, where **100+
ingested rows** were verified via KQL queries.

------------------------------------------------------------------------

## Table of Contents

-   [Architecture & Data Flow](#architecture--data-flow)
-   [Repository Structure](#repository-structure)
-   [Components & DP-700 Concepts](#components--dp-700-concepts)
-   [Prerequisites & Setup](#prerequisites--setup)
-   [Running the Pipeline](#running-the-pipeline)
-   [KQL Verification & Exports](#kql-verification--exports)
-   [Security, Privacy & Sanitization
    Checklist](#security-privacy--sanitization-checklist)
-   [Troubleshooting & Lessons
    Learned](#troubleshooting--lessons-learned)
-   [Future Enhancements](#future-enhancements)

------------------------------------------------------------------------

## Architecture & Data Flow

``` text
+--------------------------------+
| VS Code (Python Producer)      |
| producer/temperature_simulator.py |
| EventHubProducerClient (JSON)  |
+---------------+----------------+
                |
                v
+---------------+----------------+
| Fabric Eventstream             |
| Custom Endpoint: ce_temperature|
| Stream: es_dp700_e005_temperature |
+---------------+----------------+
                |
                v
+---------------+----------------+
| Stream Transformations         |
|  1. Expand (flatten array)     |
|  2. ManageFields (map/cast)    |
|  3. GroupBy / Join (tested)    |
|  4. ManageFields1 (enforce)    |
+---------------+----------------+
                |
                v
+--------------------------------+
| Fabric Eventhouse (eh_dp700)   |
| KQL Table: e005_temperature    |
| Verified: 100+ rows queried    |
+--------------------------------+
```

## Repository Structure

``` text
fabric-realtime-telemetry-dp700/
├── README.md
├── .gitignore
├── .env.example
├── requirements.txt
├── producer/
│   └── temperature_simulator.py
├── kql/
│   └── code.kql
└── assets/
    ├── Real-Time Telemetry Pipeline Flowchart.png
    └── Screenshot 2026-12-27 005039.png
```

## Components & DP-700 Concepts

  -----------------------------------------------------------------------------------------------------
  Stage / Artifact  Name / Path                           Role in Pipeline            DP-700 Skill
                                                                                      Demonstrated
  ----------------- ------------------------------------- --------------------------- -----------------
  Producer          `producer/temperature_simulator.py`   Generates simulated sensor  External
                                                          telemetry payloads and      ingestion source
                                                          sends batches via           simulation and
                                                          `EventHubProducerClient`.   SDK integration

  Source            `ce_temperature`                      Eventstream Custom Endpoint Real-time
                                                          receiving streaming events. ingestion
                                                                                      endpoint
                                                                                      configuration

  Stream            `es_dp700_e005_temperature`           Tenant-scoped live stream   Stream lifecycle
                                                          (`Live` state means active  and tenant
                                                          inside the workspace, not   boundary
                                                          public internet).           awareness

  Expand            `Expand` operator                     Flattens nested             Semi-structured /
                                                          `temperature_readings`      nested JSON
                                                          arrays into tabular         handling
                                                          records.                    

  Schema Curation   `ManageFields` and `ManageFields1`    Selects, renames, casts,    Schema drift
                                                          and enforces final output   control and
                                                          fields.                     contract
                                                                                      enforcement

  Processing Nodes  `GroupBy`, `Join`                     Explored aggregation and    Real-time
                                                          stream enrichment patterns  transformation
                                                          in the topology.            graph design

  Destination       `eh_dp700` (`e005_temperature`)       Eventhouse KQL table        Real-Time
                                                          storing ingested telemetry. Intelligence
                                                                                      storage and KQL
                                                                                      querying
  -----------------------------------------------------------------------------------------------------

## Prerequisites & Setup

### Software & Access

-   Python 3.x with VS Code.
-   Microsoft Fabric workspace with Trial / Capacity enabled.
-   Eventstream and Eventhouse permissions.

### Install Python Dependencies

``` bash
pip install -r requirements.txt
```

Typical `requirements.txt` entries:

``` text
azure-eventhub
python-dotenv
```

### Configure Environment Variables (Local Only)

Copy `.env.example` to `.env` and populate the placeholders locally.
**Never commit `.env`.**

``` dotenv
EVENTHUB_CONNECTION_STRING=Endpoint=sb://<namespace>.servicebus.windows.net/;SharedAccessKeyName=<policy>;SharedAccessKey=<key>;EntityPath=<entity>
EVENTHUB_NAME=ce_temperature
```

## Running the Pipeline

### 1. Publish / Activate Eventstream

-   Verify `ce_temperature` is connected to `es_dp700_e005_temperature`.
-   Confirm `Expand`, `ManageFields`, and `ManageFields1` are wired to
    the `eh_dp700` destination.
-   Ensure the stream is `Live` inside the workspace.

### 2. Start Telemetry Simulation

``` bash
cd producer
python temperature_simulator.py
```

### 3. Stop After Validation

Press `Ctrl + C` once ingestion is verified so Fabric trial capacity
units (CUs) are not unnecessarily consumed.

## KQL Verification & Exports

Queries used to inspect schema, validate row counts, and export sample
data live in `kql/code.kql`.

-   **Row & Schema Check:** Verified 100+ rows landed in
    `e005_temperature` with the expected timestamp, sensor, location,
    and metric fields.
-   **Exporting Results:** Run the query in KQL Queryset and use
    **Export / Download** (CSV or JSON) for offline inspection. Keep raw
    exports out of Git if they contain sensitive metadata.
-   **Visual Proof:** `assets/Screenshot 2026-12-27 005039.png`. Verify
    tenant IDs, workspace URLs, and personal account information are
    cropped or redacted before sharing.

## Security, Privacy & Sanitization Checklist

Before every Git push or LinkedIn post:

-   [ ] No `Endpoint=sb://`, `SharedAccessKey`, SAS tokens, or real
    `EntityPath` values in `producer/temperature_simulator.py` or
    documentation.
-   [ ] `.env`, `__pycache__/`, and local virtual environments are
    ignored via `.gitignore`.
-   [ ] Screenshots and diagrams do not expose workspace GUIDs, tenant
    IDs, email addresses, or internal URLs.
-   [ ] Any copyrighted lab / instructor files are excluded unless
    explicitly permitted.
-   [ ] If a secret is ever exposed, rotate it immediately and purge it
    from Git history before making the repository public.

## Troubleshooting & Lessons Learned

### Nested Schema & Preview Quirks

`ManageFields` can look unpopulated or awkward until upstream `Expand`
types and sample data preview are initialized. Validate schema mapping
before publishing.

### "Live" Does Not Mean Public

Publishing / activating an Eventstream keeps data inside your Microsoft
Fabric tenant / workspace for authorized roles. It does not publish the
data to the open internet.

### Cost Hygiene

Always stop local producers (`Ctrl + C`) after testing and double-check
active streams during trial periods.

## Future Enhancements

-   Add automated schema validation and unit tests for payload
    generation.
-   Land curated telemetry into a Lakehouse (Delta / Parquet) alongside
    Eventhouse for batch + real-time comparison.
-   Configure KQL alerts / Real-Time Dashboards for temperature
    threshold monitoring.
