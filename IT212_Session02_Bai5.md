# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

### 1. Ý đồ thiết kế quy trình 2 bước
Quy trình này được thiết kế theo mô hình **"Tạo lập - Phản biện" (Generation - Audit)**:
* **Bước 1 (Generator):** Tập trung vào việc chuyển đổi yêu cầu nghiệp vụ thành mã nguồn, buộc AI phải chú trọng vào việc xử lý các điều kiện biên và cấu trúc định dạng.
* **Bước 2 (Auditor):** Đóng vai trò là "Kiểm toán viên" (Reviewer) độc lập. Việc tách biệt bước này giúp AI thoát khỏi "tư duy lối mòn" khi tự sinh code, từ đó chủ động tìm kiếm các lỗ hổng logic mà chính nó đã bỏ sót ở bước đầu tiên.

### 2. Thiết kế Prompt
* **Prompt Bước 1 (Sinh mã nguồn):** "Bạn hãy viết lớp `TicketValidator` trong Java để kiểm tra mã vé xe bus. Quy tắc: bắt đầu bằng 'BUS-', theo sau là 2 chữ in hoa (mã tỉnh), dấu '-', và 6 chữ số (YYMMDD - ngày đi). 
Yêu cầu:
1. Chặn các trường hợp null, trống, sai định dạng.
2. Kiểm tra tính hợp lệ của ngày (ví dụ: tháng không quá 12, ngày không quá 31).
3. Ngày đi phải >= ngày hiện tại. 
4. Sử dụng Java 8 trở lên."

* **Prompt Bước 2 (Kiểm chứng độc lập):** "Bạn đang đóng vai là một Chuyên gia Kiểm toán bảo mật phần mềm (Security Auditor). Hãy rà soát đoạn mã `TicketValidator` vừa tạo. Hãy phân tích kỹ các rủi ro sau:
1. Lỗi logic khi xử lý định dạng ngày YYMMDD (Ví dụ: năm 26 có phải là 2026 không? Xử lý năm nhuận?).
2. Khả năng phát sinh NullPointerException hoặc IndexOutOfBoundsException khi cắt chuỗi (substring).
3. Rủi ro về múi giờ hoặc hiệu năng khi so sánh ngày.
Sau khi rà soát, hãy chỉ ra các điểm yếu và cung cấp bản mã nguồn hoàn chỉnh, đã tối ưu."

### 3. Minh chứng thực nghiệm với AI

```text
[Mã nguồn bước 1 - AI sinh lần đầu]
public class TicketValidator {
    public static boolean isValid(String code) {
        if (code == null || !code.matches("BUS-[A-Z]{2}-\\d{6}")) return false;
        // Logic cắt chuỗi và kiểm tra ngày ở đây... 
        // (AI lần 1 thường chủ quan với các tháng có 30/31 ngày)
    }
}

---

[Kết quả AI Kiểm chứng - Bước 2]
AI Auditor: Rà soát phát hiện các lỗ hổng:
1. Phương thức .matches() chưa kiểm tra được ngày 32/13.
2. Việc cắt chuỗi thủ công dễ gây lỗi nếu tiền tố thay đổi.
3. Không sử dụng LocalDate khiến việc so sánh ngày đi với ngày hiện tại trở nên rủi ro.

---

[Mã nguồn tối ưu cuối cùng]
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {
    public static boolean isValid(String code) {
        if (code == null || !code.matches("BUS-[A-Z]{2}-\\d{6}")) return false;

        String datePart = code.substring(code.length() - 6);
        try {
            DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyMMdd");
            LocalDate travelDate = LocalDate.parse(datePart, formatter);
            
            // Xử lý logic năm (YY thường lấy năm hiện tại)
            if (travelDate.isBefore(LocalDate.now())) return false;
            return true;
        } catch (DateTimeParseException e) {
            return false;
        }
    }
}