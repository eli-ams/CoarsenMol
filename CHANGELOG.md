# Release notes

## 1.0.0 — stable release

- GitHub tag: `v.1.0.0`
- Python package version: `1.0.0`
- GitHub release title: **CoarsenMol 1.0.0**
- Release status: **stable**.

### Identity

- Renamed the application and package to CoarsenMol.
- Added the `coarsenmol` launch command; existing launch commands remain available.
- Existing project files and saved settings remain compatible.

### Included

- Atomistic LAMMPS input inspection, species detection and 2D/3D visualization.
- Visual bead mapping, custom rules and automatic united-atom mapping.
- Per-interaction fitting controls, independent/coupled force matching and table preparation.
- LAMMPS setup generation and initialization smoke testing.
- Optional property-based refinement, Explore → Refine searches and study continuation.
- AA/CG validation, linked trajectory playback and portable project export.
- A manual Squalane tutorial guide and illustrated workflow documentation.

### Requirements and limitations

- The full workflow requires a compatible Linux/OpenMSCG environment; the Windows
  environment provides the interface and previews without OpenMSCG.
- LAMMPS must be installed separately for smoke testing and refinement simulations.
- The Squalane tutorial input-download link is not yet configured.
- Check installation and scientific results for your system; a completed workflow
  alone does not establish force-field quality.

See [README.md](README.md) for installation, workflow, licensing and citations.
