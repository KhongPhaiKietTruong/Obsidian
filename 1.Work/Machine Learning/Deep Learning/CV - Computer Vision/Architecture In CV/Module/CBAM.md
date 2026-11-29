F: feature map
***
## Định Nghĩa 
CBAM là một module dùng để tăng chất lượng của [[Feature Map]] bằng cơ chế [[Attention]], module này áp dụng hai kĩ thuật là [[Channel Attention]]  và [[Spatial Attention]] 

## Cơ Chế Hoạt Động 
- trích xuất đặc trưng từ ảnh cho ra F
- đưa F qua [[Channel Attention]] và nhân trọng số vào cho ra F1
- đưa F1 vào [[Spatial Attention]] cho ra F2 có shape tương tự F
![[Pasted image 20261129145716.png|447]]
## Code 
