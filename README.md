# benin-localities

A reusable dataset of Benin's localities for developers and applications.

## Tables

| Table           | Rows  | Description                              |
| --------------- | ----- | ---------------------------------------- |
| `countries`     | 250   | World countries (reference data)         |
| `departements`  | 12    | Benin's departments                      |
| `communes`      | 77    | Communes, each in a department           |
| `arrondissements` | 551 | Arrondissements, each in a commune       |
| `villages`      | 5417  | Villages, each in an arrondissement      |

## Database dialects

The dataset is provided in two equivalent dialects:

- **`mysql-mariadb/`** — original MySQL/MariaDB dump (phpMyAdmin).
- **`postgresql/`** — transcribed PostgreSQL version.

Both contain the same schema semantics and identical data.

### Load order

Because of foreign keys, load the files in this order:

```
countries → departements → communes → arrondissements → villages
```

### PostgreSQL notes

- `char(36)` id/FK columns → native `uuid`.
- `decimal(p,s)` → `numeric`; `mediumint(8) UNSIGNED` → `integer` (identity on `countries.id`); `tinyint(1)` → `boolean`.
- `timestamp` → `timestamp without time zone`; `DEFAULT current_timestamp() ON UPDATE` → `DEFAULT now()` (PostgreSQL has no native `ON UPDATE`; the `updated_at` trigger behavior is omitted and noted as a comment).
- Real `FOREIGN KEY` constraints are declared inline (e.g. `communes.departement_id → departements(id)`).
- After loading `countries.sql`, its identity sequence is re-synced via `setval`.

### Loading

```bash
# PostgreSQL (order matters)
psql -d your_db -f postgresql/countries.sql
psql -d your_db -f postgresql/departements.sql
psql -d your_db -f postgresql/communes.sql
psql -d your_db -f postgresql/arrondissements.sql
psql -d your_db -f postgresql/villages.sql

# MySQL / MariaDB
mysql -u user -p your_db < mysql-mariadb/countries.sql
mysql -u user -p your_db < mysql-mariadb/departements.sql
mysql -u user -p your_db < mysql-mariadb/communes.sql
mysql -u user -p your_db < mysql-mariadb/arrondissements.sql
mysql -u user -p your_db < mysql-mariadb/villages.sql
```
