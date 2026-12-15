# Research Agent Skills

This inventory records 66 explicitly requested skills for Oh My Pi. Downloaded
skills are installed user-globally in `~/.omp/agent/skills`. Colloquium is an
explicitly included, auto-managed tool-backed skill under
`~/.omp/agent/managed-skills`.

## Polars

Source: [polars-inc/skills](https://github.com/polars-inc/skills)

- `polars` — Writes fast, idiomatic Polars queries and transformations, primarily using the lazy API.

## MLflow

Source: [mlflow/skills](https://github.com/mlflow/skills)

- `mlflow-agent-improvement` — Improves AI agent behavior using MLflow traces and regression tests.
- `mlflow-agent` — Routes general MLflow requests to the appropriate tracing, evaluation, debugging, or improvement workflow.
- `mlflow-docs` — Searches official MLflow documentation for features, APIs, integrations, tracing, and tracking.
- `mlflow-evaluation` — Designs MLflow scorers and runs GenAI evaluations on agents, datasets, outputs, and traces.
- `mlflow-onboarding` — Guides initial MLflow setup and integration for GenAI or traditional ML workflows.
- `mlflow-sagemaker` — Connects SageMaker Managed MLflow backends and hands off to other MLflow workflows.
- `mlflow-trace-analysis` — Diagnoses traces, agent failures, quality issues, latency, and multi-turn behavior.
- `mlflow-trace-instrumentation` — Adds or repairs MLflow tracing in Python and TypeScript applications.
- `mlflow-trace-metrics` — Queries aggregate trace metrics for latency, tokens, counts, and quality trends.
- `mlflow-trace-retrieval` — Finds MLflow traces by ID, run, session, user, status, time, tags, feedback, or span fields.

## Astral

Source: [astral-sh/agent-plugins](https://github.com/astral-sh/agent-plugins/tree/main/plugins/astral/skills)

- `ruff` — Runs Ruff for extremely fast Python linting, formatting, and code fixes.
- `ty` — Runs the ty Python type checker and helps configure type checking.
- `uv` — Uses uv to manage Python projects, dependencies, scripts, environments, and tools.

## Pydantic

Source: [pydantic/skills](https://github.com/pydantic/skills/tree/main/skills)

- `building-pydantic-ai-agents` — Builds Pydantic AI agents with tools, capabilities, structured output, streaming, testing, and multi-agent patterns.
- `pydantic-ai-harness` — Extends Pydantic AI agents with workspaces, coding tools, sub-agents, memory, persistence, and guardrails.
- `pydantic` — Models and validates complex Python data using Pydantic type hints, constraints, and model hierarchies.

## marimo

Source: [marimo-team/skills](https://github.com/marimo-team/skills)

- `add-molab-badge` — Adds “Open in molab” badges that link to marimo notebooks.
- `anywidget-generator` — Generates anywidget components for marimo notebooks (source directory: `anywidget`).
- `auto-paper-demo` — Automatically creates marimo notebook demos of research papers.
- `implement-paper-auto` — Automatically implements research papers as interactive marimo notebooks.
- `implement-paper` — Collaboratively implements research papers as focused interactive marimo notebooks.
- `jupyter-to-marimo` — Converts Jupyter notebooks into marimo Python notebooks.
- `marimo-batch` — Prepares marimo notebooks for reliable scheduled runs.
- `marimo-notebook` — Writes reactive marimo notebooks in the correct Python file format.
- `streamlit-to-marimo` — Converts Streamlit applications into marimo notebooks.
- `wasm-compatibility` — Checks marimo notebooks for WebAssembly compatibility and reports issues.

## Colloquium

Upstream: [natolambert/colloquium](https://github.com/natolambert/colloquium)

- `colloquium` — Creates, builds, visually inspects, and exports Markdown-based research presentations using the Colloquium CLI.

## Jane Street

Source: [janestreet/agent_skills](https://github.com/janestreet/agent_skills)

- `socratic-tutor` — Provides structured Socratic tutoring with diagnostic placement, skill maps, spaced review, and mastery assessment.

## Kaggle Agent

Source: [TonaliNoHitsuzi/kaggle-agent-skill](https://github.com/TonaliNoHitsuzi/kaggle-agent-skill)

- `kaggle-agent` — Guides Kaggle registration, GPU setup, kernel execution, monitoring, uploads, and proxy troubleshooting with helper scripts.

## Google Colab

Source: [googlecolab/google-colab-cli](https://github.com/googlecolab/google-colab-cli/tree/main/skills/colab-operator)

- `colab-operator` — Operates Colab CPU, GPU, and TPU sessions through the `colab` CLI, including remote execution and file synchronization.

## Official Kaggle CLI

Source: [Kaggle/kaggle-cli](https://github.com/Kaggle/kaggle-cli/tree/main/skills)

- `kaggle-cli` — Provides official command guidance for competitions, datasets, kernels, models, uploads, forums, benchmarks, authentication, and quota.

## GeoAI

Source: [TerraLabAI/geoai-skills](https://github.com/TerraLabAI/geoai-skills)

Only the seven current skills were requested for installation. The repository's
eight legacy pointer skills are excluded.

- `qgis` — Works through QGIS, PyQGIS, Processing, and `qgis_process` workflows with explicit result checks.
- `gis-data` — Finds, downloads, converts, reprojects, cleans, validates, and cites geospatial data.
- `spatial-analysis` — Runs checked vector and raster analysis, suitability, terrain, hydrology, and accessibility workflows.
- `remote-sensing` — Selects and processes satellite imagery, indices, cloud masks, composites, and change-detection workflows.
- `cartography` — Creates and validates maps, symbology, labels, print layouts, exports, and web maps.
- `object-detection` — Detects, segments, counts, cleans, and validates objects in aerial, drone, and satellite imagery.
- `spatial-sql` — Writes and checks PostGIS and DuckDB spatial queries, indexes, joins, measurements, and GeoParquet workflows.

## Scientific Literature

Source: Gemini plugin `scientific-literature` in
`~/.gemini/config/plugins/scientific-literature`.

- `citation-check-viewer` — Renders interactive citation-audit diagnostics, claim checks, and PDF evidence highlights.
- `citation-checker` — Verifies bibliography metadata and fact-checks attributed claims against cited papers.
- `clinical-trials-database` — Searches ClinicalTrials.gov trials, eligibility criteria, recruitment, sponsors, and phases.
- `credentials` — Handles API credentials safely, checks availability, and prompts securely when credentials are missing.
- `curated-dataset-viewer` — Displays curated datasets interactively with evidence quotes and CSV or Excel export.
- `dataset-curator` — Extracts structured research data from papers into strict JSON schemas.
- `literature-search-arxiv` — Searches arXiv papers, metadata, abstracts, and downloadable full text.
- `literature-search-biorxiv` — Browses bioRxiv and medRxiv preprints with metadata, category, keyword, and date filters.
- `literature-search-europepmc` — Searches Europe PMC and retrieves open-access full text and citations.
- `literature-search-openalex` — Queries OpenAlex papers, authors, institutions, topics, DOIs, and bibliometric data.
- `map-ncbi-taxonomy` — Maps free-text species names to scientific terms and NCBI taxonomy IDs.
- `map-uberon` — Maps free-text anatomical locations and cell types to standardized UBERON terms.
- `openfda-database` — Queries openFDA drug, device, food, safety, and regulatory data.
- `paper-finder` — Downloads academic papers and supplements as PDFs, XML, TeX, text, or figures.
- `paper-processing` — Decomposes papers and supplements into structured text, figures, tables, and source coordinates.
- `predictingthepast` — Restores, attributes, dates, and analyzes ancient Latin and Greek texts with Aeneas and Ithaca.
- `pubmed-database` — Searches PubMed literature, abstracts, full text, citations, and linked biological databases.
- `workflow-skill-creator` — Distills completed workflows and interactions into reusable agent skills.

## Modern Web Guidance

Source: [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)

- `chrome-extensions` — Builds, modifies, debugs, and publishes Chrome Extensions using Manifest V3 practices.
- `modern-web-guidance` — Searches current HTML, CSS, client-side JavaScript, accessibility, and browser API best practices.

## Elephant-Goldfish Model

Source: [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)

- `egm-bootstrap` — Bootstraps directory `README.md` files across a repository subtree.
- `egm-brainstorm` — Turns early ideas into structured hypotheses and RFC summaries through iterative refinement.
- `egm-draft` — Drafts design documents section by section from an aligned concepts brief.
- `egm-drift-report` — Detects and reports inconsistencies between design documents, READMEs, and code.
- `egm-resolve` — Applies approved fixes from concurrent review reports with negotiation and resynchronization checkpoints.
- `egm-review` — Runs the five-phase EGM design review from comprehension through implementation readiness.
- `egm-review-loop` — Runs multi-agent document audits and applies approved fixes through an automated review loop.
