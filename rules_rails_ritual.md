# rules_rails_ritual.md

# Memory AI — Rules / Rails / Ritual

**Risk lớn nhất:** Team paste **raw customer journal entries** từ Memory AI vào public AI tools để debug, tóm tắt hoặc viết prompt. Nếu xảy ra, Memory AI mất trust vì sản phẩm xử lý nhật ký, ký ức, lời hứa và dữ liệu cá nhân rất nhạy cảm.

## R1 — RULES

- **❌ Cấm:** Không paste/copy/export `journal_entries`, customer chat, email, vector-search results, prompt chứa ký ức user, API keys vào **ChatGPT public, Claude public, Gemini public, Perplexity, Poe** hoặc tool AI cá nhân.
- **✅ Được làm:** Dùng **internal `/ai-safe` sandbox** chạy qua **OpenAI API + LiteLLM Gateway**; chỉ dùng synthetic data, anonymized snippet, hoặc đoạn dữ liệu user đã có consent rõ ràng. **API spend cap: $100/month** cho pilot.
- **⚠️ Hậu quả:** Lần 1 → founder talk 1-1 + ghi incident note + revoke AI access 7 ngày. Lần 2 → **let go**. Nếu raw journal data bị exposed ra ngoài → immediate let go + customer notice.
- **🔁 Update:** Founder owns Notion page: [AI Safety Rules — Memory AI v1](https://www.notion.so/memory-ai/ai-safety-rules-v1). Update trong 24h sau incident, vendor change, hoặc trước khi launch AI feature mới.

## R2 — RAILS

| Rail | Tool concrete | Cách chặn tự động | Cost |
|---|---|---|---:|
| **Block public AI paste** | **NextDNS Business** | Block trên company Wi-Fi + company devices: `chatgpt.com`, `claude.ai`, `gemini.google.com`, `perplexity.ai`, `poe.com`. Log domain attempts mỗi tuần. | **~$20/month** |
| **Force approved AI path** | **LiteLLM Proxy OSS** | Không share OpenAI/Anthropic/Gemini raw API keys. Dev/team chỉ dùng LiteLLM virtual keys. Allowlist model, per-key budget, request log, và guardrail: reject request nếu thiếu `consent_id`, `purpose`, `data_class`, hoặc `data_class=raw_journal`. | **$0/month tool** + **~$25/month VPS** |

**Rails total:** ~**$45/month**. Nếu tính cả OpenAI API pilot cap: ~**$145/month**. Vẫn dưới $500/month.

## R3 — RITUAL

**Weekly ritual:** Friday 30' **Memory Trust Review**.

**Ai tham gia:** Founder + tech lead + người xử lý customer support tuần đó.

**Agenda:**
1. Check NextDNS blocked attempts và LiteLLM denied/logged requests.
2. Review 1 random LLM request: có `consent_id`, `purpose`, `data_class`, source journal ID, và không có full journal export.
3. Review customer complaints về privacy, wrong reminder, creepy reminder, hoặc AI nói quá mức user đã viết.
4. Nếu có gap → update Notion rule ngay, assign owner, fix trong tuần sau.

**Founder question cho customer:**
> “Tuần này có lúc nào Memory AI làm bạn thấy dữ liệu nhật ký bị dùng quá tay, quá riêng tư, hoặc sai ngữ cảnh không? Nếu có, bạn bắt đầu mất trust ở điểm nào?”

**Founder question cho team:**
> “Có lúc nào tuần này bạn muốn copy dữ liệu user ra ngoài để debug không? Vì sao rails hiện tại chưa giúp bạn làm việc đó an toàn hơn?”

## Self-check

- **Rails cost dưới $500/month?** Yes — ~$45/month, hoặc ~$145/month nếu tính cả OpenAI API cap.
- **Ritual implement trong 1 tuần?** Yes — tạo Notion page trong 30 phút, setup NextDNS trong 2 giờ, setup LiteLLM proxy + virtual keys trong 1 ngày, chạy Friday review ngay tuần này.
