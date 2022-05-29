Conditions for your sql

The default condition for the query is `AND`, `OR` is possible

# Basic work
Normally the default condition is inserted when using the builder, for a better understanding examples are available

## Example
Normaly
```python
conn.table("myTable").select("name, age, email").where("age", 20).where("name", "Benjamin").where("email", "benjamin@mail.com").fetchone()
```
What it really looks like
```python
conn.table("myTable").select("name, age, email").where("age", 20).AND().where("name", "Benjamin").AND().where("email", "benjamin@mail.com").fetchone()
```
It saves you the step of repeating `AND`.
If you set the condition default to `or` you will see everywhere instead of `AND`, `OR`

```python
conn.table("myTable").select("name, age, email").defaultOR().where("age", 20).where("name", "Benjamin").where("email", "benjamin@mail.com").fetchone()
```
What it really looks like
```python
conn.table("myTable").select("name, age, email").defaultOR().where("age", 20).OR().where("name", "Benjamin").OR().where("email", "benjamin@mail.com").fetchone()
```
# Change default Condition

## To AND

- `defaultAND`

## To OR

- `defaultOR`
