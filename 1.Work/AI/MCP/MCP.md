viết tắt của Model Context Protocol 

## Định Nghĩa 
MCP là một giao thức chuẩn hoá cách mà AI kết nối và tương tác đến những dịch vụ, dữ liệu và công cụ bên ngoài 

khác với [[API]] vốn dùng cho website, dev sử dụng định dạng json, nếu dùng API cho AI, với mỗi endpoint có ý nghĩa riêng của nó thì ta phải tự viết tài liệu kĩ thuật cho LLM đọc để hiểu từng cái endpoint, đấy là chưa nói đến việc trong mỗi endpoint lại có định dạng input/output khác nhau, MCP chính là API phiên bản được chuẩn hoá để LLM có thể sử dụng một cách dễ dàng hơn

## Vấn đề MCP giải quyết 
trước khi có MCP, AI có thể giao tiếp với các dịch vụ ngoài bằng [[API]] hoặc [[Function Calling]], tuy nhiên với mỗi một hệ thống thì ta phải viết cách tích hợp riêng cho hệ thống đó, MCP giúp ta kết nối tới nhiều hệ thống mà không cần phải làm việc đó 

## Kiến trúc MCP
MCP bao gồm 3 thành phần chính:
- [[MCP Host]] 
