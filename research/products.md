# Sản phẩm AllScale

AllScale được mô tả như một **neobank stablecoin self-custody** với một số sản phẩm/tính năng tích hợp. Dưới đây là những gì đã được xác nhận từ nguồn chính.

## 1. Self-custodial Wallet (lõi nền tảng)
- Người dùng giữ quyền sở hữu hoàn toàn (full ownership) đối với tiền của mình — khác với TradFi và các neobank custodial.
- Đăng nhập bằng **passkey** (không cần private key).
- Không có **gas fee** cho người dùng cuối (nhờ account abstraction — xem `architecture.md`).
- Mở tài khoản trong **10 giây**.

## 2. AllScale Pay
- **Sản phẩm cổng vào (product entry):** https://app.allscale.io/pay/
- **Lưu ý quan trọng:** link cũ `https://dashboard.allscale.io/pay/` **đã không còn hợp lệ**. Khi viết content/dẫn link, **phải dùng link `app.allscale.io`**.
- Cho phép nhận thanh toán stablecoin instant từ bất kỳ đâu.

## 3. AllScale Invoice
- Công cụ invoicing tích hợp sẵn trong nền tảng.
- Tham khảo giới thiệu: https://x.com/i/status/1968520031853019634
- [suy luận] Phù hợp cho freelancer/microbusiness gửi hóa đơn xuyên biên giới và nhận thanh toán bằng stablecoin mà không qua trung gian ngân hàng.

## 4. AllScale Checkout
- Công cụ checkout tích hợp sẵn — phục vụ các microbusiness có nhu cầu nhận thanh toán từ khách hàng.
- Tham khảo giới thiệu: https://x.com/i/status/2028817939340886275

## 5. Compliance / KYT tools
- Built-in compliance tools (theo phần "Our Advantages" và "Last-Mile Solution").
- KYT (Know Your Transaction) là một trong các nhu cầu vận hành mà AllScale giải quyết ở "last-mile".

## 6. Off-ramps
- Được nhắc đến như một phần của "last-mile solution" — cho phép chuyển stablecoin về tiền pháp định / hệ thống tài chính truyền thống.
- [suy luận] Đây là tính năng quan trọng cho remote workforce ở các thị trường mới nổi cần rút về fiat.

## 7. AI / LLM Financial Copilot
- AllScale dùng **LLM-enabled financial copilots** để giảm friction.
- [suy luận] Đây có thể là chatbot/assistant tích hợp giúp người dùng thực hiện các tác vụ tài chính bằng ngôn ngữ tự nhiên.
- Tính năng này gắn liền với việc nền tảng phục vụ cả **AI agents** như một class user — một định vị khá đặc biệt.

## Bảng tóm tắt nhanh

| Sản phẩm | Chức năng chính | Trạng thái nguồn |
|----------|-----------------|------------------|
| Self-custodial Wallet | Giữ tiền, login bằng passkey, không gas fee | Xác nhận |
| AllScale Pay | Nhận thanh toán stablecoin instant | Xác nhận, có link |
| AllScale Invoice | Xuất hóa đơn | Xác nhận, có link giới thiệu |
| AllScale Checkout | Cổng checkout cho khách | Xác nhận, có link giới thiệu |
| Compliance / KYT | Built-in compliance | Xác nhận (mục advantages) |
| Off-ramps | Chuyển sang fiat | Xác nhận (mục advantages) |
| LLM Financial Copilot | Assistant AI cho tác vụ tài chính | Xác nhận (mục advantages) |

## Khi viết content về sản phẩm
- Luôn nhấn mạnh **tích hợp** — không phải các module rời rạc, mà là một neobank thống nhất.
- Khi nói về Pay/Invoice/Checkout, nên gắn vào use case cụ thể (ví dụ: "freelancer gửi invoice cho client nước ngoài và nhận USDC trong vài giây").
- Nếu cần dẫn link sản phẩm, **dùng `app.allscale.io/pay/`**, KHÔNG dùng `dashboard.allscale.io/pay/`.
