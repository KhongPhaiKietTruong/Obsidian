F: feature map
***
## Định nghĩa
GAP là [[Spatial Max Pooling|Spatial Max Pooling]] với pool size = [[Spatial Size]] của [[Feature Map]], output sẽ là một F có spatial size bằng 1 

ví dụ: (32, 512, 244, 244) -> GAP -> (32, 512, 1, 1)
## Ứng Dụng 
dùng để chuyển F thành [[Feature Vector]]