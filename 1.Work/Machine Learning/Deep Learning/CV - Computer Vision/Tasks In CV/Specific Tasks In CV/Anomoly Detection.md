
## Định Nghĩa
Anomoly Detection là dạng bài yêu cầu phát hiện bất thường (như vết nứt, ...)
chia thành hai dạng chính là [[1.Work/Machine Learning/Machine Learning/Type Of Tasks In ML/Image Classification/Image Classification]] và [[Image Segmentation]]  

## Đặc Điểm 
Đặc điểm chính của bài toán này là số mẫu có bất thường rất ít hoặc không có

## Giải Pháp
### Reconstruct-based Methods 
phương pháp thường dùng là [[CAE - Convolutional AutoEncoder]]:
- train model CAE học cách tái tạo ảnh bình thường (loss thường là [[MSE - Mean Squared Error]] cho mỗi giá trị pixel) 
- ở giai đoạn inference, đưa ảnh mới vào và yêu cầu model tái tạo lại ảnh đó, tính reconstruction error bằng ảnh gốc và ảnh vừa tái tạo ra, nếu giá trị cao thì ảnh đó có chứa anomoly  ([[AE - AutoEncoder]])
### Embedding Methods 
phương pháp phổ biến nhất là patchcore 
bao gồm 4 bước cơ bản:
- trích xuất feature map của các ảnh bình thường, 
- chia feature map đó ra thành các patch lưu vào bank
- khi đưa ảnh mới vào, cũng trích xuất và chia ra xong so sánh giữa nó và feature map **bình thường** gần nhất, nếu khoảng cách vượt threshold thì xem là anomoly (cách phổ biến nhất)
cách làm này code khá phức tạp, thường sử dụng thư viện có sẵn 
### Teacher-Student Methods 
### Normalizing Flow-based Methods 