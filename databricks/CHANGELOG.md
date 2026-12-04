# Osysharp.Warehouses.Databricks — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `DatabricksColumn` → `DatabricksConnection.ResultColumn` (a class)
  - `DatabricksError` → `DatabricksConnection.StatementError` (a class)
  - `DatabricksManifest` → `DatabricksConnection.ResultManifest` (a class)
  - `DatabricksParameter` → `DatabricksSql.BoundValue` (a class)
  - `DatabricksResultChunk` → `DatabricksConnection.ResultChunk` (a class)
  - `DatabricksSchema` → `DatabricksConnection.ResultSchema` (a class)
  - `DatabricksStatement` → `DatabricksSql.BoundStatement` (a class)
  - `DatabricksStatementRequest` → `DatabricksConnection.StatementRequest` (a class)
  - `DatabricksStatementResponse` → `DatabricksConnection.StatementResponse` (a class)
  - `DatabricksStatus` → `DatabricksConnection.StatementStatus` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Warehouses.Databricks@1;`, then the calls above.
