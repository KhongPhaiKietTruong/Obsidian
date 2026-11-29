torch.mean() dùng để tính trung bình một tensor theo chiều chỉ định 
```python
torch.mean(tensor, dim=0, keepdim=False)
```
với:
- tensor: [[Tensor]] đầu vào
- dim: chiều thực hiện tính 
- keepdim: có giữ lại chiều được tính sau khi nó trở thành 1 hay không
ví dụ:
```python
x = torch.tensor([[1.0, 2.0, 3.0], 
                  [4.0, 5.0, 6.0]])  # Shape: (2, 3)

# dim=None (tính tổng tất cả phần tử của tensor):
res = torch.mean(x) 
print(res) # tensor(3.5)

# dim=0 (tính theo các hàng, gom các phần tử của các hàng kháu nhau lại):
mean_col = torch.mean(x, dim=0)
print(mean_col)  # tensor([2.5, 3.5, 4.5]), Shape: (3,)

mean_col = torch.mean(x, dim=0, keepdim=True)
print(mean_col)  # tensor([2.5, 3.5, 4.5]), Shape: (3, 1)

# dim=1 (tính ngang theo các cột, gom các cột lại):
mean_row = torch.mean(x, dim=1)
print(mean_row)  # tensor([2., 5.]), Shape: (2,)
```