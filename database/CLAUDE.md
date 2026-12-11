# Database

Schema design + naming conventions. Sub-directory rules:

- `database/migrations/CLAUDE.md` — migration workflow.
- `database/factories/CLAUDE.md` — factory rules.
- `database/seeders/CLAUDE.md` — seeder rules.

## Naming

| Entity       | Pattern                                              | Examples                               |
| ------------ | ---------------------------------------------------- | -------------------------------------- |
| Table        | `snake_case`, plural                                 | `users`, `products`, `categories`      |
| Pivot table  | `snake_case`, singular names, alphabetical           | `category_product`, `order_user`       |
| Column       | `snake_case`, no table prefix                        | `title`, `price`, `description`        |
| Primary key  | always `id`                                          | `id`                                   |
| Foreign key  | `{singular_model}_id`                                | `user_id`, `product_id`, `category_id` |

**MUST** avoid SQL [reserved words](https://dev.mysql.com/doc/refman/8.0/en/keywords.html) (e.g. `order`, `group`, `desc`, `key`, `range`) as identifiers. Prefer a more specific name (`order_column`, `group_name`).

## Primary keys

- **MUST** name the PK `id`.
- **SHOULD** use an auto-incrementing big integer.
- **SHOULD** give a row that is exposed in a public URL or holds sensitive data (orders, invoices, bank accounts) a separate UUID/ULID column for external use, and keep `id` internal — see **UUIDs** below.

## Foreign keys

- **MUST** name `{singular_model}_id`, or after the role when the key carries domain meaning (`owner_id`, `approved_by`) — see **Relationships** in `app/Models/CLAUDE.md`.
- **SHOULD** declare with `foreignIdFor(Model::class)->constrained()` and an explicit `onDelete()` policy — see `database/migrations/CLAUDE.md`.

## Column type → name patterns

- **boolean** → prefix `is_` / `has_` (`is_enabled`, `has_reviews`).
- **timestamp** → suffix `_at` / `_from` / `_for` (`published_at`, `valid_from`, `scheduled_for`).
- **PREFER** a nullable timestamp over a boolean when the moment of state-change is also useful: replace `is_finished` with `finished_at` — encodes two facts (whether + when) in one column.

## Column sorting

Order columns top-to-bottom as:

1. `id`
2. Foreign keys
3. Domain columns, ordered by priority and **grouped by context**
4. Native timestamps (`created_at`, `updated_at`, `deleted_at`)

> When adding columns in later migrations on **MySQL/MariaDB**, **SHOULD** use `after()` / `first()` to preserve this ordering. Those modifiers are MySQL/MariaDB-only — Postgres, SQLite, and SQL Server do not support column positioning; omit them there.

## Common column patterns

- `order_column` — sort position.

## Indexes

- **MUST** index columns that enforce uniqueness.
- **MUST** index every foreign key column explicitly with `->index()`. `foreignId()` / `foreignIdFor()` / `constrained()` add only the constraint, never an index, and Postgres, SQLite, and SQL Server do not create one for you. On MySQL/InnoDB the explicit index replaces the one InnoDB would create, so it adds no duplicate. Skip `->index()` only when the column is already the leading column of a composite index (see the redundant-index rule below).
- **SHOULD** add an index (or composite index) for filters, sorts, and joins that show up in real query paths — verify with `EXPLAIN` / slow-query logs rather than indexing every `WHERE`/`ORDER BY` column by habit. The default sort of a paginated list endpoint is a real query path from the first release: back it with a composite index led by the tenant or owner key (`['organization_id', 'created_at']`), or sort by the primary key instead.
- **MUST** add a composite index when multiple columns are queried together as a unit (and order columns to match the query).
- **AVOID** indexes on low-cardinality columns alone (booleans, small enums) unless they are part of a selective composite.
- **AVOID** redundant single-column indexes that are already covered by a composite index's leading column.
- **MUST** keep index and constraint names at 63 characters or fewer. Laravel's generated names (`{table}_{columns}_{type}`) grow past that on long tables and composites. MySQL rejects names over 64 characters, and Postgres silently truncates them to 63, so two long names that share a prefix collide, and introspection such as `Schema::hasIndex()` sees only the truncated name. Pass an explicit short name as the last argument: `$table->index(['company_id', 'scheduled_at'], 'appts_company_scheduled_idx')`.

## UUIDs

- **SHOULD** use UUID/ULID for publicly addressable rows: external order numbers, public profile pages, signed invoices.
- **SHOULD** keep `id` as an internal bigint and add a separate `uuid` column for external use, unless the project explicitly switches to UUID PKs.
