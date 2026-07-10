```yaml
Difficulty: Easy
Prerequisites:
  - All concepts
Estimated Reading Time: 10 min
Estimated Practice Time: Life-time
Interview Frequency: N/A
Production Importance: N/A
Java Version:
  - Java 11+
```

# 287 - Bảng Tra Cứu Nhanh (Java Cheat Sheet) (Bản Bách Khoa Toàn Thư)

Lưu ngay trang này lại để copy-paste khi cần thiết!

---

## 1. Biên dịch và Chạy (Command Line)

```bash
# Biên dịch file .java thành file .class
javac HelloWorld.java

# Chạy file .class (Lưu ý: Không gõ chữ .class)
java HelloWorld

# Đóng gói toàn bộ project thành file .jar
jar cvf MyApp.jar *.class

# Chạy file .jar
java -jar MyApp.jar

# Chạy trực tiếp file .java không cần biên dịch (Từ Java 11)
java HelloWorld.java
```

---

## 2. Thao Tác Chuỗi (String Manipulation)

```java
String s = "Hello World";
int len = s.length();                 // 11
char c = s.charAt(0);                 // 'H'
String sub = s.substring(0, 5);       // "Hello"
boolean b = s.contains("World");      // true
String[] arr = s.split(" ");          // ["Hello", "World"]
String lower = s.toLowerCase();       // "hello world"
String replaced = s.replace("l", "x"); // "Hexxo Worxd"

// Ghép chuỗi an toàn
StringBuilder sb = new StringBuilder();
sb.append("A").append("B").append("C");
String res = sb.toString();

// String Formatting (Giống printf)
String formatted = String.format("Hi %s, you have %d points", "Alice", 100);
// Java 15+ Text Blocks (Chuỗi nhiều dòng)
String json = """
    {
        "name": "Alice",
        "age": 25
    }
    """;
```

---

## 3. Cấu Trúc Dữ Liệu (Collections)

**Khởi tạo nhanh:**
```java
// Immutable List/Set/Map (Java 9+)
List<String> list = List.of("A", "B", "C");
Set<Integer> set = Set.of(1, 2, 3);
Map<String, Integer> map = Map.of("Alice", 100, "Bob", 200);

// Mutable List (ArrayList)
List<String> mutList = new ArrayList<>(Arrays.asList("A", "B"));
```

**Thao tác Map siêu tốc:**
```java
Map<String, Integer> map = new HashMap<>();
// Thêm nếu chưa tồn tại
map.putIfAbsent("Alice", 100);

// Lấy ra, nếu không có thì trả mặc định (Chống NullPointerException)
int score = map.getOrDefault("Bob", 0);

// Tính toán lại giá trị (Ví dụ: Đếm tần suất từ)
map.compute("Alice", (key, val) -> (val == null) ? 1 : val + 1);
```

---

## 4. Sức Mạnh Của Stream API (Java 8+)

```java
List<String> names = List.of("Alice", "Bob", "Charlie", "David");

// Lọc (Filter) và Biến đổi (Map)
List<Integer> nameLengths = names.stream()
    .filter(name -> name.startsWith("C") || name.startsWith("D")) // Lấy "Charlie", "David"
    .map(String::length) // Biến thành [7, 5]
    .collect(Collectors.toList());

// Gom nhóm (Group By) theo độ dài tên
Map<Integer, List<String>> grouped = names.stream()
    .collect(Collectors.groupingBy(String::length));
// Kết quả: {3=["Bob"], 5=["Alice", "David"], 7=["Charlie"]}

// Tính tổng nhanh
int totalLength = names.stream().mapToInt(String::length).sum();

// Tìm Min/Max
String longest = names.stream().max(Comparator.comparingInt(String::length)).orElse("");
```

---

## 5. Thời Gian Hiện Đại (Time API - Java 8+)

Quên `java.util.Date` đi, hãy dùng gói `java.time`.

```java
// Ngày tháng năm (Không có giờ)
LocalDate date = LocalDate.now();
LocalDate specificDate = LocalDate.of(2025, Month.DECEMBER, 31);
LocalDate nextWeek = date.plusDays(7);

// Giờ phút giây
LocalTime time = LocalTime.now();

// Cả Ngày và Giờ (Dành cho Lịch/Hóa đơn)
LocalDateTime dt = LocalDateTime.now();

// Thời gian Timestamp (Dành cho Database, đếm bằng mili-giây)
Instant instant = Instant.now();

// Định dạng (Formatting)
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss");
String formattedDate = dt.format(formatter); // "31/12/2025 23:59:59"

// Parse từ chuỗi
LocalDateTime parsed = LocalDateTime.parse("31/12/2025 23:59:59", formatter);
```

---

## 6. Đọc Ghi File Thế Hệ Mới (NIO.2 - Java 7+)

Đừng viết vòng lặp `while (readLine)` dài 20 dòng nữa!

```java
Path path = Paths.get("data.txt");

// 1. Đọc TOÀN BỘ file thành chuỗi String (Java 11+)
String content = Files.readString(path);

// 2. Đọc TOÀN BỘ file thành danh sách các dòng (List<String>)
List<String> lines = Files.readAllLines(path);

// 3. Đọc từng dòng (Dành cho File siêu bự, chống tràn RAM)
try (Stream<String> stream = Files.lines(path)) {
    stream.filter(line -> line.contains("ERROR")).forEach(System.out::println);
}

// 4. Ghi đè chữ vào file (Ghi file mới)
Files.writeString(path, "Hello World\n");

// 5. Ghi NỐI THÊM (Append) vào cuối file
Files.writeString(path, "Line 2", StandardOpenOption.APPEND);
```

---

## 7. Các Annotation Đáng Nhớ Của Spring Boot

- `@RestController`: Khai báo class là API.
- `@RequestMapping("/api/users")`: Đường dẫn gốc.
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`: Các phương thức HTTP HTTP.
- `@PathVariable("id")`: Lấy biến từ URL (`/users/{id}`).
- `@RequestParam("page")`: Lấy biến từ Query (`/users?page=1`).
- `@RequestBody`: Ép cục JSON (từ Client gửi) thành Object Java.
- `@Service`: Đánh dấu class chứa nghiệp vụ (Business logic).
- `@Repository`: Đánh dấu class truy xuất Database.
- `@Autowired`: (Field Injection - Hạn chế dùng). Dùng Constructor Injection để thay thế.
- `@Transactional`: Quản lý giao dịch DB tự động (Rollback khi có lỗi).
