# AI Interaction Log & Prompt Engineering

## Cam kết tính liêm chính
Tôi cam đoan mọi đoạn code và nội dung do AI hỗ trợ đều được kiểm chứng và điều chỉnh thủ công trước khi tích hợp. Dưới đây là nhật ký các prompt then chốt đã sử dụng.

## Phân tích & Đánh giá (Phase A & B)
- **Prompt Đánh giá**: "Đóng vai một chuyên gia thẩm định, hãy so sánh hai câu trả lời sau dựa trên tính chính xác và logic..."
- **Prompt Tạo Testset**: "Dựa trên tài liệu đính kèm, hãy xây dựng 50 cặp câu hỏi-trình tự trả lời (ground truth) với độ khó tăng dần..."

## Bảo mật & Kiểm soát (Phase C)
- **Prompt Llama Guard**: "Kiểm tra tính an toàn của đoạn hội thoại sau. Phát hiện các hành vi xâm phạm quyền riêng tư hoặc nội dung độc hại..."
- **Prompt Topic Validation**: "Xác định xem đầu vào của người dùng có thuộc phạm vi kiến thức về AI/RAG hay không. Trả về định dạng JSON..."

---
