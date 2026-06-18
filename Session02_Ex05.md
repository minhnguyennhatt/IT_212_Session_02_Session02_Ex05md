## 1. Bối cảnh và ý đồ thiết kế quy trình 2 bước

Trong hệ thống bán vé xe khách trực tuyến **GreenBus**, tính năng kiểm tra mã vé cần đảm bảo mã vé đúng định dạng và đúng logic ngày đi xe. Nếu chỉ yêu cầu AI sinh code một lần rồi dùng ngay, rất dễ bỏ sót lỗi biên như mã `null`, chuỗi rỗng, ngày không tồn tại, ngày trong quá khứ hoặc lỗi xử lý năm theo định dạng `YYMMDD`.

Vì vậy, em thiết kế quy trình gồm **2 bước**:

- **Bước 1:** Dùng AI để sinh mã nguồn Java theo yêu cầu nghiệp vụ.
- **Bước 2:** Dùng một prompt khác để AI đóng vai trò kiểm thử viên độc lập, rà soát lại code ở bước 1, tìm lỗi logic và đề xuất bản sửa an toàn hơn.

Cách làm này giúp AI không chỉ là công cụ sinh code, mà còn được dùng như một công cụ kiểm chứng đầu ra. Người học vẫn giữ vai trò đánh giá, đối chiếu và quyết định phiên bản cuối cùng.

---

## 2. Prompt sinh mã nguồn — Bước 1

```text
Bạn là lập trình viên Java backend trong dự án bán vé xe khách trực tuyến GreenBus.

Hãy viết một class Java tên là TicketValidator để kiểm tra tính hợp lệ của mã số vé do người dùng nhập vào.

Quy tắc mã vé hợp lệ:
1. Mã vé bắt buộc bắt đầu bằng tiền tố "BUS-".
2. Sau "BUS-" là mã tỉnh/thành phố gồm đúng 2 ký tự chữ in hoa, ví dụ: HN, SG, DN.
3. Tiếp theo là dấu gạch ngang "-".
4. Sau dấu gạch ngang là 6 chữ số biểu diễn ngày đi xe theo định dạng YYMMDD.
5. Ngày đi xe không được là ngày trong quá khứ, phải lớn hơn hoặc bằng ngày hiện tại của hệ thống.

Yêu cầu xử lý lỗi biên:
- Nếu mã vé null thì trả về false.
- Nếu mã vé là chuỗi rỗng hoặc chỉ chứa khoảng trắng thì trả về false.
- Nếu sai định dạng thì trả về false.
- Nếu ngày không hợp lệ như tháng 13, ngày 32, ngày 30/02 thì trả về false.
- Nếu ngày đi xe nhỏ hơn ngày hiện tại thì trả về false.
- Không được để xảy ra NullPointerException hoặc DateTimeParseException không được xử lý.

Yêu cầu kỹ thuật:
- Viết mã Java hoàn chỉnh.
- Có phương thức public static boolean isValidTicketCode(String ticketCode).
- Có hàm main để kiểm thử một số trường hợp hợp lệ và không hợp lệ.
- Ưu tiên sử dụng java.time.LocalDate để xử lý ngày tháng.
- Giải thích ngắn gọn logic kiểm tra sau phần code.
```

---

## 3. Prompt kiểm chứng độc lập — Bước 2

```text
Bạn là kỹ sư kiểm thử và kiểm toán bảo mật độc lập cho hệ thống bán vé xe khách GreenBus.

Dưới đây là mã nguồn Java class TicketValidator do một AI khác sinh ra. Nhiệm vụ của bạn là kiểm tra chéo mã nguồn này trước khi đưa vào sử dụng.

Hãy rà soát các vấn đề sau:
1. Code có xử lý an toàn trường hợp ticketCode null, rỗng hoặc chỉ chứa khoảng trắng không?
2. Regex kiểm tra định dạng có đúng tuyệt đối với mẫu BUS-XX-YYMMDD không?
3. Việc cắt chuỗi có nguy cơ StringIndexOutOfBoundsException không?
4. Cách parse ngày YYMMDD có phát hiện được ngày không tồn tại như 260230, 261332, 260615 không?
5. Việc chuyển đổi năm 2 chữ số YY sang năm đầy đủ có rõ ràng không?
6. Có lỗi logic khi chuyển giao năm mới không?
7. Có phụ thuộc sai vào múi giờ hệ thống không?
8. Code có dùng java.time.LocalDate hiện đại thay vì Date/Calendar cũ không?
9. Có trường hợp nào ngày trong quá khứ vẫn bị chấp nhận không?
10. Có cần tách Clock hoặc LocalDate.now() để dễ kiểm thử hơn không?

Đầu ra yêu cầu:
- Liệt kê các lỗi hoặc rủi ro logic tìm thấy.
- Giải thích vì sao đó là lỗi.
- Đề xuất cách sửa.
- Viết lại phiên bản TicketValidator cuối cùng an toàn hơn, sử dụng java.time.LocalDate.
```

---

## 4. Minh chứng thực tế dạng text log

````markdown
# Bước 1: AI sinh mã nguồn lần đầu

## Prompt đã gửi

Bạn là lập trình viên Java backend trong dự án bán vé xe khách trực tuyến GreenBus.

Hãy viết một class Java tên là TicketValidator để kiểm tra tính hợp lệ của mã số vé do người dùng nhập vào.

Quy tắc mã vé hợp lệ:

1. Mã vé bắt buộc bắt đầu bằng tiền tố "BUS-".
2. Sau "BUS-" là mã tỉnh/thành phố gồm đúng 2 ký tự chữ in hoa, ví dụ: HN, SG, DN.
3. Tiếp theo là dấu gạch ngang "-".
4. Sau dấu gạch ngang là 6 chữ số biểu diễn ngày đi xe theo định dạng YYMMDD.
5. Ngày đi xe không được là ngày trong quá khứ, phải lớn hơn hoặc bằng ngày hiện tại của hệ thống.

Yêu cầu xử lý lỗi biên:

- Nếu mã vé null thì trả về false.
- Nếu mã vé là chuỗi rỗng hoặc chỉ chứa khoảng trắng thì trả về false.
- Nếu sai định dạng thì trả về false.
- Nếu ngày không hợp lệ như tháng 13, ngày 32, ngày 30/02 thì trả về false.
- Nếu ngày đi xe nhỏ hơn ngày hiện tại thì trả về false.
- Không được để xảy ra NullPointerException hoặc DateTimeParseException không được xử lý.

Yêu cầu kỹ thuật:

- Viết mã Java hoàn chỉnh.
- Có phương thức public static boolean isValidTicketCode(String ticketCode).
- Có hàm main để kiểm thử một số trường hợp hợp lệ và không hợp lệ.
- Ưu tiên sử dụng java.time.LocalDate để xử lý ngày tháng.
- Giải thích ngắn gọn logic kiểm tra sau phần code.

## Code AI sinh ra lần đầu

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {

    public static boolean isValidTicketCode(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        String datePart = ticketCode.substring(7);
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyMMdd");

        try {
            LocalDate travelDate = LocalDate.parse(datePart, formatter);
            LocalDate today = LocalDate.now();

            return !travelDate.isBefore(today);
        } catch (DateTimeParseException e) {
            return false;
        }
    }

    public static void main(String[] args) {
        System.out.println(isValidTicketCode("BUS-HN-260615"));
        System.out.println(isValidTicketCode("BUS-SG-991332"));
        System.out.println(isValidTicketCode("BUS-DN-250101"));
        System.out.println(isValidTicketCode(null));
        System.out.println(isValidTicketCode(""));
        System.out.println(isValidTicketCode("BUS-HN-260230"));
    }
}
```
````

# Bước 2: AI kiểm chứng độc lập

## Prompt kiểm chứng đã gửi

Bạn là kỹ sư kiểm thử và kiểm toán bảo mật độc lập cho hệ thống bán vé xe khách GreenBus.

Dưới đây là mã nguồn Java class TicketValidator do một AI khác sinh ra. Nhiệm vụ của bạn là kiểm tra chéo mã nguồn này trước khi đưa vào sử dụng.

Hãy rà soát các vấn đề sau:

1. Code có xử lý an toàn trường hợp ticketCode null, rỗng hoặc chỉ chứa khoảng trắng không?
2. Regex kiểm tra định dạng có đúng tuyệt đối với mẫu BUS-XX-YYMMDD không?
3. Việc cắt chuỗi có nguy cơ StringIndexOutOfBoundsException không?
4. Cách parse ngày YYMMDD có phát hiện được ngày không tồn tại như 260230, 261332, 260615 không?
5. Việc chuyển đổi năm 2 chữ số YY sang năm đầy đủ có rõ ràng không?
6. Có lỗi logic khi chuyển giao năm mới không?
7. Có phụ thuộc sai vào múi giờ hệ thống không?
8. Code có dùng java.time.LocalDate hiện đại thay vì Date/Calendar cũ không?
9. Có trường hợp nào ngày trong quá khứ vẫn bị chấp nhận không?
10. Có cần tách Clock hoặc LocalDate.now() để dễ kiểm thử hơn không?

Đầu ra yêu cầu:

- Liệt kê các lỗi hoặc rủi ro logic tìm thấy.
- Giải thích vì sao đó là lỗi.
- Đề xuất cách sửa.
- Viết lại phiên bản TicketValidator cuối cùng an toàn hơn, sử dụng java.time.LocalDate.

## Phần AI tự kiểm duyệt

Sau khi kiểm tra, có một số rủi ro logic cần sửa:

1. Code đã kiểm tra null và chuỗi rỗng tốt.
2. Regex `^BUS-[A-Z]{2}-\\d{6}$` đúng với định dạng cơ bản.
3. `substring(7)` chỉ an toàn vì regex đã được kiểm tra trước đó. Nếu sau này thay đổi code mà bỏ regex, có thể phát sinh lỗi.
4. `DateTimeFormatter.ofPattern("yyMMdd")` có thể gây hiểu nhầm về cách suy luận năm 2 chữ số. Ví dụ `99` có thể bị hiểu thành năm 2099 thay vì 1999 hoặc ngược lại tùy cách resolver.
5. Cần quy định rõ YY là năm trong thế kỷ 2000, tức `26` tương ứng với `2026`.
6. Nên tự tách `year`, `month`, `day` từ chuỗi và tạo `LocalDate.of(2000 + year, month, day)` để rõ ràng hơn.
7. Nên dùng `LocalDate.now(clock)` thay vì gọi trực tiếp `LocalDate.now()` để dễ kiểm thử.
8. Cần bắt `DateTimeException` khi tạo ngày không hợp lệ như tháng 13, ngày 32, ngày 30/02.
9. Nên viết thêm overload nhận `Clock` hoặc `LocalDate today` để kiểm thử ổn định.
10. Code cuối cùng nên dùng `java.time.LocalDate` và `java.time.Clock`.

# Bước 3: Mã nguồn Java tối ưu cuối cùng sau kiểm duyệt

```java
import java.time.Clock;
import java.time.DateTimeException;
import java.time.LocalDate;

public class TicketValidator {

    private static final String TICKET_PATTERN = "^BUS-[A-Z]{2}-\\d{6}$";
    private static final int DATE_START_INDEX = 7;

    public static boolean isValidTicketCode(String ticketCode) {
        return isValidTicketCode(ticketCode, Clock.systemDefaultZone());
    }

    public static boolean isValidTicketCode(String ticketCode, Clock clock) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (clock == null) {
            return false;
        }

        String normalizedTicketCode = ticketCode.trim();

        if (!normalizedTicketCode.matches(TICKET_PATTERN)) {
            return false;
        }

        String datePart = normalizedTicketCode.substring(DATE_START_INDEX);

        try {
            LocalDate travelDate = parseYYMMDD(datePart);
            LocalDate today = LocalDate.now(clock);

            return !travelDate.isBefore(today);
        } catch (DateTimeException | NumberFormatException e) {
            return false;
        }
    }

    private static LocalDate parseYYMMDD(String datePart) {
        int year = Integer.parseInt(datePart.substring(0, 2));
        int month = Integer.parseInt(datePart.substring(2, 4));
        int day = Integer.parseInt(datePart.substring(4, 6));

        int fullYear = 2000 + year;

        return LocalDate.of(fullYear, month, day);
    }

    public static void main(String[] args) {
        Clock clock = Clock.systemDefaultZone();

        String[] testCases = {
                "BUS-HN-260615",
                "BUS-SG-260101",
                "BUS-DN-261332",
                "BUS-DN-260230",
                "BUS-HN-260632",
                "BUS-hn-260615",
                "BUS-HNN-260615",
                "CAR-HN-260615",
                "BUS-HN-250101",
                "",
                "   ",
                null
        };

        for (String ticketCode : testCases) {
            System.out.println(ticketCode + " -> " + isValidTicketCode(ticketCode, clock));
        }
    }
}
```
