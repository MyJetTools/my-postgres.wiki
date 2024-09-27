
### $[wrap_column_name]

Wraps the content while rendering select field and replacing ${} with the name of the struct property name

```rust
#[derive(Debug, Clone, PartialEq, SelectDbEntity)]
pub struct DbInfoEntity {
    pub table_schema: Option<String>,
    pub table_name: Option<String>,
    #[wrap_column_name("pg_total_relation_size(table_schema || '.' || table_name) AS  ${}")]
    pub total_size: Option<i64>,
}
```