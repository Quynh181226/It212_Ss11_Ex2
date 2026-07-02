# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của prompt thô sơ hiện tại
Prompt cũ: *"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"*

* **Thiếu Vai trò (Role) và Ngữ cảnh (Context):** Không cung cấp thông tin hệ thống (E-commerce) và nghiệp vụ cụ thể. Điều này khiến AI không thể hiểu ý nghĩa thực sự của các con số (magic numbers) và các biến (a, b, c) trong dự án. Kết quả là AI chỉ có thể giải thích logic toán học hoặc luồng điều kiện bề mặt thay vì giải thích "nghiệp vụ".
* **Thiếu Ràng buộc (Constraints):** Không có ràng buộc giữ nguyên logic cũ. Với những code không có comment, việc AI tự ý "tối ưu hóa" (refactor) hoặc viết lại code theo cách của nó có thể vô tình làm thay đổi luồng hoạt động, gây ra regression bug (lỗi hồi quy). Cũng không có lệnh ép buộc AI map các biến vô nghĩa với tên nghiệp vụ đúng.
* **Thiếu Định dạng (Format):** Không chỉ định chuẩn tài liệu (ví dụ: Javadoc) hay quy cách viết inline comment, dẫn đến comment sinh ra bị lộn xộn, dài dòng, không đồng nhất, khó phục vụ tốt cho quá trình bảo trì dài hạn.

## 2. Prompt tối ưu đề xuất

```text
Đóng vai Senior Java Developer.
Nhiệm vụ: Dịch ngược logic, đổi tên biến thành có ý nghĩa và thêm Javadoc, inline comment cho hàm tính toán chiết khấu (cD) đang bị thiếu tài liệu. 
Ngữ cảnh: Đây là module tính tiền của hệ thống E-commerce. Hàm cD đang thực hiện tính chiết khấu cho đơn hàng. Các biến vô nghĩa có ý nghĩa thực tế như sau: 
- tham số `a`: tổng tiền đơn hàng
- tham số `b`: hạng thành viên (với b=1 là hạng Silver, b=2 là hạng Gold)
- tham số `c`: voucher freeship
Ràng buộc:
- Đổi tên các biến a, b, c thành các tên biến có ý nghĩa theo chuẩn Java (camelCase).
- Thêm Javadoc chuẩn cho hàm, giải thích rõ các tham số và giá trị trả về.
- Thêm inline comments giải thích nghiệp vụ ở các dòng tính toán chiết khấu, dựa trên map ý nghĩa biến ở trên.
- Tuyệt đối không làm thay đổi logic tính toán cốt lõi của code hiện tại (chỉ đổi tên biến và comment).
Định dạng: Trả về duy nhất mã nguồn Java đã được refactor tên biến và có đầy đủ comment trong một khối mã (code block), không giải thích gì thêm.

Code cần xử lý:
[Dán đoạn code hàm cD vào đây]
```

## 3. Kết quả chạy thử AI với Prompt tối ưu (Minh họa)

*Ghi chú: Do đề bài không cung cấp chi tiết toàn bộ mã nguồn của hàm `cD` gốc, dưới đây là minh họa quá trình AI sinh code dựa trên giả định logic của hàm là: Giảm 5% cho `b=1`, giảm 10% cho `b=2`, và trừ phí ship khi `c=true`.*

```java
/**
 * Tính toán số tiền cuối cùng của đơn hàng sau khi áp dụng chiết khấu theo hạng thành viên và voucher freeship.
 * 
 * @param orderTotal  Tổng số tiền của đơn hàng trước khi giảm giá (nguyên bản là 'a').
 * @param memberTier  Hạng thành viên của khách hàng: 1 cho Silver, 2 cho Gold (nguyên bản là 'b').
 * @param hasFreeShip Cờ đánh dấu khách hàng có sử dụng voucher freeship hay không (nguyên bản là 'c').
 * @return Số tiền cuối cùng khách hàng cần thanh toán (luôn >= 0).
 */
public double calculateDiscount(double orderTotal, int memberTier, boolean hasFreeShip) {
    double finalAmount = orderTotal;
    
    // Áp dụng mức chiết khấu theo hạng thành viên
    if (memberTier == 1) {
        // Hạng Silver: Giảm 5% tổng giá trị đơn hàng
        finalAmount = orderTotal * 0.95;
    } else if (memberTier == 2) {
        // Hạng Gold: Giảm 10% tổng giá trị đơn hàng
        finalAmount = orderTotal * 0.90;
    }
    
    // Áp dụng voucher freeship
    if (hasFreeShip) {
        // Trừ thẳng một khoản phí ship cố định (ví dụ 15.000 VNĐ) vào tổng tiền
        finalAmount = finalAmount - 15000;
    }
    
    // Đảm bảo số tiền thanh toán không bị âm
    return finalAmount > 0 ? finalAmount : 0;
}
```