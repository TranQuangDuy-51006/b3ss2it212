# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

## Giải thích nguyên lý sinh lỗi ảo giác của AI

Lỗi ảo giác (Hallucination) xảy ra khi AI tạo ra thông tin nghe có vẻ hợp lý nhưng thực tế không tồn tại. Trong trường hợp này, prompt đã giả định rằng thư viện Apache Commons Lang có phương thức `StringUtils.hasSpecialCharacters()`. Do AI được huấn luyện để dự đoán văn bản có khả năng xuất hiện tiếp theo, nó có thể tin rằng đây là một phương thức hợp lệ và sinh ra mã nguồn sử dụng phương thức đó mà không kiểm chứng sự tồn tại thực tế.

Kết quả là đoạn code được tạo ra có thể trông hoàn toàn hợp lý nhưng sẽ gây lỗi biên dịch vì phương thức không tồn tại trong thư viện. Đây là lý do lập trình viên cần xác minh lại các API, thư viện và tài liệu chính thức thay vì tin tưởng hoàn toàn vào kết quả do AI sinh ra.

## Prompt tối ưu mới

```text
Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:
- Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến đã được kiểm chứng.
- Không được sử dụng các phương thức nếu không chắc chắn chúng thực sự tồn tại.
- Sau khi viết code, hãy giải thích phương thức hoặc lớp được sử dụng và cho biết chúng thuộc thư viện nào.
- Nêu căn cứ từ tài liệu chính thức (ví dụ: Java Documentation) để chứng minh API được sử dụng là có thật.
- Trả về mã nguồn Java hoàn chỉnh.
```

## Đoạn mã nguồn Java do AI sinh ra

```java
import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    // Biểu thức chính quy kiểm tra ký tự không phải chữ cái hoặc chữ số
    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9]");

    public static boolean hasSpecialCharacter(String input) {

        if (input == null || input.isEmpty()) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        System.out.println(hasSpecialCharacter("Hello123"));   // false
        System.out.println(hasSpecialCharacter("Hello@123"));  // true
    }
}
```

## Giải thích API được sử dụng

- `java.util.regex.Pattern` là lớp chính thức thuộc Java Standard Library dùng để làm việc với biểu thức chính quy (Regular Expression).
- Phương thức `Pattern.compile(String regex)` dùng để tạo một mẫu regex.
- Phương thức `matcher(String input).find()` kiểm tra xem chuỗi đầu vào có chứa ký tự khớp với mẫu regex hay không.

Các API trên đều tồn tại trong tài liệu chính thức của Java và thuộc gói `java.util.regex`, do Oracle cung cấp và duy trì.