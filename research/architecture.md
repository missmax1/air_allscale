# Kiến trúc kỹ thuật AllScale

> Lưu ý: nguồn chính (`what_is_allscale.md`) chỉ nêu các thành phần ở mức cao. Phần dưới đây tổng hợp lại đúng những gì được xác nhận, và đánh dấu rõ những phần là [suy luận] để khi viết content có thể chọn dùng/không dùng.

## 1. Self-Custodial Wallet (lớp lõi)
- **Xác nhận:** ví self-custodial — người dùng giữ full ownership tài sản.
- **Trải nghiệm:** không yêu cầu người dùng quản lý private key thủ công.

## 2. Account Abstraction
- **Xác nhận:** AllScale dùng account abstraction để loại bỏ friction.
- **Hệ quả UX:**
  - Không cần private key.
  - Không có gas fee cho người dùng cuối (gasless UX).
  - Đăng nhập bằng **passkey**.
- [suy luận] Có thể đang dùng chuẩn ERC-4337 (vì là BNB Chain Partner và đó là chuẩn account abstraction phổ biến nhất hiện nay). Không nên khẳng định trừ khi xác nhận từ docs chính thức.

## 3. Passkey Login
- **Xác nhận:** đăng nhập bằng passkey (không dùng seed phrase / private key).
- [suy luận] Nhiều khả năng triển khai trên chuẩn WebAuthn / FIDO2 — nhưng không khẳng định trong nguồn.

## 4. Blockchain Layer
- **Xác nhận:** AllScale là **Official BNB Chain Partner**.
- [suy luận] BNB Chain (đặc biệt là opBNB hoặc BNB Smart Chain) có khả năng là chain chính. Cần kiểm tra `docs.allscale.io` trước khi viết chi tiết kỹ thuật.
- **Tham gia:** EASY Residency Season 2 (chương trình hệ sinh thái BNB Chain — [suy luận về chi tiết]).

## 5. Stablecoin Layer
- **Xác nhận:** giao dịch và payout dùng **stablecoin**.
- Không nêu rõ stablecoin nào trong nguồn — [suy luận: nhiều khả năng USDT/USDC trên BNB Chain]. Khi viết content, nói chung "stablecoins" cho an toàn.

## 6. AI / LLM Layer
- **Xác nhận:** sử dụng **LLM-enabled financial copilots** để giảm friction.
- [suy luận] Có thể là chatbot trong ứng dụng giúp:
  - Soạn invoice bằng ngôn ngữ tự nhiên.
  - Tóm tắt thu/chi.
  - Hỗ trợ tuân thủ.
- AllScale cũng định vị **AI agents** là một class user — gợi ý có thể có **API/SDK cho AI agent** thực hiện thanh toán autonomously [suy luận].

## 7. Application Layer (Last-Mile)
- Bao gồm các module nghiệp vụ:
  - **Invoicing** (xem [products.md](./products.md)).
  - **Checkout**.
  - **KYT** (Know Your Transaction — compliance).
  - **Off-ramps** (chuyển stablecoin → fiat).

## Sơ đồ logic (high-level, [suy luận về cấu trúc trình bày])

```
┌─────────────────────────────────────────────┐
│  User: microbusinesses, freelancers, AIs    │
└──────────────────┬──────────────────────────┘
                   │ Passkey login
┌──────────────────▼──────────────────────────┐
│  Application Layer                          │
│  Invoice • Checkout • Pay • KYT • Off-ramp  │
│  + LLM Financial Copilot                    │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  Account Abstraction (gasless, no keys)     │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  Self-custodial Wallet on BNB Chain         │
│  Stablecoin settlement                      │
└─────────────────────────────────────────────┘
```

## Khi viết content kỹ thuật
- An toàn: dùng các thuật ngữ "account abstraction", "self-custodial", "passkey login", "BNB Chain", "stablecoin", "LLM financial copilot" — đều có trong nguồn.
- Cần kiểm tra trước khi khẳng định: **chuẩn AA cụ thể (ERC-4337?)**, **stablecoin cụ thể (USDT/USDC?)**, **chain cụ thể (BSC vs opBNB?)**, **mô hình triển khai passkey**. Tất cả nên kiểm `docs.allscale.io` hoặc hỏi team.
