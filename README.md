# spatio-flux-studies

[![read-only workbench](https://img.shields.io/badge/read--only_workbench-live-2ea44f)](https://vivaworkbench.org/app/?data=https%3A%2F%2Fvivarium-collective.github.io%2Fspatio-flux-studies%2Fworkbench)

The **investigation workspace** for
[spatio-flux](https://github.com/vivarium-collective/spatio-flux): its studies,
investigations, figure pipeline, and reports. The **simulator** — the
`spatio_flux` processes and composites — lives in the `spatio-flux` package and
is pinned here by git tag for reproducibility.

This split mirrors `viva-munk` / `viva-munk-studies`: `spatio-flux` stays the
importable simulator package (so its ecosystem consumers are unchanged), and the
scientific content moves here.

## Layout

- `studies/` — 30 studies (dFBA/COMETS, Monod kinetics, diffusion-advection,
  Brownian/Newtonian particles, spatial cross-feeding, the paper figures).
- `investigations/` — `spatio-flux-test-suite` and `paper-figures`.
- `scripts/` — the scaffolder, report builder, figure pipeline, and EC2/Ray
  cluster tooling.
- `tests/` — integration tests over the workspace (scaffolder table, fidelity,
  report inputs, workspace manifest).
- `deploy/`, `reports/`, `docs/`, `demo/`, `assets/` — deployment configs,
  rendered reports, design docs, and dashboard assets.

## Simulator pin

Each `study.yaml` records the simulator pin:

```yaml
simulator:
  package: spatio-flux
  ref: "1.5.5"
  registry: git
```

and `pyproject.toml` resolves the package from the matching git tag:

```toml
[tool.uv.sources]
spatio-flux = { git = "https://github.com/vivarium-collective/spatio-flux.git", tag = "1.5.5" }
```

Bump the tag in both places to adopt a newer simulator.

## Install

```bash
uv pip install -e ".[dev]"
```

This resolves `spatio-flux` (the simulator) from the pinned tag, so
`import spatio_flux` and the `spatio_flux.composites.*` dotted paths referenced
by the studies resolve exactly as in the original monorepo.
