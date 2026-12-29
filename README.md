# tournamentbuilder
Live application running at: https://vpinhub.github.io/tournamentbuilder and https://vpinhub.com/competition/tournamentbuilder

## Data
`data/pool.json` (tables from the [VPS database](https://github.com/VirtualPinballSpreadsheet/vps-db)) and `data/history.json` (past [competitioncentral](https://github.com/vpinhub/competitioncentral) winners) are refreshed daily by the **Update tournament data** workflow. To refresh right away, run it from the Actions tab, or locally:

    python scripts/update_data.py

Authors whose nFozzy releases feed the Random button are listed in `TARGET_AUTHORS` in `scripts/update_data.py`.
