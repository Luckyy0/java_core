# 79 - Bộ Duyệt Song Song (Spliterator)

## 1. Purpose

Giả sử bạn là Tổng giám đốc và có một xấp hồ sơ 1000 trang cần đóng mộc.
Nếu bạn xài `Iterator` (Bài 78), nó giống như bạn thuê **1 Cậu Nhân Viên** cặm cụi đóng mộc từ trang 1 đến trang 1000 (Duyệt tuần tự - Sequential). Dù công ty bạn có 1000 nhân viên đang rảnh rỗi, thì 999 người vẫn ngồi chơi xơi nước nhìn 1 người làm. Tốn 10 tiếng đồng hồ!
Để bóc lột sức lao động của CPU đa nhân (Multi-core), Java 8 tung ra một vũ khí tối thượng: **`Spliterator`** (Viết tắt của **Splitable Iterator** - Bộ duyệt có khả năng Chặt nhỏ).
Mục đích của nó: **CHIA ĐỂ TRỊ**. Nó cầm xấp 1000 trang, CHẶT làm 2 nửa. Giao cho Luồng A 500 trang, Luồng B 500 trang. Luồng A lại tiếp tục chặt làm đôi... Cứ thế chia cho 10 người cùng làm. Thời gian từ 10 tiếng rút gọn xuống còn 1 tiếng!

## 2. Prerequisite

- Đã đọc `78-Iterator.md`.
- Hiểu khái niệm Đa luồng (Multi-threading). 
- (*Sẽ rất tốt nếu bạn đã biết Java 8 Stream API, nếu chưa thì xem như bài này là tiền đề*).

## 3. Overview

`Spliterator<T>` là một Interface ra đời ở Java 8.
Tương tự Iterator, mọi Class họ hàng nhà Collection đều cung cấp hàm sinh ra nó.
Đặc tính cốt lõi:
- Vẫn có thể duyệt tuần tự giống hệt Iterator.
- Nhưng Kỹ năng ẩn của nó là: **Chặt đôi Khối dữ liệu (Split)** để phục vụ Xử lý Song song (Parallel Processing).
- Nó KHÔNG CÓ hàm XÓA (remove) phần tử. Nó sinh ra chỉ để Duyệt và Tính toán cực nhanh.

## 4. Cách khởi tạo trong Code

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Spliterator;

List<String> list = new ArrayList<>();
// ... add data

// Sinh ra Bộ duyệt đa năng
Spliterator<String> split1 = list.spliterator();
```

## 5. Các hàm cốt lõi (Methods)

Nó lật đổ hoàn toàn các hàm cũ của Iterator (Không xài `hasNext`, `next`):
- **`tryAdvance(Consumer)`**: Là sự gộp chung của `hasNext` và `next`. Nó bốc 1 phần tử ra, chạy một đoạn code xử lý (Consumer Lambda), và tự nhích con trỏ tới. Trả về `false` nếu hết mảng.
- **`forEachRemaining(Consumer)`**: Hàm tự động lặp tất cả các phần tử còn sót lại cho đến cuối đường. Ngắn gọn hơn vòng lặp `while`.
- **`estimateSize()`**: Ước lượng độ dài còn lại của mảng.
- **`trySplit()`**: ĐÂY LÀ HÀM ĂN TIỀN NHẤT. Khi bạn gọi hàm này, nó cầm cái mảng gốc, CHẶT ĐÔI ra. Bản thân nó thu hẹp lại quản lý Nửa Đầu. Nó đẻ ra một cái Spliterator mới tinh quản lý Nửa Sau và trả về cho bạn. (Nếu mảng quá nhỏ không đáng để chặt, hàm này trả về `null`).

## 6. Internal Mechanism

Bạn có bao giờ thắc mắc hàm `list.parallelStream()` của Java 8 làm sao có thể tự động chia việc cho 4 nhân CPU chạy cùng lúc không?
Nó dựa 100% vào hàm `trySplit()` của `Spliterator`.
- Nếu bạn xài ArrayList: Mảng là các con số nằm liền kề nhau trên RAM. `trySplit()` tính cực kỳ nhanh. Nó lấy `size / 2` rồi chặt cái rụp. Khúc đầu 500 đứa, khúc sau 500 đứa. Nhờ vậy ArrayList chạy `parallelStream` cực kỳ nhanh.
- Nếu bạn xài LinkedList: Đồ đạc móc nối lằng nhằng. Bạn không thể chặt đôi sợi dây nếu không chạy vòng lặp đếm từ 1 đến 500 để tìm ra điểm giữa. Việc này quá tốn thời gian. Do đó, chạy song song trên LinkedList đem lại hiệu quả RẤT TỆ so với ArrayList.

## 7. Example

**Chơi trò Chặt Mảng thủ công để xem nó hoạt động thế nào:**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Spliterator;

public class SpliteratorDemo {
    public static void main(String[] args) {
        List<String> data = new ArrayList<>();
        data.add("A"); data.add("B"); data.add("C"); data.add("D");
        
        // Tạo Spliterator quản lý cả 4 phần tử [A, B, C, D]
        Spliterator<String> split1 = data.spliterator();
        
        // CHIA ĐỂ TRỊ (trySplit)
        // split1 tự thu mình lại, chỉ ôm Nửa Đầu: [A, B]
        // Đẻ ra split2 ôm Nửa Sau: [C, D]
        Spliterator<String> split2 = split1.trySplit();
        
        System.out.println("---- NỬA ĐẦU (do Luồng 1 chạy) ----");
        split1.forEachRemaining(item -> System.out.println(item)); // In ra A, B
        
        System.out.println("---- NỬA SAU (do Luồng 2 chạy) ----");
        split2.forEachRemaining(item -> System.out.println(item)); // In ra C, D
    }
}
```

## 8. Lưu ý khi sử dụng (Caveats & Common Mistakes)

- **Bạn Không Bao Giờ Phải Tự Code `trySplit()`:** 
  Đoạn code ở phần 7 chỉ là để Trình diễn cơ chế nội bộ (Demonstration). Trong thực tế công việc hàng ngày, bạn **tuyệt đối không** tự tay gọi `trySplit` và tạo `Thread` thủ công. Mọi thứ đã có Framework ngầm định làm giùm bạn qua lời gọi:
  `list.parallelStream().forEach(item -> ...);`
- **Tưởng rằng Xử lý song song luôn Nhanh hơn:**
  Nhiều bạn có mảng 10 phần tử cũng gọi `parallelStream()`. Chặt mảng và Khởi tạo Thread tốn rất nhiều thời gian (Overhead). Nếu mảng của bạn quá nhỏ (dưới 10,000 phần tử) hoặc code xử lý bên trong quá đơn giản, việc chạy Song song CÒN CHẬM HƠN chạy Tuần tự (For-Each). Spliterator chỉ thực sự bá đạo với dữ liệu cực khủng (Big Data).

## 9. Performance Consideration

- `tryAdvance` chạy từng bước y hệt Iterator, tốc độ ngang nhau O(1).
- Hiệu năng của việc CHIA CẮT (`trySplit`) phụ thuộc mãnh liệt vào kiểu Collection:
  - Tốt nhất: `ArrayList`, `ArrayDeque` (Chặt ở O(1)).
  - Trung bình: `HashSet`, `TreeSet`.
  - Tệ nhất: `LinkedList` (Chặt ở O(n)).

## 10. Best Practices

- Xem `Spliterator` như một kiến thức nền tảng để vượt qua các bài Phỏng vấn Khó về Java 8 và Cấu trúc dữ liệu. 
- Ứng dụng thực tiễn của nó là dùng làm chất xúc tác ngầm để khởi chạy `Stream API` ở các khóa học tiếp theo.

## 11. Interview Questions

1. **Sự khác biệt giữa `Iterator` và `Spliterator`?**
   *Gợi ý:* 
   - `Iterator`: Duyệt tuần tự, có hàm `remove()`.
   - `Spliterator`: Duyệt tuần tự VÀ Duyệt song song (chia cắt mảng bằng `trySplit`), KHÔNG CÓ hàm `remove()`, hỗ trợ lập trình hàm (Truyền Lambda vào tryAdvance/forEachRemaining).
2. **Hàm `trySplit()` trả về cái gì khi số lượng phần tử còn lại quá ít (ví dụ chỉ còn 1 phần tử)?**
   *Gợi ý:* Trả về `null`. Nó báo hiệu cho hệ thống biết là mảng đã quá nhỏ, không đáng để tiếp tục chặt đôi tạo thread mới nữa, hãy tự chạy tuần tự nốt đi.

## 12. Exercises

1. Khởi tạo một `ArrayList` chứa các số từ 1 đến 10.
2. Tạo `Spliterator<Integer> s1 = list.spliterator()`.
3. Gọi `s2 = s1.trySplit()`.
4. Gọi `s3 = s1.trySplit()`. (Lúc này s1 chứa cái gì, s3 chứa cái gì?).
5. Dùng `forEachRemaining` in ra dữ liệu của `s1`, `s2`, `s3` để xem cách Java băm nhỏ mảng này ra làm 3 khúc không đều nhau như thế nào.

## 13. References

- [Oracle Java Docs - Spliterator](https://docs.oracle.com/javase/8/docs/api/java/util/Spliterator.html)
- [Baeldung - Guide to Spliterator](https://www.baeldung.com/java-spliterator)
