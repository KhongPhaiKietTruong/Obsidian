## Định Nghĩa 
Weight Decay là một phương pháp [[Regularization]] mà ta thực hiện giảm tham số đi một tí ở mỗi bước 
$$\theta_{t+1} = (1 - \alpha\lambda)\theta_t$$
với: 
- $\theta$ là [[Learnable Parameters]] 
- $\alpha$ là [[Base Learning Rate]] 
- $\lambda$ là [[Weight Decay Factor]] 
## Code
```python
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-4, weight_decay=1e-2)
```