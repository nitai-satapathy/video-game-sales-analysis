# Video Game Sales Analysis

## Team Members

| Name              | Roll Number |
|-------------------|-------------|
| Aadvik Mehrotra   | 2311101     |
| Gourav Pandey     | 2311139     |
| Nitai Satapathy   | 2311163     |
| Saksham Gupta     | 2311184     |
| Suryansh Sharma   | 2311191     |

---

## Project Overview

This project is part of our **Database Management Systems (DBMS)** coursework.  
The objective was to collect a **large financial/business-related dataset**, normalize it into multiple SQL tables, perform SQL queries using **JOIN statements**, and create **data visualizations** based on the processed data.

We chose a dataset related to **Video Game Sales** that contains sales figures from various regions, game metadata, and publisher/developer details.

---

## Contents
- `game.ipynb` — main notebook for data loading, cleaning, normalization, and schema creation in SQLite.
- `game.csv` — raw dataset used by the notebook.
- `game.db` — SQLite database produced by the notebook workflow.
- `ER Diagram.png` - ER Diagram

## ER Diagrams
![ER Diagram](./ER%20Diagram.png)

## Database Schema (from the Notebook)
The notebook code creates and populates the schema in this order:
- Drop tables if they exist (idempotent runs).
- Create dimension tables with `INTEGER PRIMARY KEY` and `UNIQUE` names.
- Populate each dimension from distinct values in the raw `games` table.
- Create `normalized_games` by joining the raw table to dimension tables on names, selecting foreign keys.

Key relationships:
- `normalized_games.console_id → consoles.console_id`
- `normalized_games.genre_id → genres.genre_id`
- `normalized_games.publisher_id → publishers.publisher_id`
- `normalized_games.developer_id → developers.developer_id`

These are many-to-one relationships from games to each dimension.

## License

This project is licensed under the terms of the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html).  
See the [LICENSE](./LICENSE) file for details.

## Acknowledgments
[VGChartz](https://www.vgchartz.com/) for providing the financial data.