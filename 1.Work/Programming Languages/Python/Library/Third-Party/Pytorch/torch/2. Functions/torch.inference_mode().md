## Định Nghĩa 
torch.inference_mode có chức năng tương tự như [[torch.no_grad()]] nhưng tối ưu thêm nhiều thứ hơn để thực hiện quá trình inference 

```python
with torch.inference_mode():
        for X, y in test_dataloader:
        ...
```

## Ứng Dụng
- dùng khi ta cần thực hiện inference để cho ra dự đoán và không cần tính toán gì thêm