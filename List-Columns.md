# List Columns

```yaml
tool:
  name: list_columns
  title: List Columns
  description: >-
    Lists the columns of one table, with the data type, nullability and
    length of each. Use it to learn a table's structure before querying it.
    Get the schema name from list_schemas and the table name from
    list_tables. Results are paginated. When the response contains
    next_cursor, call again with the same schema, table and name_filter and
    that value as cursor to get the next page.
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
          Name of the schema that contains the table, exactly as returned by
          list_schemas.
        example: batch
      table:
        type: string
        description: >-
          Name of the table whose columns to list, exactly as returned by
          list_tables.
        example: job_execution
      name_filter:
        type: string
        description: >-
          Returns only columns whose name contains this text, ignoring case.
          Omit to list all columns of the table.
        example: time
      cursor:
        type: string
        description: >-
          Opaque pagination token. Pass the next_cursor value from the previous
          response exactly as returned, together with the same schema, table
          and name_filter. Omit to get the first page.
        example: dGhpcyBpcyBhIGJhc2ljIGV4YW1wbGU=
    required: [schema, table]
  output:
    properties:
      schema:
        type: string
        description: The schema that was queried, echoed from the request.
        example: batch
      table:
        type: string
        description: The table that was queried, echoed from the request.
        example: job_execution
      columns:
        type: array
        description: >-
          Columns on this page that match name_filter, sorted by name in
          ascending alphabetical order. Empty when no column matches.
        items:
          type: object
          properties:
            name:
              type: string
              description: >-
                Column name. Use it unchanged wherever another tool expects a
                column name.
              example: start_time
            type:
              type: string
              description: >-
                Data type as reported by the database, without length or
                precision.
              example: timestamp
            nullable:
              type: boolean
              description: True when the column accepts NULL values.
              example: true
            length:
              type: integer
              description: >-
                Maximum length for character and binary types, or precision
                for numeric types. Absent when the type has no length.
              example: 100
          required: [name, type, nullable]
      next_cursor:
        type: string
        description: >-
          Token for the next page. Present only when more results exist, absent
          on the last page.
    required: [schema, table, columns]
  errors:
    - cause: No schema with the given name exists on this server.
      message: >-
        Unknown schema. Call list_schemas to find the available schemas and
        pass the name exactly as returned.
    - cause: No table with the given name exists in the schema.
      message: >-
        Unknown table. Call list_tables with this schema to find the available
        tables and pass the name exactly as returned.
    - cause: The cursor is malformed and cannot be decoded.
      message: >-
        Malformed cursor. Pass the next_cursor value exactly as returned, or
        omit cursor to start from the first page.
    - cause: The cursor was issued by a different tool.
      message: >-
        Cursor belongs to another tool. Use a next_cursor returned by
        list_columns, or omit cursor to start from the first page.
    - cause: The cursor was issued for a different schema, table or name_filter.
      message: >-
        Cursor does not match the current schema, table or name_filter. Repeat
        the call with the original schema, table and name_filter, or omit
        cursor to start from the first page.
```
