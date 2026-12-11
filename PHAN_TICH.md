# Phân tích lỗi hàng chờ đóng gói Tiki

## 1. Chuỗi nút sau ba lần enqueue của mã gốc

| Sau thao tác | head | tail | Các đơn đi tới được từ head | `_size` |
|---|---|---|---|---|
| Thêm TK101 | TK101 | TK101 | TK101 | 1 |
| Thêm TK102 | TK101 | TK101 | TK101, TK102 | 2 |
| Thêm TK103 | TK101 | TK101 | TK101, TK103 | 3 |

Trong sơ đồ, nét liền là liên kết hiện tại. Nét chấm là liên kết cũ đã bị ghi đè.

```mermaid
flowchart LR
    H["head"] --> A["TK101"]
    T["tail"] --> A
    A -->|next| C["TK103"]
    C -->|next| N["None"]
    A -. "next cũ" .-> B["TK102 (đã tách)"]
```

Sau khi thêm TK102, `tail` vẫn trỏ tới TK101. Vì vậy, lúc thêm TK103, lệnh `self.tail.next = node` ghi vào `TK101.next` lần thứ hai. Liên kết từ TK101 tới TK102 bị thay bằng liên kết tới TK103. Từ `head` chỉ đi tới được hai đơn, dù `_size` đã tăng lên 3.

Hai lần `dequeue()` đầu trả TK101 rồi TK103. Lúc này `head` bằng `None` nhưng `_size` vẫn bằng 1. Lần gọi thứ ba báo `IndexError("hàng đợi rỗng")`. Python tính các đối số trước khi gọi `print`, nên cả dòng “Đóng gói” chưa được in.

## 2. Sửa enqueue và peek

Khi hàng rỗng, gán `self.head = node`. Khi hàng đã có đơn, gán `self.tail.next = node`. Sau cả hai trường hợp, gán `self.tail = node` và tăng `_size` đúng một lần.

Ở mã gốc, `peek()` đọc `self.tail.value` và tình cờ trả TK101 do `tail` còn mắc ở đầu hàng. Sau khi chỉ sửa `enqueue`, đuôi đã trỏ đúng tới TK103 nên `peek()` cũ sẽ hiện TK103. Đơn cần đóng gói tiếp theo là TK101. Vì vậy, sau khi kiểm tra hàng rỗng, `peek()` phải trả `self.head.value`. Thao tác xem giữ nguyên số đơn.

## 3. Chạy tay khi đã sửa enqueue và peek nhưng dequeue vẫn là bản cũ

Ba đơn TK101, TK102, TK103 lúc này đã được nối đúng thứ tự.

| Sau thao tác | head | tail | `_size` | Việc xảy ra |
|---|---|---|---|---|
| Lấy TK101 rồi TK102 | TK103 | TK103 | 1 | Còn một đơn. |
| Lấy TK103 | None | TK103 | 0 | Đuôi vẫn trỏ vào nút vừa lấy. |
| Thêm TK104 | None | TK104 | 1 | Vì đuôi khác `None`, chương trình gán `TK103.next = TK104`. |
| Thêm TK105 | None | TK105 | 2 | Chương trình gán `TK104.next = TK105`. Từ `head` vẫn không tới được đơn nào. |
| Gọi `dequeue()` | None | TK105 | 2 | Kiểm tra `head` thấy `None` nên báo lỗi hàng rỗng. |

## 4. Sửa dequeue và giải thích vì sao phải kiểm tra tail

Lưu giá trị ở đầu rồi chuyển `head` sang `head.next`. Nếu `head is None` sau bước này thì vừa lấy nút cuối, phải gán `self.tail = None`. Sau đó giảm `_size` một lần và trả giá trị đã lưu.

Hàng rỗng có `head is None`, `tail is None` và `_size == 0`. Khi có đơn, `tail` trỏ tới nút cuối đi tới được từ `head`, và `tail.next is None`. Nhờ duy trì các điều kiện này, `enqueue` có thể dùng `tail is None` để nhận biết hàng rỗng.

Test kiểm tra `q.tail is None` ngay sau khi lấy hết vì giá trị trả về chỉ chứng minh lần lấy vừa rồi trả đúng đơn. Nếu `tail` vẫn trỏ tới nút cũ, lần thêm kế tiếp sẽ nối vào nút đã lấy. Kiểm tra `tail` ngay giúp xác định lỗi xảy ra ở bước xóa nút cuối.

## 5. Độ phức tạp

| Thao tác | Thời gian | Giải thích |
|---|---|---|
| `enqueue(order)` | O(1) | Có `tail` nên nối trực tiếp vào cuối. |
| `dequeue()` | O(1) | Đọc giá trị đầu và chuyển qua một liên kết. |
| `peek()` | O(1) | Đọc giá trị tại `head`. |
| `size()` | O(1) | Trả biến đếm `_size`. |

Nếu chỉ có `head`, với n đơn và n ≥ 1, muốn thêm cuối phải đi qua n − 1 liên kết để tìm nút cuối. Khi đó `enqueue` tốn O(n) trong trường hợp xấu nhất.

## 6. Bốn bộ dữ liệu thử

Mỗi dòng bắt đầu với một hàng rỗng. Dấu `+` là thêm đơn, dấu `−` là lấy đơn đầu.

| Trường hợp | Các thao tác | Kết quả mong đợi | Chạy bản sửa |
|---|---|---|---|
| Hàng một đơn | +A, peek, size, − | Peek trả A, size là 1, lấy được A. Sau đó hai đầu là None và size là 0. | Đạt |
| Lấy hết rồi thêm lại | +A, −, +X, +Y, peek, −, − | Lấy A xong thì hai đầu về None. Sau đó peek trả X, hai lần lấy trả X rồi Y, size cuối là 0. | Đạt |
| Peek khi rỗng | peek | Báo `IndexError("hàng đợi rỗng")`, size vẫn là 0. | Đạt |
| Thêm xen kẽ lấy | +A, +B, −, +C, peek, −, − | Lần lấy đầu trả A. Peek trả B. Hai lần lấy tiếp trả B rồi C, size cuối là 0. | Đạt |