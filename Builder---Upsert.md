What is Upsert? Upsert is an Insert with Update when a key is duplicated

# First
## Example
```python
connection.table("myTable").upsert()
```

# Repeatable

- [all of conditions builder](https://github.com/princessmiku/MariaDB-SQLBuilder/wiki/Builder---Conditions)
- `set(column: str, value: Union[str, int, None])` - set the data of a specific column

# Endpoints

- `execute()`
- `get_sql()`

# Example Code
```python
# upsert
connection.table("myTable").upsert().set("id", 10).set("name", "Helgo").execute()
# this will update the row before
connection.table("myTable").upsert().set("id", 10).set("name", "Helgo the Hero").execute()
```