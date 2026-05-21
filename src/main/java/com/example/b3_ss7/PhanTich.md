# Phân tích vấn đề

## 1. Input / Output của hệ thống OTP

### Input

Các hàm giao dịch nhạy cảm nhận:

- amount
- toUser
- otp

Ví dụ:

```java
withdraw(double amount, String otp)
transfer(String toUser, double amount, String otp)
Output

Nếu OTP hợp lệ:

Rút tiền thành công
Chuyển khoản thành công

Nếu OTP sai / rỗng / null:

OTP không hợp lệ

hoặc ném Exception bảo mật.

2. Vấn đề của cách kiểm tra OTP thủ công

Code:

if (!verifyOtp(otp))

bị lặp lại ở nhiều method.

Hậu quả:

Code duplication
Business logic bị trộn với security logic
Dễ quên kiểm tra OTP khi thêm method mới
Khó bảo trì
3. Vì sao dùng Custom Annotation tối ưu hơn Pointcut theo tên hàm?
Cách cũ (quét theo tên hàm)

Ví dụ:

execution(* *withdraw(..))

hoặc:

execution(* *transfer(..))
Nhược điểm
Phụ thuộc tên method
Đổi tên hàm sẽ làm hỏng bảo mật
Khó mở rộng
Không linh hoạt

Ví dụ:

sendMoney()

cũng cần OTP nhưng không match pointcut.

Cách dùng Custom Annotation

Ví dụ:

@RequiresOTP
Ưu điểm
Rõ ràng mục đích bảo mật
Không phụ thuộc tên method
Dễ mở rộng
Dev chỉ cần thêm annotation
Tránh quên logic OTP
Aspect chỉ quét đúng các method cần bảo vệ
4. Kết luận

Custom Annotation giúp:

Tách biệt Security Concern khỏi Business Logic
Tuân thủ Single Responsibility Principle
Giảm lặp mã
Dễ bảo trì và mở rộng hệ thống

---

# 1. Tạo Annotation `@RequiresOTP`

```java
package com.example.fintech.annotation;

import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RequiresOTP {
}
2. Service sau khi loại bỏ verifyOtp thủ công
package com.example.fintech.service;

import com.example.fintech.annotation.RequiresOTP;
import org.springframework.stereotype.Service;

@Service
public class BankingService {

    @RequiresOTP
    public String withdraw(double amount, String otp) {

        return "Rút tiền thành công";
    }

    @RequiresOTP
    public String transfer(String toUser, double amount, String otp) {

        return "Chuyển khoản thành công";
    }

    // Không cần OTP
    public String getBalance() {

        return "Số dư hiện tại: 10,000,000 VNĐ";
    }
}
3. Aspect xử lý OTP
package com.example.fintech.aspect;

import com.example.fintech.annotation.RequiresOTP;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class OtpSecurityAspect {

    @Around("@annotation(requiresOTP)")
    public Object verifyOTP(
            ProceedingJoinPoint joinPoint,
            RequiresOTP requiresOTP
    ) throws Throwable {

        Object[] args = joinPoint.getArgs();

        String otp = null;

        // Tìm tham số kiểu String cuối cùng làm OTP
        for (Object arg : args) {
            if (arg instanceof String) {
                otp = (String) arg;
            }
        }

        // Chặn OTP null hoặc rỗng
        if (otp == null || otp.trim().isEmpty()) {
            throw new RuntimeException("OTP không được để trống");
        }

        // Giả lập OTP đúng
        if (!verifyOtp(otp)) {
            throw new RuntimeException("OTP không hợp lệ");
        }

        return joinPoint.proceed();
    }

    private boolean verifyOtp(String otp) {

        // OTP hợp lệ giả lập
        return "123456".equals(otp);
    }
}