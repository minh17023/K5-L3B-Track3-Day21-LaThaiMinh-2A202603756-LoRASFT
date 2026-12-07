# LAB 21 · Nhóm

Tên nhóm: LaThaiMinh (Cá nhân / Nhóm 1 người) · Lớp: L3B · Repo: K5-L3B-Track3-Day21-LaThaiMinh-2A202603756-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | La Thái Minh (trưởng nhóm) | 2A202603756 | Thực hiện toàn bộ CP1–CP4, phân tích kết quả & viết báo cáo | có |

# Cá nhân

## LaThaiMinh-2A202603756

- Checkpoint đã làm: CP1, CP2, CP3, CP4
- Đã làm gì: Kiểm tra loss mask trên tokenizer `Qwen/Qwen3-0.6B` ở bước 1 và phân tích lý do loại `<tool_response>` cùng hiện tượng lệch prefix khối `<think></think>` giữa các lượt. Huấn luyện LoRA adapter (`r=16, α=32, all-linear, lr=2e-4, 1 epoch`) cho Contract A (tool-call) trên Google Colab T4 GPU, đánh giá công bằng với base model (`zero` và `few`-shot) kèm regression check trên Contract B (text-to-SQL) với `k = 3`. Thực hiện merge adapter, convert sang GGUF (`f16`, `Q8_0`, `Q4_K_M`), chạy lại round-trip qua `llama-server --jinja` và tổng hợp báo cáo trung thực từ `results/`.
- Đóng góp: 100%
