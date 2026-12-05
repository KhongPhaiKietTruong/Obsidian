## Định Nghĩa 
DataFrame.reset_index() dùng để đặt lại index cho df, mặc định sẽ biến index cũ thành một cột mới trong df, truyền đối số cho tham số drop để giải quyết việc này 
thường dùng để đặt lại index của một df khi df đó là kết quả của một thao tác lọc df 
```python
df = df.reset_index(drop=True)
```
từ 
```
    name    age
2   Kiệt     23
5   Bình     21 
9  Cường     22

```
thành
```
    name    age
0   Kiệt     23
1   Bình     21
2  Cường     22
```