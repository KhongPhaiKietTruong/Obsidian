## Định Nghĩa 
torch.optim là module nằm trong thư viện pytorch dùng để định nghĩa các loại [[Optimizer]] 

## Code 
```python
optimizer = torch.optim.AdamW([{"params": model.backbone.parameters(), "lr": 1e-5}], lr=3-4)
```