## Định Nghĩa 
Multimodal Fusion là cách kết hợp nhiều thông tin của nhiều dạng modality lại thành một dạng biểu diễn chung 
ví dụ: concat [[Embeddings]] của ảnh và text lại thành một embedding duy nhất 


## Các cách kết hợp dữ liệu 
### Early Fusion
Đưa các dạng dữ liệu qua [[Encoder]] của riêng nó cho ra [[Embeddings]] rồi kết hợp các embeddings của các dạng dữ liệu lại với nhau ![[Pasted image 20261111104515.png|501]]
### Intermediate Fusion 
Kết hợp các embeddings ở tầng trung gian 

### Late Fusion
Kết hợp các prediction 
![[Pasted image 20261111104718.png|491]]

