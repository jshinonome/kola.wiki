## Utilities

### Generate IPC

```python
import polars as pl
from kola import generate_ipc

df = pl.DataFrame(
    {
        "sym": pl.Series("sym", ["a", "b", "c"], pl.Categorical),
        "price": [1, 2, 3],
    }
)
# without compression, -8!
buffer = generate_ipc("sync", False, ["upd", "table", df])

# with compression, -18!
buffer = generate_ipc("sync", True, ["upd", "table", df])
```
