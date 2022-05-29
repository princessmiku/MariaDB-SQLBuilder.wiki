Insert data into the database

# First
## Example
```python
conn.table("myTable").insert()
```

# Repeatable

- `set(column: str, value: Union[str, int, None])` - set the data of a specific column
- `ignore()` - insiert or ignore

# Endpoints

- `execute()`
- `get_sql()`

# Example Code
```python
# normal insert
result = connection.table("myTable").insert().set("id", 10).set("age", 25).set("Name", "Helgo").execute()
# insert ignore
result = connection.table("myTable").insert().set("id", 10).ignore().execute()
```