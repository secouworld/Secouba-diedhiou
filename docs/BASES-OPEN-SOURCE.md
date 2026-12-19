# Bases de données open source par langage

[Accueil](../README.md) · [Index par langage](INDEX-LANGAGES.md) · [Bases de données du dépôt](BASES-DE-DONNEES.md)

Sélection de bases et bibliothèques **open source**, classées selon les langages actifs de ce dépôt. Chaque projet est cloné (fork) sous le compte `secouworld` : si le dépôt d'origine disparaît ou devient indisponible, le fork reste accessible. Licences à vérifier sur chaque dépôt avant réutilisation.

## Moteurs de bases de données (tous langages)

| Projet | Licence | Original | Fork secouworld |
|---|---|---|---|
| SQLite | Domaine public | <https://github.com/sqlite/sqlite> | <https://github.com/secouworld/sqlite> |
| PostgreSQL | PostgreSQL License | <https://github.com/postgres/postgres> | <https://github.com/secouworld/postgres> |
| MariaDB Server | GPL-2.0 | <https://github.com/MariaDB/server> | <https://github.com/secouworld/mariadb-server> |
| DuckDB | MIT | <https://github.com/duckdb/duckdb> | <https://github.com/secouworld/duckdb> |
| Valkey | BSD-3-Clause | <https://github.com/valkey-io/valkey> | <https://github.com/secouworld/valkey> |
| Apache CouchDB | Apache-2.0 | <https://github.com/apache/couchdb> | <https://github.com/secouworld/couchdb> |

## Par langage actif du dépôt

| Langage | Projet | Rôle | Fork secouworld |
|---|---|---|---|
| PHP | Doctrine DBAL | Couche d'accès aux bases (MIT) | <https://github.com/secouworld/dbal> |
| PHP | PDO / mysqli | Extensions fournies avec PHP (php-src, licence PHP) | <https://github.com/php/php-src> |
| Hack | HHVM | Runtime Hack avec accès base de données asynchrone (licence PHP/Zend) | <https://github.com/facebook/hhvm> |
| JavaScript | Knex | Générateur de requêtes SQL (MIT) | <https://github.com/secouworld/knex> |
| JavaScript | Sequelize | ORM (MIT) | <https://github.com/secouworld/sequelize> |
| JavaScript | sql.js | SQLite compilé en WebAssembly (MIT) | <https://github.com/secouworld/sql.js> |
| HTML / CSS | Dexie.js | Surcouche d'IndexedDB côté navigateur (Apache-2.0) | <https://github.com/secouworld/Dexie.js> |
| HTML / CSS | PouchDB | Base locale synchronisable avec CouchDB (Apache-2.0) | <https://github.com/secouworld/pouchdb> |
| Python | SQLAlchemy | ORM et toolkit SQL (MIT) | <https://github.com/secouworld/sqlalchemy> |
| SQL | Voir moteurs ci-dessus | Requêtes de ce dépôt dans [BASES-DE-DONNEES.md](BASES-DE-DONNEES.md) | — |

HTML et CSS n'ont pas de base propre : ils utilisent des bases côté navigateur (IndexedDB, WebAssembly) via les bibliothèques ci-dessus.

> Les projets sans lien « secouworld » ne sont pas clonés ; seul le dépôt officiel est indiqué.
