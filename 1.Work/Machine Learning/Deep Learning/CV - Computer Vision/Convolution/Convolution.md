kí hiệu trong toán học là * 

## Định Nghĩa 
Convolution là phép toán mà một ma trận được gọi là [[Filter]] sẽ "trượt" trên ma trận gốc và tính tổng có trọng số tại mỗi vị trí, ta thường sử dụng nhiều tích chập lên cùng một ảnh để học được nhiều đặc trưng khác nhau từ ảnh đó 
![[Pasted image 20261130223601.png|333]]<center>(filter phát hiện cạnh dọc và ngang)</center>
## Tại Sao Convolution Học Được Đặc Trưng Ảnh 
Ban đầu các filter sẽ được khởi tạo với trọng số ngẫu nhiên và thông qua quá trình [[Backpropagation]] các filter có trọng số phù hợp để học được các đặc trưng khác nhau từ ảnh

mấu chốt của việc mỗi filter học một loại đặc trưng khác nhau là do trọng số được khởi tạo ngẫu nhiên, nếu trọng số chúng nó khởi tạo giống nhau thì chúng nó chỉ học cùng một loại đặc trưng

> [!NOTE] Notes
> để thực hiện được phép tính tích chập thì số channels của filter và số channels của ma trận gốc sẽ phải bằng nhau 
