## Định Nghĩa 
Spatial Attention là cơ chế giúp mạng CNN tập trung vào những vùng quan trọng trên [[Feature Map]] 

## Cơ Chế Hoạt Động 
- ta thực hiện trích xuất đặc trưng của ảnh ra được một [[Feature Tensor]]: (B, C, H, W)
- thực hiện [[Average Pooling]] và [[1.Work/Machine Learning/Deep Learning/CV - Computer Vision/Pooling/Spatial Pooling/Max Pooling|Max Pooling]] **theo chiều channel** cho ra hai feature map mới có shape (B, 1, H, W) 
- thực hiện phép nối hai feature map đó lại thành (B, 2, H, W)
- thực hiện [[Same Convolution]] với kernel size 7x7 

![[Pasted image 20261129141536.png|560]]