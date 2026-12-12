# Installing nf-inventory

## Before you start

- A FiveM server (FXServer) for GTA V
- [oxmysql](https://github.com/overextended/oxmysql) with a MySQL / MariaDB database
- Optional: [qbx_core](https://github.com/Qbox-project/qbx_core) (inventories are saved per character)
- Optional: nf-appearance for the clothing slots
- Stop ox_inventory: run only one inventory

Start every required resource **before** `nf-inventory` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf-inventory` folder into your server's `resources` folder. Do not rename it.
3. Import `sql/nf_inventory.sql`.
4. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf-inventory
   ```
5. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf-inventory` and the requirements are running.

[Back to the overview](../README.md)
