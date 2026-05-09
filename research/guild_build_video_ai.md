# Guide — Build AI Meme Video with Gemini Premium

> Hướng dẫn dùng Gemini Premium (Veo 3 + Imagen + Gemini 2.5) để tạo **AI meme video** cho campaign AllScale. File này dùng để tham chiếu khi user yêu cầu "làm video chủ đề X" — assistant sẽ generate prompt sẵn để paste vào tool.

---

## 1. Tools có trong Gemini Premium

| Tool | Dùng cho | Output |
|------|---------|--------|
| **Veo 3** (trong Gemini app / Flow) | Video AI text-to-video, image-to-video, có audio | MP4, 8s/clip (Veo 3), 1080p |
| **Imagen 4** | Sinh ảnh tĩnh (làm thumbnail, frame chuyển cảnh, base image cho img2video) | PNG/JPG |
| **Gemini 2.5 Pro** | Soạn script, viết caption, dịch, brainstorm | Text |
| **Whisk** (Labs) | Remix ảnh + style transfer | PNG → PNG |
| **Flow** (labs.google/flow) | Chuỗi nhiều clip Veo thành video dài | MP4 ghép |

**Tip:** Veo 3 mỗi clip tối đa ~8 giây. Muốn video 30s → tạo 4 clip 8s rồi ghép trong CapCut/Flow.

---

## 2. Anatomy của 1 video meme thành công trên X

```
[0–2s]  Hook visual + text overlay   → giữ chân scroll
[2–6s]  Setup pain point             → relatable, gây cười / đồng cảm
[6–18s] Punchline / so sánh / twist  → cú đánh chính
[18–25s] Demo AllScale (logo/UI)     → branded payoff
[25–30s] CTA + handle + hashtag      → app.allscale.io/pay/ + @allscaleio
```

Rule:
- **Subtitle bắt buộc** (80% xem mute).
- **Mở đầu KHÔNG dùng intro logo** — hook phải là content.
- **Aspect ratio 9:16** (mobile) hoặc **1:1** (timeline).
- **Watermark nhỏ** `@allscaleio` góc dưới.

---

## 3. Quy trình chuẩn (5 bước)

### Bước 1 — Brief
User nói chủ đề → assistant viết `Creative Brief`:
- Hook idea
- Punchline
- Tone (hài / châm biếm / inspirational / shock)
- Style (cinematic / cartoon / vlog POV / retro / 3D anim)
- Aspect ratio + duration

### Bước 2 — Storyboard (3–5 cảnh)
Chia thành các shot 4–8 giây. Mỗi shot có:
- Visual description
- Action / camera movement
- Dialogue / SFX
- Text overlay

### Bước 3 — Prompt Veo cho từng shot
Dùng template ở **mục 4** dưới đây.

### Bước 4 — Caption + tag
Dùng `writing-rules.md` để viết caption (English long + Việt dịch).

### Bước 5 — Edit + post
Ghép clip → add subtitle → add CTA frame cuối → export 9:16 → post X.

---

## 4. Prompt Templates — Veo 3

### 4.1. Template chuẩn (dán vào Veo 3 / Gemini)

```
[STYLE]: {cinematic / pixar 3d / anime / retro 80s / claymation / hand-drawn}
[CAMERA]: {handheld / static / tracking shot / dolly in / orbit / drone}
[SUBJECT]: {ai mô tả nhân vật / vật thể chi tiết}
[ACTION]: {hành động cụ thể, dùng động từ mạnh}
[ENVIRONMENT]: {bối cảnh, ánh sáng, thời gian trong ngày}
[MOOD]: {playful / tense / dramatic / absurd / cozy}
[AUDIO]: {dialogue: "..."; sfx: ...; music: ...}
[TEXT_OVERLAY]: "{text on screen}"
[NEGATIVE]: blurry, low quality, distorted hands, extra fingers, watermark
[ASPECT]: 9:16
[DURATION]: 8s
```

### 4.2. Tip viết prompt mạnh

- **Cụ thể > chung chung**: "young Vietnamese freelancer in Hanoi café, MacBook open, frustrated face" thay vì "a person at a laptop".
- **Camera motion**: chỉ định rõ `slow push-in`, `whip pan`, `static shot`. Veo bắt rất tốt.
- **Lighting** quan trọng: `golden hour`, `neon cyberpunk`, `soft window light`.
- **Audio** nói rõ dialogue trong ngoặc kép — Veo 3 sync môi rất tốt với English.
- **Aspect ratio** ghi rõ ngay đầu hoặc cuối prompt.

---

## 5. Prompt Library — sẵn cho 5 chủ đề meme phổ biến AllScale

> Mỗi chủ đề có **3 shot** ghép thành 1 video ~24 giây. Copy paste trực tiếp vào Veo 3.

### 5.1. CHỦ ĐỀ: "PayPal hold 21 days vs AllScale instant"

**Shot 1 — Pain (8s)**
```
Cinematic close-up, slow push-in on a tired young Vietnamese freelancer at her desk, late night, soft lamp light. She refreshes her PayPal dashboard repeatedly. Screen shows "Pending - 21 days". She sighs and rests her face on the keyboard. Mood: defeated, relatable. Audio: keyboard tap, soft sad lo-fi music. Text overlay top: "Day 1 of waiting for PayPal payout..." Aspect: 9:16. Negative: blurry, distorted hands, watermark.
```

**Shot 2 — Twist (8s)**
```
Same room, same girl, but bright morning light. She opens AllScale Checkout link on her phone, sends invoice to client with one tap. Phone screen shows "Paid - 4 seconds". Her face lights up, she does a small fist pump. Mood: triumphant, light. Camera: handheld over-the-shoulder. Audio: cheerful coin sound, upbeat synth. Text overlay: "Same job. Different rail." Aspect: 9:16.
```

**Shot 3 — Brand payoff (6s)**
```
Macro product shot of a smartphone screen showing AllScale Pay interface with stablecoin balance updating in real time. The AllScale logo subtly fades in bottom-right. Background: clean studio gradient, soft blue. Audio: confident whoosh sfx, branded chime. Text overlay center: "AllScale Checkout — instant. self-custody. yours." Bottom: "@allscaleio · app.allscale.io/pay/" Aspect: 9:16.
```

---

### 5.2. CHỦ ĐỀ: "AI agent gets its first bank account"

**Shot 1 — Setup (8s)**
```
Pixar-style 3D animation, cute small robot AI agent character with glowing blue eyes sitting in a vast empty digital plain. It looks at a blank wallet/badge in its hand sadly. Other floating "merchant" icons around it have "NO HUMAN = NO ACCOUNT" signs. Mood: lonely, sympathetic. Audio: melancholic music box. Text overlay: "Every AI agent's problem in 2026." Aspect: 9:16.
```

**Shot 2 — Discovery (8s)**
```
Same Pixar-style robot finds a glowing portal labeled "AllScale". It steps through, gets a self-custody wallet that materializes around it like armor, with a passkey symbol glowing on its chest. Camera orbits around the robot as it powers up. Mood: heroic, hopeful. Audio: rising synth, magical sparkle sfx. Text overlay: "Until now." Aspect: 9:16.
```

**Shot 3 — Action + Brand (6s)**
```
Pixar-style robot now zipping across a digital cityscape, paying merchants instantly with stablecoin streams flowing from its hand. Each merchant lights up green. AllScale logo appears in sky. Mood: energetic, optimistic. Audio: triumphant short jingle. Text overlay: "AI agents need bank accounts. AllScale gives them one." Bottom: "@allscaleio #AllScale". Aspect: 9:16.
```

---

### 5.3. CHỦ ĐỀ: "Drake meme — TradFi vs AllScale"

**Shot 1 — Reject (6s)**
```
Cartoon caricature of a businessman in a tight suit, frowning and pushing away a giant credit card with "5% FEE · 7-DAY PAYOUT · CHARGEBACK RISK" written on it. Style: hand-drawn meme aesthetic, bold thick lines, bright flat colors. Mood: comedic disgust. Audio: comedic "ugh" sound. Text overlay: "TradFi neobanks." Aspect: 1:1.
```

**Shot 2 — Approve (6s)**
```
Same cartoon style, same character but smiling wide, pointing at a glowing AllScale Pay screen labeled "INSTANT · SELF-CUSTODY · 0% CHARGEBACK". Confetti bursts. Mood: comedic delight. Audio: ding ding sfx, party horn. Text overlay: "AllScale Checkout." Aspect: 1:1.
```

**Shot 3 — Tagline (4s)**
```
Static end card, AllScale logo center on clean gradient, animated text underneath types out: "Your money. Your keys. Your customers." Bottom: "@allscaleio · app.allscale.io/pay/". Audio: branded chime. Aspect: 1:1.
```

---

### 5.4. CHỦ ĐỀ: "POV: First time using AllScale Checkout"

**Shot 1 — POV setup (8s)**
```
First-person POV vlog style, hand holding a smartphone in a coffee shop, ambient blurred customers in background. The phone shows an invoice from a freelance designer for $480. POV looks up briefly, takes a sip of coffee. Camera: slight handheld shake, realistic. Mood: casual, everyday. Audio: ambient coffee shop chatter, espresso machine. Text overlay (small, vlog style): "POV: paying my designer for the new logo". Aspect: 9:16.
```

**Shot 2 — The pay flow (8s)**
```
Same POV, finger taps "Pay with AllScale" on the invoice. Screen smoothly shows passkey prompt → biometric scan → confirmation → "Paid · 4s". Camera: macro focus on phone screen. Mood: smooth, satisfying. Audio: subtle UI taps, success chime. Text overlay: "no card. no signup. no waiting." Aspect: 9:16.
```

**Shot 3 — Reaction + Brand (6s)**
```
POV pulls phone away, person leans back in chair smiling, takes a sip. Cuts to AllScale logo appearing on a clean background. Mood: relaxed satisfaction. Audio: relaxed exhale, branded chime. Text overlay: "That's the whole thing." Bottom: "Try it: app.allscale.io/pay/  ·  @allscaleio". Aspect: 9:16.
```

---

### 5.5. CHỦ ĐỀ: "Speedrun: AllScale Pay setup in 10 seconds"

**Shot 1 — Timer starts (4s)**
```
Retro arcade-style aesthetic, big pixel timer "00:00" starts ticking up at top of screen. Hands hold a phone, opens app.allscale.io/pay/. Camera: top-down macro. Mood: playful gamer energy. Audio: 8-bit Mario-style start sound. Text overlay: "SPEEDRUN: AllScale Pay setup". Aspect: 9:16.
```

**Shot 2 — The 10 seconds (8s)**
```
Same retro arcade style, fast-cut macro shots of the setup steps: passkey prompt → fingerprint scan → wallet generated → checkout link copied. Timer racing on screen. Each step gets a "PERFECT!" pixel pop-up. Camera: rapid cuts, snappy. Mood: chaotic fun. Audio: 8-bit power-up sfx every step, urgent chiptune. Text overlay: each step labeled "STEP 1 PASSKEY · STEP 2 WALLET · STEP 3 PAY LINK". Aspect: 9:16.
```

**Shot 3 — Victory (6s)**
```
Timer freezes at "00:09". A "WORLD RECORD!" pixel banner explodes on screen with retro fireworks. AllScale logo materializes. Mood: arcade victory. Audio: 8-bit victory fanfare. Text overlay: "Your bank account: 9 seconds." Bottom: "@allscaleio · #AllScale". Aspect: 9:16.
```

---

## 6. Prompt cho Imagen (làm thumbnail / frame phụ)

```
A high-contrast meme-style poster image, {subject description}, bold sans-serif text "{punchline}" at top, AllScale logo small at bottom-right, clean gradient background, social media optimized, 1:1 aspect ratio, sharp typography, vivid but not overwhelming colors.
```

**Ví dụ:**
```
A high-contrast meme-style poster image, a frustrated cartoon freelancer next to a giant calendar with "21 DAYS" crossed out, bold sans-serif text "PayPal hold? Not anymore." at top, AllScale logo small at bottom-right, clean blue gradient background, social media optimized, 1:1 aspect ratio.
```

---

## 7. Prompt cho Gemini 2.5 Pro (soạn caption + dịch)

```
You are a senior copywriter for AllScale — a self-custody stablecoin neobank for microbusinesses.

Task: write a long-form X post (1500–3000 characters) to caption a 30-second AI meme video about: {topic}.

Rules:
- Hook in first 2 lines (no clichés like "did you know").
- Use "you" voice, not "users".
- Concrete > abstract.
- End with CTA + link app.allscale.io/pay/ + @allscaleio + #AllScale.
- After the English version, provide a natural Vietnamese translation (not machine-translated).

Context:
- AllScale = world's first self-custody stablecoin neobank for microbusinesses.
- Backed by YZi Labs (formerly Binance Labs).
- Official BNB Chain Partner.
- Avoid: "crypto wallet", "decentralized bank", "buy AllScale token" (no token).

Tone: {confident / playful / sarcastic / inspirational}.
```

---

## 8. Workflow khi user yêu cầu "làm video chủ đề X"

Assistant sẽ:

1. **Đọc topic** từ user.
2. **Đối chiếu** với `content-topics.md` để chọn angle.
3. **Sinh Creative Brief** ngắn (3–5 dòng).
4. **Sinh storyboard 3 shot** (hoặc 4–5 shot nếu phức tạp).
5. **Viết prompt Veo 3** đầy đủ cho từng shot, theo template mục 4.1.
6. **Viết prompt Imagen** cho thumbnail (nếu cần).
7. **Viết prompt Gemini 2.5 Pro** để soạn caption.
8. **Đề xuất tên file** lưu output: `content/YYYY-MM-DD-video-shortslug.md` (theo `writing-rules.md`).

---

## 9. Edit & ghép — tools gợi ý

| Tool | Dùng cho |
|------|----------|
| **Google Flow** (labs.google/flow) | Ghép nhiều clip Veo, kiểm soát continuity |
| **CapCut** | Edit nhanh, add subtitle auto, transition, CTA frame |
| **Descript** | Auto subtitle chuẩn xác cho English |
| **Kapwing** | Edit web, dễ add text overlay meme |
| **ezgif.com** | Convert MP4 → GIF nếu muốn dùng làm GIF entry |

**Quick edit checklist:**
- [ ] Subtitle English + size đủ to (mobile readable)
- [ ] Watermark `@allscaleio` góc dưới mọi clip
- [ ] CTA frame cuối với link `app.allscale.io/pay/`
- [ ] Music không vi phạm bản quyền (dùng YouTube Audio Library / Epidemic Sound)
- [ ] Export 9:16 1080×1920 hoặc 1:1 1080×1080
- [ ] File < 512MB (giới hạn X), < 2:20 length

---

## 10. Checklist cuối trước khi post

- [ ] Video có hook 2 giây đầu hấp dẫn
- [ ] Subtitle bật mặc định
- [ ] AllScale logo / handle xuất hiện ít nhất 1 frame rõ
- [ ] CTA cuối có link đúng `app.allscale.io/pay/`
- [ ] Caption đã viết theo `writing-rules.md` (English + Việt)
- [ ] Caption có `@allscaleio` + `#AllScale`
- [ ] File entry đã lưu vào `content/YYYY-MM-DD-video-xxx.md`
- [ ] Status frontmatter đổi → `ready` trước khi post
- [ ] Sau post → cập nhật `posted_url` + status → `posted`

---

## 11. Anti-patterns

- ❌ Prompt Veo quá ngắn ("a man pays online") → output chung chung, vô hồn.
- ❌ Tạo 1 clip 8s rồi post nguyên — quá ngắn, không kể được câu chuyện.
- ❌ Bỏ subtitle vì "tiếng Anh đơn giản dễ nghe" — 80% user mute.
- ❌ Dùng nhạc bản quyền (Drake, Taylor Swift...) → bị X mute audio.
- ❌ Logo AllScale mờ / nhỏ tới mức không thấy.
- ❌ Generate face người thật cụ thể (CEO, người nổi tiếng) — dễ bị flag.
- ❌ Không lưu seed Veo của clip thành công → không tái tạo / sequel được.

---

## 12. Cách user yêu cầu nhanh

User chỉ cần nói:
> "Làm video AI chủ đề: PayPal hold 21 ngày vs AllScale 4 giây, tone hài"

Assistant sẽ tự động sinh:
- Creative brief
- Storyboard 3 shot
- Prompt Veo 3 đầy đủ cho từng shot
- Prompt Imagen cho thumbnail
- Prompt Gemini 2.5 cho caption (En + Vi)
- Đề xuất tên file `content/YYYY-MM-DD-video-paypal-vs-allscale.md`
