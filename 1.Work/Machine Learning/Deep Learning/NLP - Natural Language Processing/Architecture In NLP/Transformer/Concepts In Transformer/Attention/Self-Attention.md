kí hiệu: $A^{t}$ 

## Định Nghĩa 
Self-attention là cơ chế tính trọng số attention của một [[Token]] đối với tất cả token trong cùng một chuỗi bao gồm cả chính nó, cơ chế này cho phép một token "nhìn" với các token khác 

ví dụ:
"The cat didn’t cross the street because it was tired.”
khi xử lí "it", model sẽ gán trọng số attention cao cho "cat" vì hai từ này liên quan đến nhau 

## Thành Phần 
trong self-attention, mỗi token gồm 3 thành phần quan trọng:
- **Q (Query)**: token này đang tìm gì ?
- **K (Key)**: token này có thông tin gì ?
- **V (Value)**: token này cung cấp nội dung gì về các thông tin ?

## Ứng Dụng


## Cơ Chế Hoạt Động
### Bước 1: tính Q, K, V
giả sử đầu vào là một chuỗi gồm các token:
$$
X \in R^{N\times D}
$$
với: 
- N: số lượng token (cũng chính là batch size)
- D: số chiều của mỗi token

cách tính mỗi thành phần:
$$
\begin{align}
&Q=W_{Q}X \\
&K=W_{K}X \\
&V=W_{V}X
\end{align}
$$
<center>(có thể thấy rằng, QKV được tạo từ cùng một token X)</center>

### Bước 2: tính Attention Score 
công thức tính attention score:
$$
Scores=QK^T
$$
hiểu trực quan: $Q\times K$ ("tìm gì" và "đang có gì"), ta tính điều này giữa một token so với các token khác cho ta biết mức độ liên quan của token đó với các token khác, trong khi V cho biết nội dung của thông tin mà cả hai liên quan về 

giả sử ta có 3 token, nghĩa là ta có Q và K:
$$
Q= \begin{bmatrix} q_1 & q_2 &  q_3 \end{bmatrix}\\ \\
K= \begin{bmatrix} k_1 & k_2 & k_3 \end{bmatrix}
$$
thực hiện tính **attention score**: 
$$
QK^T= \begin{bmatrix} q_1k_1^T&q_1k_2^T&q_1k_3^T\\ q_2k_1^T&q_2k_2^T&q_2k_3^T\\ q_3k_1^T&q_3k_2^T&q_3k_3^T \end{bmatrix}
$$
hay:
$$
QK^T = \begin{bmatrix} s_{11} & s_{12} & s_{13} \\ s_{21} & s_{22} & s_{23} \\ s_{31} & s_{32} & s_{33} \end{bmatrix}
$$

$s_{ij}$ chính là các logits thô, giá trị của $s_{ij}$ càng cao thì nghĩa là mức độ liên quan của token thứ i đến token thứ j cao  


### Bước 3: scale và softmax
transformer không sử dụng trực tiếp các giá trị trong $QK^T$ mà tiến hành scale nó để giá trị không rơi vào vùng bão hòa của [[Softmax]]:
$$
\frac{QK^T}{\sqrt{d_k}}
$$
với: 
- $d_{k}$ là số chiều của cả hai vector 

giá trị sau khi scale gọi là **scaled dot product attention** 
ta thực hiện tính **attention matrix**: 
$$
A = \operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)
$$
### Bước 4: tổng hợp thông tin
thực hiện tổng hợp thông tin bằng công thức:
$$
Output=AV
$$
hay:
$$
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$
độ phức tạp thuật toán của việc tính self-attention là $O(N^2d)$



