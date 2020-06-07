### Working with large datasets
Working with single cell data can be quite demanding both in terms of computational power and memory consumption – even in a server setting. If you are experiencing long loading times, try the following approach to decrease memory workload and speed up things:

```python
import numpy as np
import pandas as pd
import cellex as cx

data = pd.read_csv("./data.csv", index_col=0, dtype="np.float32")
metadata = pd.read_csv("./metadata.csv", index_col=0)

eso = cx.ESObject(data=data, annotation=metadata, verbose=True)
```

By setting `dtype="np.float32"`, we decrease the memory load significantly.