MongoDB is set to deprecate support for [server-side JavaScript functions](https://www.mongodb.com/docs/manual/tutorial/store-javascript-function-on-server/), a change already noted in the [8.0 compatibility release notes](https://www.mongodb.com/docs/upcoming/release-notes/8.0-compatibility/#deprecations) and [community discussions](https://www.mongodb.com/community/forums/t/why-is-function-deprecated-in-mongod-8-0/291213). While not yet a migration blocker, this change is worth paying attention to, especially for teams considering long-term maintenance or planning migrations to other platforms like the Oracle Database.

Although I haven’t directly encountered this requirement in customer migrations yet, I anticipate it becoming more common as more MongoDB users upgrade to 8.0 or plan modernization efforts.

## Workload Complexity Consideration

When evaluating migrations, I typically group workloads into three tiers:

- **Simple** – CRUD operations with minimal logic
- **Medium** – Involves limited aggregation or computation
- **Complex** – Includes custom logic, stored functions, or batch processing

Use of server-side JavaScript functions in MongoDB typically places the workload into the **Medium** or **Complex** category. These functions are often embedded in application logic and represent important business transformations or validations.

## Migration Paths

To address this feature deprecation, customers have two primary options:

1. **Refactor using MongoDB’s Aggregation Pipelines**  
   This is MongoDB’s recommended approach, and it works well when the logic is expressible in MQL.

2. **Migrate logic to Oracle and invoke via the `$sql` operator**  
   This is the preferred option when migrating to the Oracle Database, as it provides two powerful choices:
   - PL/SQL functions
   - JavaScript functions using the [Oracle Multilingual Engine (MLE)](https://docs.oracle.com/en/database/oracle/oracle-database/23/mlejs/index.html)

Let’s walk through how you can approach both PL/SQL and MLE solutions in Oracle and invoke them from MongoDB API clients using the `$sql` operator.

## MongoDB Server-Side JavaScript Example

```js
db.system.js.insertOne({
  _id: "echo",
  value: function(x) { return x; }
});
echo("test");
```

## Oracle PL/SQL Equivalent

```sql
CREATE OR REPLACE FUNCTION echo_plsql(name VARCHAR2 := NULL)
  RETURN VARCHAR2
IS
  whatname VARCHAR2(2000);
BEGIN
  SELECT UPPER(name) INTO whatname FROM dual;
  RETURN whatname;
END;
/
```

## Oracle JavaScript (MLE) Equivalent

```sql
CREATE OR REPLACE MLE MODULE echo_js
LANGUAGE JAVASCRIPT
AS
export function echojs(name) {
  if (name === null || name === undefined) {
    return null;
  }
  return name.toUpperCase();
};
/

CREATE OR REPLACE FUNCTION echo_js_fn(name VARCHAR2)
RETURN VARCHAR2
AS MLE MODULE echo_js
SIGNATURE 'echojs(string)';
/
```

## Testing via SQL Developer or SQLcl

```sql
VAR my_input VARCHAR2(100)
EXEC :my_input := 'Hello from SQL!'

SELECT echo_plsql(:my_input) AS echothisplsql FROM dual;
SELECT echo_js_fn(:my_input) AS echothismlejs FROM dual;
```

## Using Oracle MongoDB API with `$sql`

### Single value example

```js
let inputName = 'matt';

db.aggregate([
  {
    $sql: `
      SELECT echo_plsql('${inputName}') 
    `
  }
]);

db.aggregate([
  {
    $sql: `
      SELECT echo_js_fn('${inputName}') 
    `
  }
]);
```

### List input example

```js
let inputNameList = ['matt', 'nick', 'sunil'];

db.aggregate([
  {
    $sql: `
      SELECT echo_js_fn('${inputNameList}')
    `
  }
]);
```

## Working with a JSON Collection

```js
db.echonames.insertMany([
  { "name": "Lance" },
  { "name": "Prakash" },
  { "name": "Virginia" },
  { "name": "Nick" },
  { "name": "Sunil" },
  { "name": "Matt" }
]);
```

### Using PL/SQL Function

```js
db.echonames.aggregate([
  {
    $sql: `
      SELECT JSON_OBJECT(
        'original' VALUE JSON_VALUE(v.data, '$.name'),
        'echoed'   VALUE echo_plsql(JSON_VALUE(v.data, '$.name'))
      )
      FROM input v
    `
  }
]);
```

### Using MLE JavaScript Function

```js
db.echonames.aggregate([
  {
    $sql: `
      SELECT JSON_OBJECT(
        'original' VALUE JSON_VALUE(v.data, '$.name'),
        'echoed'   VALUE echo_js_fn(JSON_VALUE(v.data, '$.name'))
      )
      FROM input v
    `
  }
]);
```

## Final Thoughts

The deprecation of MongoDB server-side JavaScript may initially seem like a minor note in the release notes, but it represents a broader shift in how logic is managed in modern data platforms. Migrating this logic to the Oracle Database, using PL/SQL or JavaScript via MLE, offers a robust and maintainable path forward for customers considering consolidation or modernization.

For teams evaluating migration strategies, this is a great opportunity to clean up, centralize, and enhance server-side processing logic while maintaining compatibility through the Oracle Database API for MongoDB.