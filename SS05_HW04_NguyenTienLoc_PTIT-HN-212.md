# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

## Đáp án lựa chọn: B

---

# 1. Phân tích vì sao phương án B là lựa chọn tối ưu nhất

Phương án **B** là phương án tốt nhất vì nó không chỉ yêu cầu AI sinh code mà còn thiết kế cách học theo lộ trình nhận thức phù hợp với một chủ đề trừu tượng như **Spring AOP (Aspect-Oriented Programming)**.

AOP là khái niệm khó vì nó chứa nhiều thuật ngữ như:

* Aspect
* JoinPoint
* Pointcut
* Advice
* Cross-cutting Concerns

Nếu học trực tiếp bằng định nghĩa kỹ thuật thì người mới thường hiểu rất máy móc mà không hiểu bản chất.

Phương án B áp dụng đồng thời 3 nguyên tắc học kỹ thuật nâng cao:

* Level-based Explanation
* Comparative Analysis
* Practical Examples

---

## 1.1 Level-based Explanation (Giải thích đa cấp độ)

Prompt B yêu cầu:

```text id="s4ehsl"
Giải thích theo 2 cấp độ:

Cấp độ 1:
Người mới bắt đầu

Cấp độ 2:
Senior Developer
```

Điều này hiệu quả vì quá trình học diễn ra theo từng lớp nhận thức.

### Cấp độ người mới

Ví dụ:

```text id="v1kwtw"
Camera filter
```

hoặc:

```text id="vhn9d6"
Trạm kiểm soát giao thông
```

Ví dụ:

Một camera filter:

```text id="r4i3sh"
Ảnh gốc
→ Bộ lọc xử lý
→ Kết quả
```

AOP:

```text id="5v9g8n"
Method
→ Aspect xử lý
→ Kết quả
```

Người học sẽ hiểu:

```text id="jyjlwm"
AOP = lớp xử lý phụ tự động chèn vào
```

---

### Cấp độ Senior Developer

Sau khi hiểu trực quan mới đi vào:

```text id="1jlwm8"
Aspect
Pointcut
JoinPoint
Advice
```

Ví dụ:

```text id="kmj88n"
Aspect

= module chứa logic cắt ngang

Pointcut

= nơi áp dụng

JoinPoint

= điểm thực thi

Advice

= hành động thực hiện
```

Cách học này giảm việc học thuộc lòng.

---

## 1.2 Comparative Analysis (So sánh khái niệm)

Prompt yêu cầu:

```text id="zbbps3"
So sánh AOP và OOP
```

Đây là điểm rất quan trọng.

Ví dụ:

```text id="55zjvz"
OOP:
chia nhỏ chức năng theo đối tượng

AOP:
tách các xử lý cắt ngang
```

Bảng so sánh:

```text id="4z1r9q"
OOP:

UserService
OrderService
PaymentService
...

AOP:

Logging
Security
Transaction
Performance Monitoring
```

Người học hiểu:

```text id="9a6k1j"
AOP không thay thế OOP
AOP bổ sung cho OOP
```

---

## 1.3 Practical Example (Ví dụ thực tiễn)

Prompt yêu cầu:

```text id="uifrm2"
Viết ví dụ @Aspect
@Before
@After
```

Điều này giúp chuyển từ:

```text id="gjp78y"
Biết lý thuyết
```

sang:

```text id="b8g6yx"
Biết ứng dụng
```

Ví dụ thực tế:

```text id="1vrlqs"
Tự động log:

- tên method
- thời gian chạy
- trạng thái
```

Đây là use-case phổ biến trong Production.

---

# 2. Phân tích lý do loại trừ các phương án còn lại

## Phương án A

Prompt:

```text id="sfoj9t"
Giải thích Spring AOP là gì và viết ví dụ.
```

### Nhược điểm

### Thiếu Level-based Explanation

AI thường trả:

```text id="1xy3cs"
AOP là kỹ thuật...
```

rồi đi vào định nghĩa học thuật.

Người mới khó hình dung.

---

### Thiếu Comparative Analysis

Không có:

```text id="yy7xvq"
AOP vs OOP
```

Dễ hiểu sai:

```text id="wgthk0"
AOP thay thế OOP
```

---

### Thiếu định hướng học

AI có thể:

* giải thích quá ngắn
* quá dài
* không nhất quán

---

## Phương án C

Prompt:

```text id="71v5qx"
Viết class Aspect và cấu hình pom.xml
```

### Nhược điểm

### Tập trung code quá sớm

AI nhảy ngay vào:

```java id="krm19v"
@Aspect
@Before(...)
```

Người học chỉ copy-paste.

---

### Không giải thích bản chất

Không giúp hiểu:

* Aspect
* JoinPoint
* Pointcut
* Advice

---

### Không có so sánh

Không giải thích:

```text id="0xdtzt"
Tại sao dùng AOP?
```

---

# 3. Mã nguồn Java ví dụ Aspect ghi log

## LoggingAspect.java

```java id="0l9q44"
package com.example.aspect;

import lombok.extern.slf4j.Slf4j;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.*;

import org.springframework.stereotype.Component;

@Aspect
@Component
@Slf4j
public class LoggingAspect {

    @Before(
    "execution(* com.example.service.*.*(..))"
    )
    public void beforeMethod(
            JoinPoint joinPoint){

        log.info(
                "Bắt đầu chạy method: {}",
                joinPoint
                        .getSignature()
                        .getName()
        );
    }

    @After(
    "execution(* com.example.service.*.*(..))"
    )
    public void afterMethod(
            JoinPoint joinPoint){

        log.info(
                "Kết thúc method: {}",
                joinPoint
                        .getSignature()
                        .getName()
        );
    }
}
```

---

## UserService.java

```java id="2v1uxv"
package com.example.service;

import org.springframework.stereotype.Service;

@Service
public class UserService {

    public void createUser(){

        System.out.println(
                "Creating user..."
        );

    }
}
```

---

## Kết quả khi chạy

```text id="svr5z4"
Bắt đầu chạy method: createUser

Creating user...

Kết thúc method: createUser
```

---

# Kết luận

Phương án B tốt nhất vì:

✓ Giải thích nhiều cấp độ nhận thức

✓ So sánh khái niệm

✓ Liên hệ thực tế

✓ Chuyển từ lý thuyết sang ứng dụng

✓ Phù hợp cho cả người mới và Senior Developer

✓ Không chỉ tạo code mà còn giúp hiểu bản chất

```
```
