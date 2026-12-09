# Example Oasis simulation reproduction

This Area C profile reproduces the simulation stack reported by the live Example Oasis at https://nomad-lab.eu/playground on 2026-12-09. Its API is https://nomad-lab.eu/backend/playground/api/v1. The source reference is nomad-distro commit ab29358560e3753d7c60395fbc14ca776cf96d50, whose core/GUI 2.0.0 and simulation revisions match the live inventory. The current deployment branch lock has advanced to core 2.0.2.

Use Python 3.12, uv, and Docker Compose.

```sh
git submodule update --init --recursive
uv sync --locked
uv run --locked poe setup
uv run --locked poe start
```

The local GUI is http://localhost:8000/nomad-oasis/gui/v2/. Use the documented Area C shared test account. Stop the other local development stack before startup. Containers and data volumes are project-specific.

This profile retains the dual-writing FHI-aims parser, legacy normalizers, legacy Run/workflow schemas, and the older simulation schema. The standalone nomad-results-normalizer is absent. Other research plugins on the public deployment are outside this simulation profile.

For the comparison entry, the parser produces run and data. Its data.model_system is empty while legacy run and results retain material information. DOS arrays, total energy, and band gap agree with the modern parser replay.

To update this profile, save the live API inventory, identify the matching deployment build lock, update the exact submodule and distribution pins, regenerate uv.lock, and replay the comparison input through parsing, normalization, and the local upload API. Record any differences and review the update through an Area C PR. Keep source URLs pinned to commits.
