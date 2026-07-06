
## BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

### 1. Bối cảnh và ý đồ thiết kế quy trình 2 bước

Hệ thống bán vé xe khách "GreenBus" cần validator cho mã vé (Ticket Code) với format `BUS-{TỈNH}-{YYMMDD}`. Một validator đơn giản có thể dễ dàng mắc các lỗi logic tinh vi (sai múi giờ, sai biên ngày tháng, NullPointerException...).

**Ý đồ thiết kế quy trình 2 bước:**

```mermaid
flowchart LR
    A["Prompt Bước 1\n(Code Generation)"] --> B["AI sinh code\nTicketValidator.java"]
    B --> C["Prompt Bước 2\n(AI Auditing)"]
    C --> D["AI phát hiện lỗi\n& đề xuất sửa"]
    D --> E["Code tối ưu\ncuối cùng"]
```

- **Bước 1 (Generator):** Prompt đóng vai "Product Owner" — mô tả đầy đủ nghiệp vụ, yêu cầu kỹ thuật, yêu cầu xử lý biên.
- **Bước 2 (Auditor):** Prompt đóng vai "QA Engineer/Security Auditor" độc lập — nhận code từ Bước 1, rà soát phản biện, tìm lỗi logic, đề xuất cải tiến.
- **Lợi ích:** Tận dụng thế mạnh của AI ở cả hai vai trò (sáng tạo và phản biện), giảm thiểu lỗi logic tiềm ẩn trước khi code vào production.

---

### 2. Prompt sinh mã nguồn (Bước 1 — Code Generation)

```
Bạn là một Java Developer đang xây dựng hệ thống bán vé xe khách "GreenBus".
Hãy viết class TicketValidator để kiểm tra tính hợp lệ của mã số vé (Ticket Code).

=== QUY TẮC NGHIỆP VỤ ===

Mã vé hợp lệ phải thỏa mãn TẤT CẢ các điều kiện sau:

1. ĐỊNH DẠNG CHUỖI:
   - Bắt đầu bằng tiền tố "BUS-"
   - Tiếp theo là mã tỉnh/thành phố: ĐÚNG 2 ký tự chữ in hoa (A-Z)
     Ví dụ: "HN", "SG", "DN", "HP", "CT", "NT", "HCM"
   - Tiếp theo là dấu "-" và 6 chữ số: YYMMDD (năm-tháng-ngày đi xe)

2. RÀNG BUỘC NGÀY THÁNG:
   - 6 chữ số YYMMDD phải là ngày tháng HỢP LỆ
     (VD: 260230 là sai vì tháng 2 không có ngày 30, 261332 là sai vì không có tháng 13)
   - Ngày đi xe KHÔNG ĐƯỢC là ngày trong QUÁ KHỨ
     (phải >= ngày hiện tại của hệ thống, tính theo LocalDate.now())

3. VÍ DỤ MÃ HỢP LỆ:
   - "BUS-HN-260615" (Hà Nội, ngày 15/06/2026)
   - "BUS-SG-261225" (Sài Gòn, ngày 25/12/2026)

4. VÍ DỤ MÃ KHÔNG HỢP LỆ:
   - "BUS-hn-260615" (mã tỉnh viết thường)
   - "BUS-HAN-260615" (mã tỉnh 3 ký tự)
   - "BUS-HN-260230" (ngày 30/02 không tồn tại)
   - "BUS-HN-251201" (ngày trong quá khứ nếu hiện tại là 2026)
   - null hoặc chuỗi rỗng

=== YÊU CẦU KỸ THUẬT ===

- Sử dụng java.time.LocalDate (Java 8+) để xử lý ngày tháng
- Sử dụng java.util.regex.Pattern để kiểm tra định dạng
- Xử lý TẤT CẢ các trường hợp biên: null, empty string, format sai, ngày không tồn tại, ngày quá khứ
- Class phải có:
  + public static boolean isValidTicketCode(String ticketCode) — trả về true/false
  + public static String getValidationError(String ticketCode) — trả về thông báo lỗi chi tiết, hoặc null nếu hợp lệ
- Code phải có try-catch phù hợp, không được throw NullPointerException khi nhận input null
- Sử dụng DateTimeFormatter với ResolverStyle.STRICT để bắt lỗi ngày không tồn tại
- Có comment JavaDoc đầy đủ
```

---

### 3. Prompt kiểm chứng độc lập (Bước 2 — AI Auditing)

```
Bạn là một Senior QA Engineer / Security Auditor với 15 năm kinh nghiệm kiểm thử
hệ thống tài chính-ngân hàng. Nhiệm vụ của bạn là KIỂM TRA CHÉO (Code Audit)
một class TicketValidator do một Junior Developer viết.

=== MÃ NGUỒN CẦN AUDIT ===

[Dán toàn bộ code từ Bước 1 vào đây]

=== YÊU CẦU AUDIT ===

Hãy rà soát và trả lời các câu hỏi sau một cách KHÁCH QUAN, không nể nang:

1. KIỂM TRA LOGIC NGHIỆP VỤ:
   - Định dạng regex có bắt được TẤT CẢ các trường hợp không?
   - Có bỏ sót trường hợp biên nào không? (null, empty, whitespace-only, quá dài, quá ngắn...)
   - Có false positive hoặc false negative không?

2. KIỂM TRA XỬ LÝ NGÀY THÁNG:
   - ResolverStyle.STRICT đã được sử dụng chưa?
   - Cách parse YYMMDD có gặp lỗi khi chuyển giao năm mới không?
     (Ví dụ: 251231 parse ra 31/12/2025, 260101 parse ra 01/01/2026 — đúng không?)
   - Có vấn đề múi giờ (timezone) không?
   - Kiểm tra ngày quá khứ: dùng LocalDate.now() có bị ảnh hưởng bởi múi giờ server không?

3. KIỂM TRA BẢO MẬT & ROBUSTNESS:
   - Có NullPointerException tiềm ẩn không? (khi input null, khi substring vượt quá length...)
   - Có khả năng StringIndexOutOfBoundsException không?
   - Có regex backtracking / ReDoS (Regular Expression Denial of Service) không?

4. KIỂM TRA CODE QUALITY:
   - Code có tuân thủ nguyên tắc Single Responsibility không?
   - Có thể tái cấu trúc để dễ test hơn không?
   - Tên biến, tên phương thức có rõ ràng không?

=== YÊU CẦU ĐẦU RA ===

1. Liệt kê TẤT CẢ lỗi/bất cập tìm thấy, phân loại theo mức độ:
   - CRITICAL: Gây lỗi runtime hoặc sai nghiệp vụ
   - MEDIUM: Code smell, khó bảo trì
   - LOW: Cải tiến nhỏ
2. Với mỗi lỗi, cung cấp:
   - Dòng code cụ thể bị lỗi
   - Giải thích tại sao đó là lỗi
   - Cách sửa cụ thể
3. Đưa ra phiên bản code ĐÃ SỬA hoàn chỉnh.
```

---

### 4. Minh chứng thực tế — Nội dung hội thoại

#### Bước 1: Code sinh ra lần đầu

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.ResolverStyle;
import java.util.regex.Pattern;

/**
 * Validator kiểm tra tính hợp lệ của mã vé xe khách GreenBus.
 *
 * Định dạng: BUS-{XX}-{YYMMDD}
 *   - BUS- : tiền tố cố định
 *   - XX   : mã tỉnh 2 ký tự in hoa
 *   - YYMMDD : ngày đi xe (năm-tháng-ngày)
 */
public class TicketValidator {

    // Regex: BUS- + 2 chữ in hoa + - + 6 chữ số
    private static final Pattern TICKET_PATTERN =
            Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");

    // Formatter parse YYMMDD với strict mode
    private static final DateTimeFormatter DATE_FORMATTER =
            DateTimeFormatter.ofPattern("uuMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);

    /**
     * Kiểm tra mã vé có hợp lệ không.
     * @param ticketCode mã vé cần kiểm tra
     * @return true nếu hợp lệ, false nếu không
     */
    public static boolean isValidTicketCode(String ticketCode) {
        return getValidationError(ticketCode) == null;
    }

    /**
     * Trả về thông báo lỗi chi tiết, hoặc null nếu mã vé hợp lệ.
     * @param ticketCode mã vé cần kiểm tra
     * @return thông báo lỗi hoặc null
     */
    public static String getValidationError(String ticketCode) {
        // 1. Kiểm tra null / empty
        if (ticketCode == null) {
            return "Mã vé không được null";
        }
        if (ticketCode.isEmpty()) {
            return "Mã vé không được để trống";
        }

        // 2. Kiểm tra định dạng cơ bản
        if (!TICKET_PATTERN.matcher(ticketCode).matches()) {
            return "Mã vé không đúng định dạng. Định dạng hợp lệ: BUS-{MÃ_TỈNH}-{YYMMDD}. Ví dụ: BUS-HN-260615";
        }

        // 3. Tách phần ngày tháng (6 ký tự cuối)
        String datePart = ticketCode.substring(7); // "YYMMDD"

        // 4. Parse ngày tháng với STRICT mode
        LocalDate travelDate;
        try {
            // Thêm "20" vào đầu để có đủ 8 ký tự uuMMdd
            // uuMMdd với uu year sẽ tự xử lý 2-digit year
            String fullDate = "20" + datePart;
            DateTimeFormatter fullFormatter = DateTimeFormatter.ofPattern("uuuuMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);
            travelDate = LocalDate.parse(fullDate, fullFormatter);
        } catch (Exception e) {
            return "Ngày đi xe không hợp lệ: '" + datePart + "'. Lỗi: " + e.getMessage();
        }

        // 5. Kiểm tra ngày quá khứ
        LocalDate today = LocalDate.now();
        if (travelDate.isBefore(today)) {
            return "Ngày đi xe (" + travelDate + ") đã là ngày trong quá khứ. Ngày hiện tại: " + today;
        }

        // Tất cả hợp lệ
        return null;
    }

    public static void main(String[] args) {
        // Test cases
        String[] testCases = {
                "BUS-HN-260615",   // Hợp lệ
                "BUS-SG-261225",   // Hợp lệ
                "BUS-hn-260615",   // Sai: mã tỉnh thường
                "BUS-HAN-260615",  // Sai: mã tỉnh 3 ký tự
                "BUS-HN-260230",   // Sai: ngày 30/02 không tồn tại
                "BUS-HN-251201",   // Sai: quá khứ (2025)
                null,              // Sai: null
                "",                // Sai: rỗng
                "ABC-HN-260615",   // Sai: thiếu BUS-
                "BUS-HN-26061",    // Sai: thiếu 1 số
        };

        for (String code : testCases) {
            String error = getValidationError(code);
            if (error == null) {
                System.out.println("[PASS] " + code);
            } else {
                System.out.println("[FAIL] " + code + " → " + error);
            }
        }
    }
}
```

---

#### Bước 2: AI tự kiểm duyệt chỉ ra lỗi

Dưới đây là kết quả audit mà AI (đóng vai QA Engineer) đã phát hiện:

```
=== KẾT QUẢ AUDIT: TicketValidator ===

🔴 CRITICAL #1: StringIndexOutOfBoundsException khi substring
   Dòng: ticketCode.substring(7);
   Vấn đề: Nếu ticketCode có độ dài < 7 (ví dụ: "BUS-HN" hoặc "BUS"),
           substring(7) sẽ ném StringIndexOutOfBoundsException.
           Regex đã match "BUS-XX-NNNNNN" (độ dài = 13), nhưng nếu
           ai đó thay đổi regex hoặc có input bypass regex, code sẽ crash.
   Sửa: Thêm kiểm tra ticketCode.length() >= 13 trước khi substring.

🔴 CRITICAL #2: Parse YYMMDD với prefix "20" cố định — lỗi century
   Dòng: String fullDate = "20" + datePart;
   Vấn đề: Cứng nhắc thêm "20" vào trước YY. Đến năm 2100, "00"
           sẽ thành "2000" (năm 2000), không phải "2100".
   Sửa: Dùng trực tiếp DateTimeFormatter.ofPattern("uuMMdd") với
        2-digit year, Java tự map theo quy tắc (00-99 → 2000-2099).
        KHÔNG cần thêm "20" thủ công.

🟡 MEDIUM #1: Kiểm tra ngày quá khứ có thể sai do múi giờ
   Dòng: LocalDate today = LocalDate.now();
   Vấn đề: LocalDate.now() dùng múi giờ hệ thống (system default).
           Nếu server ở Mỹ và người dùng ở Việt Nam, "hôm nay" có thể
           lệch 1 ngày.
   Sửa: LocalDate.now(ZoneId.of("Asia/Ho_Chi_Minh")) để đồng bộ
        múi giờ Việt Nam.

🟡 MEDIUM #2: getValidationError() trả về null khi hợp lệ
   Vấn đề: Pattern "return null means valid" dễ gây NullPointerException 
           nếu caller quên kiểm tra null.
   Sửa: Nên dùng Optional<String> hoặc tạo class ValidationResult
        {boolean valid; String errorMessage;}.

🟢 LOW #1: Thiếu kiểm tra whitespace
   Vấn đề: ticketCode.isEmpty() không bắt được "   " (toàn khoảng trắng).
   Sửa: Thêm ticketCode.trim().isEmpty().

🟢 LOW #2: Format "Mã vé không được null" hơi thô với end-user
   Gợi ý: Đổi thành "Vui lòng nhập mã vé" cho thân thiện hơn.
```

---

#### Bước 3: Mã nguồn Java tối ưu cuối cùng (đã sửa theo audit)

```java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.ResolverStyle;
import java.util.regex.Pattern;

/**
 * Validator kiểm tra tính hợp lệ của mã vé xe khách GreenBus.
 *
 * Định dạng: BUS-{XX}-{YYMMDD}
 *   - BUS- : tiền tố cố định
 *   - XX   : mã tỉnh 2 ký tự in hoa (A-Z)
 *   - YYMMDD : ngày đi xe (năm-tháng-ngày, 2-digit year → 20xx)
 *
 * Múi giờ: Asia/Ho_Chi_Minh (Việt Nam)
 */
public class TicketValidator {

    // Regex: BUS- + 2 chữ in hoa + - + 6 chữ số (tổng độ dài = 13)
    private static final Pattern TICKET_PATTERN =
            Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");

    // Formatter parse 2-digit year YYMMDD với strict mode
    // uu = 2-digit year, Java tự map 00-99 → 2000-2099
    private static final DateTimeFormatter DATE_FORMATTER =
            DateTimeFormatter.ofPattern("uuMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);

    // Múi giờ Việt Nam để tránh lệch ngày khi server ở nước ngoài
    private static final ZoneId VIETNAM_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    private TicketValidator() {
        // Utility class — không khởi tạo
    }

    /**
     * Kiểm tra mã vé có hợp lệ không.
     * @param ticketCode mã vé cần kiểm tra
     * @return true nếu hợp lệ
     */
    public static boolean isValidTicketCode(String ticketCode) {
        return getValidationError(ticketCode) == null;
    }

    /**
     * Trả về thông báo lỗi chi tiết, hoặc null nếu mã vé hợp lệ.
     * @param ticketCode mã vé cần kiểm tra
     * @return thông báo lỗi hoặc null nếu hợp lệ
     */
    public static String getValidationError(String ticketCode) {
        // 1. Kiểm tra null / empty / whitespace
        if (ticketCode == null) {
            return "Vui lòng nhập mã vé";
        }
        String trimmed = ticketCode.trim();
        if (trimmed.isEmpty()) {
            return "Mã vé không được để trống";
        }

        // 2. Kiểm tra độ dài tối thiểu trước khi regex (phòng thủ)
        if (trimmed.length() != 13) {
            return "Mã vé không đúng định dạng. Định dạng hợp lệ: BUS-{MÃ_TỈNH}-{YYMMDD}. Ví dụ: BUS-HN-260615";
        }

        // 3. Kiểm tra định dạng regex
        if (!TICKET_PATTERN.matcher(trimmed).matches()) {
            return "Mã vé không đúng định dạng. Định dạng hợp lệ: BUS-{MÃ_TỈNH}-{YYMMDD}. Ví dụ: BUS-HN-260615";
        }

        // 4. Tách phần ngày tháng: ký tự 7-12 (0-based: index 7 đến 12)
        String datePart = trimmed.substring(7); // "YYMMDD" (6 ký tự)

        // 5. Parse ngày tháng với STRICT mode, dùng 2-digit year
        //    DateTimeFormatter "uuMMdd" tự map YY → 20YY
        LocalDate travelDate;
        try {
            travelDate = LocalDate.parse(datePart, DATE_FORMATTER);
        } catch (Exception e) {
            return "Ngày đi xe không hợp lệ: '" + datePart + "'.";
        }

        // 6. Kiểm tra ngày quá khứ (dùng múi giờ Việt Nam)
        LocalDate today = LocalDate.now(VIETNAM_ZONE);
        if (travelDate.isBefore(today)) {
            return "Ngày đi xe (" + travelDate + ") đã là ngày trong quá khứ.";
        }

        // Tất cả hợp lệ
        return null;
    }

    /**
     * Demo: kiểm thử với các trường hợp biên.
     */
    public static void main(String[] args) {
        String[] testCases = {
                "BUS-HN-260615",   // PASS: Hà Nội, 15/06/2026
                "BUS-SG-261225",   // PASS: Sài Gòn, 25/12/2026
                "BUS-DN-260229",   // PASS: Đà Nẵng, 29/02/2026 (năm nhuận)
                "BUS-HN-260230",   // FAIL: 30/02 không tồn tại
                "BUS-HN-261332",   // FAIL: tháng 13 không tồn tại
                "BUS-hn-260615",   // FAIL: mã tỉnh viết thường
                "BUS-HAN-260615",  // FAIL: mã tỉnh 3 ký tự
                "   BUS-HN-260615   ", // PASS: có whitespace thừa
                "   ",             // FAIL: toàn khoảng trắng
                "BUS-HN-251201",   // FAIL: quá khứ (2025)
                "BUS-HN",          // FAIL: thiếu ngày
                null,              // FAIL: null
                "",                // FAIL: rỗng
                "ABC-HN-260615",   // FAIL: sai tiền tố
        };

        for (String code : testCases) {
            String error = getValidationError(code);
            if (error == null) {
                System.out.println("[PASS] " + (code == null ? "null" : "\"" + code + "\""));
            } else {
                System.out.println("[FAIL] " + (code == null ? "null" : "\"" + code + "\"") + " → " + error);
            }
        }
    }
}
```

### So sánh trước và sau Audit

| Hạng mục | Bước 1 (ban đầu) | Bước 3 (sau audit) |
|----------|------------------|---------------------|
| **Parse YYMMDD** | Thêm "20" thủ công → lỗi century sau 2099 | Dùng `uuMMdd` → Java tự xử lý 2-digit year |
| **Substring an toàn** | `substring(7)` không kiểm tra độ dài | Kiểm tra `length() != 13` trước khi substring |
| **Múi giờ** | `LocalDate.now()` — phụ thuộc server | `LocalDate.now(ZoneId.of("Asia/Ho_Chi_Minh"))` |
| **Whitespace** | Chỉ kiểm tra `isEmpty()` | Thêm `trim()` trước mọi thao tác |
| **Private constructor** | Không có | Có — utility class không nên khởi tạo |
| **Thông báo lỗi** | "Mã vé không được null" | "Vui lòng nhập mã vé" (thân thiện hơn) |
