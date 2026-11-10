# Helios Wiki

Documentation for Helios, a server that exposes database metadata through a set of tools. This wiki holds the specification for each tool: what it does, what it accepts, what it returns, and how it fails.

## Contents

- [Tools](Tools): index of all tool specifications, the shared format they follow, and the typical call flow.
  - [List Schemas](List-Schemas): discover the schemas on the server and how many tables each contains.
  - [List Tables](List-Tables): list the tables in a schema and how many columns each contains.
  - [List Columns](List-Columns): list the columns of a table with type, nullability and length.

## Conventions

- Every tool page follows the same layout: name, title, description, annotations, input schema, output schema, and errors.
- Tool names are `snake_case`; page titles are the human-readable form of the same name.
- Names returned by one tool (such as a schema name) are meant to be passed unchanged to the next tool.
- List tools return results sorted by name in ascending alphabetical order.
- Paginated tools return `next_cursor` only when more results exist. Repeat the call with the same filters and that cursor to continue.
