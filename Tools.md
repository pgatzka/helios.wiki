# Tools

Specifications for the tools exposed by the Helios server. Each page describes one tool in the same format: name, title, description, annotations, input and output schemas, and the errors it can return.

All tools listed here are read-only and idempotent. List tools return results sorted by name in ascending alphabetical order and are paginated: when a response contains `next_cursor`, repeat the call with the same filters and that value as `cursor` to get the next page.

## Discovery

| Tool | Page | Purpose |
| --- | --- | --- |
| `list_schemas` | [List Schemas](List-Schemas) | Lists the database schemas on the server, with the number of tables in each. Supports filtering by partial name. |
| `list_tables` | [List Tables](List-Tables) | Lists the tables in one schema, with the number of columns in each. Supports filtering by partial name. |
| `list_columns` | [List Columns](List-Columns) | Lists the columns of one table, with the data type, nullability and length of each. Supports filtering by partial name. |

## Typical flow

1. Call `list_schemas` to find the schema you are interested in.
2. Call `list_tables` with that schema name to see its tables.
3. Call `list_columns` with the schema and table name to see its structure.
