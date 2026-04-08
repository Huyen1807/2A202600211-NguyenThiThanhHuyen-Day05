# UX exercise — MoMo Moni AI

## Sản phẩm: MoMo — Moni AI Assistant (phân loại chi tiêu)

## 4 paths

### 1. AI đúng
- User thanh toán đơn hàng TikTok Shop → Moni gợi ý "Mua sắm"
- User thấy tag đúng, không cần làm gì thêm
- UI: hiện tag + icon category, không hỏi confirm

### 2. AI không chắc
- User chuyển tiền 200k cho bạn → Moni tag "chưa phân loại"
- UI: không hiện gợi ý nào, user phải tự chọn lại tag
- Vấn đề: Không có gợi ý nào, user phải xem lại giao dịch để tag lại

### 3. AI sai
- User chuyển tiền về tài khoản ngân hàng → Moni tag "Chợ, siêu thị"
- User phát hiện khi xem báo cáo tháng
- Sửa: vào chi tiết giao dịch và chọn lại tag
- Vấn đề: không rõ AI có học từ correction này không

### 4. User mất niềm tin
- Sau nhiều lần tag sai, user không tin báo cáo chi tiêu tự động nữa
- Không có option "tắt auto-tag" 
- Không có fallback rõ ràng ngoài việc sửa từng giao dịch

## Path yếu nhất: Path 3 + 4
- Khi AI sai, recovery flow mất quá nhiều bước và phải thực hiện cho từng giao dịch
- Không có feedback loop rõ — user sửa nhưng không biết AI có học không
- Không có exit/fallback cho user mất niềm tin

## Gap marketing vs thực tế
- Marketing: "Moni giúp quản lý chi tiêu thông minh"
- Thực tế: auto-tag chỉ đúng ~70% cho giao dịch phổ biến, các trường hợp edge case
  (chuyển tiền, mua online) thường bị tag sai hoặc không tag
- Gap lớn nhất: marketing không nói về khi AI sai — user kỳ vọng 100% chính xác