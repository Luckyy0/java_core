# 52 - Giao diện Iterable (Nguồn gốc của mọi vòng lặp)

## 1. Purpose

Bạn đã bao giờ thắc mắc tại sao mình có thể dùng vòng lặp For-Each thanh lịch `for (String s : list)` đối với ArrayList, LinkedList hay HashSet, nhưng lại không thể dùng nó đối với một Class bạn tự viết chưa?
Bí mật nằm ở **`java.lang.Iterable<T>`**. Đây là Giao diện (Interface) tối cao, đứng trên cùng của đỉnh kim tự tháp Collections Framework (Đứng trên cả giao diện `Collection`). Bất kỳ Class nào được dán nhãn (implements) `Iterable` đều phát đi một thông điệp: *"Tôi chứa một danh sách, và tôi cho phép bạn duyệt qua từng phần tử của tôi"*.

## 2. Prerequisite

- Đã đọc `51-Collections-Overview.md`.
- Hiểu về Generic `<T>` cơ bản.

## 3. Overview

**Cấu trúc phả hệ:**
```
Iterable (Ông cố)
   |
Collection (Ông nội)
   |
List, Set, Queue (Cha)
```

`Iterable` cực kỳ đơn giản, nó chỉ bắt buộc bạn cài đặt đúng một hàm cốt lõi:
`Iterator<T> iterator();` (Hàm này trả về một "Người chỉ đường" - Iterator).
Từ Java 8, nó có thêm 2 hàm `default` cực hay là `forEach()` và `spliterator()`.

## 4. Cách khởi tạo trong Code

Vì `Iterable` là một Interface, bạn **KHÔNG THỂ** dùng từ khóa `new Iterable()`.
Bạn khởi tạo nó gián tiếp thông qua các Class con (như ArrayList), hoặc thông qua một Class do chính bạn tự viết và implements nó.

```java
// Khởi tạo gián tiếp qua đa hình
Iterable<String> myIterable = new ArrayList<>(Arrays.asList("A", "B", "C"));
```

## 5. Các hàm cốt lõi (Methods)

1. **`iterator()`:** Trả về đối tượng `Iterator` dùng để duyệt qua các phần tử.
2. **`forEach(Consumer<? super T> action)`:** (Java 8) Lặp qua tất cả phần tử và thực thi một hành động. Cực kỳ ngắn gọn khi dùng chung với Lambda.
3. **`spliterator()`:** (Java 8) Trả về một đối tượng Spliterator dùng để chia nhỏ danh sách và xử lý song song (Parallel Processing).

## 6. Internal Mechanism

**Ảo thuật đằng sau Vòng lặp For-Each:**
Cú pháp For-Each (`for(item : list)`) ra đời từ Java 5 thực chất chỉ là một "Cú pháp kẹo ngọt" (Syntactic Sugar). Khi bạn ấn Compile, trình biên dịch sẽ lén lút dịch nó về một vòng lặp `while` sử dụng `Iterator`.

*Code bạn viết:*
```java
for (String s : list) {
    System.out.println(s);
}
```
*Code máy ảo Java nhìn thấy:*
```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}
```

## 7. Example

**Chế tạo một Custom Iterable Class:**
Bạn có một class `Team` chứa danh sách các cầu thủ. Bạn muốn người dùng có thể nhét thẳng `Team` vào vòng lặp for-each thay vì phải gọi `team.getPlayers()`.

```java
import java.util.Arrays;
import java.util.Iterator;
import java.util.List;

// 1. Phải khai báo implements Iterable
public class Team implements Iterable<String> {
    private List<String> players = Arrays.asList("Messi", "Ronaldo", "Neymar");

    // 2. Ghi đè hàm iterator() BẮT BUỘC
    @Override
    public Iterator<String> iterator() {
        return players.iterator(); // Nhờ cái List làm hộ luôn việc duyệt
    }

    public static void main(String[] args) {
        Team myTeam = new Team();

        // 3. HƯỞNG THÀNH QUẢ: Class của bạn giờ đây có thể nhét vào vòng lặp!
        for (String player : myTeam) {
            System.out.println(player);
        }

        // Hoặc dùng hàm forEach siêu ngắn của Java 8
        myTeam.forEach(player -> System.out.println(player));
    }
}
```

## 8. Lưu ý khi sử dụng (Caveats & Common Mistakes)

- **Lỗi `ConcurrentModificationException` KINH ĐIỂN:**
  Tuyệt đối **KHÔNG BAO GIỜ** được xóa (`remove`) hoặc thêm (`add`) phần tử trực tiếp vào List trong khi đang duyệt nó bằng vòng lặp For-Each.
  *Ví dụ code NGU (Crash ngay lập tức):*
  ```java
  for (String s : list) {
      if (s.equals("Bad")) list.remove(s); // CRASH!
  }
  ```
  *Lý do:* Vòng lặp For-Each đang chạy ngầm bằng `Iterator`. Nhưng bạn lại dùng hàm `.remove()` của `list`. `Iterator` phát hiện ra danh sách đã bị ai đó lén lút thay đổi cấu trúc, nó sẽ hoảng loạn và quăng bom (Exception) ngay lập tức để bảo vệ dữ liệu (Cơ chế Fail-fast).
  *Giải pháp:* Nếu bắt buộc phải xóa khi đang duyệt, BẠN PHẢI dùng trực tiếp `Iterator` và gọi hàm `it.remove()`. (Sẽ học kỹ ở Bài 78).

## 9. Performance Consideration

Mỗi khi bạn bắt đầu một vòng lặp For-Each, Java phải tốn CPU để tạo ra một Object `Iterator` (lệnh `new`). Tuy nhiên, đối với các JVM hiện đại, vòng đời của Object này cực ngắn và chi phí tạo ra nó là gần như bằng 0 (Zero Overhead) nhờ cơ chế Escape Analysis. Do đó, hãy thoái mái sử dụng For-Each vì tính Clean Code mà nó mang lại.

## 10. Best Practices

- Trừ khi bạn cần truy cập vào chỉ số Index (Ví dụ: in ra số thứ tự, hoặc lặp bước nhảy 2 phần tử `i+=2`), BẤT CỨ KHI NÀO CÓ THỂ, hãy luôn ưu tiên sử dụng Vòng lặp For-Each (hoặc `.forEach()`) thay vì vòng lặp `for (int i=0;...)` truyền thống. Code an toàn hơn, không sợ bị quá viền mảng (IndexOutOfBounds).

## 11. Interview Questions

1. **Sự khác biệt giữa `Iterable` và `Iterator` là gì?**
   *Gợi ý:* `Iterable` là một Đặc tính (Nó tuyên bố: Tao có thể bị duyệt). `Iterator` là Công cụ (Nó làm nhiệm vụ: Nhớ vị trí hiện tại và đi từng bước). Một class triển khai `Iterable` bắt buộc phải có hàm để đẻ ra cái công cụ `Iterator` đó.
2. **Cấu trúc dữ liệu `Map` (HashMap) có implements `Iterable` không?**
   *Gợi ý:* KHÔNG. `Map` đứng ngoài cây phả hệ của Collection. Map chứa cặp Key-Value nên không thể trực tiếp lặp For-Each qua Map được. Bạn phải lấy `map.keySet()` hoặc `map.entrySet()` (trả về kiểu `Set` - là con của `Iterable`) rồi mới lặp được.

## 12. Exercises

1. Viết một Class `DeckOfCards` (Bộ bài).
2. Bên trong nó tự chứa 1 mảng tĩnh `String[] cards = {"Ace", "King", "Queen"}`.
3. Cho `DeckOfCards implements Iterable<String>`.
4. Viết hàm `iterator()`. *Gợi ý: Dùng `Arrays.asList(cards).iterator()` cho lẹ.*
5. Viết hàm main, khởi tạo `DeckOfCards` và dùng vòng lặp For-Each để in ra từng quân bài.

## 13. References

- [Oracle Tutorials - The Collection Interfaces](https://docs.oracle.com/javase/tutorial/collections/interfaces/index.html)
- [Baeldung - Guide to Iterable in Java](https://www.baeldung.com/java-iterable)
