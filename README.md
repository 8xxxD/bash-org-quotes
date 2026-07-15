 Because its really just multiplayer notepad. 

# bash.org quotes

The original bash.org quote database: 21,092 IRC quotes, provided in multiple formats.

## Files

| file | format | size |
|------|--------|------|
| `quotes.json` | JSON array | 6.3 MB |
| `quotes.parquet` | Apache Parquet (zstd) | 2.65 MB |
| `quotes.feather` | Arrow IPC / Feather v2 (zstd) | 2.54 MB |

## Schema

| column | type | description |
|--------|------|-------------|
| `id` | int64 | quote id (sequential; lower ≈ older submission) |
| `votes` | int64 | net score |
| `text` | string | the quote, with HTML entities and `<br>` line breaks |

## Usage

```python
import pandas as pd
df = pd.read_parquet("quotes.parquet")   # or pd.read_feather("quotes.feather")

import html
def clean(t): return html.unescape(t).replace("<br>", "\n").strip()
```
