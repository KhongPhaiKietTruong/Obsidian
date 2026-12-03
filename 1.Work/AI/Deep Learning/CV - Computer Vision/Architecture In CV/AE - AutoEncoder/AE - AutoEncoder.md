## Định Nghĩa 
AutoEncoder là một họ kiến trúc học không giám sát với ý tưởng nén dữ liệu đầu vào thành một dạng cô đọng, sau đó thực hiện khôi phục lại dữ liệu ban đầu từ phần cô đọng đó rồi so sánh giữa dữ liệu do nó tái tạo được với dữ liệu gốc để học

Các thành phần chính của AutoEncoder gồm:
- [[Encoder]]
- Bottleneck / Latent Space 
- [[Decoder]]![[Pasted image 20261001212657.png|415]]
## Ứng Dụng 
- Phát hiện bất thường (dữ liệu bất thường thì sai số tái tạo sẽ cao)
- Khử nhiễu 
- Giảm chiều dữ liệu 
## Kiến Trúc Cụ Thể 
- [[CAE - Convolutional AutoEncoder]] 
- [[DAE - Denoising AutoEncoder]] 