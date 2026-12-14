# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Giả sử mã lỗi ban đầu thêm nút mới vào đầu danh sách (`add_first`: `node.next = self.head; self.head = node`) hoặc quên cập nhật con trỏ `tail` khi thêm vào cuối, khiến thứ tự liên kết bị đảo ngược thành ngăn xếp (LIFO) thay vì hàng đợi (FIFO).

Sau 3 lần gọi `enqueue("DH01")`, `enqueue("DH02")`, `enqueue("DH03")`:

* **Trạng thái chuỗi nút hiện tại (lỗi):**
  ```text
  head ──▶ [ "DH03" ] ──▶ [ "DH02" ] ──▶ [ "DH01" ] ──▶ None
                                              ▲
                                             tail