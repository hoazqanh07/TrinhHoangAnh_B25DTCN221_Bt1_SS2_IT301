# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
"Danh sách today có len(orders) = 4, điều kiện dừng hiện tại là i < len(orders) - 1 tương đương i < 3.
* Biến i chỉ chạy qua các giá trị: 0, 1, 2.
* Khi i tăng lên 3, điều kiện 3 < 3 sai nên vòng lặp kết thúc. Vì vậy, đơn ở chỉ số 3 — tức đơn cuối cùng 
* {"code": "DH1004", "status": "Đang giao"} — không bao giờ được xét."
## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | {"code": "DH0901", "status": "Đã giao"} | Không phải đơn hủy, tăng checked lên 1. Mã khác DH0903, tăng i lên 1. |
| 2 | 1 | 1 | {"code": "DH0902", "status": "Đã hủy"} | Gặp status == "Đã hủy" nên chạy lệnh continue, nhảy thẳng về đầu vòng lặp, bỏ qua checked += 1 và i += 1. |
| 3 | 1 | 1 | {"code": "DH0902", "status": "Đã hủy"} | i vẫn bằng 1 (1 < 2 đúng), tiếp tục gặp continue và không tăng i. |

Vì sao vòng lặp không dừng: Từ lượt thứ 2 trở đi, giá trị của i không còn thay đổi (luôn bằng 1). Vì 1 < 2 luôn đúng nên vòng lặp chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
while i < len(orders):
        checked += 1
        if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
            return i, checked
        i += 1
## 4. Đơn đã hủy có được cộng vào checked không
Không, vì lệnh continue nằm phía trên dòng checked += 1 nên chương trình nhảy qua bước cộng biến đếm.
## 5. Tra mã DH0902 phải trả về gì
Phải trả về (None, 3)
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Tốt nhất: 1 đơn (đơn cần tìm nằm ngay vị trí đầu tiên và không bị hủy).
Xấu nhất: n đơn (mã không có trong danh sách, mã nằm ở cuối danh sách, hoặc mã thuộc đơn "Đã hủy").
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có |orders = [{"code": "DH01", "status": "Đã hủy"}, {"code": "DH02", "status": "Đang giao"}], code = "DH02" |(1, 2) |(1, 2) |
| Mã không có |orders = [{"code": "DH01", "status": "Đã hủy"}, {"code": "DH02", "status": "Đang giao"}], code = "DH01" |(None, 2) |(None, 2) |
| Danh sách rỗng |orders = [], code = "DH01" |(None, 0) |(None, 0) |
