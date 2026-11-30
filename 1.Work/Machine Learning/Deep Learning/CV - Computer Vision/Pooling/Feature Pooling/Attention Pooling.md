## Định Nghĩa 
Attention Pooling là cải tiến của [[Mean Pooling]] (xem tất cả [[Hidden State]] là quan trọng bằng nhau) thì loại pooling này áp dụng cơ chế attention vào để xác định những hidden state nào mới là quan trọng 
## Code
```python
class AttentionPooling(nn.Module):
    def __init__(self, embed_dim):
        super().__init__()
        self.attention = nn.Linear(embed_dim, 1)
        
    def forward(self, x):
        # x: (B, N, D)
        scores = self.attention(x)
        # (B, N, 1)
        weights = F.softmax(scores, dim=1)
        # (B, N, 1)
        output = torch.sum(weights * x, dim=1)
        # (B, D)
        return output
        
x = torch.randn(32, 196, 128)
pooling = AttentionPooling(embed_dim=128)
output = pooling(x)
print(output.shape)
# torch.Size([32, 128])

```