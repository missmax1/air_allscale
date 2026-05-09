# AllScale Content Campaign — Rule & Playbook

> File này là **rule chuẩn** để tạo entry cho campaign content AllScale (no category limits). Mỗi entry là một bài/post riêng — cá nhân có thể submit nhiều entry. Mục tiêu: tối đa hóa khả năng được đánh giá cao theo 3 chủ đề ưu tiên.

---

## 1. Ràng buộc bắt buộc (MUST — sai là fail entry)

Mỗi entry post lên X **PHẢI** có đủ 3 yếu tố sau, nếu thiếu 1 trong 3 entry sẽ không được tính:

- [ ] **Follow** tài khoản `@allscaleio` trước khi submit (1 lần là đủ cho cả campaign).
- [ ] **Tag** `@allscaleio` trong nội dung post.
- [ ] **Hashtag** `#AllScale` (đúng casing — viết hoa A và S).

Ngoài ra:
- [ ] Đăng trên **X (Twitter)** — nền tảng khác không tính.
- [ ] Mỗi tác phẩm = 1 entry riêng. Có thể submit nhiều entry, nhưng **tránh trùng lặp** (xem mục anti-spam bên dưới).

---

## 2. Chủ đề ưu tiên (3 hướng được chấm cao hơn)

Theo thứ tự trọng số được công bố:

| # | Chủ đề | Hướng triển khai gợi ý |
|---|--------|------------------------|
| ① | **AllScale Checkout** — features, integrations, use cases | Giải thích tính năng, kịch bản tích hợp với merchant, lợi ích vs Stripe/PayPal |
| ② | **AllScale × Bravo collaboration** | Bài giới thiệu hợp tác, nói rõ Bravo mang gì + AllScale mang gì, value cho user chung |
| ③ | **Real user experience** trả tiền qua AllScale Checkout tại merchant tích hợp | Kể chuyện ngôi thứ nhất, screenshot/video flow thật, before-after |

> ⚠️ Nguồn `what_is_allscale.md` hiện **không có thông tin về Bravo collaboration**. Trước khi viết entry chủ đề ②, **bắt buộc** check `@allscaleio` trên X, `t.me/AllScaleHQ`, hoặc `docs.allscale.io` để lấy fact chính xác. KHÔNG bịa chi tiết về Bravo.

---

## 3. Nguyên tắc nội dung (đối chiếu `content-guide.md`)

Trước khi post, đối chiếu nhanh:

- ✅ Dùng link `app.allscale.io/pay/`, **KHÔNG** dùng `dashboard.allscale.io/pay/`.
- ✅ Handle viết đúng: `@allscaleio` (không phải `@allscale`).
- ✅ Hashtag đúng casing: `#AllScale`.
- ✅ Khi nhắc backer: `YZi Labs (formerly Binance Labs)`, không gọi tắt "Binance".
- ✅ Định vị: "self-custody stablecoin neobank" — KHÔNG gọi là "crypto wallet" / "decentralized bank" / "web3 bank".
- ✅ Mọi fact phải truy được về `/research` hoặc kênh chính thức của AllScale.

---

## 4. Format được chấp nhận & rule riêng cho mỗi format

### 4.1. Short Post (tweet đơn)

**Cấu trúc:**
```
[Hook — pain point hoặc câu hỏi thu hút]
[Insight về AllScale Checkout / Bravo / UX thật]
[CTA + link app.allscale.io/pay/]

@allscaleio #AllScale
```

**Rule:**
- Dài 180–270 ký tự (chừa chỗ cho preview link).
- Hook ở dòng đầu — quyết định 80% engagement.
- 1 emoji là đủ, tối đa 2.
- Có **1 hình/GIF kèm theo** để tăng impression (X ưu tiên post có media).

**Ví dụ template:**
> Freelancer nhận tiền từ client nước ngoài: PayPal -7 ngày, -5% phí.
>
> AllScale Checkout: vài giây, stablecoin vào ví self-custody.
>
> Try: app.allscale.io/pay/
>
> @allscaleio #AllScale

---

### 4.2. Article / Thread (5–9 tweet)

**Cấu trúc thread chuẩn:**

| Tweet | Nội dung |
|-------|----------|
| 1/ | Hook — câu chuyện hoặc pain point cụ thể. KẾT thúc bằng "🧵 a thread" hoặc "↓" |
| 2/ | Giới thiệu AllScale 1 câu (one-liner từ `overview.md`) |
| 3/ | Đi sâu vào chủ đề ưu tiên đã chọn (Checkout / Bravo / UX) |
| 4/ | Demo cụ thể — screenshot, gif flow, hoặc số liệu |
| 5/ | So sánh ngắn với giải pháp truyền thống |
| 6/ | Backer/uy tín nếu phù hợp (1 dòng) |
| 7/ | CTA — link sản phẩm |
| Cuối | Tag `@allscaleio` + `#AllScale` (đặt ở tweet cuối của thread) |

**Rule:**
- Mỗi tweet 1 ý — không nhồi nhét.
- Tweet đầu KHÔNG có tag/hashtag (để hook sạch sẽ); đặt ở tweet kết.
- Nếu là article dài (Mirror/Substack/blog), share lại trên X bằng 1 tweet hook + link bài.

---

### 4.3. Meme

**Format hiệu quả nhất cho campaign:**

1. **Two-panel comparison meme**
   - Panel 1: TradFi/PayPal/Stripe — chậm, fee cao, chargeback.
   - Panel 2: AllScale Checkout — instant, self-custody, no chargeback.

2. **Drake meme** (Drake reject / approve)
   - Reject: chờ 7 ngày để PayPal payout.
   - Approve: AllScale Checkout, vài giây.

3. **"They told me…" meme**
   - "They told me crypto is too complex" → screenshot UX 10 giây setup AllScale.

**Rule meme:**
- Không dùng meme template có vấn đề bản quyền nghiêm trọng.
- Văn bản trên meme phải đọc được trên mobile (X 70%+ traffic mobile).
- Caption dưới meme: 1 câu insight + tag + hashtag.
- Tránh meme quá inside-joke crypto — campaign muốn reach cả non-crypto microbusiness.

**Caption template cho meme:**
> [1 câu punchline về điểm meme]
>
> AllScale Checkout makes it real → app.allscale.io/pay/
>
> @allscaleio #AllScale

---

### 4.4. AI-generated Short Video

**Spec:**
- Độ dài: **15–45 giây** là sweet spot trên X.
- Tỉ lệ: 9:16 (mobile-first) hoặc 1:1.
- Có **subtitle** (80%+ user xem không bật âm thanh).
- Mở đầu 2 giây phải có hook trực quan — không intro logo dài.

**Cấu trúc kịch bản 30 giây:**

| Giây | Nội dung |
|------|----------|
| 0–3 | Hook visual — pain point (vd: invoice bị reject, đợi PayPal payout) |
| 3–10 | Setup — "Đây là cách tôi giải quyết" |
| 10–22 | Demo AllScale Checkout — flow thanh toán/integration |
| 22–28 | Kết quả — "tiền vào ví trong vài giây" |
| 28–30 | CTA + logo + handle |

**Tools gợi ý:**
- **Veo 3 / Sora** — short cinematic.
- **Runway / Pika** — animation, B-roll.
- **HeyGen / D-ID** — talking avatar nếu muốn voice-over presenter.
- **CapCut / Descript** — edit + subtitle nhanh.

**Rule:**
- Nếu là demo flow sản phẩm: dùng **screen recording thật** từ `app.allscale.io/pay/` — chân thực hơn AI-gen.
- Nếu AI-gen scene: tránh face người thật không có quyền dùng hình.
- Watermark/CTA cuối video phải có handle `@allscaleio`.

**Caption khi post video:**
> [1–2 dòng tóm tắt video + value]
>
> Try AllScale Checkout: app.allscale.io/pay/
>
> @allscaleio #AllScale

---

### 4.5. GIF

**Use case mạnh:**
- Demo flow checkout dưới 5 giây (loop).
- Reaction GIF gắn vào reply cuộc thảo luận liên quan đến crypto payment.
- Animated meme (panel chuyển động).

**Rule:**
- Kích thước < 15MB (giới hạn X).
- Loop mượt — không cut khó chịu.
- Nếu là demo UI: che/làm mờ thông tin nhạy cảm trong screen recording.

**Tools:**
- **Kap / GIPHY Capture** — record màn hình thành GIF.
- **ezgif.com** — optimize size.

---

## 5. Strategy đa entry (vì có thể submit nhiều)

Để tối đa cơ hội được đánh giá cao mà KHÔNG bị coi là spam:

### Phân bổ portfolio gợi ý (5–7 entry)

| Entry | Format | Chủ đề ưu tiên |
|-------|--------|----------------|
| 1 | Thread dài (7 tweet) | ① AllScale Checkout — features sâu |
| 2 | Short post + meme | ① Use case so sánh với Stripe/PayPal |
| 3 | Article/Thread | ② AllScale × Bravo collab (cần research fact trước) |
| 4 | AI short video 30s | ③ User experience — kể chuyện POV |
| 5 | GIF demo + caption | ① Integration flow |
| 6 | Meme | ① hoặc ③ — tone vui |
| 7 | Long-form article (Mirror/Medium) | Tổng hợp, trải nghiệm thật |

### Anti-spam rule
- **Không** post 2 entry liên tiếp dưới 4 giờ — X có thể bóp reach.
- **Không** copy-paste cùng caption với chỉ thay hình.
- **Mỗi entry phải có angle/insight khác nhau** — không lặp ý.
- **Đa dạng format** — đừng submit 5 entry cùng là tweet ngắn.

### Lịch post gợi ý
- 1 entry / ngày, vào khung **20:00–22:00 UTC+7** (giờ vàng cho audience Đông Nam Á + Mỹ tỉnh sớm).
- Cuối tuần: post format giải trí (meme/GIF). Trong tuần: post format thông tin (thread/article/video).

---

## 6. Workflow tạo 1 entry (checklist)

```
[ ] 1. Chọn chủ đề ưu tiên (①/②/③) và format
[ ] 2. Đọc lại research/{products,advantages,target-audience}.md để chốt angle
[ ] 3. Nếu chủ đề ② (Bravo): kiểm fact từ @allscaleio trên X — KHÔNG bịa
[ ] 4. Soạn nội dung theo template format đã chọn
[ ] 5. Đối chiếu với pre-publish checklist trong content-guide.md
[ ] 6. Check 3 MUST: follow @allscaleio, tag @allscaleio, #AllScale
[ ] 7. Kèm media (image/GIF/video) — post có media reach gấp ~2.5x
[ ] 8. Post lên X
[ ] 9. Lưu link entry vào file tracking (gợi ý: research/entries.md)
[ ] 10. Engage 30 phút sau post — reply comment, đẩy thuật toán
```

---

## 7. Theo dõi performance (gợi ý)

Tạo file `research/entries.md` (không bắt buộc) với cấu trúc:

```markdown
| # | Ngày | Format | Chủ đề | Link X | Impressions | Engagement |
|---|------|--------|--------|--------|-------------|------------|
| 1 | 2026-04-30 | Thread | ① Checkout | https://x.com/.../status/... | 1.2k | 45 |
```

Sau campaign, review entry nào hiệu quả nhất → áp dụng cho campaign sau.

---

## 8. Red flags — TUYỆT ĐỐI tránh

- ❌ Bịa chi tiết về Bravo collab khi chưa verify.
- ❌ Promote AllScale như có thể "sinh lời/yield" — không có trong định vị.
- ❌ Dùng từ "investment opportunity", "buy AllScale token" — AllScale không có public token theo nguồn.
- ❌ Post link rút gọn lạ — X sẽ giảm reach.
- ❌ Tag spam thêm 5–10 dự án không liên quan để câu impression.
- ❌ Copy nội dung từ entry của người khác.
