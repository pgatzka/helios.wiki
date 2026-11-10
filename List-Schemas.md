# List Schemas

```yaml
tool:
  name: list_schemas
  title: List Schemas
  description: >-
    Lists the database schemas available on this server, with the number of
    tables in each. Use it to discover which schemas exist, or to find a schema
    by partial name, before inspecting its tables. Results are paginated. When
    the response contains next_cursor, call again with the same name_filter and
    that value as cursor to get the next page.
  annotations:
    readOnlyHint: true
    destructiveHint: false
    idempotentHint: true
    openWorldHint: false
  input:
    properties:
      name_filter:
        type: string
        description: >-
          Returns only schemas whose name contains this text, ignoring case.
          Omit to list all schemas.
        example: user
      cursor:
        type: string
        description: >-
          Opaque pagination token. Pass the next_cursor value from the previous
          response exactly as returned, together with the same name_filter.
          Omit to get the first page.
        example: dGhpcyBpcyBhIGJhc2ljIGV4YW1wbGU=
    required: []
  output:
    properties:
      schemas:
        type: array
        description: >-
          Schemas on this page that match name_filter, sorted by name in
          ascending alphabetical order. Empty when no schema matches.
        items:
          type: object
          properties:
            name:
              type: string
              description: >-
                Schema name. Use it unchanged wherever another tool expects a
                schema name.
              example: batch
            table_count:
              type: integer
              description: Number of tables in the schema.
              example: 20
          required: [name, table_count]
      next_cursor:
        type: string
        description: >-
          Token for the next page. Present only when more results exist, absent
          on the last page.
    required: [schemas]
  errors:
    - cause: The cursor is malformed and cannot be decoded.
      message: >-
        Malformed cursor. Pass the next_cursor value exactly as returned, or
        omit cursor to start from the first page.
    - cause: The cursor was issued by a different tool.
      message: >-
        Cursor belongs to another tool. Use a next_cursor returned by
        list_schemas, or omit cursor to start from the first page.
    - cause: The cursor was issued for a different name_filter.
      message: >-
        Cursor does not match the current name_filter. Repeat the call with the
        original name_filter, or omit cursor to start from the first page.
```
