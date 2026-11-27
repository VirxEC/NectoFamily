# RLBot v5 Necto family

This project ports Necto, Nexto, and Toxic Nexto from RLBot v4 to RLBot v5.

## License

The original bots are from [Necto](https://github.com/Rolv-Arild/Necto) by Rolv, Soren, and the Necto contributors.
The upstream code, model files, and logos use [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
See [LICENSE](LICENSE) for the license text and warranty disclaimer.

This port changes the bot code and configuration for RLBot v5 and adds build files for the v5 botpack.
The model files and logos are unchanged.
Share the upstream material and the adapted bots only for noncommercial purposes under the terms of the license.

## Prerequisites

Install the normal bot requirements via `pip install -r requirements.txt`.

## Configuring for the v5 botpack

1. `pip install pyinstaller`
1. `pyinstaller --onefile necto/bot.py --paths=necto --add-data=necto/necto-model.pt:. --exclude-module=torch --hidden-import=timeit --hidden-import=pickletools --hidden-import=uuid --hidden-import=unittest.mock  --hidden-import=ctypes.wintypes --name necto`
1. `pyinstaller --onefile nexto/bot.py --paths=nexto --add-data=nexto/nexto-model.pt:. --exclude-module=torch --hidden-import=timeit --hidden-import=pickletools --hidden-import=uuid --hidden-import=unittest.mock  --hidden-import=ctypes.wintypes --name nexto`

These commands generate `necto.spec`, `nexto.spec`, and runnable binaries in `dist/`.
Run `bob build bob.toml` with [Bob](https://github.com/RLBot/bob/releases/latest) to build the botpack projects.

Nexto and Toxic Nexto share one executable per platform.
Their bot configs keep separate GUI entries and set `NEXTO_VARIANT` to `standard` or `toxic`.
Use a GUI version that supports `[settings.environment]` to launch the variants.
