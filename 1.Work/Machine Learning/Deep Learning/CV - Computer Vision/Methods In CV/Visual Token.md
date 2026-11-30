feature map: F
VK: visual token 
## Định Nghĩa 
Visual token là một vector [[Feature Representation]] biểu diễn đặc trưng cho một vùng ảnh, là dạng biểu diễn đặc trưng thay cho feature map để các mô hình transformer-based có thể hiểu được (VK cũng giống như [[Token]] nhưng thay vì biểu diễn text thì nó biểu diễn ảnh)
VK có dạng:  $$X_{token} \in (B, N, D)$$ với:
- B: batch size
- N: số lượng visual token 
- D: số chiều của vector token 
## Cách Tạo Visual Token 
### Path-based Tokenization
đây là cách làm của [[ViT]] 
### Feature Map-based Tokenization 
Dùng một [[Feature Extractor]] để trích xuất đặc trưng từ ảnh, sau đó ta biến F đó thành các VK bằng các bước sau:
- flatten [[Spatial Size]] của F: (B, C, H, W) -> (B, C, H\*W)
- ta xem mỗi vị trí có toạ độ (b, :, i, j) $\in$ (B, C, H, W) của F là một VK, do đó ta sắp xếp lại: (B, C, H\*W) -> (B, H\*W, C) (có H\*W số lượng vector VK, mỗi VK có C chiều )
- linear projection, kiến trúc transformer có thể yêu cầu số chiều mỗi token, ta có thể dùng một lớp [[FCN - Fully Convolutional Network]] để thực hiện điều đó: (B, H\*W, C) -> (B, H\*W, C_new)
## Ứng Dụng
- dùng làm input cho các kiến trúc Transformer-based (như [[VLM]], [[ViT]], ...)