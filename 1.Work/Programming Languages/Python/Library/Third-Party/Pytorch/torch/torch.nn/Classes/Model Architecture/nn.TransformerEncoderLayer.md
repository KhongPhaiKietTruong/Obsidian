## Định Nghĩa 
nn.TransformerEncoderLayer dùng để khai báo một khối [[nn.TransformerEncoder]]

## Cú Pháp
```python 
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
với: 
- d_model: số chiều của mỗi token 
- nhead: số lượng head
- dim_feedforward: số chiều của layer trong mạng feedforward 

## Cách Dùng
```python
layer = nn.TransformerEncoderLayer(
    d_model=128,
    nhead=4,
    dim_feedforward=512,
    batch_first=True
)

x = torch.randn(8, 32, 128)

x_new = layer(x) # tra ve x da duoc enhance

print(output.shape)
# torch.Size([8, 32, 128])
```