# BÀI 3: THỰC HÀNH REFACTOR CLEAN CODE - REFINEMENT PROCESS

## 1. Phân tích các điểm vi phạm Clean Code

Đoạn mã ban đầu tồn tại nhiều vấn đề về chất lượng mã nguồn:

### 1.1 Tên biến không rõ nghĩa

```java
public double calc(List<Account> list, String branch, boolean activeOnly)
```

* `calc` không mô tả rõ chức năng.
* `list` quá chung chung.
* `a` không thể hiện ý nghĩa nghiệp vụ.

Nên đổi thành:

```java
calculateTotalBalance
accounts
account
```

### 1.2 If-Else lồng nhau quá sâu

Đoạn code chứa nhiều tầng điều kiện:

```java
if (list != null)
    if (a != null)
        if (a.getBranch().equals(branch))
            if (activeOnly)
                if (a.getStatus().equals("ACTIVE"))
```

Vi phạm nguyên tắc:

* Deep Nesting
* Khó đọc
* Khó bảo trì
* Khó debug

### 1.3 Magic String

```java
"ACTIVE"
```

Nên chuyển thành constant hoặc enum.

### 1.4 Thiếu Logging

Không có log:

* Số lượng tài khoản được xử lý.
* Tổng số dư tính được.
* Trạng thái thực thi.

### 1.5 Chưa tận dụng Java hiện đại

Đang sử dụng vòng lặp thủ công thay vì:

* Stream API
* Functional Programming

### 1.6 Chưa tối ưu cho Spring Boot

Thiếu:

```java
@Transactional(readOnly = true)
```

cho nghiệp vụ chỉ đọc dữ liệu.

---

# 2. Refinement Chain

## Vòng 1 - Robustness & Clean Code

Prompt:

Bạn là Senior Java Engineer.

Hãy refactor đoạn mã sau theo nguyên tắc Clean Code.

Yêu cầu:

1. Đổi tên method, biến và tham số thành tên rõ nghĩa.
2. Loại bỏ cấu trúc if-else lồng nhau sâu bằng Guard Clauses hoặc Return Early.
3. Giữ nguyên chức năng nghiệp vụ.
4. Giải thích các thay đổi đã thực hiện.
5. Sinh lại toàn bộ class hoàn chỉnh.

---

## Vòng 2 - Maintainability & OOP

Prompt:

Tiếp tục cải tiến phiên bản vừa refactor.

Yêu cầu:

1. Chuyển toàn bộ vòng lặp sang Java 17 Stream API.
2. Tăng khả năng bảo trì và khả năng đọc mã nguồn.
3. Nếu class chạy trong môi trường Spring Boot:

    * Bổ sung annotation @Transactional(readOnly = true).
4. Loại bỏ các đoạn mã dư thừa.
5. Sinh lại toàn bộ class hoàn chỉnh.

---

## Vòng 3 - Logging & Context Tuning

Prompt:

Tiếp tục tối ưu phiên bản hiện tại theo tiêu chuẩn Production-ready.

Yêu cầu:

1. Tích hợp Lombok @Slf4j.
2. Log số lượng tài khoản được xử lý.
3. Log tổng số dư cuối cùng bằng log.info().
4. Áp dụng các best practice của Java 17 và Spring Boot.
5. Sinh lại toàn bộ class hoàn chỉnh.
6. Giải thích vì sao phiên bản này tốt hơn phiên bản ban đầu.

---

# 3. Minh chứng phản hồi AI ở vòng cuối

## Phân tích

Phiên bản cuối đã giải quyết các vấn đề:

* Không còn if-else lồng nhau.
* Biến được đặt tên rõ nghĩa.
* Sử dụng Stream API.
* Hỗ trợ Spring Boot.
* Có logging.
* Dễ đọc, dễ kiểm thử và dễ bảo trì.

## Mã nguồn hoàn chỉnh

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateTotalBalance(
            List<Account> accounts,
            String branchCode,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("No accounts found for processing.");
            return 0.0;
        }

        long processedAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .count();

        double totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> branchCode.equals(account.getBranch()))
                .filter(account ->
                        !activeOnly ||
                        ACTIVE_STATUS.equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info(
                "Processed {} accounts. Total balance calculated: {}",
                processedAccounts,
                totalBalance
        );

        return totalBalance;
    }
}
