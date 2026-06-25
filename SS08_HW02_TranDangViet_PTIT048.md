# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi do tôi thiết kế

```text
Hãy đóng vai trò là một Java Debugger chuyên nghiệp và Senior Backend Developer có kinh nghiệm xử lý lỗi cơ sở dữ liệu trong Spring Boot.

[NGỮ CẢNH]

Tôi đang phát triển hệ thống ngân hàng SecureBank.

Khi lưu giao dịch vào cơ sở dữ liệu, chương trình bị sập và xuất hiện lỗi Data Integrity Constraint Violation.

[MÃ NGUỒN GÂY LỖI]

import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount)
            throws Exception {

        String sql =
            "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps =
                connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}

[STACK TRACE THỰC TẾ]

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:

Referential integrity constraint violation:

"CONSTRAINT_FOREIGN_KEY_USER:

PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)

REFERENCES PUBLIC.USERS(ID) (99)"

SQL statement:

INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)

[NHIỆM VỤ]

1. Giải nghĩa Stack Trace theo từng dòng.
2. Chỉ ra nguyên nhân gốc rễ (Root Cause).
3. Giải thích tại sao lỗi xảy ra ở tầng cơ sở dữ liệu.
4. Chỉ ra lỗi thiết kế trong phương thức saveTransaction().
5. Đề xuất giải pháp xử lý an toàn theo chuẩn doanh nghiệp.

[RÀNG BUỘC]

Trước khi INSERT giao dịch:

- Phải kiểm tra userId có tồn tại trong bảng USERS hay không.
- Không được để CSDL tự ném lỗi khóa ngoại.
- Nếu userId không tồn tại:
  ném ngoại lệ tùy chỉnh UserNotFoundException.

Yêu cầu:

- Java 17.
- JDBC thuần.
- Sử dụng PreparedStatement.
- Không làm thay đổi nghiệp vụ hiện tại.
- Sinh đầy đủ:
  + UserNotFoundException
  + TransactionRepository đã sửa

[YÊU CẦU ĐẦU RA]

Trình bày theo cấu trúc:

A. Phân tích Stack Trace

B. Root Cause

C. Giải pháp sửa lỗi

D. Mã nguồn UserNotFoundException

E. Mã nguồn TransactionRepository sau khi tối ưu
```

---

# 2. Minh chứng chạy thực tế

## Prompt gửi AI

```text
(Sử dụng Prompt tại Mục 1)
```

---

## Phản hồi của AI

# Phân tích Lỗi Toàn Vẹn Dữ Liệu (Data Integrity) trong Spring Boot / JDBC

Tài liệu này phân tích và đưa ra giải pháp khắc phục lỗi `Data Integrity Constraint Violation` khi lưu giao dịch vào cơ sở dữ liệu trong hệ thống ngân hàng SecureBank.

## A. Phân tích Stack Trace

Cùng bóc tách các dòng lỗi quan trọng:

- **`org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException`**: Đây là ngoại lệ cốt lõi được hệ quản trị CSDL H2 ném ra khi có một thao tác vi phạm ràng buộc dữ liệu.
- **`Referential integrity constraint violation`**: Lỗi vi phạm tính toàn vẹn tham chiếu. Điều này xảy ra khi dữ liệu ở bảng con tham chiếu đến một bản ghi không tồn tại ở bảng cha.
- **`"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"`**: Chỉ ra đích danh tên khóa ngoại bị vi phạm là `CONSTRAINT_FOREIGN_KEY_USER`. Bản ghi bảng `TRANSACTIONS` mang giá trị `USER_ID` là `99` tham chiếu đến bảng `USERS` tại cột `ID`, nhưng `ID` = `99` không tồn tại.
- **`SQL statement: INSERT INTO transactions...`**: Lệnh SQL cụ thể gây ra vi phạm.
- **`[23506-214]`**: Mã lỗi nội bộ của H2 ứng với lỗi khóa ngoại (phiên bản H2 2.x).
- **`at TransactionRepository.saveTransaction(TransactionRepository.java:13)`**: Vị trí trong mã nguồn ứng dụng Java kích hoạt lỗi, cụ thể là khi gọi hàm `ps.executeUpdate()` tại dòng 13.

## B. Root Cause (Nguyên nhân gốc rễ)

Nguyên nhân gốc rễ là do chương trình đang cố gắng gán một giao dịch ngân hàng cho một **người dùng không tồn tại trong hệ thống**.

Khi ứng dụng gọi `INSERT INTO transactions ... VALUES (?, 99, ?)`, cơ sở dữ liệu (nhờ có ràng buộc khóa ngoại Foreign Key) đã kiểm tra và phát hiện bảng `USERS` không có bản ghi nào mang ID `99`. Để bảo vệ tính nhất quán của dữ liệu (không để xảy ra giao dịch mồ côi - orphan record), DB từ chối lệnh INSERT này và báo lỗi.

## C. Giải thích và Giải pháp sửa lỗi

### Tại sao lỗi xảy ra ở tầng Cơ sở dữ liệu và Lỗi thiết kế

1. **Thiếu kiểm tra tiền điều kiện (Pre-condition Validation)**:
   Mã nguồn hiện tại có lỗi thiết kế là bỏ qua việc kiểm tra sự tồn tại của `userId` trước khi thực hiện logic ghi. Nó đẩy thẳng dữ liệu xuống tầng DB và hy vọng mọi thứ đều đúng.
2. **Đẩy trách nhiệm cho Database Constraints**:
   Thay vì chủ động kiểm soát luồng (flow) ở tầng ứng dụng và ném ra các ngoại lệ nghiệp vụ (Business Exception) có ý nghĩa, code lại ỷ lại hoàn toàn vào DB. Việc nhận về một `JdbcSQLIntegrityConstraintViolationException` thuần túy về kỹ thuật sẽ rất khó khăn cho việc xử lý tập trung (Global Exception Handler) và trả về thông báo thân thiện cho Client (ví dụ: HTTP 404 User Not Found).
3. **Quản lý tài nguyên (Resource Management) kém**:
   `PreparedStatement` không được đóng đúng cách. Nếu để lâu, ứng dụng sẽ bị rò rỉ tài nguyên (Resource Leak). Ngoài ra trong JDBC, cần có try-catch để close các statement ngay cả khi logic bị lỗi.

### Đề xuất giải pháp theo chuẩn doanh nghiệp

1. **Chủ động Query kiểm tra User**: Thực hiện lệnh `SELECT 1 FROM users WHERE id = ?` trước.
2. **Ném ngoại lệ tùy chỉnh**: Nếu không có dữ liệu trả về, chủ động ném `UserNotFoundException` để báo lỗi nghiệp vụ.
3. **Áp dụng Try-With-Resources**: Sử dụng cú pháp của Java 7/17 để đảm bảo `PreparedStatement` và `ResultSet` luôn được tự động đóng (`close()`) một cách an toàn.

---

## D. Mã nguồn UserNotFoundException

Định nghĩa ngoại lệ tùy chỉnh (Custom Runtime Exception) để đại diện cho lỗi nghiệp vụ "Không tìm thấy người dùng".

```java
public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

## E. Mã nguồn TransactionRepository sau khi tối ưu

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    // Trong môi trường thực tế, connection thường được pass qua hoặc Inject từ Pool
    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount)
            throws Exception {

        // 1. CHỦ ĐỘNG KIỂM TRA SỰ TỒN TẠI CỦA USER_ID
        // Dùng "SELECT 1" để tối ưu hiệu suất so với "SELECT *"
        String checkUserSql = "SELECT 1 FROM users WHERE id = ?";

        // Sử dụng Try-With-Resources để tránh rò rỉ PreparedStatement và ResultSet
        try (PreparedStatement checkPs = connection.prepareStatement(checkUserSql)) {
            checkPs.setLong(1, userId);

            try (ResultSet rs = checkPs.executeQuery()) {
                if (!rs.next()) {
                    // CSDL chưa quăng lỗi, ta CHỦ ĐỘNG ném ngoại lệ nghiệp vụ
                    throw new UserNotFoundException(
                        String.format("Transaction aborted: User with ID %d does not exist.", userId)
                    );
                }
            }
        }

        // 2. THỰC HIỆN LƯU GIAO DỊCH KHI USER ĐÃ HỢP LỆ
        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement insertPs = connection.prepareStatement(insertSql)) {
            insertPs.setString(1, transactionId);
            insertPs.setLong(2, userId);
            insertPs.setDouble(3, amount);

            insertPs.executeUpdate();
        }
    }
}
```
