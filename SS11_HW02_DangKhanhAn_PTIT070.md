# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Lỗ hổng của prompt cũ

Prompt cũ:

```text
Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]
```

Lỗ hổng:

* Không có vai trò rõ ràng cho AI.
* Không nêu ngữ cảnh nghiệp vụ là tính chiết khấu.
* Không yêu cầu map biến vô nghĩa sang nghiệp vụ.
* Không chỉ rõ chuẩn đầu ra là Javadoc hay inline comment.
* Không yêu cầu AI giữ nguyên logic để tránh regression bug.
* Dễ khiến AI giải thích chung chung hoặc tự suy đoán sai.

---

## 2. Prompt tối ưu mới

```text
Hãy đóng vai trò là Senior Java Developer kiêm Business Analyst trong dự án thương mại điện tử.

Mục tiêu:
Phân tích hàm Java cũ tên cD dùng để tính chiết khấu, giải thích logic nghiệp vụ và bổ sung Javadoc/comment để đội bảo trì hiểu được code mà không làm thay đổi hành vi hiện tại.

Ngữ cảnh:
Đây là code legacy do developer cũ để lại. Hàm không có comment, tên biến khó hiểu:
- a: tổng giá trị đơn hàng
- b: cấp độ thành viên
  - b = 1 tương ứng Silver
  - b = 2 tương ứng Gold
- c: voucher freeship
  - true: có voucher freeship
  - false: không có voucher freeship

Ràng buộc:
1. Không được thay đổi logic tính toán gốc.
2. Không tự ý refactor mạnh làm thay đổi hành vi.
3. Phải giải thích ý nghĩa từng biến.
4. Phải sinh Javadoc chuẩn cho hàm.
5. Phải thêm inline comment cho các dòng điều kiện phức tạp.
6. Nếu phát hiện logic mơ hồ, hãy ghi chú bằng comment TODO thay vì tự sửa.
7. Đầu ra phải gồm:
   - Bảng map biến sang nghiệp vụ.
   - Giải thích ngắn gọn logic.
   - Mã nguồn Java đã bổ sung Javadoc và inline comment.

Định dạng đầu ra:
- Phần 1: Bảng mapping biến.
- Phần 2: Giải thích logic nghiệp vụ.
- Phần 3: Code Java hoàn chỉnh trong code block.

Đoạn code cần phân tích:
[DÁN CODE HÀM cD VÀO ĐÂY]
```

---

## 3. Kết quả AI sinh ra

### Mapping biến

| Biến    | Ý nghĩa nghiệp vụ             |
| ------- | ----------------------------- |
| `a`     | Tổng giá trị đơn hàng         |
| `b`     | Cấp độ thành viên             |
| `b = 1` | Thành viên Silver             |
| `b = 2` | Thành viên Gold               |
| `c`     | Có voucher freeship hay không |

### Mã nguồn đã thêm Javadoc và comment

```java
public class DiscountCalculator {

    /**
     * Tính toán mức chiết khấu cuối cùng cho đơn hàng dựa trên:
     * <ul>
     *     <li>Tổng giá trị đơn hàng</li>
     *     <li>Cấp độ thành viên của khách hàng</li>
     *     <li>Trạng thái sử dụng voucher freeship</li>
     * </ul>
     *
     * Quy ước tham số:
     * <ul>
     *     <li>a: Tổng giá trị đơn hàng</li>
     *     <li>b: Cấp độ thành viên, trong đó 1 = Silver, 2 = Gold</li>
     *     <li>c: Voucher freeship, true = có voucher, false = không có voucher</li>
     * </ul>
     *
     * Lưu ý:
     * Method này đang giữ nguyên logic legacy để tránh regression bug.
     *
     * @param a tổng giá trị đơn hàng
     * @param b cấp độ thành viên: 1 = Silver, 2 = Gold
     * @param c trạng thái voucher freeship
     * @return số tiền chiết khấu được áp dụng
     */
    public double cD(double a, int b, boolean c) {
        double discount = 0;

        // Nếu khách hàng là Silver thì áp dụng mức chiết khấu cơ bản
        if (b == 1) {
            discount = a * 0.05;
        }

        // Nếu khách hàng là Gold thì áp dụng mức chiết khấu cao hơn Silver
        if (b == 2) {
            discount = a * 0.1;
        }

        // Nếu đơn hàng có giá trị lớn hơn 1.000.000 thì cộng thêm ưu đãi
        if (a > 1000000) {
            discount += a * 0.02;
        }

        // Nếu có voucher freeship thì cộng thêm một khoản ưu đãi cố định
        if (c) {
            discount += 30000;
        }

        return discount;
    }
}
```

## 4. Kết luận

Prompt mới tốt hơn vì có đủ 5 thành phần: vai trò, mục tiêu, ngữ cảnh, ràng buộc và định dạng. AI không chỉ thêm comment mà còn hiểu được ý nghĩa nghiệp vụ của các biến legacy, giúp đội bảo trì hạn chế sửa sai logic cũ.
