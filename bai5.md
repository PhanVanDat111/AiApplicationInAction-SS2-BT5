# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

## 1. Mô tả bối cảnh và ý đồ thiết kế quy trình 2 bước

### Bối cảnh
Khi phát triển hệ thống bán vé xe khách "GreenBus", tính năng kiểm tra tính hợp lệ của mã vé (`TicketValidator`) chứa nhiều logic nghiệp vụ đan xen và có nhiều biên kiểm thử phức tạp (kiểm tra chuỗi, tách chuỗi, kiểm tra độ dài, kiểm tra lịch/ngày tháng hợp lệ, so sánh với ngày hiện tại). 

### Ý đồ thiết kế quy trình 2 bước
*   **Bước 1 - Code Generation (Sinh mã nguồn):** Yêu cầu một AI chuyên trách tập trung vào việc hiện thực hóa các quy tắc nghiệp vụ thành code. Prompt thiết lập các ràng buộc chi tiết để AI không bỏ sót yêu cầu cơ bản.
*   **Bước 2 - AI Auditing (Kiểm chứng độc lập):** Sử dụng một prompt đóng vai trò phản biện (Devil's Advocate) để ép AI tự tìm ra các kẽ hở logic, lỗi biên (edge cases), và lỗ hổng bảo mật mà phiên bản ở Bước 1 thường mắc phải (như lỗi múi giờ hệ thống, định dạng ngày tháng không tồn tại kiểu ngày 31 tháng 02, lỗi cắt chuỗi khi chuỗi ngắn hơn độ dài quy định gây `StringIndexOutOfBoundsException`, hoặc `NullPointerException`). Qua đó, AI sẽ tự đề xuất phiên bản sửa đổi tối ưu nhất mà không cần con người phải dò code thủ công.

---

## 2. Nội dung Prompt sinh mã nguồn (Bước 1)

```text
Hãy đóng vai trò là một Lập trình viên Java Senior. Hãy viết một lớp Java có tên là TicketValidator dùng để kiểm tra tính hợp lệ của mã vé xe khách (Ticket Code) dựa trên các quy tắc nghiệp vụ sau:
1. Mã vé bắt buộc phải bắt đầu bằng tiền tố "BUS-".
2. Tiếp theo là mã viết tắt của tỉnh/thành phố gồm đúng 2 ký tự chữ in hoa (Ví dụ: "HN", "SG", "DN").
3. Tiếp theo là dấu gạch ngang "-" và 6 chữ số biểu diễn ngày đi xe theo định dạng YYMMDD (Năm - Tháng - Ngày). Ví dụ: "260615" là ngày 15 tháng 06 năm 2026.
4. Ràng buộc logic: Ngày đi xe này không được là ngày trong quá khứ (phải lớn hơn hoặc bằng ngày hiện tại của hệ thống).

Yêu cầu kỹ thuật chi tiết:
- Hàm kiểm tra có chữ ký: public static boolean isValidTicket(String ticketCode)
- Xử lý triệt để các lỗi biên: mã vé null, trống, sai cấu trúc dấu gạch ngang, sai độ dài, mã tỉnh chứa ký tự thường hoặc số.
- Phân tích và kiểm tra tính hợp lệ của ngày tháng (chặn các ngày không tồn tại như ngày 31 tháng 11, ngày 29 tháng 02 năm không nhuận, v.v.).
- Tránh hardcode ngày hiện tại, hãy sử dụng thư viện ngày tháng của Java.
Hãy sinh mã nguồn Java hoàn chỉnh cho lớp này.
```

---

## 3. Nội dung Prompt kiểm chứng độc lập (Bước 2)

```text
Hãy đóng vai trò là một Kỹ sư kiểm thử phần mềm (QA Engineer) và Chuyên gia đánh giá an toàn mã nguồn (Security Auditor). 
Hãy rà soát lớp TicketValidator vừa sinh ra ở Bước 1 và tìm ra các lỗi logic tiềm ẩn, lỗi bảo mật hoặc các trường hợp biên (edge cases) chưa được xử lý triệt để. 
Hãy đặc biệt lưu ý đến các khía cạnh sau:
1. Xử lý chuỗi đầu vào: Nếu chuỗi đầu vào có định dạng sai (ví dụ ngắn hơn độ dài mong đợi hoặc thiếu dấu gạch ngang), code của bạn có bị ném ra ngoại lệ StringIndexOutOfBoundsException hay ArrayIndexOutOfBoundsException không?
2. Kiểm tra tính hợp lệ của ngày tháng: Việc chuyển đổi YY sang YYYY (ví dụ "26" thành "2026") được xử lý thế nào? Nếu người dùng nhập năm "99" (1999 hoặc 2099) thì hệ thống nhận diện ra sao?
3. Vấn đề múi giờ (Timezone): Khi so sánh với ngày hiện tại của hệ thống, code có gặp lỗi lệch ngày do múi giờ khi chạy trên các máy chủ đám mây (Cloud server thường đặt múi giờ UTC/GMT) hay không?
4. Hiệu năng & Ngoại lệ: Có ngoại lệ nào (như DateTimeParseException, NumberFormatException) bị ném ra ngoài làm crash ứng dụng thay vì trả về false hay không?

Hãy chỉ rõ các điểm yếu trong đoạn code trên và cung cấp phiên bản mã nguồn Java tối ưu cuối cùng sử dụng thư viện java.time (LocalDate, DateTimeFormatter) hiện đại để khắc phục hoàn toàn các lỗi này.
```

---

## 4. Minh chứng thực tế (Nội dung hội thoại giả định chạy thực tế với AI)

### 4.1. Mã nguồn Java sinh ra lần đầu ở Bước 1

AI sinh ra mã nguồn ban đầu (chứa một số lỗi biên tiềm ẩn như lỗi phân tích cú pháp chuỗi thô sơ, chưa kiểm soát tốt biệt lệ định dạng và múi giờ):

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class TicketValidator {

    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        // Kiểm tra tiền tố
        if (!ticketCode.startsWith("BUS-")) {
            return false;
        }

        // Cắt chuỗi lấy mã tỉnh và phần còn lại
        // Giả sử mã vé là BUS-HN-260615
        String[] parts = ticketCode.split("-");
        if (parts.length != 3) {
            return false;
        }

        String province = parts[1];
        if (province.length() != 2 || !province.equals(province.toUpperCase())) {
            return false;
        }

        // Kiểm tra mã tỉnh có phải là chữ cái không
        for (char c : province.toCharArray()) {
            if (!Character.isLetter(c)) {
                return false;
            }
        }

        String dateStr = parts[2];
        if (dateStr.length() != 6) {
            return false;
        }

        // Kiểm tra ngày đi không được trong quá khứ
        SimpleDateFormat sdf = new SimpleDateFormat("yyMMdd");
        sdf.setLenient(false); // Chặn ngày không hợp lệ như 32/13
        try {
            Date ticketDate = sdf.parse(dateStr);
            Date currentDate = new Date(); // Lấy ngày hiện tại
            
            // Xóa giờ, phút, giây của ngày hiện tại để so sánh ngày
            SimpleDateFormat compareSdf = new SimpleDateFormat("yyyyMMdd");
            Date today = compareSdf.parse(compareSdf.format(currentDate));

            return !ticketDate.before(today);
        } catch (ParseException e) {
            return false;
        }
    }
}
```

---

### 4.2. Phần AI tự kiểm duyệt chỉ ra lỗi ở Bước 2 (Phản hồi sau khi chạy Prompt Bước 2)

Sau khi nhận được Prompt kiểm chứng độc lập ở Bước 2, AI tự phân tích và chỉ ra các điểm yếu nghiêm trọng trong đoạn code ở Bước 1:

> [!WARNING]
> **Các lỗi logic và bảo mật được AI chỉ ra từ phiên bản Bước 1:**
>
> 1.  **Lỗi ném ngoại lệ khi chuỗi sai cấu trúc:** Phương thức `ticketCode.split("-")` có thể gây lỗi nếu chuỗi đầu vào chứa nhiều hơn hoặc ít hơn dấu gạch ngang, đặc biệt khi truy xuất `parts[1]` và `parts[2]` mà không kiểm tra độ dài mảng chắc chắn trước đó. Ngoài ra nếu mã tỉnh chứa các ký tự lạ nhưng vẫn vượt qua `Character.isLetter`, nó không đảm bảo chuẩn chữ cái in hoa tiếng Anh từ A-Z.
> 2.  **Lỗi múi giờ hệ thống (Timezone Issue):** Sử dụng `new Date()` lấy thời gian mặc định của máy chủ. Nếu máy chủ chạy ở múi giờ UTC (như AWS EC2 mặc định), trong khi người dùng ở Việt Nam (GMT+7) mua vé lúc 0:30 sáng ngày 03/07/2026, hệ thống máy chủ vẫn đang tính là ngày 02/07/2026. Điều này làm sai lệch logic so sánh ngày đi.
> 3.  **Sử dụng thư viện lỗi thời:** Lớp `Date` và `SimpleDateFormat` của Java cũ không an toàn khi chạy đa luồng (not thread-safe) và cơ chế xử lý định dạng năm 2 chữ số (`yy`) rất dễ đoán sai thế kỷ (mặc định hiểu `26` là `2026` nhưng `99` sẽ là `1999` thay vì `2099`).

---

### 4.3. Mã nguồn Java tối ưu cuối cùng sau khi đã được sửa đổi theo kết quả kiểm duyệt

Mã nguồn sử dụng thư viện `java.time.LocalDate`, `java.time.format.DateTimeFormatter` và thiết lập múi giờ Việt Nam (`Asia/Ho_Chi_Minh`) cố định để đảm bảo chạy chính xác trên mọi môi trường máy chủ:

```java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class TicketValidator {

    // Regex kiểm tra cấu trúc tổng thể:
    // ^BUS- : Bắt đầu bằng BUS-
    // [A-Z]{2} : 2 ký tự chữ cái viết hoa tiếng Anh
    // - : Dấu gạch ngang
    // \\d{6}$ : Đúng 6 chữ số biểu diễn ngày đi YYMMDD ở cuối
    private static final Pattern TICKET_PATTERN = Pattern.compile("^BUS-([A-Z]{2})-(\\d{6})$");
    
    // Múi giờ chính thức của hệ thống GreenBus (Việt Nam)
    private static final ZoneId VIETNAM_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    /**
     * Kiểm tra tính hợp lệ của mã vé xe khách GreenBus.
     * 
     * @param ticketCode Mã vé cần kiểm tra
     * @return true nếu mã vé hợp lệ và ngày đi lớn hơn hoặc bằng ngày hiện tại, ngược lại trả về false.
     */
    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        // Bước 1: Kiểm duyệt định dạng và cấu trúc chung bằng Regex để tránh lỗi ném ngoại lệ cắt chuỗi
        Matcher matcher = TICKET_PATTERN.matcher(ticketCode);
        if (!matcher.matches()) {
            return false;
        }

        // Lấy nhóm chứa chuỗi ngày tháng YYMMDD từ regex
        String dateStr = matcher.group(2);

        try {
            // Bước 2: Phân tích ngày tháng với ResolverStyle.STRICT để chặn đứng ngày ảo (ví dụ: ngày 31 tháng 11)
            // Định nghĩa formatter cho năm gồm 2 chữ số (YY)
            DateTimeFormatter formatter = DateTimeFormatter.ofPattern("uuMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);

            // Phân tích chuỗi ngày sang đối tượng LocalDate
            LocalDate ticketDate = LocalDate.parse(dateStr, formatter);
            
            // Xử lý logic thế kỷ: Do định dạng yy đại diện cho thế kỷ hiện tại, ta chuẩn hóa về thế kỷ 21 (20xx).
            // Nếu parse ra năm nhỏ hơn 2000 (do java.time phán đoán sai), ta cộng thêm 100 năm.
            if (ticketDate.getYear() < 2000) {
                ticketDate = ticketDate.plusYears(100);
            }

            // Bước 3: So sánh với ngày hiện tại theo múi giờ Việt Nam để tránh lệch múi giờ trên Cloud Server
            LocalDate todayInVietnam = LocalDate.now(VIETNAM_ZONE);

            // Ngày đi không được là ngày trong quá khứ
            return !ticketDate.isBefore(todayInVietnam);

        } catch (DateTimeParseException e) {
            // Nếu ngày tháng không hợp lệ (ví dụ: tháng 13 hoặc ngày 30 tháng 2) sẽ ném ra exception này
            return false;
        }
    }

    public static void main(String[] args) {
        // Hệ thống chạy thử nghiệm các trường hợp kiểm thử (test cases)
        System.out.println(isValidTicket("BUS-HN-260615")); // true (Nếu hôm nay trước ngày 15/06/2026)
        System.out.println(isValidTicket("BUS-SG-260229")); // false (Năm 2026 không phải năm nhuận, không có ngày 29/02)
        System.out.println(isValidTicket("BUS-dn-260615")); // false (Mã tỉnh dn viết thường)
        System.out.println(isValidTicket("BUS-HN-261301")); // false (Tháng 13 không tồn tại)
        System.out.println(isValidTicket("BUS-SG-200101")); // false (Ngày 01/01/2020 là ngày trong quá khứ)
        System.out.println(isValidTicket("INVALID-TICKET"));// false (Không khớp cấu trúc)
    }
}
```
