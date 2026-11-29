## Định Nghĩa 
Spatial Attention là cơ chế giúp mạng CNN tập trung vào những vùng quan trọng trên [[Feature Map]] 
## Cơ Chế Hoạt Động 
- ta thực hiện trích xuất đặc trưng của ảnh ra được một [[Feature Tensor]]: (B, C, H, W)
- thực hiện [[Average Pooling]] và [[1.Work/Machine Learning/Deep Learning/CV - Computer Vision/Pooling/Spatial Pooling/Max Pooling|Max Pooling]] **theo chiều channel** cho ra hai feature map mới: 2x (B, 1, H, W) 
- thực hiện phép nối hai feature map đó lại: (B, 2, H, W)
- thực hiện [[Same Convolution]] với kernel size 7x7 để học mối quan hệ ngữ nghĩa của ảnh: (B, 1, H, W)
- sau đó đưa feature map đó qua lớp [[Sigmoid]] cho ra tensor trọng số: (B, 1, H, W)
- nhân tensor trọng số đó cho feature map ban đầu 

## Code 

```python
import torch
import torch.nn as nn


class SpatialAttention(nn.Module):
    def __init__(self, kernel_size=7):
        super().__init__()

        assert kernel_size in (3, 7)

        self.conv = nn.Conv2d(
            in_channels=2,
            out_channels=1,
            kernel_size=kernel_size,
            padding=kernel_size // 2,
            bias=False
        )

        self.sigmoid = nn.Sigmoid()

    def forward(self, x):
        # x: (B, C, H, W)

        # Pool along channel dimension
        avg_out = torch.mean(
            x, dim=1, keepdim=True
        )

        max_out = torch.max(
            x, dim=1, keepdim=True
        )[0]

        # Concatenate
        x = torch.cat(
            [avg_out, max_out],
            dim=1
        )

        # Generate spatial attention map
        attention = self.sigmoid(
            self.conv(x)
        )

        # Apply attention
        return x_input * attention

```

![[Pasted image 20261129141536.png|560]]