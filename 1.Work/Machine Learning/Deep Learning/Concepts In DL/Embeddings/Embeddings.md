kí hiệu: e
## Định Nghĩa 
Embeddings là các [[Vector]] chứa các giá trị số biểu diễn cho dữ liệu (như ảnh, một từ, .. ) nằm trong một không gian embedding mà khoảng cách giữa các embedding thể hiện sự tương đồng về mặt ngữ nghĩa giữa chúng 
## Đặc Điểm 
- một đặc trưng quan trọng của embeddings là hai mẫu dữ liệu có mối quan hệ tương đồng nhau thì embeddings của hai mẫu đó cũng nằm gần nhau trong không gian vector 
- số chiều của một embedding cũng chính là số [[Hidden Feature]] của mẫu dữ liệu mà nó biểu diễn 
## Đo Lường Độ Tương Đồng 
ta có thể tính độ tương đồng giữa hai embedding bằng:
- [[Cosine Similarity]]
- [[1.Work/Math For Data Science/Math/Euclidean Distance]]
- [[Dot product]]
## Khác Biệt So Với Feature Vector
|                                                    | Embedding | Feature Vector |
| :------------------------------------------------: | :-------: | :------------: |
| Các vector có ý nghĩa về<br>mặt không gian không ? |    Có     |     Không      |

