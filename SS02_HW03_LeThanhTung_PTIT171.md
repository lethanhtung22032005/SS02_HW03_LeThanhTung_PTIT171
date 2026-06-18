# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

## Giải thích nguyên lý sinh lỗi ảo giác của AI

AI sinh mã nguồn dựa trên việc dự đoán mẫu dữ liệu đã học chứ không thực sự kiểm tra sự tồn tại của mọi lớp, phương thức hay thư viện trong môi trường lập trình thực tế. Khi người dùng đưa vào prompt một phương thức có vẻ hợp lý như `StringUtils.hasSpecialCharacters()`, AI có thể cho rằng phương thức đó tồn tại và tiếp tục sinh mã nguồn dựa trên giả định sai này.

Đây là hiện tượng "hallucination" (ảo giác AI), tức là AI tạo ra thông tin có vẻ đúng nhưng thực tế không tồn tại. Nếu lập trình viên không kiểm chứng lại bằng tài liệu chính thức hoặc thử biên dịch mã nguồn, lỗi sẽ chỉ được phát hiện khi chạy chương trình hoặc trong quá trình build dự án.

## Prompt tối ưu mới

```text id="m1v8qn"
Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:
- Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến có tài liệu chính thức.
- Không được tự tạo hoặc giả định sự tồn tại của bất kỳ phương thức nào nếu không có trong tài liệu.
- Trước khi đưa ra mã nguồn, hãy nêu rõ lớp và phương thức được sử dụng, đồng thời giải thích ngắn gọn cơ sở hoặc tài liệu chính thức chứng minh chúng tồn tại.
- Nếu sử dụng biểu thức chính quy (Regular Expression), hãy giải thích ý nghĩa của biểu thức đó.
- Cung cấp mã nguồn Java hoàn chỉnh và có thể biên dịch được.
```

## Mã nguồn Java do AI sinh ra

```java id="g4z2kr"
public class StringChecker {

    public static boolean hasSpecialCharacter(String input) {

        if (input == null || input.isEmpty()) {
            return false;
        }

        return input.matches(".*[^a-zA-Z0-9 ].*");
    }

    public static void main(String[] args) {
        System.out.println(hasSpecialCharacter("Hello123"));
        System.out.println(hasSpecialCharacter("Hello@123"));
    }
}
```

### Giải thích

Đoạn mã sử dụng phương thức `matches()` của lớp `String` trong Java Standard Library. Đây là phương thức chính thức được tài liệu Java cung cấp để kiểm tra chuỗi theo biểu thức chính quy.

Biểu thức:

```text id="n8q6xc"
.*[^a-zA-Z0-9 ].*
```

có nghĩa là chuỗi chứa ít nhất một ký tự không thuộc các nhóm:

* Chữ cái từ a-z hoặc A-Z.
* Chữ số từ 0-9.
* Dấu cách.

Nếu tồn tại ký tự ngoài các nhóm trên (ví dụ: @, #, $, %, &, !, ...), hàm sẽ trả về `true`, ngược lại trả về `false`.
