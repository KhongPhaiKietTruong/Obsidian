## Định Nghĩa 
MHA là quá trình tính nhiều phép tính attention một cách song song, mỗi phép tính như vậy được xem là một head

mỗi phép tính attention có thể là [[Self-Attention]] hoặc [[Cross-Attention]] công thức tuỳ bài toán:

lí do mà ta thực hiện tính nhiều head là vì mỗi head ta tính sẽ thấy được những đặc trưng khác nhau của chuỗi (ví dụ: head 1: what, head 2: when, head 3: who, ...)
![[Pasted image 20260921002601.png]]
các head này có thể được tính song song với nhau trên GPU
$$
\operatorname{head}_i=\operatorname{Attention}(W_i^Q Q,W_i^K K,W_i^V V)
$$
$$
\operatorname{MultiHead}(Q,K,V)=\operatorname{concat}(\operatorname{head}_1,\operatorname{head}_2,\ldots,\operatorname{head}_h)W_O
$$
