dùng để khởi tạo một [[1.Work/OOP/Theory/Object|Object]] model cho tác vụ [[1.Work/Machine Learning/Machine Learning/Type Of Tasks In ML/Image Classification/Image Classification|Image Classification]] 
```python
from transformers import AutoModelForImageClassification 
model = AutoModelForImageClassification.from_pretrained('google/vit-base-patch16-224')
```