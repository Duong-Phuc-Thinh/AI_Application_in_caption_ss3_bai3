# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Phân tích lý do prompt thô thất bại

Prompt:

**“Code này có chạy được không?”**

Prompt này thất bại vì quá chung chung và không định hướng AI thực hiện kiểm thử logic. AI có thể chỉ kiểm tra mã nguồn ở mức cú pháp hoặc trường hợp đầu vào bình thường mà bỏ qua các trường hợp biên.

Cụ thể:

* **Thiếu Role:** Không yêu cầu AI đóng vai QA/Tester hoặc chuyên gia kiểm thử.
* **Goal không rõ:** “Có chạy được không” không nói rõ cần tìm lỗi logic, lỗi runtime hay trường hợp biên.
* **Thiếu Context:** Không cho biết hàm phải xử lý cả danh sách rỗng và `null`.
* **Thiếu Constraint:** Không bắt buộc AI kiểm tra các trường hợp có thể làm chương trình lỗi hoặc trả kết quả bất thường.
* **Thiếu Format:** Không yêu cầu liệt kê lỗi, sửa code và viết test case.

### Hệ quả

AI dễ chỉ kết luận rằng mã nguồn đúng cú pháp và chạy được với đầu vào thông thường, nhưng bỏ qua:

* `numbers == null` → gây `NullPointerException`.
* `numbers.isEmpty()` → `numbers.size()` bằng `0`; do ép kiểu sang `double`, biểu thức `0.0 / 0` trả về `NaN`, không phải một giá trị trung bình hợp lệ.
* Không có test case để xác minh các trường hợp biên.

Vì vậy, prompt thô không đủ mạnh để buộc AI thực hiện **code tracing**, **boundary testing** và **verification**.

---

## 2. Nội dung Prompt tối ưu mới

“Bạn hãy đóng vai một **Chuyên gia Kiểm thử phần mềm QA/Tester giàu kinh nghiệm về Java**, có tư duy sắc bén trong việc phát hiện lỗi logic và các trường hợp biên.

### Mục tiêu

Hãy phân tích đoạn mã Java bên dưới để xác định các trường hợp đầu vào có thể:

* Làm chương trình phát sinh exception.
* Trả về kết quả sai hoặc bất thường.
* Khiến hàm không đáp ứng đúng mục đích tính giá trị trung bình.

### Bối cảnh

Đây là hàm `calculateAverage()` dùng để tính trung bình cộng của một `List<Integer>`. Hàm cần được kiểm tra đặc biệt với đầu vào bình thường, danh sách rỗng và `null`.

### Ràng buộc

1. Không chỉ kiểm tra cú pháp; phải phân tích logic thực thi của code.
2. Phải kiểm tra tối thiểu các trường hợp:

   * Danh sách có nhiều phần tử.
   * Danh sách có một phần tử.
   * Danh sách rỗng.
   * Danh sách `null`.
3. Với mỗi lỗi, giải thích rõ:

   * Đầu vào gây lỗi.
   * Dòng code liên quan.
   * Exception hoặc kết quả bất thường thực tế.
4. Sau khi phân tích, hãy sửa hoàn chỉnh lớp `AverageCalculator`.
5. Quy ước: nếu danh sách `null` hoặc rỗng, ném `IllegalArgumentException` với thông báo rõ ràng.
6. Viết JUnit 5 test case kiểm thử đầy đủ các trường hợp trên.
7. Mã nguồn phải tương thích Java 17, sạch, dễ đọc và có chú thích tiếng Việt ở các bước quan trọng.

### Định dạng đầu ra

Trình bày theo thứ tự:

1. Danh sách lỗi phát hiện được.
2. Mã Java đã sửa hoàn chỉnh.
3. Mã JUnit 5 test case hoàn chỉnh.

Đặt phần mã nguồn Java và JUnit trong các khối code Markdown.

### Mã nguồn cần kiểm tra

````java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```”

---

## 3. Phản hồi AI sau khi chạy Prompt tối ưu

### 3.1. Các lỗi được phát hiện

**Trường hợp 1: `numbers == null`**

Vòng lặp:

```java
for (int num : numbers)
````

cố duyệt một danh sách `null`, dẫn đến:

```text
NullPointerException
```

**Trường hợp 2: `numbers.isEmpty()`**

Khi danh sách rỗng:

```java
sum = 0
numbers.size() = 0
```

Biểu thức:

```java
(double) sum / numbers.size()
```

trở thành:

```java
0.0 / 0
```

Kết quả là:

```text
NaN
```

Đây không phải giá trị trung bình hợp lệ.

---

### 3.2. Mã nguồn Java đã sửa lỗi

```java
import java.util.List;

public class AverageCalculator {

    /**
     * Tính giá trị trung bình cộng của danh sách số nguyên.
     *
     * @param numbers danh sách các số nguyên cần tính trung bình
     * @return giá trị trung bình cộng
     * @throws IllegalArgumentException nếu danh sách null hoặc rỗng
     */
    public static double calculateAverage(List<Integer> numbers) {

        // Bước 1: Kiểm tra trường hợp danh sách bị null
        if (numbers == null) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được null."
            );
        }

        // Bước 2: Kiểm tra trường hợp danh sách rỗng
        // nhằm tránh trả về NaN khi thực hiện phép chia 0.0 / 0
        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được rỗng."
            );
        }

        // Bước 3: Tính tổng các phần tử trong danh sách
        long sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        // Bước 4: Ép kiểu sang double để thực hiện phép chia số thực
        return (double) sum / numbers.size();
    }
}
```

**Giải thích:** Sử dụng `long` cho biến `sum` giúp giảm nguy cơ tràn số so với `int` khi danh sách chứa nhiều số nguyên lớn.

---

### 3.3. Mã nguồn JUnit 5 test case

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class AverageCalculatorTest {

    /**
     * Kiểm tra danh sách có nhiều phần tử.
     */
    @Test
    void shouldCalculateAverageForMultipleNumbers() {

        List<Integer> numbers = Arrays.asList(10, 20, 30);

        double result = AverageCalculator.calculateAverage(numbers);

        assertEquals(20.0, result, 0.0001);
    }

    /**
     * Kiểm tra danh sách chỉ có một phần tử.
     */
    @Test
    void shouldCalculateAverageForSingleNumber() {

        List<Integer> numbers = List.of(25);

        double result = AverageCalculator.calculateAverage(numbers);

        assertEquals(25.0, result, 0.0001);
    }

    /**
     * Kiểm tra trường hợp danh sách rỗng.
     */
    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        List<Integer> numbers = Collections.emptyList();

        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(numbers)
        );

        assertEquals(
                "Danh sách numbers không được rỗng.",
                exception.getMessage()
        );
    }

    /**
     * Kiểm tra trường hợp danh sách null.
     */
    @Test
    void shouldThrowExceptionWhenListIsNull() {

        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );

        assertEquals(
                "Danh sách numbers không được null.",
                exception.getMessage()
        );
    }
}
```

---

## 4. Kết luận

Prompt tối ưu hiệu quả hơn vì áp dụng đầy đủ cấu trúc 5 thành phần:

| Thành phần     | Nội dung                                                                   |
| -------------- | -------------------------------------------------------------------------- |
| **Role**       | Chuyên gia QA/Tester Java                                                  |
| **Goal**       | Tìm lỗi logic, trường hợp biên, sửa code và viết test                      |
| **Context**    | Hàm tính trung bình của `List<Integer>`                                    |
| **Constraint** | Kiểm tra `null`, rỗng, một phần tử, nhiều phần tử; dùng Java 17 và JUnit 5 |
| **Format**     | Phân tích lỗi → code sửa → JUnit test                                      |

Nhờ đó, AI không dừng ở việc kiểm tra cú pháp mà phải chủ động truy vết luồng thực thi, phát hiện lỗi biên, sửa mã nguồn và tạo test case để kiểm chứng kết quả.
