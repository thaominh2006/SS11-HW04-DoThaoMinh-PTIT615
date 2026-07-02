# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

**Class đang xét:** `UserAuthentication`
**Phương thức đang xét:** `login(String username, String password)`

---

## 1. Mega-Prompt Duy Nhất

```
[VAI TRÒ]
Bạn là một QA Automation Engineer kiêm Senior Java Developer, có kinh
nghiệm thiết kế Mock Data phục vụ kiểm thử và viết Unit Test bằng JUnit 5
cho các hệ thống xác thực người dùng (authentication).

[MỤC TIÊU]
Thực hiện đồng thời 2 tác vụ sau trong một lần trả lời duy nhất để phục
vụ kiểm thử phương thức login(String username, String password) thuộc
class UserAuthentication, trước khi merge code lên nhánh chính:
1. Sinh bộ dữ liệu giả lập (Mock Data) chuẩn JSON.
2. Sinh mã nguồn JUnit 5 Test Case bằng Java, đọc bộ dữ liệu trên để
   kiểm thử phương thức login().

[NGỮ CẢNH]
- Class UserAuthentication có phương thức login(String username, String
  password), hiện chưa có Database test thật, cần dùng Mock Data để
  kiểm thử độc lập (không phụ thuộc hạ tầng database).
- Không có sẵn source code của hàm login(); bạn được phép tự giả định
  logic hợp lý của hàm dựa trên tên hàm và các kịch bản kiểm thử bên
  dưới, miễn là giả định phải nhất quán giữa Mock Data và Test Case
  (nêu rõ giả định nếu có).
- Đây là module xác thực, cần đặc biệt chú trọng đến các kịch bản bảo
  mật (ví dụ SQL Injection) và các kịch bản input không hợp lệ.

[RÀNG BUỘC]
Tác vụ 1 - Mock Data (JSON):
- Sinh đúng 5 bản ghi user, mỗi bản ghi tương ứng với đúng 1 trong 5
  kịch bản sau, không được gộp hoặc bỏ sót kịch bản nào:
  1. Thông tin đăng nhập đúng (username và password hợp lệ, khớp nhau).
  2. Sai mật khẩu (username đúng, password sai).
  3. Tài khoản đang ở trạng thái bị khóa (locked/inactive).
  4. Trường username hoặc password chứa chuỗi có dấu hiệu SQL Injection
     (ví dụ chứa cú pháp như OR 1=1, dấu nháy đơn, ký tự đặc biệt SQL).
  5. Mật khẩu rỗng (empty string).
- Mỗi bản ghi phải có thêm các trường mô tả phục vụ test: id, scenario
  (mô tả ngắn kịch bản), accountStatus (ACTIVE/LOCKED), và
  expectedResult (kết quả mong đợi khi gọi login(), ví dụ SUCCESS,
  INVALID_PASSWORD, ACCOUNT_LOCKED, INVALID_INPUT).

Tác vụ 2 - JUnit 5 Test Case (Java):
- Dùng JUnit 5 (Jupiter), đọc bộ Mock Data JSON ở trên (giả định file
  tên mock_users.json nằm trong resources của test), sử dụng thư viện
  Jackson để deserialize.
- Viết Test Case dạng Parameterized Test (dùng @ParameterizedTest kết
  hợp @MethodSource) để chạy lần lượt cả 5 kịch bản từ Mock Data, so
  sánh kết quả thực tế trả về từ login() với trường expectedResult
  tương ứng trong Mock Data.
- Với kịch bản SQL Injection, phải có assertion riêng xác nhận hệ thống
  không cho phép đăng nhập thành công và không phát sinh lỗi hệ thống
  (exception không kiểm soát), mà phải trả về kết quả từ chối hợp lệ.
- Với kịch bản mật khẩu rỗng, phải có assertion riêng xác nhận hệ thống
  từ chối input rỗng trước khi thực hiện bất kỳ so khớp mật khẩu nào.
- Đặt tên các test method rõ ràng, mô tả đúng kịch bản đang kiểm thử.

[ĐỊNH DẠNG ĐẦU RA]
1. Mục "Mock Data" - trả về đúng một khối code JSON duy nhất.
2. Mục "JUnit 5 Test Case" - trả về đúng một khối code Java duy nhất,
   bao gồm cả các import cần thiết và một class giả định login() tối
   thiểu (kèm ghi chú rõ đây là giả định) nếu cần để code có thể biên
   dịch minh họa được logic test.
Không dùng emoji hoặc icon Unicode trong code hoặc comment.
```

---

## 2. Mock Data (JSON) Do AI Sinh Ra

```json
{
  "testUsers": [
    {
      "id": 1,
      "scenario": "Thong tin dang nhap dung",
      "username": "nguyenvana",
      "password": "SecurePass123",
      "accountStatus": "ACTIVE",
      "expectedResult": "SUCCESS"
    },
    {
      "id": 2,
      "scenario": "Sai mat khau",
      "username": "nguyenvana",
      "password": "WrongPassword999",
      "accountStatus": "ACTIVE",
      "expectedResult": "INVALID_PASSWORD"
    },
    {
      "id": 3,
      "scenario": "Tai khoan bi khoa",
      "username": "tranthib",
      "password": "AnyPassword123",
      "accountStatus": "LOCKED",
      "expectedResult": "ACCOUNT_LOCKED"
    },
    {
      "id": 4,
      "scenario": "Chua ma doc SQL Injection",
      "username": "admin' OR '1'='1",
      "password": "' OR '1'='1' --",
      "accountStatus": "ACTIVE",
      "expectedResult": "INVALID_INPUT"
    },
    {
      "id": 5,
      "scenario": "Mat khau rong",
      "username": "levanc",
      "password": "",
      "accountStatus": "ACTIVE",
      "expectedResult": "INVALID_INPUT"
    }
  ]
}
```

---

## 3. JUnit 5 Test Case (Java) Do AI Sinh Ra

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.InputStream;
import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.*;

/**
 * Lop giai dinh UserAuthentication va enum LoginResult, vi khong co san
 * source code that. Day chi la gia dinh toi thieu de minh hoa logic test,
 * khong dai dien cho trien khai thuc te cua he thong.
 */
class UserAuthentication {

    // Gia dinh: co mot danh sach user mau duoc nap san trong bo nho de
    // doi chieu, tuong ung voi Mock Data (khong bao gom kich ban SQL
    // Injection va mat khau rong, vi day la cac truong hop bi tu choi
    // ngay tu buoc validate input).
    public LoginResult login(String username, String password) {
        // Buoc 1: validate input co ban - tu choi ngay neu rong hoac
        // chua dau hieu SQL Injection, khong thuc hien so khop mat khau.
        if (password == null || password.isEmpty()) {
            return LoginResult.INVALID_INPUT;
        }
        if (containsSqlInjectionPattern(username) || containsSqlInjectionPattern(password)) {
            return LoginResult.INVALID_INPUT;
        }

        // Buoc 2: gia dinh tra cuu user (mock don gian cho muc dich test).
        if ("tranthib".equals(username)) {
            return LoginResult.ACCOUNT_LOCKED;
        }
        if ("nguyenvana".equals(username)) {
            if ("SecurePass123".equals(password)) {
                return LoginResult.SUCCESS;
            }
            return LoginResult.INVALID_PASSWORD;
        }

        return LoginResult.INVALID_PASSWORD;
    }

    private boolean containsSqlInjectionPattern(String input) {
        if (input == null) {
            return false;
        }
        String lower = input.toLowerCase();
        return lower.contains("' or '") || lower.contains("--") || lower.contains("1=1");
    }
}

enum LoginResult {
    SUCCESS,
    INVALID_PASSWORD,
    ACCOUNT_LOCKED,
    INVALID_INPUT
}

/**
 * Data class anh xa tung ban ghi trong mock_users.json.
 */
class MockUser {
    public int id;
    public String scenario;
    public String username;
    public String password;
    public String accountStatus;
    public String expectedResult;
}

/**
 * Wrapper anh xa toan bo cau truc file mock_users.json.
 */
class MockUserData {
    public List<MockUser> testUsers;
}

class UserAuthenticationTest {

    private static final UserAuthentication userAuthentication = new UserAuthentication();

    /**
     * Doc du lieu tu file mock_users.json trong thu muc resources cua
     * test, dung Jackson de deserialize thanh danh sach MockUser.
     */
    static Stream<MockUser> mockUserProvider() throws Exception {
        ObjectMapper objectMapper = new ObjectMapper();
        InputStream inputStream = UserAuthenticationTest.class
                .getClassLoader()
                .getResourceAsStream("mock_users.json");

        assertNotNull(inputStream, "Khong tim thay file mock_users.json trong resources");

        MockUserData data = objectMapper.readValue(inputStream, MockUserData.class);
        return data.testUsers.stream();
    }

    @ParameterizedTest(name = "Kich ban {0}: {1}")
    @MethodSource("mockUserProvider")
    void testLoginWithMockData(MockUser mockUser) {
        LoginResult actualResult = userAuthentication.login(mockUser.username, mockUser.password);
        LoginResult expectedResult = LoginResult.valueOf(mockUser.expectedResult);

        assertEquals(expectedResult, actualResult,
                "That bai o kich ban: " + mockUser.scenario);
    }

    /**
     * Assertion rieng cho kich ban SQL Injection: dam bao he thong tu
     * choi hop le, khong throw exception khong kiem soat.
     */
    @org.junit.jupiter.api.Test
    void testLoginRejectsSqlInjectionSafely() {
        assertDoesNotThrow(() -> {
            LoginResult result = userAuthentication.login(
                    "admin' OR '1'='1",
                    "' OR '1'='1' --"
            );
            assertEquals(LoginResult.INVALID_INPUT, result,
                    "He thong phai tu choi input chua dau hieu SQL Injection");
        });
    }

    /**
     * Assertion rieng cho kich ban mat khau rong: dam bao he thong tu
     * choi truoc khi thuc hien buoc so khop mat khau.
     */
    @org.junit.jupiter.api.Test
    void testLoginRejectsEmptyPassword() {
        LoginResult result = userAuthentication.login("levanc", "");
        assertEquals(LoginResult.INVALID_INPUT, result,
                "He thong phai tu choi mat khau rong truoc khi so khop");
    }
}
```

---

## 4. Ghi Chú

- Toàn bộ yêu cầu được xử lý trong một Mega-Prompt duy nhất, đúng theo yêu cầu đề bài, giúp AI sinh đồng thời cả Mock Data và JUnit 5 Test Case trong một lần trả lời, đảm bảo tính nhất quán giữa hai phần (ví dụ trường `expectedResult` trong JSON khớp chính xác với enum `LoginResult` dùng trong test).
- Vì không có source code thật của `login()`, AI đã tự giả định một class `UserAuthentication` tối thiểu (có ghi chú rõ là giả định) để đoạn test có thể biên dịch minh họa được, đúng theo lưu ý trong đề bài.
- Test Case bao phủ đủ 5 kịch bản qua `@ParameterizedTest`, đồng thời có 2 test riêng biệt (`testLoginRejectsSqlInjectionSafely`, `testLoginRejectsEmptyPassword`) để nhấn mạnh yêu cầu bảo mật và validate input theo đúng ràng buộc đã nêu trong prompt.
