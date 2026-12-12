# Custom Extension: Regional Carrier SLA & Live Cloud Run Command Center

- **GCP Project:** `code-vipassana-s17`
- **Live Cloud Run Service:** `https://auraretail-command-center-h7fc4dohda-uc.a.run.app`
- **Extended Capability:** Added end-to-end verification metrics across BigQuery ML, Knowledge Catalog (OKF v0.2), BigLake Apache Iceberg, AlloyDB PG 18 (`bigquery_fdw`, `alloydb_sync`, `USING iceberg` + Columnar Engine), and Google ADK + MCP Toolbox.
- **Custom MCP Tool Added:** `alloydb_get_regional_vip_exposure` in `toolbox/tools.template.yaml` (wired into `checkout_rescue_readonly_toolset`) to aggregate live regional VIP cart exposure directly from `public.v_live_vip_checkout_guard`.
