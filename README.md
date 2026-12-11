# 🏫 Chatbot lớp học AI

Chatbot tĩnh 1 file HTML cho lớp học Việt Nam: **giáo viên cấu hình** môn, lớp, phong cách trả lời; **học sinh hỏi bài** ngay trên trình duyệt. Không cần máy chủ, không cần cài đặt.

## Tính năng
- Cấu hình môn học + lớp + phong cách (gợi mở không cho đáp án ngay / giải thích từng bước / ngắn gọn).
- AI chỉ hỗ trợ học tập, không làm hộ bài kiểm tra, đưa câu hỏi ngoài bài về lại bài học.
- Nút câu hỏi mẫu cho học sinh; nhớ ngữ cảnh 12 lượt gần nhất.
- Key của giáo viên lưu trên máy lớp học (localStorage), học sinh không thấy key.

## Cách dùng
1. Giáo viên lấy API key miễn phí tại [tokenharbor.ai](https://tokenharbor.ai) (tầng Free, model `:free` như `deepseek-v4.1-flash:free`, bật **free models** trong dashboard).
2. Mở `index.html`, mở mục **Cấu hình của giáo viên**, chọn môn/lớp, dán key.
3. Chiếu/mở trang cho học sinh hỏi bài.

Đổi được mọi endpoint tương thích OpenAI qua ô Endpoint + Model.

## Lưu ý
AI có thể sai — giáo viên nên theo dõi và đính chính khi cần. Không nhập dữ liệu cá nhân của học sinh vào câu hỏi.

## Giấy phép
MIT. Dự án cộng đồng của [Tiện Ích Số](https://tienichso.id.vn) phục vụ giáo dục.
