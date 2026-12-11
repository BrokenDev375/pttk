# Sơ đồ lớp thực thể tổng thể của 6 chủ đề

Cập nhật: 11/12/2026.

**Sáu hình phân tích tổng hợp bằng Visual Paradigm** để ôn các thực thể và quan hệ xuất hiện trong bộ 37 đề. Mô hình chỉnh sửa: [THUC_THE_TONG_THE_6_CHU_DE.vpp](THUC_THE_TONG_THE_6_CHU_DE.vpp). Chức năng từng đề: [ÔN_TẬP_TỔNG_HỢP.md](ÔN_TẬP_TỔNG_HỢP.md). Quy ước: [AGENTS.md](AGENTS.md).

## Cách đọc và phạm vi

- **Xanh dương:** thực thể nghiệp vụ, gồm cả lớp liên kết thuần nếu có.
- **Xanh lá:** lớp thống kê kế thừa lớp được thống kê. Đây là kết quả báo cáo, không phải bảng lưu thống kê.
- **Cam:** cách nhìn dữ liệu giao dịch dùng riêng ở một bài báo cáo. Giữ để đối chiếu đủ các bài ôn, không mặc định tạo thêm bảng lưu trùng cạnh đơn/hóa đơn.
- Đây là **sơ đồ lớp thực thể/phân tích**, không phải ERD hoặc hình lớp thiết kế. Hiện thuộc tính nghiệp vụ cùng constructor/getter hoặc hàm tính kết quả tối thiểu; chưa đưa setter, View/DAO/Service hoặc id/FK vào hình phân tích. Liên kết là association có bội số, không aggregation/composition; lớp thống kê có generalization.
- Các thuộc tính là hợp của những trường trực tiếp dùng ở các module trong cùng chủ đề; không tự thêm xe, tài khoản, tồn kho hoặc nhân viên vì thấy hệ thống thực tế có thể cần. Khi làm riêng một đề phải **lọc lại lớp/thuộc tính theo module**, không chép nguyên hình tổng thể.
- Khi các bài độc lập có cách nhìn dữ liệu khác nhau, ghi rõ ở phần lưu ý. Không giả định các bảng của mọi đề có thể ghép nguyên thành một CSDL tích hợp. Chỉ bổ sung quan hệ liên thông nếu nghiệp vụ đã xác định nó.
- `/` chỉ thuộc tính suy dẫn. `0..*` = chưa có hoặc có nhiều; `1..*` = ít nhất một; `0..1` = không có hoặc một; `1` = đúng một. Bội số dòng tối thiểu nói về phiếu đã lưu hợp lệ, nháp trên View có thể tạm rỗng.

## Tổng số lớp trên các hình

| Chủ đề | Phạm vi đề | Nghiệp vụ (xanh dương) | Thống kê (xanh lá) | Cách nhìn giao dịch (cam) | Tổng Class |
|---|---|---|---|---|---|
| Thư viện — LibMan | 1–6 | 9 | 3 | 0 | 12 |
| Siêu thị điện máy — QLST | 7–12 | 8 | 3 | 2 | 13 |
| Rạp chiếu phim — CineMan | 13–17 | 7 | 4 | 1 | 12 |
| Nhà hàng — RestMan | 18–25 | 14 | 3 | 0 | 17 |
| Gara ô tô — GaraMan | 26–31 | 14 | 4 | 0 | 18 |
| Bách hóa trực tuyến — ShopMan | 32–37 | 10 | 3 | 1 | 14 |

**Số Class không phải số bảng CSDL.** Ví dụ lớp thống kê và các lớp màu cam không tự phát sinh bảng riêng; lớp liên kết thuần được ánh xạ thành bảng nối khi làm ERD.

## 1. Thư viện — LibMan — Đề 1–6

![Sơ đồ thực thể tổng thể Thư viện — LibMan](thuc_the_tong_the_images/01_libman.png)

[Mở SVG để phóng to chữ](thuc_the_tong_the_images/01_libman.svg).

### Các lớp và thuộc tính

| Lớp | Thuộc tính nghiệp vụ | Vai trò | Các đề có lớp nguồn |
|---|---|---|---|
| DocGia | `barcode:String`, `hoTen:String` | Nghiệp vụ | 2, 4, 5, 6 |
| ChiTietMuon | `soLuong:int` | Nghiệp vụ | 2, 4, 5 |
| TaiLieu | `barcode:String`, `ten:String`, `tacGia:String`, `nhaXuatBan:String`, `namXuatBan:int`, `loaiTaiLieu:String` | Nghiệp vụ | 2, 3, 4, 5, 6 |
| PhieuTra | `ngayTra:LocalDate` | Nghiệp vụ | 2 |
| ChiTietTra | `soLuong:int`, `tienPhat:BigDecimal` | Nghiệp vụ | 2 |
| NhaCungCap | `ten:String` | Nghiệp vụ | 3, 6 |
| HoaDonNhap | `/tongTien:BigDecimal`, `ngayNhap:LocalDate` | Nghiệp vụ | 3, 6 |
| ChiTietNhap | `soLuong:int`, `donGia:BigDecimal` | Nghiệp vụ | 3, 6 |
| PhieuMuon | `ngayMuon:LocalDate` | Nghiệp vụ | 4, 5 |
| TaiLieuThongKe | `soLanMuon:long` | Thống kê, kế thừa | 4 |
| DocGiaThongKe | `soLanMuon:long` | Thống kê, kế thừa | 5 |
| NhaCungCapThongKe | `soLuongNhap:long` | Thống kê, kế thừa | 6 |

### Quan hệ và bội số

| Quan hệ | Bội số tại đầu trái | Bội số tại đầu phải |
|---|---|---|
| ChiTietMuon — TaiLieu | `0..*` | `1` |
| PhieuTra — DocGia | `0..*` | `1` |
| PhieuTra — ChiTietTra | `1` | `1..*` |
| ChiTietTra — ChiTietMuon | `0..*` | `1` |
| HoaDonNhap — NhaCungCap | `0..*` | `1` |
| HoaDonNhap — ChiTietNhap | `1` | `1..*` |
| ChiTietNhap — TaiLieu | `0..*` | `1` |
| PhieuMuon — DocGia | `0..*` | `1` |
| PhieuMuon — ChiTietMuon | `1` | `1..*` |

- `TaiLieuThongKe` kế thừa `TaiLieu`; tam giác rỗng hướng về lớp cha.
- `DocGiaThongKe` kế thừa `DocGia`; tam giác rỗng hướng về lớp cha.
- `NhaCungCapThongKe` kế thừa `NhaCungCap`; tam giác rỗng hướng về lớp cha.

### Các điểm cần phân biệt khi ôn

- Bản tổng thể dùng PhieuMuon → ChiTietMuon và PhieuMuon → DocGia. Độc giả của dòng mượn suy ra qua đầu phiếu, không thêm đường trực tiếp dư thừa ChiTietMuon–DocGia.
- Đề 2 riêng lược PhieuMuon vì module trả không cần đầu phiếu; khi làm riêng Đề 2 vẫn giữ mô hình đã chốt. Bản tổng thể cần đầu phiếu cho chức năng mượn và các báo cáo Đề 4/5.
- ChiTietTra nối ChiTietMuon để đối chiếu lượng trả/phạt; một dòng mượn có thể được trả nhiều lần. PhieuTra gắn DocGia và có ít nhất một ChiTietTra.
- NgayTra của bản Đề 2 được chuẩn hóa cách ghi Date thành LocalDate trong hình tổng hợp. Không mang ngayTra dư của ChiTietMuon trong ngoại lệ Đề 1 sang tổng thể.
- TaiLieu giữ sáu trường chi tiết từ Đề 3/5; các bài chỉ tìm/chọn mã/tên vẫn lọc lại trường theo module. Thẻ nằm trong DocGia, không thêm ReaderCard/Copy/Staff.

Bài làm đối chiếu: [Đề 1](<đề 1.docx>), [Đề 2](<đề 2.md>), [Đề 3](<đề 3.md>), [Đề 4](<đề 4.md>), [Đề 5](<đề 5.md>), [Đề 6](<đề 6.md>).

## 2. Siêu thị điện máy — QLST — Đề 7–12

![Sơ đồ thực thể tổng thể Siêu thị điện máy — QLST](thuc_the_tong_the_images/02_qlst.png)

[Mở SVG để phóng to chữ](thuc_the_tong_the_images/02_qlst.svg).

### Các lớp và thuộc tính

| Lớp | Thuộc tính nghiệp vụ | Vai trò | Các đề có lớp nguồn |
|---|---|---|---|
| NhaCungCap | `ten:String` | Nghiệp vụ | 7, 11 |
| HoaDonNhap | `/tongTien:BigDecimal`, `ngayNhap:LocalDate` | Nghiệp vụ | 7, 11 |
| MatHang | `ten:String`, `moTa:String`, `hangSanXuat:String`, `thongSoKyThuat:String`, `giaBan:BigDecimal` | Nghiệp vụ | 7, 8, 9, 10, 11 |
| ChiTietNhap | `soLuong:int`, `donGia:BigDecimal` | Nghiệp vụ | 7, 11 |
| KhachHang | `hoTen:String`, `soDienThoai:String` | Nghiệp vụ | 7, 8, 9, 10, 12 |
| DonHang | `trangThai:String`, `diaChiGiaoHang:String`, `/tongTien:BigDecimal` | Nghiệp vụ | 8, 9 |
| ChiTietDonHang | `soLuong:int`, `donGia:BigDecimal` | Nghiệp vụ | 8, 9 |
| NhanVienGiaoHang | `hoTen:String` | Nghiệp vụ | 9 |
| MatHangThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 10 |
| GiaoDichBanMatHang | `ngayGiaoDich:LocalDate`, `soLuong:int`, `donGia:BigDecimal` | Cách nhìn giao dịch báo cáo | 10 |
| NhaCungCapThongKe | `soLuongNhap:long` | Thống kê, kế thừa | 11 |
| KhachHangThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 12 |
| GiaoDichBanKhachHang | `ngayGiaoDich:LocalDate`, `tongTien:BigDecimal` | Cách nhìn giao dịch báo cáo | 12 |

### Quan hệ và bội số

| Quan hệ | Bội số tại đầu trái | Bội số tại đầu phải |
|---|---|---|
| HoaDonNhap — NhaCungCap | `0..*` | `1` |
| HoaDonNhap — ChiTietNhap | `1` | `1..*` |
| ChiTietNhap — MatHang | `0..*` | `1` |
| DonHang — KhachHang | `0..*` | `1` |
| DonHang — ChiTietDonHang | `1` | `1..*` |
| ChiTietDonHang — MatHang | `0..*` | `1` |
| DonHang — NhanVienGiaoHang | `0..*` | `0..1` |
| GiaoDichBanMatHang — MatHang | `0..*` | `1` |
| GiaoDichBanKhachHang — KhachHang | `0..*` | `1` |

- `MatHangThongKe` kế thừa `MatHang`; tam giác rỗng hướng về lớp cha.
- `NhaCungCapThongKe` kế thừa `NhaCungCap`; tam giác rỗng hướng về lớp cha.
- `KhachHangThongKe` kế thừa `KhachHang`; tam giác rỗng hướng về lớp cha.

### Các điểm cần phân biệt khi ôn

- GiaoDichBan ở Đề 10 là một dòng bán mặt hàng; ở Đề 12 là một lần mua của khách có tổng tiền. Bản tổng hợp đặt hai tên GiaoDichBanMatHang và GiaoDichBanKhachHang để không nhập nhằng đơn vị dữ liệu.
- Hai lớp màu cam là cách nhìn dữ liệu báo cáo từ các bài độc lập, không yêu cầu tạo thêm hai bảng lưu giao dịch cạnh DonHang/ChiTietDonHang. Khi thiết kế một hệ thống tích hợp, cần chọn nguồn bán hoàn tất thống nhất và đối chiếu ngày/trạng thái ghi nhận; không tự nối hai lớp báo cáo với nhau.
- DonHang–NhanVienGiaoHang giữ 0..1 người giao trước xuất; sau DA_XUAT phải có người giao. GiaBan của MatHang dùng xem chi tiết, donGia dòng đơn dùng in/tính tiền lịch sử.
- Cùng một MatHang phục vụ nhập và bán, nhưng ChiTietNhap và ChiTietDonHang là hai lớp khác nhau, có đơn giá của hai nghiệp vụ.

Bài làm đối chiếu: [Đề 7](<đề 7.md>), [Đề 8](<đề 8.md>), [Đề 9](<đề 9.md>), [Đề 10](<đề 10.md>), [Đề 11](<đề 11.md>), [Đề 12](<đề 12.md>).

## 3. Rạp chiếu phim — CineMan — Đề 13–17

![Sơ đồ thực thể tổng thể Rạp chiếu phim — CineMan](thuc_the_tong_the_images/03_cineman.png)

[Mở SVG để phóng to chữ](thuc_the_tong_the_images/03_cineman.svg).

### Các lớp và thuộc tính

| Lớp | Thuộc tính nghiệp vụ | Vai trò | Các đề có lớp nguồn |
|---|---|---|---|
| Phim | `ten:String`, `moTa:String`, `thoiLuong:int`, `dangChieu:boolean` | Nghiệp vụ | 13, 14, 15, 16, 17 |
| SuatChieu | `thoiGianBatDau:LocalDateTime`, `giaVe:BigDecimal`, `thoiGianKetThuc:LocalDateTime` | Nghiệp vụ | 13, 14, 15, 16 |
| PhongChieu | `ten:String` | Nghiệp vụ | 13, 14, 15 |
| Ghe | `soGhe:String` | Nghiệp vụ | 13, 14 |
| Ve | `donGia:BigDecimal` | Nghiệp vụ | 13, 14, 16 |
| HoaDon | `trangThaiThanhToan:String`, `/tongTien:BigDecimal`, `ngayThanhToan:LocalDateTime` | Nghiệp vụ | 13, 14, 16 |
| KhachHang | `maThe:String`, `hoTen:String`, `soDienThoai:String` | Nghiệp vụ | 13, 14, 16, 17 |
| PhimThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 16 |
| SuatChieuThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 16 |
| HoaDonThongKe | `doanhThuTheoSuat:BigDecimal` | Thống kê, kế thừa | 16 |
| KhachHangThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 17 |
| GiaoDichBanKhachHang | `ngayGiaoDich:LocalDate`, `tongTien:BigDecimal` | Cách nhìn giao dịch báo cáo | 17 |

### Quan hệ và bội số

| Quan hệ | Bội số tại đầu trái | Bội số tại đầu phải |
|---|---|---|
| SuatChieu — Phim | `0..*` | `1` |
| SuatChieu — PhongChieu | `0..*` | `1` |
| Ghe — PhongChieu | `1..*` | `1` |
| Ve — SuatChieu | `0..*` | `1` |
| Ve — Ghe | `0..*` | `1` |
| HoaDon — Ve | `1` | `1..*` |
| HoaDon — KhachHang | `0..*` | `0..1` |
| GiaoDichBanKhachHang — KhachHang | `0..*` | `1` |

- `PhimThongKe` kế thừa `Phim`; tam giác rỗng hướng về lớp cha.
- `SuatChieuThongKe` kế thừa `SuatChieu`; tam giác rỗng hướng về lớp cha.
- `HoaDonThongKe` kế thừa `HoaDon`; tam giác rỗng hướng về lớp cha.
- `KhachHangThongKe` kế thừa `KhachHang`; tam giác rỗng hướng về lớp cha.

### Các điểm cần phân biệt khi ôn

- Ve gắn đúng một Ghe và một SuatChieu; Ghe có thể có nhiều vé qua nhiều suất. Chống trùng cặp (suatChieu, ghe), đồng thời ghế phải thuộc phòng của suất.
- HoaDon có 1..* Ve; KhachHang ở hóa đơn là 0..1 vì không có thẻ vẫn mua được. Thẻ gộp trong KhachHang; không tự bổ sung điểm/giảm giá.
- PhimThongKe, SuatChieuThongKe, HoaDonThongKe là các mức báo cáo của Đề 16; KhachHangThongKe thuộc Đề 17. Lớp con chỉ thêm chỉ tiêu, kế thừa lớp đang thống kê.
- GiaoDichBanKhachHang màu cam giữ cách nhìn một lần mua đã ghi nhận của Đề 17; đó là dữ liệu báo cáo, không mặc định một bảng giao dịch mới tách khỏi hóa đơn/vé.
- Phim có dangChieu và SuatChieu có giờ kết thúc do chức năng lập lịch dùng; chọn trường tối thiểu khi làm riêng đề bán vé/đăng ký.

Bài làm đối chiếu: [Đề 13](<đề 13.md>), [Đề 14](<đề 14.md>), [Đề 15](<đề 15.md>), [Đề 16](<đề 16.md>), [Đề 17](<đề 17.md>).

## 4. Nhà hàng — RestMan — Đề 18–25

![Sơ đồ thực thể tổng thể Nhà hàng — RestMan](thuc_the_tong_the_images/04_restman.png)

[Mở SVG để phóng to chữ](thuc_the_tong_the_images/04_restman.svg).

### Các lớp và thuộc tính

| Lớp | Thuộc tính nghiệp vụ | Vai trò | Các đề có lớp nguồn |
|---|---|---|---|
| MonAn | `ten:String`, `moTa:String`, `donGia:BigDecimal`, `theLoai:String` | Nghiệp vụ | 18, 19, 20, 21, 22, 23, 24, 25 |
| PhieuDatBan | `thoiGianDat:LocalDateTime`, `hoTen:String`, `soDienThoai:String`, `trangThai:String` | Nghiệp vụ | 18, 19, 20 |
| Ban | `soBan:String` | Nghiệp vụ | 18, 19, 20 |
| PhieuDatMon | `trangThai:String` | Nghiệp vụ | 19 |
| ChiTietDatMon | `soLuong:int` | Nghiệp vụ | 19 |
| HoaDon | `trangThaiThanhToan:String`, `/tongTien:BigDecimal`, `ngayThanhToan:LocalDateTime` | Nghiệp vụ | 20, 23, 24 |
| ChiTietHoaDon | `soLuong:int`, `donGia:BigDecimal`, `/thanhTien:BigDecimal` | Nghiệp vụ | 20, 23, 24 |
| NhaCungCap | `ten:String` | Nghiệp vụ | 21, 25 |
| NguyenLieu | `ten:String` | Nghiệp vụ | 21, 25 |
| HoaDonNhap | `trangThaiThanhToan:String`, `/tongTien:BigDecimal`, `ngayNhap:LocalDateTime` | Nghiệp vụ | 21, 25 |
| ChiTietNhap | `soLuong:BigDecimal`, `donGia:BigDecimal`, `/thanhTien:BigDecimal` | Nghiệp vụ | 21, 25 |
| Combo | Không có thuộc tính nghiệp vụ riêng trong phạm vi đang xét. | Nghiệp vụ | 22 |
| ComboMon | Không có thuộc tính nghiệp vụ riêng trong phạm vi đang xét. | Nghiệp vụ | 22 |
| MonAnThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 23 |
| KhachHang | `hoTen:String` | Nghiệp vụ | 24 |
| KhachHangThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 24 |
| NhaCungCapThongKe | `soLuongNhap:BigDecimal` | Thống kê, kế thừa | 25 |

### Quan hệ và bội số

| Quan hệ | Bội số tại đầu trái | Bội số tại đầu phải |
|---|---|---|
| PhieuDatBan — Ban | `0..*` | `1` |
| PhieuDatMon — PhieuDatBan | `0..*` | `1` |
| PhieuDatMon — ChiTietDatMon | `1` | `1..*` |
| ChiTietDatMon — MonAn | `0..*` | `1` |
| HoaDon — PhieuDatBan | `0..1` | `1` |
| HoaDon — ChiTietHoaDon | `1` | `1..*` |
| ChiTietHoaDon — MonAn | `0..*` | `1` |
| HoaDonNhap — NhaCungCap | `0..*` | `1` |
| HoaDonNhap — ChiTietNhap | `1` | `1..*` |
| ChiTietNhap — NguyenLieu | `0..*` | `1` |
| Combo — MonAn | `0..*` | `1..*` |
| HoaDon — KhachHang | `0..*` | `0..1` |

- `MonAnThongKe` kế thừa `MonAn`; tam giác rỗng hướng về lớp cha.
- `KhachHangThongKe` kế thừa `KhachHang`; tam giác rỗng hướng về lớp cha.
- `NhaCungCapThongKe` kế thừa `NhaCungCap`; tam giác rỗng hướng về lớp cha.

- `ComboMon` là **Association Class**, ô Class nối nét đứt vào association `Combo–MonAn`; nét đứt này không phải dependency hoặc một quan hệ giữa hai bảng.

### Các điểm cần phân biệt khi ôn

- PhieuDatBan gắn một Ban; một phiếu bàn có 0..* PhieuDatMon. Mỗi lần gửi đặt món tạo một phiếu món có 1..* ChiTietDatMon theo phương án Đề 19.
- ChiTietDatMon ghi yêu cầu món/số lượng; ChiTietHoaDon ghi các dòng tính tiền với đơn giá lịch sử. Không gộp hai lớp vì trách nhiệm khác nhau.
- HoaDon–PhieuDatBan giữ một phiếu bàn trên mỗi hóa đơn và tối đa một hóa đơn trên mỗi phiếu bàn theo Đề 20. Bản tổng thể chọn HoaDon–KhachHang là 0..1 phía khách để không buộc khách đặt bàn theo họ tên/điện thoại phải có hồ sơ; các hóa đơn thống kê Đề 24 thuộc tập đã xác định khách.
- Họ tên/điện thoại trên PhieuDatBan là thông tin của lần đặt; không đồng nghĩa phải phát sinh thêm liên kết tới hồ sơ KhachHang khi đề chưa yêu cầu.
- ComboMon là Association Class gắn nét đứt vào quan hệ Combo–MonAn, không thêm số lượng/giá/tên combo ngoài bài. Thiết kế có thể hiện thực thành Class riêng và hai quan hệ 1–n như quy ước đã chốt.
- NguyenLieu thuộc nhóm nhập; MonAn thuộc nhóm bán. Đề không mô tả công thức món nên không tự nối MonAn–NguyenLieu. Số lượng nguyên liệu và tổng lượng dùng BigDecimal theo các bài nhập/báo cáo.

Bài làm đối chiếu: [Đề 18](<đề 18.md>), [Đề 19](<đề 19.md>), [Đề 20](<đề 20.md>), [Đề 21](<đề 21.md>), [Đề 22](<đề 22.md>), [Đề 23](<đề 23.md>), [Đề 24](<đề 24.md>), [Đề 25](<đề 25.md>).

## 5. Gara ô tô — GaraMan — Đề 26–31

![Sơ đồ thực thể tổng thể Gara ô tô — GaraMan](thuc_the_tong_the_images/05_garaman.png)

[Mở SVG để phóng to chữ](thuc_the_tong_the_images/05_garaman.svg).

### Các lớp và thuộc tính

| Lớp | Thuộc tính nghiệp vụ | Vai trò | Các đề có lớp nguồn |
|---|---|---|---|
| DichVu | `ten:String`, `moTa:String`, `donGia:BigDecimal` | Nghiệp vụ | 26, 27, 28, 29, 30 |
| NhaCungCap | `ten:String` | Nghiệp vụ | 26, 31 |
| PhuTung | `ten:String`, `moTa:String`, `giaBan:BigDecimal` | Nghiệp vụ | 26, 27, 28, 29, 30, 31 |
| HoaDonNhap | `trangThaiThanhToan:String`, `/tongTien:BigDecimal`, `ngayNhap:LocalDateTime` | Nghiệp vụ | 26, 31 |
| ChiTietNhap | `soLuong:int`, `donGia:BigDecimal`, `/thanhTien:BigDecimal` | Nghiệp vụ | 26, 31 |
| LichHen | `ngayGio:LocalDateTime`, `hoTen:String`, `soDienThoai:String` | Nghiệp vụ | 27, 29, 31 |
| KhachHang | `hoTen:String`, `soDienThoai:String` | Nghiệp vụ | 27, 28, 30 |
| NhanVienKyThuat | `hoTen:String` | Nghiệp vụ | 27 |
| PhieuTiepNhan | Không có thuộc tính nghiệp vụ riêng trong phạm vi đang xét. | Nghiệp vụ | 27 |
| PhieuDichVu | Không có thuộc tính nghiệp vụ riêng trong phạm vi đang xét. | Nghiệp vụ | 27 |
| PhieuPhuTung | Không có thuộc tính nghiệp vụ riêng trong phạm vi đang xét. | Nghiệp vụ | 27 |
| HoaDon | `trangThaiThanhToan:String`, `/tongTien:BigDecimal`, `ngayThanhToan:LocalDateTime` | Nghiệp vụ | 28, 29, 30 |
| ChiTietDichVu | `donGia:BigDecimal` | Nghiệp vụ | 28, 29, 30 |
| ChiTietPhuTung | `soLuong:int`, `donGia:BigDecimal`, `/thanhTien:BigDecimal` | Nghiệp vụ | 28, 29, 30 |
| DichVuThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 29 |
| PhuTungThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 29 |
| KhachHangThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 30 |
| NhaCungCapThongKe | `soLuongNhap:long` | Thống kê, kế thừa | 31 |

### Quan hệ và bội số

| Quan hệ | Bội số tại đầu trái | Bội số tại đầu phải |
|---|---|---|
| HoaDonNhap — NhaCungCap | `0..*` | `1` |
| HoaDonNhap — ChiTietNhap | `1` | `1..*` |
| ChiTietNhap — PhuTung | `0..*` | `1` |
| PhieuTiepNhan — KhachHang | `0..*` | `1` |
| PhieuTiepNhan — NhanVienKyThuat | `0..*` | `1` |
| PhieuTiepNhan — DichVu | `0..*` | `0..*` |
| PhieuTiepNhan — PhuTung | `0..*` | `0..*` |
| HoaDon — ChiTietDichVu | `1` | `0..*` |
| HoaDon — ChiTietPhuTung | `1` | `0..*` |
| ChiTietDichVu — DichVu | `0..*` | `1` |
| ChiTietPhuTung — PhuTung | `0..*` | `1` |
| HoaDon — KhachHang | `0..*` | `1` |

- `DichVuThongKe` kế thừa `DichVu`; tam giác rỗng hướng về lớp cha.
- `PhuTungThongKe` kế thừa `PhuTung`; tam giác rỗng hướng về lớp cha.
- `KhachHangThongKe` kế thừa `KhachHang`; tam giác rỗng hướng về lớp cha.
- `NhaCungCapThongKe` kế thừa `NhaCungCap`; tam giác rỗng hướng về lớp cha.

- `PhieuDichVu` là **Association Class**, ô Class nối nét đứt vào association `PhieuTiepNhan–DichVu`; nét đứt này không phải dependency hoặc một quan hệ giữa hai bảng.
- `PhieuPhuTung` là **Association Class**, ô Class nối nét đứt vào association `PhieuTiepNhan–PhuTung`; nét đứt này không phải dependency hoặc một quan hệ giữa hai bảng.

### Các điểm cần phân biệt khi ôn

- PhieuDichVu và PhieuPhuTung là Association Class trên hai quan hệ nhiều–nhiều của Phiếu tiếp nhận; không tự thêm số lượng/giá vào chúng. ChiTietDichVu/ChiTietPhuTung ở hóa đơn là lớp nghiệp vụ riêng.
- HoaDon có 0..* ChiTietDichVu và 0..* ChiTietPhuTung; tổng hai nhóm phải có ít nhất một dòng. Không ép mỗi nhóm 1..* vì một lần sửa có thể chỉ dùng dịch vụ hoặc chỉ bán phụ tùng.
- ChiTietDichVu dùng donGia của một lần dịch vụ theo bài; ChiTietPhuTung có soLuong và donGia. Cộng hai nhóm trước khi nhóm doanh thu, tránh join chéo nhân tiền.
- LichHen giữ thông tin người hẹn, được để độc lập như các bài. Các đề không chỉ rõ nối lịch hẹn–phiếu tiếp nhận hoặc phiếu tiếp nhận–hóa đơn; bản tổng hợp không tự thêm các quan hệ/quy tắc 1–1 này.
- Chỉ có NhanVienKyThuat vì tiếp nhận xe cần chọn người phục vụ; không thêm lớp nhân viên bán hàng chỉ vì là tác nhân.
- PhuTung xuất hiện ở nhập/tiếp nhận/hóa đơn; đó là dùng chung danh mục, không gộp các lớp chi tiết/liên kết của ba nghiệp vụ.

Bài làm đối chiếu: [Đề 26](<đề 26.md>), [Đề 27](<đề 27.md>), [Đề 28](<đề 28.md>), [Đề 29](<đề 29.md>), [Đề 30](<đề 30.md>), [Đề 31](<đề 31.md>).

## 6. Bách hóa trực tuyến — ShopMan — Đề 32–37

![Sơ đồ thực thể tổng thể Bách hóa trực tuyến — ShopMan](thuc_the_tong_the_images/06_shopman.png)

[Mở SVG để phóng to chữ](thuc_the_tong_the_images/06_shopman.svg).

### Các lớp và thuộc tính

| Lớp | Thuộc tính nghiệp vụ | Vai trò | Các đề có lớp nguồn |
|---|---|---|---|
| NhaCungCap | `ten:String` | Nghiệp vụ | 32, 37 |
| HoaDonNhap | `/tongTien:BigDecimal`, `trangThaiThanhToan:String`, `ngayNhap:LocalDateTime` | Nghiệp vụ | 32, 37 |
| MatHang | `ten:String`, `moTa:String`, `giaBan:BigDecimal` | Nghiệp vụ | 32, 33, 34, 35, 36, 37 |
| ChiTietNhap | `soLuong:int`, `donGia:BigDecimal`, `/thanhTien:BigDecimal` | Nghiệp vụ | 32, 37 |
| KhachHang | `hoTen:String`, `soDienThoai:String` | Nghiệp vụ | 32, 33, 34, 35, 36, 37 |
| DonHang | `trangThai:String`, `diaChiGiaoHang:String`, `/tongTien:BigDecimal` | Nghiệp vụ | 33, 34, 37 |
| ChiTietDonHang | `soLuong:int`, `donGia:BigDecimal`, `/thanhTien:BigDecimal` | Nghiệp vụ | 33, 34, 37 |
| NhanVienGiaoHang | `hoTen:String` | Nghiệp vụ | 34 |
| MatHangThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 35 |
| GiaoDichBanMatHang | `ngayGiaoDich:LocalDate`, `soLuong:int`, `donGia:BigDecimal` | Cách nhìn giao dịch báo cáo | 35 |
| KhachHangThongKe | `doanhThu:BigDecimal` | Thống kê, kế thừa | 36 |
| HoaDon | `ngayThanhToan:LocalDateTime`, `trangThaiThanhToan:String`, `/tongTien:BigDecimal` | Nghiệp vụ | 36 |
| ChiTietHoaDon | `soLuong:int`, `donGia:BigDecimal`, `/thanhTien:BigDecimal` | Nghiệp vụ | 36 |
| NhaCungCapThongKe | `soLuongNhap:long` | Thống kê, kế thừa | 37 |

### Quan hệ và bội số

| Quan hệ | Bội số tại đầu trái | Bội số tại đầu phải |
|---|---|---|
| HoaDonNhap — NhaCungCap | `0..*` | `1` |
| HoaDonNhap — ChiTietNhap | `1` | `1..*` |
| ChiTietNhap — MatHang | `0..*` | `1` |
| DonHang — KhachHang | `0..*` | `1` |
| DonHang — ChiTietDonHang | `1` | `1..*` |
| ChiTietDonHang — MatHang | `0..*` | `1` |
| DonHang — NhanVienGiaoHang | `0..*` | `0..1` |
| GiaoDichBanMatHang — MatHang | `0..*` | `1` |
| HoaDon — ChiTietHoaDon | `1` | `1..*` |
| ChiTietHoaDon — MatHang | `0..*` | `1` |
| HoaDon — KhachHang | `0..*` | `1` |

- `MatHangThongKe` kế thừa `MatHang`; tam giác rỗng hướng về lớp cha.
- `KhachHangThongKe` kế thừa `KhachHang`; tam giác rỗng hướng về lớp cha.
- `NhaCungCapThongKe` kế thừa `NhaCungCap`; tam giác rỗng hướng về lớp cha.

### Các điểm cần phân biệt khi ôn

- DonHang và ChiTietDonHang phục vụ đặt hàng, duyệt/xuất và theo dõi. HoaDon/ChiTietHoaDon giữ nhóm dữ liệu mua đã thanh toán của Đề 36. Các đề chưa ấn định một đơn tạo bao nhiêu hóa đơn; không tự nối 1–1 hoặc gộp chúng trong bản ôn tổng hợp.
- GiaoDichBanMatHang màu cam là cách nhìn dòng bán hoàn tất của Đề 35. Có thể lấy từ dữ liệu bán trong một thiết kế tích hợp đã chọn nguồn; không mặc định thêm bảng bán thứ ba hoặc nối với DonHang chưa hoàn tất.
- Giá bán hiện tại thuộc MatHang; donGia dòng đặt/bán/nhập là giá của giao dịch. Ngày thanh toán ở HoaDon dùng báo cáo khách, ngayNhap dùng báo cáo NCC; không đưa ngày/trạng thái này vào mọi module một cách máy móc.
- KhachHang nhận từ phiên khi theo dõi đơn; quan hệ sở hữu DonHang–KhachHang bắt buộc. NhanVienGiaoHang ở đơn được 0..1 trước xuất.
- Lớp thống kê mặt hàng/khách/NCC kế thừa đúng lớp tương ứng. Không có lớp nhân viên quản lý/bán hàng vì các module hiện tại không lưu dữ liệu về các tác nhân đó.

Bài làm đối chiếu: [Đề 32](<đề 32.md>), [Đề 33](<đề 33.md>), [Đề 34](<đề 34.md>), [Đề 35](<đề 35.md>), [Đề 36](<đề 36.md>), [Đề 37](<đề 37.md>).

## Từ hình tổng thể về một bài thi cụ thể

1. Chọn đúng chủ đề và hai chức năng được giao.
2. Gạch lớp dùng trong các bước nhập, chọn, lưu, hiển thị, cập nhật hoặc tính báo cáo; bỏ các nhánh còn lại.
3. Lọc thuộc tính từng lớp theo đúng hai module. Không dùng đủ sáu trường chi tiết tài liệu cho một module chỉ cần mã/tên, hoặc mang giá bán vào nhập hàng khi không dùng.
4. Giữ bội số có ý nghĩa trong module; chọn một cách biểu diễn dữ liệu báo cáo phù hợp. Không cộng/trộn đơn vị của các lớp màu cam chỉ vì đều có tên giao dịch.
5. Phân tích chỉ association có bội số và kế thừa khi có; thiết kế bổ sung tham chiếu, các phương thức xử lý và aggregation/composition theo quy ước bài.
6. ERD được lập từ phương án dữ liệu đã chọn, không tạo bảng cho lớp thống kê và không lưu lặp dữ liệu báo cáo.

Hai nhóm gần nhau nhất để so sánh hình là **QLST–ShopMan** và **RestMan–GaraMan**. Thư viện cần luyện riêng mượn/trả; rạp phim cần luyện riêng suất/ghế/vé. Không gộp các chủ đề thành một hệ thống hoặc dùng chung thực thể giữa chúng.
