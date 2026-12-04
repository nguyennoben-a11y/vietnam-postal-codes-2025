# Vietnam postal codes 2025 (mã bưu chính sau sáp nhập)

Mã bưu chính 5 số của từng phường, xã mới (áp dụng từ 01/7/2025) và danh sách phường, xã cũ hợp thành, cho **TP. Hồ Chí Minh** (168 đơn vị) và **Hà Nội** (126 đơn vị). Các tỉnh, thành khác được bổ sung dần sau khi đối chiếu văn bản gốc.

5-digit postal codes for every new ward/commune of Vietnam after the 2025 administrative reform, plus the list of old wards merged into each one. Ho Chi Minh City and Hanoi first; other provinces will follow.

Tra cứu, đổi địa chỉ cũ → mới và xuất sẵn các ô form quốc tế: **https://diachichuan.com**

## Tệp dữ liệu

| Tệp | Số dòng | Nội dung |
|---|---|---|
| [`ho-chi-minh.csv`](ho-chi-minh.csv) | 168 | 113 phường, 54 xã, 1 đặc khu (Côn Đảo) |
| [`ha-noi.csv`](ha-noi.csv) | 126 | 51 phường, 75 xã |

Mã hóa UTF-8, phân tách bằng dấu phẩy.

| Cột | Ý nghĩa |
|---|---|
| `ma_dvhc` | Mã đơn vị hành chính cấp xã (5 số) theo QĐ 19/2025/QĐ-TTg |
| `ten_moi` | Tên phường, xã mới |
| `loai` | Phường / Xã / Đặc khu |
| `ma_buu_chinh` | Mã bưu chính 5 số theo QĐ 2334/QĐ-BKHCN |
| `gom_toan_bo` | Phường, xã cũ nhập **toàn bộ** vào đơn vị mới (kèm quận, huyện cũ), phân tách bằng `; ` |
| `gom_mot_phan` | Phường, xã cũ chỉ nhập **một phần** (phần còn lại thuộc đơn vị mới khác) |

Ví dụ: Phường Bến Thành (TP.HCM) và Phường Hoàn Kiếm (Hà Nội) — xem trang chi tiết tại https://diachichuan.com/ma-buu-chinh/

## Lưu ý khi dùng trong code

- **Một phường cũ có thể bị chia cho nhiều phường mới** (TP.HCM 47 trường hợp, Hà Nội 199). Khi người dùng nhập địa chỉ cũ, hãy cho họ chọn thay vì tự đoán.
- **Tên trùng khi bỏ dấu**: Xã Thanh An và Xã Thạnh An đều thuộc TP.HCM. So khớp không dấu cần giữ thêm bản có dấu.
- **Vị trí dấu thanh** không thống nhất giữa các nguồn (Hoà / Hòa). Dữ liệu ở đây dùng kiểu cũ (Hòa, Thủy); hãy chuẩn hóa trước khi so.
- **Tỉnh cũ gộp vào giữ đầu số cũ**: phường thuộc Bình Dương cũ có mã 75xxx, Bà Rịa - Vũng Tàu cũ 78xxx, dù nay thuộc TP.HCM.

## Nguồn

- Nghị quyết 202/2025/QH15 về sắp xếp đơn vị hành chính cấp tỉnh.
- Nghị quyết 1685/NQ-UBTVQH15 (TP.HCM) và 1656/NQ-UBTVQH15 (Hà Nội) ngày 16/6/2025 về sắp xếp đơn vị hành chính cấp xã.
- Quyết định 19/2025/QĐ-TTg: bảng danh mục và mã số các đơn vị hành chính.
- Quyết định 2334/QĐ-BKHCN ngày 24/8/2025: mã bưu chính quốc gia theo đơn vị hành chính mới.
- Bản máy đọc dựa trên [thanglequoc/vietnamese-provinces-database](https://github.com/thanglequoc/vietnamese-provinces-database) và [vietnamadminunits](https://pypi.org/project/vietnamadminunits/) (cùng giấy phép MIT).

Đã kiểm tra chéo: mã bưu chính khớp 168/168 (TP.HCM) và 126/126 (Hà Nội) với bảng đối chiếu độc lập. Đây không phải dữ liệu chính thức của Bưu điện Việt Nam; với hồ sơ pháp lý, hãy đối chiếu văn bản gốc.

## Liên quan

- [Cách viết địa chỉ tiếng Anh chuẩn sau sáp nhập](https://diachichuan.com/huong-dan/cach-viet-dia-chi-tieng-anh/)
- [Mã bưu chính Việt Nam là gì, tra thế nào](https://diachichuan.com/huong-dan/ma-buu-chinh-viet-nam/)
- [Đổi địa chỉ cũ sang mới](https://diachichuan.com/dia-chi-cu-sang-moi/)

Báo sai dữ liệu: mở Issue trong repo này hoặc gửi lienhe@diachichuan.com.

Cập nhật: 04/12/2026 · Giấy phép: MIT
