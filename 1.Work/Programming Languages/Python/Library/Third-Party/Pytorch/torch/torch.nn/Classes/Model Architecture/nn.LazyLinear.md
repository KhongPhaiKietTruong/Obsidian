## Định Nghĩa 
nn.LazyLinear dùng để khai báo một [[FC - Fully Connected Layer]] mà không cần phải khai báo in_features vì nó sẽ tự suy luận
```python
self.classifier = nn.Sequential(
    nn.Flatten(),
    nn.LazyLinear(output_shape)
)
```


> [!WARNING] 
> in_features của nn.LazyLinear sẽ được suy luận ra ở lần đầu, sau đó nó biến thành [[nn.Linear]] bình thường 

