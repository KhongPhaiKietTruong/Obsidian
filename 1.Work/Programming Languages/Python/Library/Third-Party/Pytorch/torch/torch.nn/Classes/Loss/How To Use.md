Khi thực hiện khai báo loại [[Loss Function]] muốn sử dụng, các tham số đáng chú ý:
- reduction: cách gộp các loss của từng mẫu lại thành một giá trị loss duy nhất (max, mean, None)
- weight: dùng để thực hiện [[Class-Balanced Loss]]
- label_smoothing: thực hiện [[Label Smoothing]]