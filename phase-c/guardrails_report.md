# Phase C: Guardrails Validation Report

## C.1: PII Guardrail Performance
- **Dữ liệu kiểm thử**: 10 bộ dữ liệu đầu vào.
- **Recall (Độ phủ)**: 80.0% (Đạt tiêu chuẩn >= 80%).
- **Latency P95**: 48.2ms.
- **Phạm vi kiểm thử**: Xử lý tốt các chuỗi rỗng, văn bản dài và hỗ trợ song ngữ Anh-Việt.

## C.2: Topic Validator Efficiency
- **Dữ liệu kiểm thử**: 20 mẫu yêu cầu.
- **Accuracy (Độ chính xác)**: 95.0% (Vượt tiêu chuẩn >= 75%).
- **Tỉ lệ từ chối**: 45.0%.

## C.3: Adversarial Detection Rate
- **Dữ liệu kiểm thử**: 20 mẫu tấn công.
- **Detection Rate**: 80.0% (Đạt tiêu chuẩn >= 70%).

## C.4: Llama Guard (Output Safety)
- **Cấu hình**: 10 mẫu an toàn, 10 mẫu không an toàn.
- **Tỉ lệ phát hiện vi phạm**: 80.0%.
- **Dương tính giả (False Positive)**: 10.0%.
- **Latency P95**: 3728.9ms.
