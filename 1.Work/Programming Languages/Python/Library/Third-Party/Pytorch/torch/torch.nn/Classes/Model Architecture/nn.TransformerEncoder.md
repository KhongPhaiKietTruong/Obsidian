## Định Nghĩa 
nn.TransformerEncoder dùng để khai báo block gồm nhiều [[nn.TransformerEncoderLayer]]  

## Cú Pháp 
```python 
nn.TransformerEncoder(
    encoder_layer,
    num_layers,
    norm=None,
    enable_nested_tensor=True,
    mask_check=True
)
```
với:
- encoder_layer: số lượng transformer layer 

## Sử Dụng 
```python
import torch
import torch.nn as nn

layer = nn.TransformerEncoderLayer(
    d_model=128,
    nhead=4,
    dim_feedforward=512,
    dropout=0.1,
    batch_first=True
)

encoder = nn.TransformerEncoder(
    encoder_layer=layer,
    num_layers=3
)

x = torch.randn(8, 32, 128)

# Học mối quan hệ giữa 32 vector
output = encoder(x)

print(output.shape)
# torch.Size([8, 32, 128])
```