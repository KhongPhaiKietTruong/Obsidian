## Định Nghĩa 
Channel Attention là cơ chế cho phép model xác định định xem channel trong [[Feature Tensor]] nào mang hữu ích cho bài toán hiện tại thay vì phải nhìn vào tất cả channel

## Cơ Chế Hoạt Động 
- ta thực hiện trích xuất đặc trưng của ảnh ra được một [[Feature Tensor]] (B, C, H, W)
- thực hiện [[GAP - Global Average Pooling]] và [[GMP - Global Max Pooling]] lên feature tensor đó cho ra 2 vector (B, C, 1, 1) có C chiều
- đưa hai vector đó qua một [[MLP (FFN)]] nhỏ để học trọng số, sau đó cộng hai vector đó lại 
- sau đó nhân vector trọng số đó vào [[Feature Tensor]] ban đầu
với nhiều kiến trúc khác, cơ chế hoạt động có thể biến đổi khác nhau 
![[Pasted image 20261129145808.png]]
## Code
```python
import torch
import torch.nn as nn

class ChannelAttention(nn.Module):
    def __init__(self, in_channels, reduction=16):
        super().__init__()
        self.avg_pool = nn.AdaptiveAvgPool2d(1)
        self.max_pool = nn.AdaptiveMaxPool2d(1)
        self.mlp = nn.Sequential(
            nn.Conv2d(in_channels, in_channels // reduction, 1, bias=False),
            nn.ReLU(inplace=True),
            nn.Conv2d(in_channels // reduction, in_channels, 1, bias=False),
        )
        self.sigmoid = nn.Sigmoid()

    def forward(self, x):
        avg_out = self.mlp(self.avg_pool(x))
        max_out = self.mlp(self.max_pool(x))
        attn = self.sigmoid(avg_out + max_out)  # (B, C, 1, 1)
        return x * attn
```