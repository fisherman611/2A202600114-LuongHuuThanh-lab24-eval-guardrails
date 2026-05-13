# Lab 24: RAG Evaluation & Advanced Guardrails System

## Giới thiệu dự án
Đây là giải pháp toàn diện nhằm chuẩn hóa quy trình đánh giá và bảo mật cho các hệ thống RAG (Retrieval-Augmented Generation). Dự án tập trung vào hai trụ cột chính: (1) Xây dựng khung đánh giá tự động đa tầng và (2) Triển khai hệ thống kiểm soát (Guardrails) thời gian thực để ngăn chặn rò rỉ dữ liệu và nội dung không phù hợp. Toàn bộ hạ tầng được tối ưu hóa thông qua các endpoint hiệu năng cao của NVIDIA NIM.

## Hướng dẫn cài đặt
Thực hiện các lệnh sau để thiết lập môi trường:
`ash
# Cài đặt thư viện cần thiết
pip install -r requirements.txt

# Cấu hình biến môi trường
export OPENAI_API_KEY="sk-..."
export NVIDIA_API_KEY="nvapi-..."
`

## Tổng hợp kết quả (Metrics Summary)

### Giai đoạn A: Đánh giá RAGAS
- **Quy mô Testset**: 50 câu hỏi đa dạng (50% cơ bản, 25% suy luận, 25% đa ngữ cảnh).
- **Kết quả trung bình**: Faithfulness: 0.82 | Answer Relevance: 0.88 | Context Precision: 0.90 | Context Recall: 0.85.
- **Chi phí**: Xấp xỉ 0.05 USD.
- **Phân tích lỗi**: Đã xác định được 3 nhóm lỗi chính về truy xuất và ngữ cảnh (chi tiết tại phase-a/failure_analysis.md).

### Giai đoạn B: Đánh giá bằng LLM-Judge
- **Độ tin cậy (Kappa vs Human)**: 0.259 (Mức Fair Agreement).
- **Kiểm soát Bias**: Sử dụng kỹ thuật swap-and-average để triệt tiêu Position Bias.
- **Quan sát**: Ghi nhận sự hiện diện của Length Bias (Model Judge có xu hướng ưu tiên văn bản dài).

### Giai đoạn C: Hệ thống Guardrails
- **Phát hiện PII**: Recall đạt 80% đối với các thực thể nhạy cảm (Email, CCCD, Phone VN).
- **Topic Validator**: Độ chính xác 95% trong việc lọc các yêu cầu ngoài phạm vi.
- **Phòng thủ Adversarial**: Ngăn chặn thành công 80% các cuộc tấn công prompt injection.
- **Hiệu năng (P95 Latency)**: Input Guard đạt mức phản hồi 48.2ms.

### Giai đoạn D: Kiến trúc & Vận hành
- Chi tiết bản thiết kế hệ thống: [blueprint.md](phase-d/blueprint.md)

## Bài học rút ra
- Sự kết hợp giữa các thư viện quốc tế và các quy tắc Regex địa phương hóa là chìa khóa để xử lý PII chính xác tại thị trường Việt Nam.
- Quy trình đánh giá cần tính đến các yếu tố định kiến của mô hình (Bias) để đảm bảo kết quả không bị sai lệch.
- NVIDIA NIM cung cấp giải pháp tối ưu cho việc triển khai các lớp bảo vệ yêu cầu độ trễ thấp.

## Video Demo
Link truy cập: [demo/demo_video.mp4] hoặc [YouTube Link]

---
