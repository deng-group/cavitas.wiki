## Python package

```bash
pip install cavitas
```

Python 3.11 or newer, from [PyPI](https://pypi.org/project/cavitas/). Optional extras:

| Extra | Adds |
|---|---|
| `widget` | The notebook panel talks back to the kernel (anywidget) |
| `viewer` | IPython display, 3D model export, layer checks |
| `md` | XTC and DCD trajectories (MDAnalysis) |
| `export` | Parquet tables for `cavitas export` |
| `volume` | Density sections |
| `figures` | Figure plates |

For the full notebook panel: `pip install "cavitas[viewer,widget]"`.

## macOS and Windows apps

Each [release](https://github.com/deng-group/cavitas/releases/latest) carries a macOS DMG (Apple Silicon) and a Windows installer. They are not signed yet: on a Mac, open the app the first time with right-click → **Open**, or run `xattr -dr com.apple.quarantine /Applications/cavitas.app`.

## From source

```bash
git clone https://github.com/deng-group/cavitas
cd cavitas
pip install -e ".[viewer,widget]"
```

Building the app from source: [cavitas.app/docs/desktop](https://cavitas.app/docs/desktop/).
