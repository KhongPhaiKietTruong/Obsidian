## Định Nghĩa
eval là [[Method]] để đưa model vào chế độ đánh giá, các layer có hành vi thay đổi tuỳ theo chế độ của model sẽ bị ảnh hưởng, nổi bật nhất là [[Drop Out]] và [[Batch Norm]] (hoặc các biển thể norm khác) 

eval() hoàn toàn khác với [[torch.inference_mode()]] nhưng hai thằng này thường được dùng chung 

