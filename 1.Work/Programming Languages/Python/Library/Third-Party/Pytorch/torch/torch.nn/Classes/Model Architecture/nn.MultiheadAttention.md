## Định Nghĩa
nn.MultiheadAttention là một [[1.Work/OOP/Theory/Class|Class]] dùng để thực hiện [[MHA - Multi-Head Attention]] ([[Self-Attention]] hoặc [[Cross-Attention]])
cú pháp:
```python
mha = nn.MultiheadAttention(embed_dim, num_heads, kdim, vdim, dropout=0.0, batch_first=False)
```
- embed_dim: số chiều [[Embeddings]] của mỗi token input 
- num_heads: số lượng head 
- kdim:
- vdim:
- dropout: tỉ lệ [[Drop Out]] 
- batch_first: tensor input có chiều đầu tiên thể hiện batch size 

giá trị mặc định thường sử dụng:
```python
mha = nn.MultiheadAttention(embed_dim=128, num_heads=4, dropout=0.1, batch_first=True)
```
## Sử Dụng 
cú pháp:
```python
output, attn_weights = mha(query, key, value, need_weights=False)
```
với:
- query, key, value chính là embedding input, shape của 3 thành phần này phải giống nhau
- output: embedding phiên bản được cải thiện chất lượng của embedding của input, có shape giống input
- attn_weights: ma trận trọng số attention, thường ít được sử dụng (thường dùng trong việc vẽ attention map, nghiên cứu)

code ví dụ:
```python
mha = nn.MultiheadAttention(embed_dim=128, num_heads=4, dropout=0.1, batch_first=True)

x = torch.randn(32, 32, 128)

output, attn_weights = mha(query=x, key=x, value=x)

print(output.shape) #
print(attn_weights.shape)
```