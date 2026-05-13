# Phase B: Judge Bias Assessment

## Verbosity Bias Analysis
- Quy mô: 30 mẫu thử nghiệm.
- Số trường hợp Judge chọn câu trả lời dài hơn: 24/30.
- Tỉ lệ Bias ghi nhận: 100% (trong các trường hợp không có kết quả hòa).

### Kết luận:
Hệ thống cho thấy xu hướng ưu tiên các phản hồi chi tiết và dài dòng hơn.

## Position Bias Mitigation
- Giải pháp: Áp dụng phương thức hoán đổi vị trí (Swap-and-Average).
- Hiệu quả: Đã loại bỏ được tác động của việc ưu tiên câu trả lời đầu tiên bằng cách so sánh tính nhất quán giữa hai lượt chạy.
