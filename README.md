<h1 align="center">Siemens Nx 2406 - Integrated CAD/CAM/CAE Platform for Windows 10/11</h1>

<p align="center"><i>Siemens Nx 2406 is a full-cycle product engineering suite used by mechanical designers, tooling engineers, and CNC programmers to model, assemble, validate, and machine parts in a single environment. This page documents the Windows 10/11 build: requirements, config paths, shortcuts, helper-binary flags, and the fixes admins actually need during rollout.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6f42c1?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Siemens Nx 2406 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zbennett11.github.io/siemens-nx-2406/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Nx 2406 is the Siemens continuous-release flagship for product engineering. On Windows it runs as a licensed desktop application backed by one or more license servers, with a separate CAM toolpath processor and Nastran-based solver stack included in the media.

### What It Does

Nx 2406 combines sketch and feature-based solid modeling, large assembly management, drafting and PMI, kinematics and FEA simulation, and NX CAM multi-axis toolpath generation. Parts stay associative from model to drawing to toolpath, so an edit propagates through to the posted G-code.

### Who It Is For

Mechanical designers, industrial engineers, manufacturing engineers, and CNC programmers working in discrete manufacturing, automotive, aerospace, and tooling shops. Administrators managing seat licenses, role assignments, and shared site standards are also in scope for this build.

### What Ships in the Build

The Windows installer media includes NX modeling and assembly, NX Drafting, NX CAM with post-processor libraries, NX Nastran solver, Teamcenter Integration hooks, and the licensing client. Optional modules (Simcenter 3D, Moldflow advisors, additive) are licensed separately and enabled at runtime through the feature bundle.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 64-bit | Windows 11 23H2 64-bit |
| CPU | 4-core x64, 2.5 GHz | 8-core x64, 3.0 GHz or better |
| RAM | 16 GB | 32 GB or more for large assemblies |
| GPU / display | DX11-capable, 1920x1080 | Certified Quadro / Radeon Pro, 2560x1440 or higher |
| Storage | 40 GB free on system drive | 100 GB NVMe for local cache and CAM outputs |
| Certified environment | Generic Windows install | Vendor-certified workstation class (Tier 1) |

## Key Features

* **Sketch and feature modeling** , builds parametric solid and surface bodies with synchronized sketch editing and history rollback.
* **Large assembly handling** , loads components by assembly reference set and manages interference checks across thousands of parts.
* **NX CAM toolpaths** , generates 2.5D through 5-axis milling, turning, and wire EDM toolpaths with stock and gouge verification.
* **Post-processing** , converts CL data into controller-specific G-code through the bundled Post Builder and post libraries.
* **NX Nastran FEA** , runs linear static, modal, and thermal simulation on parts and assemblies inside the same session.
* **Drafting and PMI** , produces associative drawings and 3D annotated models to ASME and ISO standards.
* **Teamcenter integration** , checks parts in and out of a managed environment and tracks revisions through the NX session.
* **License bundling** , consumes tokens or feature bundles from a license server at launch and releases them on exit.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Siemens\NX2406\` | Per-user session cache, thumbnail cache, and recent-file history |
| `%APPDATA%\Siemens\NX2406\` | User role files, dialog memory, and custom keyboard and toolbar definitions |
| `%PROGRAMDATA%\Siemens\NX2406\` | Site-wide defaults, environment variables, and shared customer defaults sets |
| `%PROGRAMDATA%\Siemens\NX2406\conf\` | `custom_defaults.def` and customer defaults override files |
| `%TEMP%\ugsolutions\` | CAM toolpath scratch files and solver journals |
| `C:\Program Files\Siemens\Nx2406\` | Installed application binaries, `ugraf.exe`, and CAM processor |

| Setting | Default | Notes |
|---|---|---|
| Customer defaults scope | Site | Switch to User or Group in `custom_defaults.def` to localize behavior |
| License server (`SPLM_LICENSE_SERVER`) | Unset | Must point to `port@host` of the license server; set per session or machine-wide |
| Update channel | Continuous release | Pinned by admins to a specific maintenance pack via deployment policy |
| Telemetry / improvement program | On | Disabled under Preferences > Customer Involvement in managed sites |
| Keyword logging level | Info | Raise to Debug in `ugii_env.dat` for support cases only |
| Startup part / template | Blank | Set a default startup part to short-circuit blank-session dialogs |
| CAM post output directory | User temp | Override in the operation navigator to write posts to a controlled share |

## Mode Comparison

Nx 2406 exposes distinct modules that share one session and one license bundle. The table below summarizes the operating profile of each commonly deployed mode.

| Mode | Primary Use | Typical RAM Footprint | GPU Load | When to Pick |
|---|---|---|---|---|
| Modeling | Parametric solid and surface design | 4 GB to 8 GB | Moderate | New part design and design revisions |
| Assembly | Multi-part structures and interference | 8 GB to 32 GB | High | Structures above ~500 components |
| Drafting | Associative 2D drawings and PMI | 3 GB to 6 GB | Low | Release drawings from existing models |
| NX CAM | Multi-axis toolpath generation and post | 8 GB to 24 GB | Moderate | Moving a validated model to the shop floor |
| NX Nastran | FEA solve on parts and assemblies | 8 GB to 64 GB | Low (CPU bound) | Design validation ahead of release |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Fit view to screen | `Ctrl+F` |
| Rotate about screen center | `Middle mouse drag` |
| Pan the view | `Shift+Middle mouse drag` |
| Zoom in / out | `Middle scroll` |
| Open a part | `Ctrl+O` |
| Save the active part | `Ctrl+S` |
| Start a new part | `Ctrl+N` |
| Toggle the resource bar | `Ctrl+Space` |
| Undo last operation | `Ctrl+Z` |
| Redo last operation | `Ctrl+Y` |

## Command-Line Options

NX launches through `ugraf.exe`; a helper `run_journal.exe` drives journal playback. The flags below are the ones admins script most often.

| Flag | Argument | Purpose |
|---|---|---|
| `-nx` | none | Launch the full NX modeling session |
| `-lw` | none | Launch in lightweight (viewing) mode without full load |
| `-part` | `path\to\file.prt` | Open a specific part at startup |
| `-env` | `path\to\custom_env.dat` | Override the environment file used for the session |
| `-license` | `port@host` | Set the license server for this session only |
| `-batch` | none | Run without a visible user interface for journal playback |
| `-journal` | `path\to\script.jrn` | Execute a recorded journal on launch |
| `-nographics` | none | Skip graphics initialization for headless batch jobs |

```bash
"C:\Program Files\Siemens\Nx2406\ugraf.exe" -nx -license 28000@licsrv01 -part "D:\work\bracket.prt"
```

| Exit Code | Meaning |
|---|---|
| 0 | Session completed successfully |
| 1 | General startup failure, check the session log |
| 2 | License checkout failed for one or more bundles |
| 3 | Part open failure, usually a missing reference set |
| 4 | Batch or journal execution aborted with errors |

## Troubleshooting

### License checkout fails at launch

The splash screen closes with a license error dialog and the session never opens. This usually means the license server is unreachable or the feature bundle is not in the pool.

1. Confirm `SPLM_LICENSE_SERVER` resolves to `port@host` for the correct server.
2. Test with `telnet host 28000` from the workstation to verify port reachability and firewall rules.
3. Check the license server log for denials from this machine or user.
4. Confirm the seat bundle (e.g., `nx_2406_mech`) exists in the server's license file.
5. Re-launch with `-license` pointing to a known-good server to isolate the workstation config.

### Assembly opens slowly or runs out of memory

Large assemblies stall at open or hit the paging file when rotating. Load options, not hardware, are usually the first lever.

1. Set the assembly load option to `Entire` off and use reference sets and lightweight representations.
2. Enable the assembly `Partial Loading` setting in Customer Defaults.
3. Close unused parts and clear the session cache under `%LOCALAPPDATA%\Siemens\NX2406\`.
4. Raise the Windows paging file size to at least 2x physical RAM on the drive hosting `%TEMP%`.
5. For structures above 2,000 components, move to a certified 32 GB or 64 GB workstation.

### CAM post output is missing or truncated

CAM verifies toolpaths but the post process writes an empty or partial `.tap` file. This is typically a post or output-path issue, not a toolpath issue.

1. Check the operation navigator for the post-output directory and confirm write access.
2. Re-run the post with `Output Listing` enabled to capture the CL file for inspection.
3. Verify the selected post processor matches the target controller and revision.
4. Clear `%TEMP%\ugsolutions\` of stale scratch files and re-post.
5. If the CL file posts cleanly but the controller rejects the G-code, review the post's machine definition.

### Graphics artifacts on unsupported GPUs

The session renders with missing surfaces, ghosted edges, or a black viewport. Nx 2406 expects a vendor-certified driver.

1. Check the workstation against the certified hardware list for Nx 2406.
2. Install the driver version paired with the release, not the newest available driver.
3. In Preferences > Visualization, toggle from advanced to standard rendering to isolate driver features.
4. Disable third-party GPU overlays (screen recorders, RGB suites) for one session to confirm interference.
5. If the artifact persists, capture a support package under Help > Support and open a ticket.

## FAQ

### Can Nx 2406 run from a network share without a local install?

NX requires local installation of application binaries and the licensing client. The install directory can be pushed by deployment tooling, but the workstation must have a local copy; only the license server and shared site standards live on the network.

### Does Nx 2406 open parts saved in older NX releases?

Yes, Nx 2406 opens earlier NX and Unigraphics parts and migrates them to the current format on save. Older versions cannot open parts saved by Nx 2406, so keep the "save as previous version" step in a controlled workflow.

### How do I pin a maintenance pack for the whole site?

Set the update channel in the site deployment policy to a specific maintenance pack and re-run the deployment from the shared media. Users with the continuous channel will pick up the pinned pack at their next launch.

## Notes

Siemens, NX, Teamcenter, and Simcenter are trademarks of Siemens AG. This page documents the Windows 10/11 build of Nx 2406 for administrative and power-user reference; the installed software is governed by the Siemens end-user license agreement.