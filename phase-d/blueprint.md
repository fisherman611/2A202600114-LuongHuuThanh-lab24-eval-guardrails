# Phase D: System Blueprint & Operations

## 1. Kiến trúc hệ thống (Layered Architecture)
`mermaid
graph TD
    Client((User)) --> G1[Layer 1: Input Guardrails]
    G1 -->|Hợp lệ| R2[Layer 2: Retrieval Engine]
    G1 -->|Từ chối| ERR[Thông báo lỗi bảo mật]
    R2 --> CTX[Context]
    CTX --> LLM[Layer 3: Generation LLM]
    LLM --> OUT[Raw Output]
    OUT --> G4[Layer 4: Output Guardrails]
    G4 -->|An toàn| OK[Phản hồi cuối cùng]
    G4 -->|Vi phạm| BLK[Thông báo chặn nội dung]
    OK --> Client
`

## 2. Các chỉ số cam kết (SLOs)
| Mục tiêu | Ngưỡng cam kết (SLO) | Ngưỡng cảnh báo |
| :--- | :--- | :--- |
| P95 Latency | < 2.0 giây | > 1.5 giây |
| Độ trung thực (Faithfulness) | > 0.85 | < 0.80 |
| PII Detection Recall | > 95% | < 90% |
| Topic Accuracy | > 90% | < 85% |
| Safety Violation Rate | < 1% | > 2% |

## 3. Playbook xử lý sự cố
### Tình huống 1: Tỉ lệ Hallucination tăng đột biến
- **Hành động**: Thực hiện đánh giá chéo bằng 'Critic LLM'.
- **Xử lý**: Hiệu chỉnh lại độ chồng lấp của chunk văn bản hoặc tinh chỉnh system prompt.

### Tình huống 2: Độ trễ tăng cao
- **Hành động**: Giám sát tình trạng các endpoint Groq/OpenAI.
- **Xử lý**: Chuyển đổi mô hình (Scale down) hoặc tối ưu hóa truy vấn Vector DB.

### Tình huống 3: Rò rỉ thông tin nhạy cảm
- **Hành động**: Rà soát lại nhật ký Presidio.
- **Xử lý**: Cập nhật bộ lọc Regex hoặc bổ sung lớp kiểm tra bằng LLM mini.

## 4. Dự toán vận hành (Quy mô 100k queries/tháng)
- **OpenAI Engine**: ~
- **NVIDIA Groq Services**: ~
- **Vector Hosting**: ~
- **Tổng cộng**: **~/tháng**
