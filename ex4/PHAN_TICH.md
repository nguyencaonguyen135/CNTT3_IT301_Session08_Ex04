# Phân tích lỗi: lịch sử nghe nhạc

## 1. Sau bốn lệnh add_last, prev của ZM004 và của ZM002 là gì?

Mã lỗi không gán liên kết ngược khi thêm node, nên prev của cả ZM004 và ZM002 đều là None.

## 2. Vì sao duyệt xuôi đủ bốn bài, duyệt ngược chỉ được một bài?

Liên kết next đã được cập nhật ở mỗi lần thêm, tạo đường đi xuôi từ ZM001 đến ZM004. Nhưng các prev không được cập nhật; khi duyệt ngược từ ZM004, current.prev là None nên vòng lặp dừng ngay.

## 3. Dòng lệnh cần thêm trong add_last: ở nhánh nào, trước hay sau self.tail = node, vì sao?

Trong nhánh đã có node, sau self.tail.next = node và trước self.tail = node, thêm node.prev = self.tail. Khi đó self.tail vẫn trỏ node cuối cũ, để node mới lưu đúng liên kết ngược trước khi cập nhật tail.

## 4. Sau khi sửa add_last, dòng "Bài đứng trước bài cũ nhất" in ra gì? Vì sao?

Sau khi sửa riêng add_last, chương trình sẽ in ZM001 thay vì None: head chuyển từ ZM001 sang ZM002, nhưng ZM002.prev vẫn trỏ về node ZM001 đã bỏ. remove_first phải xóa liên kết ngược này bằng cách gán self.head.prev = None.

## 5. Lệnh cần thêm trong remove_first để head mới không còn liên kết về node đã bỏ

Sau khi cập nhật self.head = self.head.next, nếu head mới không phải None, gán self.head.prev = None.

## 6. Lịch sử một bài: sau remove_first thì head, tail là gì? Sửa thế nào?

Với mã cũ, sau khi xóa node duy nhất thì head là None, nhưng tail vẫn trỏ tới node cũ. Sau khi dời head, nếu head is None thì phải đặt tail = None. Đồng thời giảm size đúng một lần.

## 7. remove_first trên lịch sử trống: vì sao AttributeError? Kiểm tra gì, báo lỗi nào?

Khi lịch sử rỗng, head là None; đọc self.head.value gây AttributeError. Kiểm tra self.head is None trước, rồi ném IndexError("lịch sử nghe đang trống").

## 8. Vì sao không báo lỗi mà kết quả vẫn sai? Phát hiện loại lỗi này bằng cách nào?

Liên kết sai là lỗi logic/invariant; phép gán vẫn hợp lệ nên Python không nhất thiết phát sinh exception. Phát hiện bằng kiểm thử kết quả hai chiều và các invariant: head.prev is None, tail.next is None, size đúng, cùng các trường hợp rỗng, một node và nhiều node.
