### My Postgres
Highly recommended using this library with Macros library: https://github.com/MyJetTools/my-postgres-macros

### Connection String

Please use connection string with template

```
host=xxx port=5432 dbname=xxx user=xxx password=xxx sslmode=require
```

or if we do not want use tls
```
host=xxx port=5432 dbname=xxx user=xxx password=xxx
```

### TLS Feature

For the sake of optimization - TLS feature is not included by default.

If you are planning to use connections with TLS required, please add feature

```toml
[dependencies]
my-postgres = { tag = "xxx", git = "https://github.com/MyJetTools/my-postgres.git", features = [
    "with-tls",
] }
```
whether use TLS or not is detected by **sslmode=require** in connection string


