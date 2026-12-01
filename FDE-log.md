# FDE Log · Roadmap 30 ngày

Theo `ROADMAP.md`. Nhật ký cũ nằm trong lịch sử git (commit `4727a55`).

**Tiến độ:** 0/30 ngày

---

## Ngày 1 · Phân loại ticket CSKH

**Tình huống:** team CSKH nhận hàng trăm ticket mỗi ngày, cần gán nhóm và độ khẩn cấp tự động.

**Prompt sai:**
```
Phân loại ticket này: "Tôi bị trừ tiền 2 lần cho đơn #8812, làm ơn xử lý gấp"
```

**Prompt đúng:**
```
Bạn là hệ thống phân loại ticket. Chỉ trả về JSON đúng schema, không giải thích.
Schema: {"category": "billing|bug|shipping|other", "urgent": true|false}

Ví dụ:
- "Bị trừ tiền 2 lần" -> {"category": "billing", "urgent": true}
- "App crash khi mở màn hình thanh toán" -> {"category": "bug", "urgent": true}
- "Muốn đổi địa chỉ giao hàng" -> {"category": "shipping", "urgent": false}

Ticket: "{ticket}"
```

**Lỗi thường gặp của prompt sai:** không có schema nên output lẫn văn xuôi; "khẩn" không được định nghĩa.

**Input test** (mỗi ticket chạy trong một chat mới):

| # | Ticket | Nhãn đúng |
|---|--------|-----------|
| 1 | Đặt hàng rồi mà app báo lỗi, tiền vẫn bị trừ | billing, true |
| 2 | Đơn chưa tới, mà hôm qua shop nói đã giao (bẫy) | shipping, true |
| 3 | Nút thanh toán không bấm được | bug, true |
| 4 | cho hỏi phí ship về Đà Nẵng bao nhiêu | shipping, false |
| 5 | Tôi muốn hủy đơn | other, false |
| 6 | app hay bị đơ, lúc nào cũng vậy | bug, false |
| 7 | Tài khoản bị khóa, không đăng nhập được, gấp quá | other, true |
| 8 | Mã giảm giá không dùng được | billing, false |
| 9 | Hàng bị hư, muốn đổi trả | shipping, false |
| 10 | Cảm ơn shop, hàng rất ổn | other, false |

**Đạt khi:** JSON hợp lệ ≥ 9/10, category ≥ 9/10, urgent ≥ 9/10.

### Kết quả
_(chưa chạy)_

### Ghi chú cuối ngày
1. Prompt sai hỏng ở đâu?
2. Prompt đúng còn lỗi gì, ticket nào?
3. Lần sau đổi gì?
