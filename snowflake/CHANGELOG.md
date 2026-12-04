# Osysharp.Warehouses.Snowflake — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `SnowflakeBinding` → `SnowflakeSql.BoundValue` (a class)
  - `SnowflakeColumnType` → `SnowflakeConnection.ResultColumn` (a class)
  - `SnowflakeJwtClaims` → `SnowflakeConnection.JwtClaims` (a class)
  - `SnowflakeJwtHeader` → `SnowflakeConnection.JwtHeader` (a class)
  - `SnowflakePartitionData` → `SnowflakeConnection.PartitionData` (a class)
  - `SnowflakePartitionInfo` → `SnowflakeConnection.ResultPartition` (a class)
  - `SnowflakeResult` → `SnowflakeConnection.StatementResponse` (a class)
  - `SnowflakeResultMetaData` → `SnowflakeConnection.ResultMetaData` (a class)
  - `SnowflakeStatement` → `SnowflakeSql.BoundStatement` (a class)
  - `SnowflakeStatementRequest` → `SnowflakeConnection.StatementRequest` (a class)
  - `SnowflakeStats` → `SnowflakeConnection.ResultStats` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Warehouses.Snowflake@1;`, then the calls above.
