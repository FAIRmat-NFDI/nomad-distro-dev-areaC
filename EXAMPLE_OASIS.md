# Example Oasis development profile

This profile combines the six submodules and development tasks from Area C main with the older Example Oasis simulation parser and schema. It enables the standalone results normalizer in preparation for that plugin joining the public deployment. The exact deployed baseline without the plugin is retained in the investigation results.

## Setup

Use Python 3.12, uv, and Docker Compose.

```sh
git submodule update --init --recursive
uv sync --locked
uv run --locked poe setup
uv run --locked poe start
```

The local GUI is http://localhost:8000/nomad-oasis/gui/v2/. This development profile uses the shared test realm. Run the separate new-schema distro sequentially because both use the same local ports.

## Development foundation

All six main-branch submodules are present. NOMAD core, simulations schema, simulation parsers, file-parser library, and results normalizer install as editable workspace packages. The parser-test-fixtures repository remains a data-only submodule excluded from the workspace. The dev dependency group and main tasks including track, record, pin, metainfo, lint, CPU/GPU workers, and legacy GUI development are available.

The exact package commits are recorded by gitlinks. Core is the v2.0.0 source tag and the file-parser library uses the Oasis-compatible revision. Simulation parsers and schema retain the older Oasis revisions. The results normalizer uses Area C main's pinned commit 5f7fe4621ec84da9ac7f9fdd3bcdfbab99d2bba8. The GUI remains the Oasis 2.0.0 release. The parser's tracked branch is test-oasis. Other tracked branches follow main's configuration.

The legacy parsers, Run/workflow schemas, and legacy normalizers remain installed alongside this workspace. The nomad.yaml include list explicitly enables nomad_results_normalizer.* as well as the relevant Area C and legacy entry points.

## Validation

The results normalizer suite passed with 88 tests and one skip. The FHI-aims suite passed with 92 tests, 47 skips, and 27 deselections under the existing test selection. The complete 696-file FHI-aims HSE06 DOS input also processed successfully through the local API and worker.

In the controlled replay, enabling the standalone plugin adds five nested results paths, including method_name and DFT method fields, increasing nested results paths from 86 to 91. It also retains a data-derived band gap alongside the legacy DOS-derived band gap. Run and workflow2 values match exactly with the plugin disabled. Data values agree after excluding the generated program timestamp. The older parser still leaves data.model_system empty for this input and stores the structure in run.

For exact replay, keep the gitlinks and uv.lock at the tested commit. The track task intentionally advances packages to their recorded branch tips during development. Updates should be tested and recorded through an Area C PR.
