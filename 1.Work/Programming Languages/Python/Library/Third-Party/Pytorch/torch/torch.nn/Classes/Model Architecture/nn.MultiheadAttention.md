## Định Nghĩa
nn.MultiheadAttention là một [[1.Work/OOP/Theory/Class|Class]] dùng để thực hiện [[MHA - Multi-Head Attention]] 
cú pháp:
```python
nn.MultiheadAttention(embed_dim, num_heads)
```
- embed_dim: số chiều [[Embeddings]] của mỗi token input
- num_heads: số lượng head 
- dropout: tỉ lệ [[Drop Out]] 