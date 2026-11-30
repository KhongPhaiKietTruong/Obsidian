feature map: F
## Định Nghĩa 
Visual token là một vector [[Feature Representation]] biểu diễn đặc trưng cho một vùng ảnh, là dạng biểu diễn đặc trưng thay cho feature map để các mô hình transformer-based có thể hiểu được (visual token cũng giống như [[Token]] nhưng thay vì biểu diễn text thì nó biểu diễn ảnh)
visual token có dạng:  $$X_{token} \in (B, N, D)$$ với:
- B: batch size
- N: số lượng visual token 
- D: số chiều của vector token 
## Cách Tạo Visual Token 
### Path-based Tokenization
đây là cách làm của [[ViT]] 
### Feature Map-based Tokenization 
Dùng một [[Feature Extractor]] để trích xuất đặc trưng từ ảnh, sau đó ta biến F đó thành các visual token bằng các bước sau:
- flatten [[Spatial Size]] của F: (B, C, H, W) -> (B, C, H\*W)
- ta xem mỗi vị trí có toạ độ (b, :, i, j) $\in$ (B, C, H, W) của F là một visual token
- 
## Ứng Dụng
- dùng làm input cho các kiến trúc Transformer-based (như [[VLM]], [[ViT]], ...)