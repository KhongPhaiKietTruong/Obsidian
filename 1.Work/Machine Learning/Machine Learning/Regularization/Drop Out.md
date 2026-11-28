## Định Nghĩa
Drop out là phương pháp tắt ngẫu nhiên một phần các neuron, giúp model học đa dạng hơn thay vì chỉ phụ thuộc vào một số đặc trưng nhất định (drop out có thể tắt các neuron là biểu diễn cho "mắt mèo", buộc model phải nhìn vào các đặc trưng khác như thân, tai để xác định đó là mèo)
## Đặc Điểm 
- các neuron sẽ bị tắt ngẫu nhiên theo một tỉ lệ chỉ định với mỗi batch được truyền vào
## Tác Dụng 
- có tác dụng [[Regularization]] lên mô hình
- giúp ta giảm [[Overfitting - High Variance]] ngăn ngừa hiện tượng [[Neural Network]] phụ thuộc nhiều vào một số [[Neuron]] 
- tăng tính [[Generalization]]  

## Nhược Điểm 
nếu prob_keep quá thấp có thể khiến mô hình bị [[Underfitting - High Bias]] do tắt quá nhiều neuron
## Vị Trí Sử Dụng
Thường nằm đằng sau [[Activation Layer]] và trước [[FC - Fully Connected Layer]] 
## Drop Out ở Test Time 
Giả sử [[Neural Network]] ta có thực hiện dropout với prob_keep = 75% thì mỗi layer cho ra ~ 0.75A thì [[Weight]] mà ta học được cũng tương ứng theo giá trị 0.75A đó, khi ta thực hiện [[Inference]] thì sẽ không có thành phần dropout thì mỗi layer cho ra A, điều này dẫn đến ta áp dụng các trọng số học được từ 0.75A lên A (từ lớp trước truyền đến) gây ra sự **không khớp** khiến mô hình dự đoán rất tệ do đó ta phải nhân các activations lúc inference cho một hệ số scale nữa, gây tăng chi phí tính toán, do đó ta dùng [[Inverted Dropout Layer]] để giải quyết vấn đề này 