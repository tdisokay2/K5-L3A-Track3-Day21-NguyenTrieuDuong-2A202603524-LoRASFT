# LAB 21 · LoRA SFT trên Qwen3-0.6B

**Người thực hiện:** Nguyễn Triều Dương · 2A202603524 · L3A (xem `TEAM.md`).
**Repo:** `K5-L3A-Track3-Day21-NguyenTrieuDuong-2A202603524-LoRASFT`.
**Thiết lập:** LogiX, `Qwen/Qwen3-0.6B`, Windows/RTX 3050 Ti Laptop 4 GB, BF16; adapter tự train, mọi đánh giá đều **live**.
**Công cụ AI đã dùng:** Codex hỗ trợ thao tác và soạn báo cáo; người nộp cần đọc, hiểu và xác nhận nhận xét theo `RULES.md`.
**Adapter:** [Hugging Face](https://huggingface.co/TDisokay/day21-qwen3-0.6b-logix-lora) · **GGUF:** [f16](https://huggingface.co/TDisokay/day21-qwen3-0.6b-logix-lora/resolve/main/gguf/n21-f16.gguf) · [Q8_0](https://huggingface.co/TDisokay/day21-qwen3-0.6b-logix-lora/resolve/main/gguf/n21-Q8_0.gguf) · [Q4_K_M](https://huggingface.co/TDisokay/day21-qwen3-0.6b-logix-lora/resolve/main/gguf/n21-Q4_K_M.gguf). Đã tải lên và kiểm tra kích thước/checksum; kho public, các link tải đã kiểm tra không cần đăng nhập.

## 1 · Mask audit

Mẫu A-0002 có 37/1194 token mang loss: chỉ quyết định cuối và token kết thúc; các lượt trước, system/user và tool result chỉ làm ngữ cảnh. Tool result là quan sát từ môi trường, không phải mục tiêu model cần sinh. Prompt inference khớp prefix training khi tách từng quyết định thành một dòng (`results/mask_audit.json`).

## 2 · Dữ liệu và train

1058 trajectory → 782 PASS → 727 sau khử trùng; contract tool tạo 1040 dòng. Pipeline kiểm tra mọi task ID train thuộc split train, tách biệt dev. Smoke và lượt train đầy đủ đều hoàn tất.

LoRA r=16, α=32, dropout=0.05, all-linear; lr=2e-4, 1 epoch, seed=21, max length=1536, batch 1, tích lũy 8, warmup 10. Train mất 1689.8 giây (28.2 phút); loss ghi log 0.6816 → 0.0031 (`results/train_meta.json`). Không chọn adapter theo loss; kết luận bằng dev. Windows dùng `USE_HUB_KERNELS=0`, `PYTHONUTF8=1`.

## 3 · Base và adapter

Cùng 20 task dev đầu tiên/contract, k=3, temperature=0.7, batch 1. Base thử zero/few; zero đạt 0.15, few là baseline tốt nhất. SQL dùng cùng prompt few cho hai model.

| Model / contract | Prompt | pass^3 | tokens / solved |
|---|---|---|---|
| Base tốt nhất · tool | few | 0.35 | 11080 |
| Adapter · tool | zero | 0.95 | 3102 |
| SQL không được train | few, base → adapter | 0.15 → 0.40 | 1596 → 1135 |

Nguồn: `results/compare.json` và các run chi tiết. pass^3 yêu cầu 3/3 lượt PASS; tokens/solved tính cả token lượt hỏng, chia số lượt PASS. Adapter thắng baseline mạnh nhất trên tool, tiết kiệm token; chưa thấy regression SQL trên lát cắt này.

## 4 · Export và round-trip

llama.cpp b12977: merge → f16 → Q8_0/Q4_K_M; chạy lại cùng 20 task tool, k=3, prompt zero. GGUF có chat template, gửi `enable_thinking=false`; GPU toàn bộ lớp, context 16384, 2 slot × 8192 token (`results/export.json`).

| Định dạng | MB | pass^3 |
|---|---|---|
| HF trước export | — | 0.95 |
| n21-f16.gguf | 1198.2 | 0.95 |
| n21-Q8_0.gguf | 639.4 | 0.95 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

f16/Q8_0 giữ điểm HF; Q4_K_M nhỏ hơn nhưng giảm 0.95 → 0.90 trong lượt đo này.

## 5 · Giới hạn

Lát cắt dev nhỏ, k=3, một seed train; chưa có test độc lập. HF còn một lượt trả lời trạng thái thiếu get_shipment. Cần đo thêm qua seed để đánh giá độ ổn định, nhất là sau export có khác backend và sampling. Các tệp trên Hugging Face đã công khai và kiểm tra tải không cần đăng nhập; việc nộp LMS chưa xác nhận.
