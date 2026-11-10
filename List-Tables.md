# List Tables

```yaml
tool:
  name: list_tables
  title: List Tables
  description: >-
    Lists the tables in one database schema, with the number of columns in
    each. Use it to discover which tables a schema contains, or to find a table
    by partial name, before inspecting its columns. Get the schema name from
    list_schemas. Results are paginated. When the response contains
    next_cursor, call again with the same schema and name_filter and that value
    as cursor to get the next page.
  annotations:
    readOnlyHint: true
    destructiveHint: false
    idempotentHint: true
    openWorldHint: false
  input:
    properties:
      schema:
        type: string
        description: >-
          Name of the schema whose tables to list, exactly as returned by
          list_schemas.
        example: batch
      name_filter:
        type: string
        description: >-
          Returns only tables whose name contains this text, ignoring case.
          Omit to list all tables in the schema.
        example: job
      cursor:
        type: string
        description: >-
          Opaque pagination token. Pass the next_cursor value from the previous
          response exactly as returned, together with the same schema and
          name_filter. Omit to get the first page.
        example: dGhpcyBpcyBhIGJhc2ljIGV4YW1wbGU=
    required: [schema]
  output:
    properties:
      schema:
        type: string
        description: The schema that was listed, echoed from the request.
        example: batch
      tables:
        type: array
        description: >-
          Tables on this page that match name_filter, sorted by name in
          ascending alphabetical order. Empty when no table matches.
        items:
          type: object
          properties:
            name:
              type: string
              description: >-
                Table name. Use it unchanged wherever another tool expects a
                table name.
              example: job_execution
            column_count:
              type: integer
              description: Number of columns in the table.
              example: 12
          required: [name, column_count]
      next_cursor:
        type: string
        description: >-
          Token for the next page. Present only when more results exist, absent
          on the last page.
    required: [schema, tables]
  errors:
    - cause: No schema with the given name exists on this server.
      message: >-
        Unknown schema. Call list_schemas to find the available schemas and
        pass the name exactly as returned.
    - cause: The cursor is malformed and cannot be decoded.
      message: >-
        Malformed cursor. Pass the next_cursor value exactly as returned, or
        omit cursor to start from the first page.
    - cause: The cursor was issued by a different tool.
      message: >-
        Cursor belongs to another tool. Use a next_cursor returned by
        list_tables, or omit cursor to start from the first page.
    - cause: The cursor was issued for a different schema or name_filter.
      message: >-
        Cursor does not match the current schema or name_filter. Repeat the
        call with the original schema and name_filter, or omit cursor to start
        from the first page.
```
