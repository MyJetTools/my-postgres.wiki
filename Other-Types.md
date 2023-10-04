### DateTime as Microseconds

Can be in form of bigint or timespan in database

```RUST
#[derive(SelectDbEntity)]
pub struct HistoryDtoModel {
    #[sql_type(bigint)]
    pub date_time: DateTimeAsMicroseconds,
}
```

```RUST
#[derive(SelectDbEntity)]
pub struct HistoryDtoModel {
    #[sql_type(timestamp)]
    pub date_time: DateTimeAsMicroseconds,
}
```