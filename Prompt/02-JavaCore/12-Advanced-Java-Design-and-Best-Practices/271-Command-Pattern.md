```yaml
Difficulty: Medium
Prerequisites:
  - 255-SOLID
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Thường gặp trong các bài toán về Queue, Undo/Redo)
Production Importance: High (Nền tảng của ThreadPool, Message Queue, Macro)
Java Version:
  - Java 8+
```

# 271 - Tờ Lệnh Đóng Gói (Command Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong một nhà hàng, bạn (Khách hàng) đọc thực đơn và gọi món. Cô phục vụ (Người nhận lệnh) sẽ viết món ăn đó vào một tờ giấy (Tờ lệnh) và dán lên tường nhà bếp. Anh đầu bếp (Người thực thi) lúc nào rảnh sẽ ra nhìn tờ giấy và nấu ăn.
Bạn thấy đấy, Cô phục vụ KHÔNG CẦN BIẾT nấu ăn. Cô ấy chỉ truyền "Tờ giấy" đi. Nếu bạn muốn Hủy món (Undo), chỉ cần giật tờ giấy vứt đi.

**Command Pattern (Mẫu Mệnh lệnh)** thuộc nhóm Behavioral (Hành vi), dùng để biến một Lời yêu cầu (Request) thành một Đối tượng độc lập (Tờ giấy). Nhờ đóng gói thành đối tượng, bạn có thể: Xếp hàng chúng (Queue), Lên lịch (Schedule), Ghi log (History), hoặc Hoàn tác (Undo/Redo).

Kết thúc bài học, bạn sẽ hiểu cấu trúc 4 thành phần của Command, cách triển khai chức năng Undo/Redo, và sự kết hợp hoàn hảo với Lambda trong Java 8.

---

## 2. Kẻ Địch: Bảng Điều Khiển Cứng Nhắc

Tưởng tượng bạn thiết kế một cái Remote TV có 4 nút.
Nút số 1 được bạn code CHẾT là `Light.turnOn()`.
Nút số 2 là `TV.turnOff()`.
```java
public class RemoteControl {
    private Light light = new Light();
    private TV tv = new TV();
    
    public void pressButton(int slot) {
        if (slot == 1) light.turnOn();
        else if (slot == 2) tv.turnOff();
    }
}
```
**Lỗi:** Ngày mai người dùng muốn cấu hình lại Nút số 1 để mở Cửa cuốn (`GarageDoor.open()`). Bạn phải cạy mã nguồn Remote ra sửa đống if-else. Vi phạm OCP! Cái Remote đã bị phụ thuộc quá chặt (Tight Coupling) vào thiết bị cụ thể.

---

## 3. Triển Khai Command Pattern

Đừng để Remote gọi trực tiếp Thiết bị. Bắt chúng nó giao tiếp qua "Tờ Lệnh" (Command).

**Bước 1: Tạo Interface Tờ Lệnh (The Command Interface)**
Rất đơn giản, chỉ có 1 hàm duy nhất.
```java
public interface Command {
    void execute(); // Làm
    void undo();    // Hoàn tác
}
```

**Bước 2: Cài đặt các Lệnh cụ thể (Concrete Commands)**
Nó chứa thiết bị thật (Receiver) và biết phải làm gì.
```java
// Lệnh Bật Đèn
public class LightOnCommand implements Command {
    private Light light; // Thiết bị thực thi lệnh (Receiver)
    
    public LightOnCommand(Light light) { this.light = light; }
    
    public void execute() { light.turnOn(); }
    public void undo() { light.turnOff(); }
}

// Lệnh Mở Cửa Cuốn
public class GarageDoorOpenCommand implements Command {
    private GarageDoor door;
    
    public GarageDoorOpenCommand(GarageDoor door) { this.door = door; }
    
    public void execute() { door.up(); }
    public void undo() { door.down(); }
}
```

**Bước 3: Người Gọi Lệnh (The Invoker)**
Cái Remote bây giờ hoàn toàn "Mù". Nó không biết Thiết bị là ai. Nó chỉ chứa 1 cái `Command` do bạn cấu hình, và khi bấm nút, nó gọi `execute()`.
```java
public class RemoteControl {
    private Command button1;
    private Command button2;
    private Command lastCommand; // Lưu lại để Undo
    
    // Nạp lệnh vào nút (Giống như cài đặt shortcut)
    public void setCommand(int slot, Command command) {
        if (slot == 1) button1 = command;
        else if (slot == 2) button2 = command;
    }
    
    public void pressButton(int slot) {
        if (slot == 1 && button1 != null) {
            button1.execute();
            lastCommand = button1; // Lưu lịch sử
        }
    }
    
    public void pressUndo() {
        if (lastCommand != null) {
            lastCommand.undo(); // Bấm 1 nút, Cửa cuốn đang lên tự tụt xuống!
        }
    }
}
```

**Sử dụng (Client):**
```java
RemoteControl remote = new RemoteControl();
Light livingRoomLight = new Light();
GarageDoor garage = new GarageDoor();

// Lắp pin cho remote
remote.setCommand(1, new LightOnCommand(livingRoomLight));
remote.setCommand(2, new GarageDoorOpenCommand(garage));

remote.pressButton(1); // Đèn sáng
remote.pressUndo();    // Đèn tắt (Hoàn tác)
```
Tuyệt vời! Cái Remote được thiết kế 1 lần và vĩnh viễn không bao giờ phải sửa code nữa. Bạn có thể thêm 1000 lệnh mới (Bật quạt, Tưới cây) thoải mái.

---

## 4. Sức Mạnh Khác Của Command

Việc bọc Request thành 1 object `Command` mang lại những sức mạnh siêu việt:
1. **Macro Command (Lệnh chùm):** Viết 1 `MacroCommand` chứa một `List<Command>`. Khi gọi `execute()`, vòng lặp for chạy toàn bộ List. Bấm 1 nút: Tắt đèn, Đóng rèm, Bật TV, Mở Netflix.
2. **Task Queue (Hàng đợi tác vụ):** Các `Command` có thể được Serialize (biến thành mảng Byte), nhét vào Redis hoặc RabbitMQ. Ở Server khác, lấy mảng byte đó ra, Deserialize thành `Command` rồi gọi `execute()`.
3. **Thread Pool:** Interface `java.lang.Runnable` chính là Command Pattern! Bạn tạo ra 100 object `Runnable`, quăng vào hàng đợi của `ExecutorService`. Các Worker Thread (Đóng vai trò Invoker) lấy `Runnable` ra và gọi `run()`. Worker không cần biết bên trong cái `Runnable` đó code cái gì.

---

## 5. Rút Ngọn Code Với Java 8 (Lambda)

Vì Interface `Command` (chỉ xét hàm `execute`) là một Functional Interface (có 1 hàm), bạn không cần tạo hàng chục class `LightOnCommand`, `GarageDoorOpenCommand` nữa.

Dùng thẳng Method Reference:
```java
RemoteControl remote = new RemoteControl();
Light light = new Light();

// Gán trực tiếp hàm turnOn vào nút bấm! Khỏi cần tạo class Command.
remote.setCommand(1, light::turnOn); 
remote.pressButton(1);
```
*(Lưu ý: Dùng Lambda thì bạn phải hy sinh tính năng `undo()` vì Lambda chỉ chứa logic của 1 hàm duy nhất).*

---

## 6. Interview Questions

**1. [Kiến Trúc] Trong Command Pattern, người ta nhắc tới 4 vai trò: Client, Invoker, Command và Receiver. Hãy gắn 4 vai trò này vào ví dụ Cô phục vụ nhà hàng ở đầu bài.**
- **Giải thích**: 
  - **Client (Người khách hàng):** Là người khởi tạo ra Yêu cầu (Request) - ví dụ gọi món Phở, và quyết định truyền Yêu cầu đó cho ai.
  - **Command (Tờ giấy ghi món):** Bọc yêu cầu "Nấu 1 bát phở" thành một đối tượng độc lập.
  - **Invoker (Cô phục vụ):** Người cầm cái Command đó. Cô ấy không biết nấu phở, cô ấy chỉ cầm cái Command và ra lệnh `command.execute()` (Dán giấy lên tường nhà bếp).
  - **Receiver (Anh đầu bếp):** Đối tượng thực sự biết cách thực hiện công việc. Hàm `execute()` của Command bản chất là ủy quyền lời gọi cho Đầu bếp `chef.cookPho()`.

**2. [Thực Chiến] Tôi muốn triển khai tính năng Undo (Hoàn tác) nhiều bước (Multi-level Undo) giống như ấn Ctrl+Z trong Word. Tôi phải dùng cấu trúc dữ liệu nào kết hợp với Command Pattern?**
- **Giải thích**: Để làm Undo nhiều bước, thay vì chỉ lưu 1 biến `lastCommand` như ví dụ trên, bạn phải sử dụng cấu trúc dữ liệu **Stack (Ngăn xếp - LIFO)**. Khi Client gọi `execute()`, bạn đẩy (push) cái Command đó vào `undoStack`. Khi Client bấm Ctrl+Z, bạn lấy (pop) cái Command trên đỉnh `undoStack` ra, gọi hàm `undo()` của nó, và có thể đẩy tiếp nó sang một `redoStack` nếu muốn hỗ trợ thêm tính năng Redo (Làm lại). Đây là giải pháp tiêu chuẩn được dùng trong mọi Editor, Photoshop hay IDE hiện đại.

---

## 7. References & Cross References
- **See Also**: [169-Executor-Framework.md](../10-Concurrency-Multithreading/173-ExecutorService.md) (Nơi ứng dụng Command qua Runnable), [118-Functional-Interfaces.md](../07-Functional-Programming/106-Functional-Interfaces.md) (Kết hợp Lambda)
- **Concept**: Callback mechanism, Queueing requests.
