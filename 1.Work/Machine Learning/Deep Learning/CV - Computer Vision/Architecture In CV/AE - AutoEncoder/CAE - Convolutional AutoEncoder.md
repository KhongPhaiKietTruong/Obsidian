## Định Nghĩa 
CAE là một dạng kiến trúc cụ thể của [[AE - AutoEncoder]] khi sử dụng các lớp [[Convolution]] (conv bình thường ở [[Encoder]] và [[Transposed Convolution]] hoặc [[Upsampling]] ở [[Decoder]])
## Ứng Dụng 
- Khử nhiễu ảnh
- Phát hiện bất thường 
- Image Reconstruction 
- Image Compression 
## Nhược Điểm 
### Tái tạo anomoly
CAE có thể tái tạo anomoly trong ảnh làm ảnh hưởng đến tác vụ anomoly detection
giải pháp: giảm capacity của model, tăng độ nén của bottleneck 
### Anomoly kích thước nhỏ
Khó phát hiện anomoly có kích thước nhỏ 
giải pháp: kết hợp đặc trưng đa tỉ lệ 
## So Sánh 

|                    | CAE   | U-Net |
| ------------------ | ----- | ----- |
| Cần Ground Truth ? | Không | Có    |
|                    |       |       |
