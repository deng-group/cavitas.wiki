<p align="center"><img src="https://cavitas.app/assets/cavity-loop.gif" alt="A CO2 molecule moving between two cavities of aluminium formate, the cavities shown as light filled regions, then as solid channels, then hidden, beside the band's energy plot"></p>

Cavitas finds the empty cavities of a porous framework and draws them three ways:

| Display | What it shows |
|---|---|
| Spheres | One sphere at each cavity's widest point, labelled |
| Regions | The space each cavity owns, filled |
| Channels | The space outside the cavities drawn solid, so the channels read as empty |

A `View` searches its structure's cavities as it opens (guests left out). To use a search of your own, pass it in:

```python
cavities = cavitas.analyze_cavities(host, guest="CO2", top_k=None)
view = cavitas.View(structure, cavities=cavities, cavity_mode="regions")
```

The cavity engine also works on its own, with no viewer:

```python
from ase.io import read
from cavitas import cavity

space = cavity.from_ase(read("host.extxyz"))
found = space.cavities(probe=1.26)
found.table          # one row per cavity: label, class, volume, widest point
```

Cavities are followed through a run's frames. Full guide: [cavitas.app/docs/cavities](https://cavitas.app/docs/cavities/).
