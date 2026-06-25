# BÀI 4: Thực hành Viết Unit Test

### 1. Phác thảo các kịch bản kiểm thử biên (Edge Cases Outline)

Để đảm bảo hệ thống hoạt động ổn định trên môi trường UAT, bộ kiểm thử cần bao phủ các trường hợp "dữ liệu bẩn" và giới hạn như sau:

**Đối với `TransactionParser`:**
1. **Biên rỗng/Null:** Chuỗi đầu vào là `null` hoặc chuỗi rỗng `""`. Hệ thống phải trả về danh sách rỗng mà không bị `NullPointerException`.
2. **Biên lỗi định dạng (Malformed JSON):** Chuỗi JSON bị thiếu dấu ngoặc hoặc hỏng cấu trúc. Hệ thống phải bắt được `JsonProcessingException` và xử lý an toàn.
3. **Biên lỗi logic (Invalid Data):** JSON đúng cấu trúc nhưng chứa dữ liệu vi phạm nghiệp vụ (số tiền âm, status rác). Dòng lỗi phải bị loại bỏ, các dòng đúng vẫn được parse thành công.
4. **Happy Path:** Chuỗi JSON hoàn hảo, parse thành công 100%.

**Đối với `LedgerBalanceCalculator`:**
1. **Biên rỗng/Null:** Danh sách `accounts` truyền vào là `null` hoặc rỗng `[]`. Kết quả phải bằng 0.0.
2. **Biên phần tử lỗi:** Trong danh sách chứa đối tượng `Account` bị `null`, hoặc tài khoản có số dư âm. Hệ thống phải bỏ qua mà không bị sập.
3. **Biên logic trạng thái (activeOnly):** Kiểm thử tính chính xác của cờ `activeOnly` (Khi bật true thì bỏ qua INACTIVE, khi bật false thì cộng cả INACTIVE).

---

### 2. Nội dung Prompt kiểm thử logic do bạn thiết kế

"**[Role]** Hãy đóng vai trò là một Senior QA Engineer chuyên nghiệp.
**[Context]** Tôi cần viết bộ Unit Test để chuẩn bị đẩy phân hệ kiểm soát giao dịch của SecureBank lên môi trường UAT. Các class cần test gồm `TransactionParser` (parse JSON) và `LedgerBalanceCalculator` (tính tổng số dư).
**[Tech Stack]** Sử dụng JUnit 5 kết hợp thư viện Mockito (áp dụng `@ExtendWith(MockitoExtension.class)`, `@InjectMocks`, `@Mock` nếu có dependencies).
**[Test Cases Requirement]** Hãy viết mã nguồn kiểm thử bao phủ toàn bộ các kịch bản sau:
- Đối với `TransactionParser`: Test chuỗi JSON rỗng/null, chuỗi JSON bị lỗi cú pháp, JSON chứa phần tử có số tiền âm, và JSON hợp lệ.
- Đối với `LedgerBalanceCalculator`: Test danh sách account null/rỗng, danh sách có chứa account bị null hoặc số dư âm, và test nghiệp vụ lọc theo cờ `activeOnly`.
  **[Format]** Trình bày mã nguồn Java JUnit 5 sạch, sử dụng `@DisplayName` cho từng test case và comment giải thích chi tiết bằng tiếng Việt theo cấu trúc Arrange - Act - Assert."

---

### 3. Minh chứng chạy thực tế (Log Chat phản hồi từ AI)

```text
Chào bạn, để đảm bảo chất lượng hệ thống trước khi lên UAT, việc bao phủ các trường hợp biên (Edge Cases) là cực kỳ quan trọng. Dưới đây là bộ Unit Test hoàn chỉnh sử dụng JUnit 5 và Mockito cho cả 2 class:

#### 1. Unit Test cho TransactionParser

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @InjectMocks
    private TransactionParser parser; // Tự động khởi tạo và inject dependencies nếu có

    @Test
    @DisplayName("Nên trả về danh sách rỗng khi chuỗi JSON là null hoặc rỗng")
    void testParseTransactions_NullOrEmptyJson() {
        // Arrange & Act
        List<TransactionDTO> resultNull = parser.parseTransactions(null);
        List<TransactionDTO> resultEmpty = parser.parseTransactions("   ");

        // Assert
        assertTrue(resultNull.isEmpty(), "Danh sách phải rỗng khi input null");
        assertTrue(resultEmpty.isEmpty(), "Danh sách phải rỗng khi input là chuỗi rỗng");
    }

    @Test
    @DisplayName("Nên trả về danh sách rỗng và không sập khi JSON sai cú pháp (Malformed)")
    void testParseTransactions_MalformedJson() {
        // Arrange
        String malformedJson = "{ invalid_json: [ }";

        // Act
        List<TransactionDTO> result = parser.parseTransactions(malformedJson);

        // Assert
        assertTrue(result.isEmpty(), "Danh sách phải rỗng và hệ thống không được văng Exception làm sập app");
    }

    @Test
    @DisplayName("Nên bỏ qua giao dịch lỗi (số tiền âm, thiếu id) và chỉ lấy giao dịch hợp lệ")
    void testParseTransactions_PartialValidJson() {
        // Arrange
        String rawJson = """
            [
                { "id": "TXN01", "amount": 1000.0, "status": "SUCCESS", "transactionDate": "2026-06-25T14:30:00" },
                { "id": "TXN02", "amount": -500.0, "status": "SUCCESS", "transactionDate": "2026-06-25T14:30:00" },
                { "id": "TXN03", "amount": 2000.0, "status": "PENDING", "transactionDate": "2026-06-25T14:30:00" }
            ]
        """;

        // Act
        List<TransactionDTO> result = parser.parseTransactions(rawJson);

        // Assert
        assertEquals(1, result.size(), "Chỉ có 1 giao dịch hợp lệ được lấy ra");
        assertEquals("TXN01", result.get(0).id(), "Giao dịch hợp lệ phải là TXN01");
    }
}

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    private final String TARGET_BRANCH = "HN_BRANCH";

    @Test
    @DisplayName("Nên trả về 0.0 khi danh sách tài khoản là null hoặc rỗng")
    void testCalc_NullOrEmptyList() {
        assertEquals(0.0, calculator.calculateTotalBalance(null, TARGET_BRANCH, true));
        assertEquals(0.0, calculator.calculateTotalBalance(Collections.emptyList(), TARGET_BRANCH, true));
    }

    @Test
    @DisplayName("Nên bỏ qua tài khoản null, số dư âm và chỉ tính chi nhánh chỉ định")
    void testCalc_WithNullsAndNegativeBalances() {
        // Arrange
        Account acc1 = new Account("1", TARGET_BRANCH, "ACTIVE", 500.0);
        Account acc2 = new Account("2", TARGET_BRANCH, "ACTIVE", -200.0); // Số dư âm, sẽ bị loại
        Account acc3 = new Account("3", "HCM_BRANCH", "ACTIVE", 1000.0); // Khác chi nhánh, sẽ bị loại
        
        List<Account> accounts = Arrays.asList(acc1, null, acc2, acc3);

        // Act
        double total = calculator.calculateTotalBalance(accounts, TARGET_BRANCH, false);

        // Assert
        assertEquals(500.0, total, "Chỉ được cộng dồn tài khoản acc1 có số dư dương đúng chi nhánh");
    }

    @Test
    @DisplayName("Kiểm thử cờ activeOnly: True thì chỉ tính ACTIVE, False thì tính cả INACTIVE")
    void testCalc_ActiveOnlyFlag() {
        // Arrange
        Account accActive = new Account("1", TARGET_BRANCH, "ACTIVE", 1000.0);
        Account accInactive = new Account("2", TARGET_BRANCH, "INACTIVE", 500.0);
        
        List<Account> accounts = Arrays.asList(accActive, accInactive);

        // Act
        double totalActiveOnly = calculator.calculateTotalBalance(accounts, TARGET_BRANCH, true);
        double totalAll = calculator.calculateTotalBalance(accounts, TARGET_BRANCH, false);

        // Assert
        assertEquals(1000.0, totalActiveOnly, "Khi activeOnly = true, chỉ cộng tài khoản ACTIVE");
        assertEquals(1500.0, totalAll, "Khi activeOnly = false, cộng tất cả trạng thái");
    }
}