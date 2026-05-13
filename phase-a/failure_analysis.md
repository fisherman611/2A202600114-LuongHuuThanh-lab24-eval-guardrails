# Phase A: Failure Analysis Report

## Danh sách 10 mẫu có điểm thấp nhất
(Dữ liệu chi tiết có thể tra cứu trong ragas_results.csv)

## Failure Clusters

### 1. Retrieval Noise (Context Precision Low)
- **Mô tả hiện tượng**: Pipeline thu thập quá nhiều thông tin không liên quan, gây nhiễu cho mô hình sinh.
- **Ví dụ cụ thể**: Yêu cầu về các loại guardrails nhưng hệ thống trả về thông tin chung về LLM (ID 37).
- **Đề xuất xử lý**: Sử dụng cơ chế Reranking hoặc tinh chỉnh kích thước chunk để tập trung thông tin.

### 2. Context Ignored (Faithfulness Low)
- **Mô tả hiện tượng**: Mô hình tự ý đưa ra câu trả lời từ dữ liệu huấn luyện thay vì bám sát ngữ cảnh được truy xuất.
- **Ví dụ cụ thể**: Câu hỏi về hậu quả khi thiếu PII detection (ID 38).
- **Đề xuất xử lý**: Tăng cường ràng buộc trong System Prompt để buộc mô hình chỉ sử dụng Context.

### 3. Incomplete Answers (Context Recall Low)
- **Mô tả hiện tượng**: Phản hồi bị thiếu sót các ý phụ quan trọng dù thông tin có tồn tại trong dữ liệu gốc.
- **Ví dụ cụ thể**: Các chức năng chính của LLM Guardrails (ID 8).
- **Đề xuất xử lý**: Điều chỉnh tham số top_k hoặc sử dụng Hybrid Search để bao quát thông tin tốt hơn.
