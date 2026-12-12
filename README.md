<div align="center">

# nf-inventory

**Drag and drop inventory with your character in the middle.**

By [NOTFOUND STUDIOS](https://notfoundstudio.dev)

![Preview](docs/preview.png)

</div>

> **Paid script by NOTFOUND STUDIOS. It will be sold through our Tebex store (link coming soon).**
>
> This repository is documentation only. It contains no source code.

Pockets on one side, the open container on the other, worn clothing next to the character.

## Features

- Pockets, trunk, glovebox and stash with their own slot counts and weight limits
- Drag items, Shift moves half a stack
- Quick slots 1 to 5
- Search, amount selector and item tooltips
- 14 clothing slots linked to **nf-appearance**
- Add your own items in `items/custom.lua`
- Imports existing ox_inventory data
- Exports with ox_inventory style names for other scripts

## Requirements

- A FiveM server (FXServer) for GTA V
- [oxmysql](https://github.com/overextended/oxmysql) with a MySQL / MariaDB database
- Optional: [qbx_core](https://github.com/Qbox-project/qbx_core) (inventories are saved per character)
- Optional: nf-appearance for the clothing slots
- Stop ox_inventory: run only one inventory

## Commands and keys

| Input | What it does |
| --- | --- |
| `TAB` (rebindable) | Open the inventory |
| `/nf_inventory` | Same, as a command |

## Documentation

- [Installation](docs/INSTALL.md)
- [Configuration](docs/CONFIGURATION.md)

**Language:** English and Turkish

---

<div align="center">

**DESIGN. BUILD. CREATE.** &nbsp;·&nbsp; [notfoundstudio.dev](https://notfoundstudio.dev)

</div>
