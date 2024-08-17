## Installing kola

Install the latest kola version with:

```bash
pip install kola
```

## Connecting and Querying

```python
import polars as pl
import kola

q = kola.Q('localhost', 1800)

# send a string query
df = q.sync("select from table")

# remote function call
df = q.sync("function_name", pl.Series("", ["sym1", "sym2"], pl.Categorical))


# define a polars dataframe
df = pl.DataFrame(
    {
        "sym": pl.Series("sym", ["a", "b", "c"], pl.Categorical),
        "price": [1, 2, 3],
    }
)

# send a polars dataframe
q.sync("upsert", "table_name", df)
```
