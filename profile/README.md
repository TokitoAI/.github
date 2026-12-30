[![Tokito Desktop showing the schematic and routed PCB for an edge AI carrier board](https://raw.githubusercontent.com/TokitoAI/.github/main/profile/assets/desktop.jpg)](https://tokito.dev/)

<p align="center">
  <a href="https://tokito.dev/downloads/"><strong>Download Tokito</strong></a> &nbsp; · &nbsp;
  <a href="https://tokito.dev/changelog/">Release notes</a> &nbsp; · &nbsp;
  <a href="https://tokito.dev/blog/">Engineering blog</a> &nbsp; · &nbsp;
  <a href="https://tokito.dev/team/">Team</a> &nbsp; · &nbsp;
  <a href="mailto:hello@tokito.dev">Contact</a>
</p>

**Tokito is a desktop app for designing electronics with AI.** Describe the circuit you want to build and work from an editable schematic with real parts. Simulate it, lay out the board, inspect the assembly in 3D, and export Gerber and drill files from the same project.

Your design stays on your computer. You can draw, simulate, route, and export offline. AI assistance and catalog searches use online services.

## What we build in the open

We publish the engines and tools behind Tokito so you can use them in your own software. Each project works independently of the Desktop app.

| Project | What you can build | Start here |
| --- | --- | --- |
| [**Tokito PCB**](https://github.com/TokitoAI/tokito-pcb) | Read Tokito and KiCad boards, generate a parts list, or export SVG layers and 3D assemblies. | [Rust API](https://docs.rs/tokito-pcb) · [Integration guide](https://github.com/TokitoAI/tokito-pcb/blob/main/docs/integration.md) |
| [**Tokito SPICE**](https://github.com/TokitoAI/tokito-spice) | Simulate a netlist in Rust and plot voltage, current, or frequency response in your own UI. | [RC filter](https://github.com/TokitoAI/tokito-spice/blob/main/examples/low_pass.rs) · [Benchmarks](https://github.com/TokitoAI/tokito-spice/tree/main/benchmarks) |
| [**TokitoUI**](https://github.com/TokitoAI/ui) | Build accessible egui interfaces with themed controls, tables, dialogs, and charts. | [Rust API](https://docs.rs/tokito_ui) |
| [**Tokito MCP**](https://github.com/TokitoAI/tokito-mcp) | Search schematic symbols from an AI agent or a REST client. | [Live search and setup](https://mcp.tokito.dev/) |
| [**DS-ViRe**](https://github.com/TokitoAI/tokito-dsvire) | Find a part’s pinout and package in a datasheet and trace each result to the source page. | [CLI guide](https://github.com/TokitoAI/tokito-dsvire/blob/main/docs/USAGE.md) |

## Try a board export

[![Blink board rendered from the Tokito PCB export, with a timer, three LEDs and copper traces](https://raw.githubusercontent.com/TokitoAI/tokito-pcb/main/docs/images/blink.png)](https://github.com/TokitoAI/tokito-pcb#export-blink-in-3d)

**Blink** is a small timer board you can inspect end to end. [Open the board and its six local models](https://github.com/TokitoAI/tokito-pcb/tree/main/examples/blink), then [export all eight components to GLB](https://github.com/TokitoAI/tokito-pcb#export-blink-in-3d). Tokito PCB placed the components. Blender provided the lighting and camera.

## Contribute

A small circuit that reproduces a simulation error or a board that exposes a geometry mismatch makes a useful first contribution. Include the tool version, expected result, and actual output. Share only files you have permission to publish.

[PCB guide](https://github.com/TokitoAI/tokito-pcb/blob/main/CONTRIBUTING.md) · [SPICE guide](https://github.com/TokitoAI/tokito-spice/blob/main/CONTRIBUTING.md) · [UI guide](https://github.com/TokitoAI/ui/blob/master/CONTRIBUTING.md) · [DS-ViRe guide](https://github.com/TokitoAI/tokito-dsvire/blob/main/CONTRIBUTING.md)

<p align="center">
  <a href="https://tokito.dev/"><img src="https://raw.githubusercontent.com/TokitoAI/.github/main/profile/assets/tokito-mark.svg" width="38" alt="Tokito"></a><br>
  <a href="https://tokito.dev/thesis/">Why we built Tokito</a> ·
  <a href="https://github.com/TokitoAI/homebrew-tokito#install">Homebrew</a> ·
  <a href="https://www.instagram.com/tokito.dev/">Instagram</a> ·
  <a href="https://tokito.dev/security/">Security</a>
</p>
