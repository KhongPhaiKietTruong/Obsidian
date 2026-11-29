## Định Nghĩa 
torch.max() dùng để tìm ra giá trị lớn nhất trong mỗi chiều so với một chiều chỉ định, trả về một [[Tuple]] (value, index)
cú pháp: 
```python
torch.max(tensor, dim=0, keepdim=False)
```
với:
- tensor: [[Tensor]] đầu vào
- dim: chiều thực hiện tính 
- keepdim: có giữ lại chiều được tính sau khi nó trở thành 1 hay không

code ví dụ:
```python
x = torch.tensor([[1.0, 5.0, 3.0], 
                  [4.0, 2.0, 8.0]])  # Shape: (2, 3)

# Tìm theo dim=1 (ngang theo hàng, tìm cột có giá trị lớn nhất)
values, indice = torch.max(x, dim=1)

print(values)   # tensor([5., 8.]) 
print(values.shape) # (2,) 
print(indice)  # tensor([1, 2]) (vị trí tương ứng ở mỗi hàng)

values, indice = torch.max(x, dim=1, keepdim=True)

print(values.shape) # (2,1)
```