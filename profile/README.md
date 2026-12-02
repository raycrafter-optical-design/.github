<p align="center">
  <img src="logo.png" alt="RayCrafter" width="200">
</p>

<h1 align="center">RayCrafter</h1>

<p align="center">
  <b>Lens-level optical design for off-the-shelf parts.</b><br>
  Place real lenses on an optical axis, drag them around, and watch the spot diagram, MTF and ray fans update live.
</p>

<p align="center">
  <a href="https://raycrafter-optical-design.github.io/raycrafter-docs/">Documentation</a> ·
  <a href="https://pypi.org/project/raycrafter">PyPI</a> ·
  <a href="https://github.com/raycrafter-optical-design/raycrafter">Source</a>
</p>

RayCrafter is a *lens-level* package: you build simple optical systems by placing real, off-the-shelf lenses and choosing the gaps between them. It is not surface-level lens design software, so there are no curvatures or glass types to tweak and no optimiser. It suits setups such as telescopes, beam expanders and relays.

<p align="center">
  <img src="../images/Keplerian_telescope_example.jpg" alt="RayCrafter showing a Keplerian telescope" width="800">
</p>

```
pip install raycrafter
raycrafter
```

Or with [uv](https://docs.astral.sh/uv/), no install needed:

```
uvx raycrafter
```

> **Status:** pre-alpha. Expect things to change.

## Repositories

| Repo | What it is |
| --- | --- |
| [**raycrafter**](https://github.com/raycrafter-optical-design/raycrafter) | The application: a GUI and Python API with Thorlabs and Edmund Optics lenses, Zemax `.zmx` import/export and shareable 3D reports. |
| [**raycrafter-docs**](https://github.com/raycrafter-optical-design/raycrafter-docs) | User documentation. |
| [**evaluation**](https://github.com/raycrafter-optical-design/evaluation) | Design-by-design evidence of how closely Optiland and RayCrafter reproduce Zemax. |
| [**optiland**](https://github.com/raycrafter-optical-design/optiland) | Our fork of [Optiland](https://github.com/optiland/optiland), the ray-tracing engine RayCrafter is built on. |
