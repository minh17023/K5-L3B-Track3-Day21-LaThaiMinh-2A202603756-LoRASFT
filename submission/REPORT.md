# LAB 21 · Báo cáo (1 trang)

Nhóm: La Thái Minh (2A202603756 — Cá nhân / Nhóm 1 người) · Máy: Google Colab GPU (Tesla T4: compute 7.x < 8.0 → fp16 (bf16 would be emulated)) · Adapter: live do nhóm tự train
Đường: LogiX (train Contract A `tool`, kiểm tra regression trên Contract B `sql`) · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-LaThaiMinh-2A202603756-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1lWNk_JvMmff7P7cgfz9iyw3oQNgOY-5B?usp=sharing (chạy ô 6 bên dưới để tự lấy link folder Drive chứa Adapter + GGUF) · Công cụ AI đã dùng: Antigravity (Gemini) hỗ trợ viết tài liệu hướng dẫn và tự động hoá trích xuất số liệu từ `results/` (100% số liệu do pipeline chạy thực tế trên Colab T4 sinh ra)

## 1 · Mask audit
Trên dòng mẫu `A-0002` (quyết định 3), chế độ `decision` chỉ tính loss trên đúng quyết định cuối `<tool_call>...</tool_call><|im_end|>` gồm **37 / 1194 token (3.1%)**; toàn bộ system prompt, 6 tool schema, câu hỏi người dùng, các lượt trước, `<tool_response>` và khối `<think></think>` rỗng đều bị mask (`-100`). Loại bỏ `<tool_response>` khỏi loss là bắt buộc vì đây là dữ liệu quan sát từ database SQLite (lời của thế giới), nếu tính loss như mode `everything` (1194/1194 token) model sẽ học cách tự bịa observation. Ngoài ra, vì template Qwen3 chỉ đặt khối `<think></think>` rỗng ở lượt assistant cuối (render cả trajectory chỉ khớp prefix 1/4 lượt), việc cắt mỗi quyết định thành một dòng riêng giúp prompt lúc inference luôn là prefix chính xác (`prompt_alignment_ok = True`).

## 2 · Train
Config: LoRA `r=16`, `α=32`, `target_modules=all-linear`, `dropout=0.05`, `lr=0.0002`, `epochs=1.0`, `effective_batch=8` (10,092,544 / 606,142,464 tham số = 1.67%) · rows: **1040** dòng SFT (lọc từ 1058 trajectory N19 → 782 PASS → 727 sau khử trùng; tách nghiêm ngặt theo `task_id` với 360 train / 60 dev, 0 rò rỉ; tỉ lệ token mang loss toàn tập đạt 3.08%) · thời gian: **11.4** phút (130 bước).
Trong quá trình train, cross-entropy loss giảm từ **0.6455** (step 5) xuống **0.0047** (step 130). Tuy nhiên, loss giảm trên các token được teacher-force không chứng minh được model sẽ gọi đúng chuỗi tool theo 5 luật vận hành và đạt trạng thái SQLite cuối đúng khi tự sinh nhiều lượt ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| Run | Contract | Prompt | pass^1 | pass^k | Format | Prompt tok/call | Tokens / solved | Nhãn |
|---|---|---|---|---|---|---|---|---|
| base (ứng viên 1) | tool | zero | 0.18 | 0.15 (0.1500) | 1.00 | 946 | 9573 | live |
| base (ứng viên 2) | tool | few (4 ví dụ) | 0.37 | 0.35 (0.3500) | 1.00 | 1920 | 11072 | live |
| **base (prompt tốt nhất)** | **tool** | **few** | **0.37** | **0.35** (0.3500) | **1.00** | **1920** | **11072** | **live** |
| **adapted (LoRA)** | **tool** | **zero** | **1.00** | **1.00** (1.0000) | **1.00** | **1037** | **3052** | **live** |
| regression: contract còn lại | sql | base (few) → adapted (few) | 0.30 → 0.32 | 0.20 → 0.20 (Δ = +0.0000) | 0.63 → 0.93 | 471 → 471 | 1682 → 1608 | live |

Kết luận: LoRA SFT **thắng** baseline prompt mạnh nhất của chính base model (`few`-shot) trên Contract A (`tool`), nâng `pass^3` từ **0.35** (0.3500) lên **1.00** (1.0000), tức tăng **+0.6500**. Đổi lại, việc cất ví dụ vào trọng số giúp adapted (`zero`-shot) chỉ tốn **1037** prompt token/call (so với **1920** của base `few`-shot) và đưa chi phí thực tế về **3052** tokens/solved (so với **11072** ở base tốt nhất). Lỗi chính của base tốt nhất là `số xe bị đổi trạng thái = 0, cần 1` (8), `số tin nhắn = 0, cần 1` (5), `lô chưa bị huỷ` (4), trong khi các ca trượt còn lại của adapted là không có. Trên Contract B (`sql` — không được train), `pass^3` biến thiên từ **0.20** sang **0.20** (`Δ = +0.0000`), cho thấy mức ảnh hưởng chéo (forgetting/interference) của LoRA lên tác vụ ngoài miền huấn luyện.

## 4 · Export
| file | MB | pass^1 | pass^k | format |
|---|---|---|---|---|
| adapted (HF, trước export) | — | 1.00 | 1.00 (1.0000) | 1.00 |
| n21-f16.gguf | 1198.2 | 0.98 | 0.95 (0.9500) | 1.00 |
| n21-Q8_0.gguf | 639.4 | 0.98 | 0.95 (0.9500) | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 | 0.85 (0.8500) | 1.00 |

Trên cùng lát cắt 20 dev tasks (`same_task_ids = True`), chat template Jinja đã được nhúng trực tiếp vào metadata của GGUF (`template_in_gguf = True`). So với điểm HF trước export (`pass^3` = **1.00**), bản `f16` đạt **0.95**, bản nén `Q8_0` đạt **0.95** và `Q4_K_M` đạt **0.85** (giảm kích thước từ 1198.2 MB xuống 396.7 MB), phản ánh mức độ bảo toàn hành vi gọi tool qua bước merge và lượng tử hoá.

## 5 · Điều chúng tôi chưa chắc
Phép đo hiện tại đánh giá trên 20 dev tasks mỗi contract ở bước 3 (và 20 dev tasks ở bước 4) với `k = 3` lượt sampling ở `temperature = 0.7`, nên `pass^3` vẫn có phương sai lấy mẫu khoảng vài điểm phần trăm ở các task ranh giới. Quá trình fine-tune mới chạy với một seed cố định (`seed = 21`, 1 epoch) nên chưa ước lượng được độ lệch chuẩn giữa nhiều lần khởi tạo LoRA khác nhau. Ngoài ra, toàn bộ dữ liệu LogiX-VN là synthetic có luật rõ ràng; khi gặp dữ liệu vận hành thực tế có nhiều câu mơ hồ, viết tắt hoặc lỗi chính tả ngoài phân phối train, khoảng cách giữa LoRA SFT và few-shot prompting có thể thay đổi.
