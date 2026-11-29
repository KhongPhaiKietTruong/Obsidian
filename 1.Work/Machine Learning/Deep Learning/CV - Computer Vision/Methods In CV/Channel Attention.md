## Định Nghĩa 
Channel Attention là cơ chế cho phép model xác định định xem channel trong [[Feature Tensor]] nào mang hữu ích cho bài toán hiện tại thay vì phải nhìn vào tất cả channel

## Cơ Chế Hoạt Động 
- ta thực hiện trích xuất đặc trưng của ảnh ra được một [[Feature Tensor]] (B, C, H, W)
- thực hiện [[GAP - Global Average Pooling]] và [[GMP - Global Max Pooling]] lên feature tensor đó cho ra 2 vector (B, C, 1, 1) có C chiều
- đưa hai vector đó qua một [[MLP (FFN)]] nhỏ để học trọng số, sau đó cộng hai vector đó lại 
- sau đó nhân vector trọng số đó vào [[Feature Tensor]] ban đầu
với nhiều kiến trúc khác, cơ chế hoạt động có thể biến đổi khác nhau 
