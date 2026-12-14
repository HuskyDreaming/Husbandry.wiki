The **studbook** is Husbandry's record of every family on your farm. It remembers each animal's parents, grandparents
and name, even after it dies, so a lamb's page in the [Farmer's Ledger](Farmers-Ledger) can still name its mother long
after she's gone.

<img src="https://raw.githubusercontent.com/HuskyDreaming/Husbandry/main/docs/screenshots/sheep-in-field.png" alt="A ewe named Sarah standing in a grassy field" width="600">

*A ewe with a name tag. Once she has lambs, their pages name her as their mother, even after she's gone.*

## 📚 Who is in it

An animal joins the studbook when it:

- **is born on the farm.** Both its parents join too, if they weren't in it yet.
- **gets a name** from a name tag.

That's all. Wild animals nobody breeds or names never reach the studbook, so it stays small however big your world is.
A founder that dies without ever breeding or getting a name leaves nothing behind.

## 📝 What it keeps

| What                    | Details                                                                       |
|-------------------------|-------------------------------------------------------------------------------|
| Species and sex         |                                                                               |
| Name                    | Its name tag, kept up to date while it lives. The name it had when it died stays. |
| Generation              | 0 for a founder, or one more than the higher of its parents'                  |
| Born                    | When it was born, or for a founder, when Husbandry first saw it               |
| Parents and grandparents | Its mother and father, and up to four grandparents. A founder has none.      |
| Genes                   | As they were when its entry was last saved                                    |
| Death                   | When it died, and whether a player, another mob or the world killed it       |

Entries are never deleted. An animal that dies is marked dead, and its young still know it.

## 🏷️ Names

Name the animals worth remembering, especially your breeding stock. A named parent shows by name on its young's
pages. One without a name shows as *unnamed*.

- Renaming an animal with another name tag updates the studbook.
- Naming a founder adds it to the studbook, even if it never breeds.

## 🪦 Deaths

When an animal in the studbook dies, its entry stays, marked dead with when and how. Its young's pages show it as
*(died)*, such as *Father Old Tom (died)*.

## 🧬 Genes live on the animal

Each animal carries its own genes, and its parents and grandparents, saved on the animal itself. They travel with it
wherever it goes, and decide whether two animals are related without the studbook. The studbook is the family's
history: the names of parents, and the animals no longer alive.

## 💾 Where it's kept

Out of the box, the studbook is a **SQLite** file, `plugins/Husbandry/husbandry.db`, which needs no setup. Back it up
along with your worlds.

To use a database you already run, or to share **one studbook between several servers**, change `database` in
`plugins/Husbandry/config.yml` and restart:

```yaml
database:
  type: mysql          # sqlite, mysql, mariadb or postgresql
  host: localhost
  port: 0              # 0 uses the usual port: 3306, or 5432 for PostgreSQL
  name: husbandry
  username: husbandry
  password: 'change me'
  table-prefix: husbandry_
```

| Database      | Driver                                              |
|---------------|-----------------------------------------------------|
| SQLite        | comes with the server                               |
| MySQL 8.0.19+ | comes with the server                               |
| MariaDB       | downloaded the first time the server starts with it |
| PostgreSQL    | downloaded the first time the server starts with it |

- Create the database, and an account that may create tables in it, before starting the server. Husbandry creates and
  upgrades its own tables.
- Servers that share a studbook need the same database and the same `table-prefix`.
- Husbandry saves to the studbook in the background, one change at a time, so the server never waits for the
  database.

## 🔎 For server owners: reading it yourself

Players read the studbook through the Ledger. Server owners can also query its table, `husbandry_studbook` with the
default `table-prefix`:

| Column          | What it holds                                                    |
|-----------------|------------------------------------------------------------------|
| `id`            | The animal's UUID                                                |
| `species`       | `cow`, `sheep`, `pig`, `chicken`, `goat` or `rabbit`             |
| `sex`           | `female` or `male`, or empty for animals recorded before 0.6.0   |
| `name`          | Its name tag, or empty                                           |
| `generation`    | 0 for a founder                                                  |
| `born_at`       | Milliseconds since 1970                                          |
| `mother_id`, `father_id` | Its parents' UUIDs, or empty for a founder              |
| `grandparents`  | Up to four UUIDs, separated by commas                            |
| `genome`        | Its genes, in Husbandry's own format                             |
| `died_at`       | Milliseconds since 1970, or empty while it lives                 |
| `death_cause`   | `PLAYER`, `MOB` or `ENVIRONMENT`, or empty while it lives        |

For example, the named animals still alive, newest generations first:

```sql
SELECT name, species, sex, generation
FROM husbandry_studbook
WHERE name IS NOT NULL AND died_at IS NULL
ORDER BY generation DESC;
```

> [!CAUTION]
> Read the table as you like, but don't change it while the server is running.
