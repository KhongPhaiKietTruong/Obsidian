## Định Nghĩa
nn.MultiheadAttention là một [[1.Work/OOP/Theory/Class|Class]] dùng để thực hiện [[MHA - Multi-Head Attention]] ([[Self-Attention]] hoặc [[Cross-Attention]])
cú pháp:
```python
mha = nn.MultiheadAttention(embed_dim, num_heads, kdim=None, vdim=None, dropout=0.0, batch_first=False)
```
- embed_dim: số chiều [[Embeddings]] của **query** và cũng là số chiều của ouput 
- num_heads: số lượng head 
- kdim: số chiều của embedding **key**
- vdim: số chiều của embedding **value**
- dropout: tỉ lệ [[Drop Out]] 
- batch_first: tensor input có chiều đầu tiên thể hiện batch size 
lưu ý: 
- embed_dim phải chia hết cho num-heads
- embed_dim, kdim, vdim có thể khác nhau 

> [!NOTE]
> khi khai báo kdim, vdim thì bên trong nn.MultiheadAttention sẽ tự động thực hiện linear projection (dùng một lớp [[FC - Fully Connected Layer]]) để đưa về cùng chiều kdim, vdim mà ta đã chỉ định

giá trị mặc định thường sử dụng:
```python
mha = nn.MultiheadAttention(embed_dim=256, num_heads=4, dropout=0.1, batch_first=True)
``` 
## Sử Dụng 
cú pháp:
```python
output, attn_weights = mha(query, key, value, need_weights=False)
```
với:
- query, key, value chính là embedding input, shape của 3 thành này (B, N, D): 
	- số chiều embedding D của key có thể khác value nếu có chỉ định tham số kdim và vdim
	- số lượng token của query có thể khác hai thằng còn lại
- output: embedding phiên bản được cải thiện chất lượng của embedding của input, có shape giống input
- attn_weights: ma trận trọng số attention, thường ít được sử dụng (thường dùng trong việc vẽ attention map, nghiên cứu)

code ví dụ:
```python
mha = nn.MultiheadAttention(embed_dim=128, num_heads=4, dropout=0.1, batch_first=True)

x = torch.randn(8, 32, 128)

# hoc mqh giua 32 vector 
output, attn_weights = mha(query=x, key=x, value=x)

print(output.shape) # tra ve x da duoc enhanced bang attention
print(attn_weights.shape)
```