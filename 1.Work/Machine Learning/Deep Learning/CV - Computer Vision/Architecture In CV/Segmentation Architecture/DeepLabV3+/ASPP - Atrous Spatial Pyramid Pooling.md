## Định Nghĩa 
ASPP là một loại [[Neck]] giúp kết hợp nhiều [[Feature Map]] được tạo ra bởi nhiều [[Dilated Convolution]] có dilation rate khác nhau, mỗi feauture map được kết hợp có [[Receptive Field]] riêng giúp model "nhìn" được cả những chi tiết cục bộ lẫn toàn cục 

khi đưa một [[Feature Tensor]] vào ASPP thì output cho ra có [[Spatial Size]] không đổi nhưng số channel thì có 
![[Pasted image 20261116151638.png|428]]