Đóng vai Senior QA Automation Engineer kiêm Java Developer.   
Nhiệm vụ: Sinh đồng thời bộ Mock Data và mã nguồn Unit Test (JUnit 5\) để kiểm thử phương thức \`login(String username, String password)\` của class \`UserAuthentication\`.  
Ngữ cảnh & Ràng buộc:  
Hệ thống hiện tại chưa kết nối Database, nên quá trình test sẽ dựa vào dữ liệu JSON. Bạn cần thực hiện 2 việc sau:  
Phần 1 \- Sinh Mock Data (JSON): Tạo một mảng JSON chứa 5 object tương ứng với 5 kịch bản (Edge cases & Happy path) sau:  
1\. Thông tin đúng (Valid credentials).  
2\. Sai mật khẩu (Wrong password).  
3\. Tài khoản bị khóa (Locked account).  
4\. Chứa mã độc SQL Injection (SQL Injection attempt).  
5\. Mật khẩu rỗng (Empty password).  
Cấu trúc JSON cần có: \`testCaseName\`, \`username\`, \`password\`, \`expectedStatus\`.  
Phần 2 \- Sinh mã nguồn JUnit 5 (Java):  
\- Viết class \`UserAuthenticationTest\`.  
\- Giả định class \`UserAuthentication\` tự xử lý logic, trả về \`true\` nếu thành công, hoặc ném ra các Exception tương ứng (\`IllegalArgumentException\`, \`LockedException\`, \`SecurityException\`) cho các luồng lỗi.  
\- Viết code đọc bộ dữ liệu JSON trên (giả định dùng thư viện Jackson \`ObjectMapper\` hoặc mock trực tiếp chuỗi JSON).  
\- Sử dụng \`@ParameterizedTest\` kết hợp \`@MethodSource\` để duyệt qua 5 kịch bản từ bộ data và verify kết quả bằng \`Assertions\`.  
Định dạng đầu ra:  
Chỉ trả về 2 khối code block: một cho dữ liệu JSON và một cho mã nguồn Java. Tuyệt đối không giải thích gì thêm bằng văn bản thường.   
JSON  
\[  
  {  
    "testCaseName": "1. Valid credentials (Happy path)",  
    "username": "vietanh\_it",  
    "password": "SecurePassword123\!",  
    "expectedStatus": "SUCCESS"  
  },  
  {  
    "testCaseName": "2. Wrong password",  
    "username": "vietanh\_it",  
    "password": "WrongPassword",  
    "expectedStatus": "WRONG\_PASSWORD"  
  },  
  {  
    "testCaseName": "3. Locked account",  
    "username": "locked\_user01",  
    "password": "Password@@2026",  
    "expectedStatus": "LOCKED"  
  },  
  {  
    "testCaseName": "4. SQL Injection attempt",  
    "username": "admin' \--",  
    "password": "' OR '1'='1",  
    "expectedStatus": "SECURITY\_VIOLATION"  
  },  
  {  
    "testCaseName": "5. Empty password",  
    "username": "vietanh\_it",  
    "password": "",  
    "expectedStatus": "EMPTY\_PASSWORD"  
  }  
\]

Java  
import com.fasterxml.jackson.core.type.TypeReference;  
import com.fasterxml.jackson.databind.ObjectMapper;  
import org.junit.jupiter.api.Assertions;  
import org.junit.jupiter.api.BeforeAll;  
import org.junit.jupiter.params.ParameterizedTest;  
import org.junit.jupiter.params.provider.MethodSource;

import java.io.IOException;  
import java.util.List;  
import java.util.Map;  
import java.util.stream.Stream;

/\*\*  
 \* Unit Test class kiểm thử tính năng đăng nhập sử dụng JUnit 5 và Mock Data từ JSON.  
 \* Đóng vai trò Senior QA Automation Engineer / Java Developer thực hiện viết kiểm thử tự động hóa.  
 \*/  
class UserAuthenticationTest {

    private static UserAuthentication authService;  
    private static List\<Map\<String, String\>\> testCases;

    @BeforeAll  
    static void setUp() throws IOException {  
        authService \= new UserAuthentication();  
        ObjectMapper objectMapper \= new ObjectMapper();

        // Giả lập chuỗi JSON Mock Data chứa 5 kịch bản kiểm thử (Happy path & Edge cases)  
        String jsonMockData \= "\["  
                \+ "  {"  
                \+ "    \\"testCaseName\\": \\"1. Valid credentials (Happy path)\\","  
                \+ "    \\"username\\": \\"vietanh\_it\\","  
                \+ "    \\"password\\": \\"SecurePassword123\!\\","  
                \+ "    \\"expectedStatus\\": \\"SUCCESS\\""  
                \+ "  },"  
                \+ "  {"  
                \+ "    \\"testCaseName\\": \\"2. Wrong password\\","  
                \+ "    \\"username\\": \\"vietanh\_it\\","  
                \+ "    \\"password\\": \\"WrongPassword\\","  
                \+ "    \\"expectedStatus\\": \\"WRONG\_PASSWORD\\""  
                \+ "  },"  
                \+ "  {"  
                \+ "    \\"testCaseName\\": \\"3. Locked account\\","  
                \+ "    \\"username\\": \\"locked\_user01\\","  
                \+ "    \\"password\\": \\"Password@@2026\\","  
                \+ "    \\"expectedStatus\\": \\"LOCKED\\""  
                \+ "  },"  
                \+ "  {"  
                \+ "    \\"testCaseName\\": \\"4. SQL Injection attempt\\","  
                \+ "    \\"username\\": \\"admin' \--\\","  
                \+ "    \\"password\\": \\"' OR '1'='1\\","  
                \+ "    \\"expectedStatus\\": \\"SECURITY\_VIOLATION\\""  
                \+ "  },"  
                \+ "  {"  
                \+ "    \\"testCaseName\\": \\"5. Empty password\\","  
                \+ "    \\"username\\": \\"vietanh\_it\\","  
                \+ "    \\"password\\": \\"\\","  
                \+ "    \\"expectedStatus\\": \\"EMPTY\_PASSWORD\\""  
                \+ "  }"  
                \+ "\]";

        // Đọc dữ liệu JSON vào List các Map để phục vụ Parameterized Test  
        testCases \= objectMapper.readValue(jsonMockData, new TypeReference\<List\<Map\<String, String\>\>\>() {});  
    }

    static Stream\<Map\<String, String\>\> provideLoginTestData() {  
        return testCases.stream();  
    }

    @ParameterizedTest(name \= "{index} \=\> Scenario: {0}")  
    @MethodSource("provideLoginTestData")  
    void testLoginScenarios(Map\<String, String\> testCase) {  
        String username \= testCase.get("username");  
        String password \= testCase.get("password");  
        String expectedStatus \= testCase.get("expectedStatus");

        switch (expectedStatus) {  
            case "SUCCESS":  
                // Kiểm thử luồng thông tin đăng nhập chính xác, trả về true  
                boolean result \= authService.login(username, password);  
                Assertions.assertTrue(result, "Đăng nhập thành công phải trả về true");  
                break;

            case "WRONG\_PASSWORD":  
                // Kiểm thử luồng sai mật khẩu, giả định trả về false hoặc ném exception tùy thiết kế (ở đây xử lý false)  
                boolean wrongPassResult \= authService.login(username, password);  
                Assertions.assertFalse(wrongPassResult, "Sai mật khẩu phải trả về false");  
                break;

            case "LOCKED":  
                // Kiểm thử tài khoản bị khóa, hệ thống ném LockedException (Giả lập custom runtime exception)  
                Assertions.assertThrows(LockedException.class, () \-\> {  
                    authService.login(username, password);  
                }, "Tài khoản bị khóa phải ném ra LockedException");  
                break;

            case "SECURITY\_VIOLATION":  
                // Kiểm thử mã độc SQL Injection, hệ thống ném SecurityException nhằm ngăn chặn tấn công  
                Assertions.assertThrows(SecurityException.class, () \-\> {  
                    authService.login(username, password);  
                }, "Phát hiện tấn công SQL Injection phải ném ra SecurityException");  
                break;

            case "EMPTY\_PASSWORD":  
                // Kiểm thử tham số đầu vào rỗng, hệ thống ném IllegalArgumentException  
                Assertions.assertThrows(IllegalArgumentException.class, () \-\> {  
                    authService.login(username, password);  
                }, "Mật khẩu rỗng hoặc null phải ném ra IllegalArgumentException");  
                break;

            default:  
                Assertions.fail("Kịch bản kiểm thử không xác định: " \+ expectedStatus);  
        }  
    }  
}

// \--- Các Class giả lập phục vụ quá trình biên dịch Unit Test độc lập \---

class UserAuthentication {  
    public boolean login(String username, String password) {  
        if (password \== null || password.isEmpty()) {  
            throw new IllegalArgumentException("Mật khẩu không được để trống");  
        }  
        if (username.contains("'") || password.contains("'") || username.contains("--")) {  
            throw new SecurityException("Phát hiện ký tự nguy hiểm nguy cơ SQL Injection");  
        }  
        if ("locked\_user01".equals(username)) {  
            throw new LockedException("Tài khoản này hiện đang bị khóa");  
        }  
        if ("vietanh\_it".equals(username) && "SecurePassword123\!".equals(password)) {  
            return true;  
        }  
        return false;  
    }  
}

class LockedException extends RuntimeException {  
    public LockedException(String message) {  
        super(message);  
    }

}  
