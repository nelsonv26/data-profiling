# Lessons Learned — Data Profiling Tool

> Last updated: 2026-12-31

## 📌 Context
- Internal tooling platform for Adoreal's clinical operations and data engineering workflows, featuring the Streamlit Data Profiling Tool (`dataprofile`).
- Monorepo structure hosting tools deployed to Kubernetes via Helm charts and managed locally using PowerShell scripts (`deploy.ps1`, `stop.ps1`).

## ✅ What Worked Well
- Sequential encoding fallback (`utf-8`, `latin-1`, `cp1252`, `iso-8859-1`) in `_load_csv()` for robust handling of uploaded CSV files.
- Configuring Streamlit readiness and liveness probes using `/_stcore/health` on port 8501 in Kubernetes deployments.
- Auto-detecting container target ports from `charts/{AppName}/values.yaml` in `deploy.ps1` to streamline local deployment execution.

## ❌ What Didn't Work / Mistakes Made
_Nothing recorded yet._

## 🔁 What I'd Do Differently
_Nothing recorded yet._

## 💡 Key Technical Insights
- Parsing Excel files larger than 50 MB in 10,000-row chunks (`_EXCEL_CHUNK_ROWS`) via `openpyxl` (`xls.parse`) avoids Out-Of-Memory (OOM) failures.
- Loading local Docker images into a `kind` cluster node (`desktop-control-plane`) requires saving to a `.tar` file, copying via `docker cp`, and executing `ctr -n k8s.io images import` inside the node.
- Setting `image.pullPolicy=Never` in local Helm deployments prevents Kubernetes from attempting to pull local images from remote registries.
- Connecting to Amazon Redshift with `sqlalchemy` using `redshift_connector` requires `sslmode="require"` in connection arguments.

## 🧱 Technical Debt & Open Issues
- Unused root `Dockerfile` remains alongside `dataprofile/Dockerfile` after the monorepo restructuring.

## 📚 References That Helped
_Nothing recorded yet._
