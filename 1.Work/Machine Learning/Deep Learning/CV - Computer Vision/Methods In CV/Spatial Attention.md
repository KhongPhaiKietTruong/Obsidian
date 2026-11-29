## Định Nghĩa 
Spatial Attention là cơ chế giúp mạng CNN tập trung vào những vùng quan trọng trên [[Feature Map]] 

## Cơ Chế Hoạt Động 
- ta thực hiện trích xuất đặc trưng của ảnh ra được một [[Feature Tensor]]: (B, C, H, W)
- thực hiện [[Average Pooling]] và [[1.Work/Machine Learning/Deep Learning/CV - Computer Vision/Pooling/Spatial Pooling/Max Pooling|Max Pooling]] **theo chiều channel** cho ra hai feature map mới có shape (B, 1, H, W) 
- đưa hai vector đó qua một [[MLP (FFN)]] nhỏ để học trọng số, sau đó cộng hai vector đó lại 
- sau đó nhân vector trọng số đó vào [[Feature Tensor]] ban đầu
với nhiều kiến trúc khác, cơ chế hoạt động có thể biến đổi khác nhau 