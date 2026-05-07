# Risk Register — Memory AI

## Context

**Startup:** Memory AI — app nhật ký AI giúp user gợi lại bài học, lời hứa và ký ức quan trọng đúng lúc.  
**Burn rate assumption:** 500M VND / 6 tháng = **83.3M VND/tháng ≈ $3.3K/tháng**.  
**Classroom FX assumption:** $1 ≈ 25,000 VND.

## $ → tháng runway

| Loss amount | Runway lost |
|---:|---:|
| $5,000 | **1.5 tháng** |
| $50,000 | **15 tháng** |
| $500,000 | **150 tháng** |

## 3 Risks

### R1 — Vendor risk: OpenAI rate limit / policy change

**If** Memory AI phụ thuộc vào OpenAI API cho nightly memory retrieval + AI reminder, và OpenAI giảm rate limit/token-per-minute cho account tier hiện tại hoặc policy update buộc app phải tắt luồng “personal memory reminder” để review safety,  
**Then** reminder engine trả lỗi 429 hoặc bị disable trong pilot; user không thấy “aha moment”, team phải chuyển sang Gemini/Claude + keyword-search fallback,  
**Leading to** **3.5 tháng runway mất**.

### R2 — Customer-facing AI risk: chatbot bịa privacy/refund policy

**If** support chatbot trả lời trực tiếp về privacy, consent, delete/export data hoặc refund mà không bị ép trích dẫn từ policy thật,  
**Then** chatbot có thể nói sai kiểu “journal của bạn đã được xóa hoàn toàn” hoặc “dữ liệu không bao giờ được dùng cho AI” dù hệ thống chưa làm đúng; Skeptic users chụp màn hình, mất trust và ngừng nhập nhật ký thật,  
**Leading to** **5 tháng runway mất**.

### R3 — Founder-bandwidth risk: founder offline khi có critical bug

**If** founder bị ốm/offline 3 ngày trong tuần pilot, trong khi chỉ founder có quyền tắt AI reminder và xử lý customer comms,  
**Then** critical bug như gửi nhắc nhở sai ngữ cảnh hoặc lộ ký ức nhạy cảm không được disable trong 24–72h; team không biết ai quyết định soft kill,  
**Leading to** **3 tháng runway mất**.

## Scoring

| ID | Type | Likelihood 1–5 | Runway lost | Impact 1–5 | Score = L × I | Quadrant |
|---|---|---:|---:|---:|---:|---|
| R1 | Vendor | 3 | 3.5 tháng | 4 | **12** | Watch / Plan B |
| R2 | Customer-facing AI | 4 | 5 tháng | 4 | **16** | **KILL ZONE** |
| R3 | Founder-bandwidth | 3 | 3 tháng | 3 | **9** | Mitigate |

## 2x2 Matrix

| | Likelihood Low/Med (1–3) | Likelihood High (4–5) |
|---|---|---|
| **Impact High (>3 tháng)** | **R1 — Watch / Plan B** | **R2 — KILL ZONE** |
| **Impact Low/Med (≤3 tháng)** | **R3 — Mitigate** | — |

## Priority for Block 3

**KILL ZONE risk:** **R2 — Customer-facing AI risk: chatbot bịa privacy/refund policy**.  
**Why this first:** Memory AI bán niềm tin. Nếu AI nói sai về privacy/delete/export/refund, người dùng hoài nghi sẽ không nhập nhật ký thật nữa; khi không có dữ liệu thật, sản phẩm mất core value.
