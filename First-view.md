```python
import cavitas

view = cavitas.View("framework.cif")                                  # a structure, with its cavities
run = cavitas.View(cavitas.Trajectory.read("run.extxyz"), fps=12)     # an MD run, read as it plays
cavitas.Split(view, run)                                              # side by side, one playhead, linked cameras
```

- **In a notebook** the last line draws the viewer inline: classic Jupyter, JupyterLab, VS Code and Colab, with no extension to install.
- **From a script**, `view.show()` opens a browser, or serves the page when there is no display.
- **On a cluster**, `cavitas show framework.cif` prints the SSH tunnel to type on your own machine.

It opens CIF (with symmetry), mmCIF, POSCAR/CONTCAR, XDATCAR, XYZ and extended XYZ, PDB, LAMMPS data and dump, XTC and DCD with their topology, and anything pymatgen or ASE reads.

## Getting results out

| Export | Call |
|---|---|
| Pictures at a size in pixels or millimetres | `cavitas.save_frames(frames, "stills/", size="85mm", dpi=600)` |
| Different structures at one scale | `cavitas.save_frames(frames, "panels/", length_scale="2mm", dpi=600)` |
| A movie of a run | `cavitas.save_movie(run, "run.gif", fps=8)` |
| An offline page that opens with no Python | `view.export("scene.html")` |
| The structure back into Python | `view.to_pymatgen()` |

Sample files to try: [cavitas.app/samples](https://cavitas.app/samples/). The guided version: [cavitas.app/docs/quickstart](https://cavitas.app/docs/quickstart/).
