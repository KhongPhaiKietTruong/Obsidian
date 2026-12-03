## Định Nghĩa 
LangGraph là framework thuộc hệ sinh thái của [[LangChain]] dùng để xây dựng các ứng dụng tích hợp AI Agent có khả năng:
- thực hiện nhiều bước: thay vì đưa vào input cho LLMs rồi nhận lại ouput, thì AI Agent có thể thực hiện nhiều tác vụ liên tục (phân tích input, tìm câu trả lời, tổng hợp lại thành báo cáo) rồi mới đưa ra output, kết quả từ bước trước có thể là input của bước hiện tại và agent cũng có khả năng quay lại bước trước nếu kết quả không đạt yêu cầu 
- truy trì trạng thái: khi thực hiện nhiều bước công việc, agent cần có kết quả của những bước trước đó, thông tin đó được lưu trong state 
- đưa ra quyết định
- phối hợp các agents với nhau 
LangGraph xây dựng một đồ thị gồm các node và edge biểu diễn cho workflow làm việc của agent
## Các Khái Niệm Chính 
### State
State là các thông tin được agent nắm giữ hiện tại (input người dùng, kết quả từ bước trước
### Nodes
Một đơn vị xử lí trong đồ thị
### Edges
Luồng di chuyển giữa các node 
### Conditional Edges
Cho phép agent quyết định node để đi tiếp theo 
