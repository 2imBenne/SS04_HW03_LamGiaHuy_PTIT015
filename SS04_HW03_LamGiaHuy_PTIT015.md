# Bài tập 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## Phần 1: Phân tích lý do thất bại của Prompt thô
Lý do câu lệnh "Mã này bị lỗi gì?" dễ khiến AI bỏ sót lỗi:
- Đoạn mã Java hoàn toàn đúng cú pháp (không có lỗi biên dịch/compile error). 
- Khi thiếu Ngữ cảnh (Context) về nghiệp vụ hoặc các ca kiểm thử (Test cases) chứng minh code chạy sai, AI sẽ có xu hướng chỉ đóng vai trò là một "trình biên dịch", quét qua thấy code chạy được là sẽ kết luận mã không có lỗi. Đây là biểu hiện rõ nhất của nguyên lý "Garbage In, Garbage Out".

## Phần 2: Thiết kế Prompt tối ưu (Áp dụng 5 thành phần)
**Role:** Bạn là một Chuyên gia kiểm duyệt mã nguồn (Code Auditor) nhạy bén.

**Goal:** Xác định nguyên nhân gốc rễ của lỗi logic lặp và sửa lại mã nguồn.

**Context:** Hàm `findDuplicate` đang bị lỗi logic nghiêm trọng. Ví dụ với mảng kiểm thử `{1, 2, 3, 4}` (không hề có phần tử trùng lặp), nhưng hàm vẫn trả về phần tử đầu tiên là `1`. Mã nguồn hiện tại:
```java
public class DuplicateFinder {
    public static int findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return -1;
    }
}
```

**Constraint:** Bắt buộc sửa lỗi bằng cách từ bỏ 2 vòng lặp lồng nhau. Hãy sử dụng cấu trúc dữ liệu `HashSet` để nâng cao hiệu năng từ độ phức tạp $O(N^2)$ xuống $O(N)$.

**Format:** Giải thích lỗi ngắn gọn bằng gạch đầu dòng và cung cấp mã nguồn Java đã sửa trong khối code Markdown.

## Phần 3: Phản hồi từ AI (Kết quả thực thi Prompt tối ưu)

**Giải thích lỗi logic:** 
- Nguyên nhân là do vòng lặp bên trong khởi tạo `j = i`. Việc này khiến phần tử luôn tự so sánh với chính nó ở ngay bước đầu tiên (`arr[i] == arr[i]` luôn là `true`), dẫn đến hàm luôn `return arr[0]` ngay lập tức.

**Mã nguồn đã sửa:**
```java
import java.util.HashSet;

public class DuplicateFinder {
    public static int findDuplicate(int[] arr) {
        HashSet<Integer> seen = new HashSet<>();
        for (int num : arr) {
            if (!seen.add(num)) {
                return num; // Phần tử đã tồn tại trong Set
            }
        }
        return -1;
    }
}
```
