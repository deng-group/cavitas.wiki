| What happens | What to do |
|---|---|
| `pip install cavitas` finds no matching version | Use Python 3.11 or newer (0.3.1 and earlier stopped at 3.12; 0.3.2 lifts it) |
| The notebook draws the viewer but the panel does not answer | Install the extras: `pip install "cavitas[viewer,widget]"` |
| Safari or an iPhone shows "A problem repeatedly occurred" | Update to 0.3.2: Safari now draws with WebGL instead of its WebGPU |
| macOS says the app cannot be opened | It is not signed yet: right-click → **Open** the first time, or `xattr -dr com.apple.quarantine /Applications/cavitas.app` |
| Viewing from a cluster with no display | `cavitas show framework.cif` prints the SSH tunnel to run on your own machine |
| XTC or DCD files do not open | `pip install "cavitas[md]"` |
| `cavitas export` refuses | `pip install "cavitas[export]"` |

Still stuck? Open an [issue](https://github.com/deng-group/cavitas/issues/new/choose) with the file, the code and your versions.
