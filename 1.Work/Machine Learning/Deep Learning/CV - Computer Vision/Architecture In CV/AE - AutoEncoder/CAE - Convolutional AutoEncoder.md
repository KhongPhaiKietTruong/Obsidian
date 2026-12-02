## Định Nghĩa 
CAE là một dạng kiến trúc cụ thể của [[AE - AutoEncoder]] khi sử dụng các lớp [[Convolution]] (conv bình thường ở [[Encoder]] và [[Transposed Convolution]] hoặc [[Upsampling]] ở [[Decoder]])
## Ứng Dụng 
- Khử nhiễu ảnh
- Phát hiện bất thường 
- Image Reconstruction 
- Image Compression 
## Nhược Điểm 
- CAE có thể tái tạo anomoly trong ảnh (ảnh hưởng đến tác vụ anomoly detection)
- Khó phát hiện anomoly có kích thước nhỏ (có thể giảm bớt bằng cách sử dụng nhiều feature map có scale khác nhau) 

## So Sánh 

|                    | CAE   | U-Net |
| ------------------ | ----- | ----- |
| Cần Ground Truth ? | Không | Có    |
|                    |       |       |
