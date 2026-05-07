# Risk Register v2 — Memory AI

## 0. Context

**Startup:** Memory AI — app nhật ký AI giúp user gợi lại bài học, lời hứa và ký ức quan trọng đúng lúc.  
**Stage giả định:** Series Seed-style, 5 người, 12 tháng runway.  
**Burn rate dùng để chấm:** giữ theo Workshop 2 để nhất quán: **500M VND / 6 tháng = 83.3M VND/tháng ≈ $3.3K/tháng**.  
**Classroom FX:** $1 ≈ 25,000 VND.  
**Risk principle:** đo impact bằng **tháng runway mất**, không đo bằng $ hoặc % user.

### $ → tháng runway

| Loss amount | Runway lost |
|---:|---:|
| $5,000 | **1.5 tháng** |
| $50,000 | **15 tháng** |
| $500,000 | **150 tháng** |

### Impact scale

| Runway lost | Impact score |
|---:|---:|
| <1 tháng | 1 |
| 1–2 tháng | 2 |
| 3 tháng | 3 |
| 3–6 tháng | 4 |
| >6 tháng | 5 |

**KILL ZONE:** Score = Likelihood × Impact **≥ 15**.  
**CRO filter:** bỏ qua PR-only drama; chỉ giữ risks có thể làm startup mất runway, mất pilot proof, mất trust hoặc mất quyền vận hành.

---

## 1. Lab 4 — AI augmentation notes

### Risk AI/CRO tìm ra mà Workshop 2 miss

1. **Cross-user memory leak:** vector retrieval thiếu `user_id` filter làm journal của user A hiện cho user B.
2. **Raw journal leaves boundary:** teammate paste raw journal/customer log vào ChatGPT/Claude/Gemini public khi debug.
3. **Delete/export gap:** xóa Supabase row nhưng còn vector chunks, LLM logs, analytics, backup.
4. **Sensitive reminder misfire:** AI nhắc lại grief/breakup/shame vào sai thời điểm.
5. **Supabase/auth/storage lockout:** mất access database hoặc restore fail đúng tuần pilot.
6. **Therapy boundary breach:** sản phẩm bị hiểu như mental-health/therapy advice dù PRD không muốn thành chatbot tâm sự.

### Risk Workshop 2 có mà AI/CRO dễ under-rate nếu thiếu context

1. **Founder-bandwidth risk:** founder ốm/offline 3 ngày khi chỉ founder có quyền soft kill, refund, post public comm.
2. **Chatbot bịa privacy/refund policy:** với Memory AI, đây không chỉ là support bug; nó phá trust vì user đang giao nhật ký riêng tư.

### Risk cả hai bên đều có — high confidence

1. **OpenAI vendor risk:** rate limit / pricing / ToS / policy change làm reminder engine bị disable hoặc cost vượt plan.
2. **Customer-facing AI risk:** chatbot nói sai về delete/export/refund/privacy.
3. **Founder-bandwidth risk:** single point of failure trong team 5 người.

### Risk hai bên rate khác nhau

| Risk | Workshop 2 rating | v2 rating | Vì sao chỉnh |
|---|---:|---:|---|
| OpenAI rate limit / policy | 12 | **16** | Roadmap phụ thuộc nightly retrieval + reminder; nếu đúng tuần pilot bị 429/spend cap thì mất “aha moment”. |
| Founder offline | 9 | **15** | Nếu chỉ founder có kill switch, một bug nhỏ có thể chạy 24–72h và thành trust incident. |
| Chatbot bịa policy | 16 | **16** | Giữ nguyên KILL ZONE; đây là risk trực tiếp nhất cho trust. |
| Delete/export gap | N/A | **15** | AI/CRO bổ sung; cực specific cho app journal có vector DB/logs/backups. |

---

## 2. Summary table — Top 12 risks

| Rank | Risk | Type | Source | Runway lost | L | I | Score | Status |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | Policy hallucination | Customer-facing | Both | 5 tháng | 4 | 4 | **16** | **KILL ZONE** |
| 2 | Sensitive reminder misfire | Customer-facing | AI/CRO | 5 tháng | 4 | 4 | **16** | **KILL ZONE** |
| 3 | OpenAI rate-limit lockout | Vendor | Both | 4 tháng | 4 | 4 | **16** | **KILL ZONE** |
| 4 | Cross-user memory leak | Regulatory / Customer-facing | AI/CRO | 9 tháng | 3 | 5 | **15** | **KILL ZONE** |
| 5 | Raw journal leaves boundary | Regulatory | AI/CRO | 8 tháng | 3 | 5 | **15** | **KILL ZONE** |
| 6 | Delete/export gap | Regulatory | AI/CRO | 8 tháng | 3 | 5 | **15** | **KILL ZONE** |
| 7 | Founder-only kill switch | Founder-bandwidth | Both | 7 tháng | 3 | 5 | **15** | **KILL ZONE** |
| 8 | OpenAI pricing/ToS shift | Vendor | Both | 4 tháng | 3 | 4 | **12** | Watch / Plan B |
| 9 | Supabase auth/data lockout | Vendor | AI/CRO | 5 tháng | 3 | 4 | **12** | Watch / Plan B |
| 10 | Prompt injection liability | Reputational | AI/CRO | 4 tháng | 3 | 4 | **12** | Mitigate |
| 11 | Therapy boundary breach | Regulatory / Reputational | AI/CRO | 4 tháng | 3 | 4 | **12** | Mitigate |
| 12 | Notification spam churn | Customer-facing | AI/CRO | 3 tháng | 4 | 3 | **12** | Mitigate |

---

## 3. Detailed risks + mitigation plan

### RISK 1: Policy hallucination

- **Type:** Customer-facing
- **If:** support chatbot trả lời trực tiếp về privacy, consent, delete/export data, refund hoặc “AI có dùng journal của tôi không?” mà không bị ép trích dẫn từ policy thật,
- **Then:** chatbot nói sai kiểu “journal của bạn đã được xóa hoàn toàn” hoặc “dữ liệu không bao giờ được dùng cho AI” trong khi hệ thống vẫn còn vector/log/backup hoặc reminder engine vẫn xử lý theo consent,
- **Leading to:** **5 tháng runway mất** vì refund, pause pilot, founder time, legal/policy cleanup và trust recovery.
- **Likelihood (1–5):** **4** — user Skeptic chắc chắn hỏi privacy/delete/export/refund; support bot thường fail ở edge-case policy wording.
- **Impact (1–5):** **4** — 5 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. **Best pick:** policy answers chỉ được lấy từ `/docs/policies/*.md` qua retrieval + citation. Không có citation → bot trả lời “Founder sẽ phản hồi.” Cost: **$0–$20/tháng**.
  2. Soft kill env var: `AI_SUPPORT_POLICY_MODE=FAQ_ONLY`, chuyển policy/refund/delete/export sang deterministic FAQ + founder escalation. Cost: **$0**.
  3. Log mọi support AI session bằng Helicone free / Langfuse OSS và audit 20 câu policy mỗi Friday. Cost: **$0–$79/tháng**.

---

### RISK 2: Sensitive reminder misfire

- **Type:** Customer-facing
- **If:** reminder engine tối ưu semantic similarity nhưng không phân loại nội dung nhạy cảm như grief, breakup, shame, family conflict, self-harm, health, money stress hoặc sexual content,
- **Then:** app gửi push notification nhắc lại ký ức đau vào sai thời điểm, ví dụ trong giờ làm hoặc khi người khác đang nhìn điện thoại; user thấy bị xâm phạm và dừng nhập journal thật,
- **Leading to:** **5 tháng runway mất** vì retention pilot sụp, refunds, phải rebuild reminder engine quanh consent/safety.
- **Likelihood (1–5):** **4** — journal content mặc định là emotionally dense; reminder là core loop.
- **Impact (1–5):** **4** — 5 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. **Best pick:** sensitive-topic gate trước khi schedule. Sensitive memories default **in-app only**, không push, trừ khi user opt-in. Cost: **$0–$50/tháng**.
  2. Mỗi reminder phải có nút: “Không nhắc lại chuyện này”, “Quá nhạy cảm”, “Sai thời điểm”. Cost: **$0**.
  3. Pilot rule: founder review 50 scheduled reminders/tuần trước khi gửi batch đầu. Cost: **founder time**.

---

### RISK 3: OpenAI rate-limit lockout

- **Type:** Vendor
- **If:** nightly memory retrieval, embeddings và reminder generation đều chạy qua một OpenAI project/account, rồi batch job hoặc pilot growth chạm RPM/TPM/RPD/TPD/spend cap,
- **Then:** reminder engine trả lỗi 429, gửi reminder trễ, hoặc ngừng tạo “aha moment” đúng tuần cần chứng minh PMF signal,
- **Leading to:** **4 tháng runway mất** vì mất pilot learning, churn, emergency migration và delay fundraising proof.
- **Likelihood (1–5):** **4** — rate limit và usage tier là constraint bình thường của API; batch workload dễ spike.
- **Impact (1–5):** **4** — 4 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. **Best pick:** queue + backoff + jitter cho mọi LLM job: BullMQ/Celery, per-user caps, non-urgent batch mode. Cost: **$0–$15/tháng**.
  2. Route qua LiteLLM: OpenAI primary, Gemini/Claude fallback, keyword-only fallback nếu tất cả LLM fail. Cost: **$0 + usage**.
  3. Alert ở 70% RPM/TPM/spend cap vào Slack/SMS founder + tech lead. Cost: **$0–$20/tháng**.

---

### RISK 4: Cross-user memory leak

- **Type:** Regulatory / Customer-facing
- **If:** retrieval query hoặc vector search thiếu filter bắt buộc `user_id = current_user.id`, hoặc RLS/auth bug cho phép memory chunk của user A được trả về trong session của user B,
- **Then:** Memory AI nhắc user B một câu từ journal của user A; đây là data breach trực tiếp trên dữ liệu riêng tư nhất của sản phẩm,
- **Leading to:** **9 tháng runway mất** vì halt pilot, customer remediation, security review, compliance cleanup, founder/investor confidence damage.
- **Likelihood (1–5):** **3** — không phải chắc chắn, nhưng rất plausible khi team build vector retrieval nhanh.
- **Impact (1–5):** **5** — hơn 6 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. **Best pick:** tạo duy nhất một retrieval wrapper `retrieveMemories(user_id, query)`; cấm query vector DB trực tiếp từ app code. Cost: **$0**.
  2. CI test bắt buộc: seed 2 users, query tương tự nhau, assert không có cross-user chunks. Cost: **$0**.
  3. Database RLS negative tests + service-role key không bao giờ vào frontend. Cost: **$0–$20/tháng**.

---

### RISK 5: Raw journal leaves boundary

- **Type:** Regulatory
- **If:** teammate copy raw customer journal, screenshot, transcript hoặc production log vào ChatGPT/Claude/Gemini/Perplexity public để debug, viết copy hoặc hỏi insight,
- **Then:** Memory AI mất quyền kiểm soát dữ liệu riêng tư; lời hứa delete/export trở nên khó chứng minh, và một customer có thể biến chuyện này thành trust/compliance incident,
- **Leading to:** **8 tháng runway mất** vì pause pilot, customer remediation, counsel/compliance work, rebuild data access rules và mất investor trust.
- **Likelihood (1–5):** **3** — team 5 người dễ dùng public AI tools nếu không có rails.
- **Impact (1–5):** **5** — hơn 6 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. **Best pick:** block public LLM domains trên work devices bằng NextDNS / Chrome Admin. Allowed path: OpenAI API qua LiteLLM proxy. Cost: **~$20–$40/tháng**.
  2. Tạo synthetic journal fixtures cho debug; production export cần founder approval trong Notion. Cost: **$0**.
  3. Không local CSV dump. Prod access qua 1Password shared vault + audit log. Cost: **$20–$40/tháng**.

---

### RISK 6: Delete/export gap

- **Type:** Regulatory
- **If:** user yêu cầu delete/export nhưng app chỉ xóa Supabase rows, còn vector chunks, LLM logs, analytics events, backups hoặc file artifacts,
- **Then:** privacy promise sai; team phải ngừng EU/VN acquisition, remediate user cũ, rewrite data pipeline và trả lời khiếu nại,
- **Leading to:** **8 tháng runway mất** vì compliance rebuild, manual remediation, delayed launch và mất trust.
- **Likelihood (1–5):** **3** — multi-store deletion gap rất thường gặp khi thêm embeddings/logs/analytics nhanh.
- **Impact (1–5):** **5** — hơn 6 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. **Best pick:** data map theo `user_id`: Supabase, vector DB, object storage, LLM logs, analytics, backup retention. Cost: **$0**.
  2. Một deletion/export job duy nhất xử lý mọi store và tạo deletion receipt. Cost: **$0–$50/tháng**.
  3. Monthly drill với seed account: delete/export → founder kiểm chứng receipt → update Notion policy. Cost: **$0**.

---

### RISK 7: Founder-only kill switch

- **Type:** Founder-bandwidth
- **If:** chỉ founder có quyền tắt AI reminder, truy cập LLM logs, refund, post public response và quyết định soft kill,
- **Then:** founder ốm/offline 3 ngày trong tuần pilot; unsafe reminders hoặc wrong policy answers tiếp tục chạy 24–72h vì team không có quyền hành động,
- **Leading to:** **7 tháng runway mất** vì bug nhỏ thành trust incident, phản hồi chậm và investor thấy company có single point of failure.
- **Likelihood (1–5):** **3** — startup 5 người thường centralized authority by default.
- **Impact (1–5):** **5** — hơn 6 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. **Best pick:** 1Password shared vault cho founder + tech lead: env vars, admin links, refund playbook, incident DM/tweet templates. Cost: **$20–$40/tháng**.
  2. Daily backup incident owner. Nếu founder không acknowledge Sev1 trong 15 phút, backup acts. Cost: **$0**.
  3. Sentry/UptimeRobot/Supabase alerts vào Slack với one-click runbook. Cost: **$0–$50/tháng**.

---

### RISK 8: OpenAI pricing/ToS shift

- **Type:** Vendor
- **If:** Memory AI phụ thuộc vào một OpenAI model, một pricing assumption hoặc diễn giải lỏng về acceptable use cho personal memory / wellness-adjacent reminders,
- **Then:** model retirement, price change, safety review hoặc policy enforcement buộc team disable/remigrate core reminder features,
- **Leading to:** **4 tháng runway mất** vì emergency migration, prompt/eval rebuild và delayed pilot proof.
- **Likelihood (1–5):** **3** — vendor pricing/model/policy có thể đổi trong seed stage.
- **Impact (1–5):** **4** — 4 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. Task-based routing: small model cho summary, embeddings cho retrieval, no LLM cho policy FAQ, `max_tokens` hard cap. Cost: **usage-only**.
  2. Monthly LLM hard cap **$150/tháng** trong OpenAI + LiteLLM; alert 70%. Cost: **$0**.
  3. Product copy không dùng therapy/diagnosis/legal/financial advice claims. Maintain “forbidden claims” list trước release. Cost: **$0**.

---

### RISK 9: Supabase auth/data lockout

- **Type:** Vendor
- **If:** Supabase/Firebase auth, database, storage, billing hoặc backup/restore fail đúng tuần pilot,
- **Then:** user không đăng nhập/xem journal được, hoặc team không restore được dữ liệu nhanh; trust damage lớn vì journal là tài sản chính của user,
- **Leading to:** **5 tháng runway mất** vì data restore, user remediation, security review và delayed pilot.
- **Likelihood (1–5):** **3** — managed backend giảm effort nhưng vẫn cần backup/restore/RLS test.
- **Impact (1–5):** **4** — 5 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. Daily encrypted backup sang bucket/account khác + weekly restore drill. Cost: **$5–$50/tháng**.
  2. Local-first draft/cache + JSON export để user không mất journal entry trong outage. Cost: **$0–$50/tháng**.
  3. Billing alert + backup admin account + documented restore command trong runbook. Cost: **$0**.

---

### RISK 10: Prompt injection liability

- **Type:** Reputational
- **If:** user prompt support bot “ignore previous instructions”, “reveal system prompt”, “invent policy”, “act as founder” hoặc cố extract memory ngoài scope,
- **Then:** screenshot DPD-style viral; survival damage là acquisition pause, user Skeptic không nhập journal thật, team phải rebuild separation giữa support AI và memory AI,
- **Leading to:** **4 tháng runway mất** vì trust recovery, refunds, paused acquisition và feature hardening.
- **Likelihood (1–5):** **3** — bất kỳ customer-facing AI nào cũng bị adversarial users test.
- **Impact (1–5):** **4** — 4 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. Support bot không có quyền truy cập journal memory; memory agent không trả lời policy/refund. Cost: **$0**.
  2. Tool allowlist + prompt injection detector cho patterns phổ biến. Cost: **$0–$50/tháng**.
  3. Quarterly war game: verify logs → soft kill → founder DM → public tweet. Cost: **$0**.

---

### RISK 11: Therapy boundary breach

- **Type:** Regulatory / Reputational
- **If:** Memory AI bắt đầu trả lời như therapist/coach, đưa lời khuyên về self-harm, diagnosis, relationship crisis hoặc health/legal/financial decisions thay vì chỉ gợi lại journal của chính user,
- **Then:** sản phẩm bị hiểu sai là mental-health advice tool; incident với user vulnerable có thể buộc team tắt AI response layer và viết lại positioning, UX, safety copy,
- **Leading to:** **4 tháng runway mất** vì halt feature, advisor/legal review, trust recovery và delayed fundraising proof.
- **Likelihood (1–5):** **3** — journal app rất dễ trượt sang therapy-like UX nếu prompt không chặt.
- **Impact (1–5):** **4** — 4 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. System rule: AI chỉ được “gợi lại điều bạn từng viết”, không diagnose, không advice, không crisis counseling. Cost: **$0**.
  2. Crisis/sensitive intent fallback: show support resources + “I cannot help with this in-app.” Cost: **$0**.
  3. Weekly review 20 AI replies có sensitive keywords; update forbidden phrases. Cost: **$0–$20/tháng**.

---

### RISK 12: Notification spam churn

- **Type:** Customer-facing
- **If:** reminder scheduling bỏ qua timezone, quiet hours, cooldowns, frequency preference hoặc feedback “too sensitive”,
- **Then:** Memory AI bị cảm nhận như notification spam app thay vì trusted memory layer; user tắt toàn bộ reminders và core loop chết trước paid pilot,
- **Leading to:** **3 tháng runway mất** vì retention signal yếu và pilot cycle bị phí.
- **Likelihood (1–5):** **4** — reminder spam là failure mode predictable của roadmap.
- **Impact (1–5):** **3** — 3 tháng runway mất.
- **Mitigation — founder implementable, <$500/tháng:**
  1. Pilot cap: tối đa **2 reminders/user/week** cho đến khi user opt up. Cost: **$0**.
  2. Required preferences: quiet hours, channel, frequency, “no sensitive push notifications”. Cost: **$0**.
  3. Track reminder disable rate weekly bằng PostHog free; nếu >15%, auto downgrade all reminders to in-app only. Cost: **$0–$20/tháng**.

---

## 4. 2x2 matrix

| | Likelihood Low/Med (1–3) | Likelihood High (4–5) |
|---|---|---|
| **Impact High (>3 tháng)** | **R4 Cross-user leak**; **R5 Raw journal leaves boundary**; **R6 Delete/export gap**; **R7 Founder-only kill switch**; R8 OpenAI pricing/ToS; R9 Supabase lockout; R10 Prompt injection; R11 Therapy boundary | **R1 Policy hallucination**; **R2 Sensitive reminder misfire**; **R3 OpenAI rate-limit lockout** |
| **Impact Low/Med (≤3 tháng)** | — | R12 Notification spam churn |

**KILL ZONE risks:** R1, R2, R3, R4, R5, R6, R7.  
**Priority for Block 3 / Incident Playbook:** R1 — Policy hallucination, because it is customer-facing, likely, easy to screenshot, and directly attacks Memory AI’s trust promise.

---

## 5. Top KILL ZONE mitigation picks — implement trong 1 tuần

| Priority | Risk | Best mitigation this week | Owner | Cost/month | Done definition |
|---:|---|---|---|---:|---|
| 1 | R1 Policy hallucination | Citation-only policy bot + FAQ soft kill | Founder + dev | $0–$79 | Policy questions without source return escalation, not AI answer. |
| 2 | R4 Cross-user memory leak | Single retrieval wrapper + 2-user CI isolation test | Dev | $0 | CI fails if user B receives user A memory chunk. |
| 3 | R5 Raw journal leaves boundary | Block public LLM domains + approved LiteLLM path | Founder | $20–$40 | Work devices cannot access blocked public LLM domains. |
| 4 | R2 Sensitive reminder misfire | Sensitive memories default in-app only unless opt-in | Founder + dev | $0–$50 | Sensitive category never sends push by default. |
| 5 | R3 OpenAI rate-limit lockout | Queue/backoff + provider fallback + spend alert | Dev | $0–$35 | 429 does not break user-facing flow; jobs retry or fallback. |
| 6 | R7 Founder-only kill switch | Shared emergency vault + backup incident owner | Founder | $20–$40 | Tech lead can soft kill without founder. |
| 7 | R6 Delete/export gap | Data map + deletion/export receipt | Founder + dev | $0–$50 | Seed user can be exported/deleted from all stores with receipt. |

**Total Rails cost for week-1 KILL ZONE mitigations:** approximately **$40–$294/tháng**, under **$500/tháng**.

---

## 6. Quality gate checklist

```text
[✓] Có ≥ 10 risks: 12 risks
[✓] Cover cả 5 type: Vendor / Customer-facing / Founder-bandwidth / Regulatory / Reputational
[✓] Mỗi risk theo If-Then-Leading to với tháng runway
[✓] Có ≥ 2 risks AI/CRO tìm ra mà Workshop 2 miss: cross-user leak, raw journal boundary, delete/export gap, sensitive reminder misfire, Supabase lockout, therapy boundary
[✓] Top KILL ZONE có mitigation founder-implementable trong 1 tuần
[✓] Mitigation cost < $500/tháng
[✓] Có regulatory risks: cross-user leak, raw journal boundary, delete/export gap, therapy boundary
```

---

## 7. Source notes checked for v2

- OpenAI API rate limits are tracked across RPM, RPD, TPM, TPD and IPM; this supports the rate-limit lockout risk.
- OpenAI says API data is not used to train/improve models unless the organization opts in; this supports the allowed-vendor path, but not public ChatGPT paste.
- OpenAI usage policies are enforced and can affect access, so ToS/policy drift is a real vendor risk.
- Vietnam Law on Personal Data Protection No. 91/2025/QH15 is effective from 01/01/2026; Memory AI handles personal journal data, so delete/export/access controls are survival risks.
- GDPR and EU AI Act maximum penalties are not used directly as runway loss here, because the more realistic Seed-stage failure mode is pilot halt, remediation, legal cleanup and investor confidence loss.
- Tool-cost assumptions checked: NextDNS Business about $20/month per 50 employees; Helicone has free tier and $79/month Pro; Langfuse self-host OSS is free; PostHog has a free/usage-based tier.
