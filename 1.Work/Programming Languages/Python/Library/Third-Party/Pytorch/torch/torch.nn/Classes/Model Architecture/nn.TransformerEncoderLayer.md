## Định Nghĩa 
nn.TransformerEncoderLayer dùng để khai báo một khối [[nn.TransformerEncoder]]

## Cú Pháp
```python 
import torch
import torch.nn as nn

layer = nn.TransformerEncoderLayer(
    d_model=128,
    nhead=4,
    dim_feedforward=512,
    dropout=0.1,
    activation="gelu",
    batch_first=True,
    norm_first=False,
    bias=True
)
```