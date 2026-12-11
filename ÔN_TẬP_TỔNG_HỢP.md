# Ôn tập tổng hợp PTTKHTTT — 37 đề

Cập nhật: 11/12/2026.

Tài liệu tra cứu chức năng, nhóm bài tương tự và khung thiết kế đã trao đổi. Bộ đề có **6 chủ đề, 37 đề, mỗi đề 2 chức năng chính**, tương ứng **74 lượt chức năng**. Một đề xuất hiện ở nhiều nhóm vì mỗi chức năng được phân loại riêng.

Nguồn đối chiếu: `Bo_37_De/De_XX/De_bai.md`; quy ước bài ôn tập: [AGENTS.md](AGENTS.md); lỗi cần tránh: [BAI_HOC_KINH_NGHIEM.md](BAI_HOC_KINH_NGHIEM.md). Tên chức năng trong bảng được rút gọn; khi làm bài vẫn đọc kịch bản của đề gốc.

Phạm vi ôn tập hiện hành: **Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b**; thời gian thi người dùng xác nhận là **60 phút**. Đề 1 có các ngoại lệ riêng được giữ trong AGENTS.md. Tài liệu tổng hợp không thay thế hoặc sửa các bài làm hiện có.

## 1. Sáu chủ đề trong bộ đề

| Chủ đề | Khoảng đề | Số đề |
|---|---|---|
| Thư viện — LibMan | 1–6 | 6 |
| Siêu thị điện máy — QLST | 7–12 | 6 |
| Rạp chiếu phim — CineMan | 13–17 | 5 |
| Nhà hàng — RestMan | 18–25 | 8 |
| Gara ô tô — GaraMan | 26–31 | 6 |
| Bách hóa trực tuyến — ShopMan | 32–37 | 6 |

## 2. Nhóm các chủ đề tương tự để học

| Nhóm ôn | Chủ đề | Phần giống nhau | Phần phải học riêng |
|---|---|---|---|
| Bán hàng và nhập hàng | Siêu thị điện máy + ShopMan | Đăng ký, tìm hàng, đặt hàng, nhập hàng, duyệt/xuất đơn; các báo cáo hàng/khách/NCC | Đề 8 sửa hàng nhưng Đề 33 thêm hàng; trường chi tiết từng loại hàng; Đề 37 theo dõi đơn |
| Dịch vụ kèm hàng hóa | Nhà hàng + Gara | Tra cứu, ghi nhận các đối tượng sử dụng, hóa đơn/thanh toán, nhập hàng, báo cáo | Nhà hàng: bàn, đặt món, combo; Gara: lịch hẹn, tiếp nhận xe, kỹ thuật viên, dịch vụ/phụ tùng |
| Nghiệp vụ riêng | Thư viện; Rạp phim | Có thể dùng lại đăng ký, tìm kiếm, báo cáo; thư viện còn dùng khung nhập hàng | Hai chủ đề này vẫn luyện riêng: thư viện có mượn–trả; rạp phim có suất–ghế–vé và lịch chiếu |

Nhóm cuối chỉ gom để sắp lịch ôn, không có nghĩa thư viện và rạp phim tương đương nghiệp vụ. Có thể chọn **ShopMan, Nhà hàng, Thư viện, Rạp phim** làm bốn chủ đề đại diện, sau đó học phần khác của Siêu thị/Gara.

## 3. Tám nhóm cách làm lớn

| Nhóm | Các dạng thuộc nhóm | Khung xử lý |
|---|---|---|
| 1. Biểu mẫu | Đăng ký; thêm/sửa thông tin | Nhập → kiểm tra → DAO lưu → báo kết quả |
| 2. Tra cứu | Tìm kiếm; xem chi tiết; theo dõi trạng thái | Điều kiện/danh sách → chọn id → lấy chi tiết; kiểm tra quyền khi xem đơn |
| 3. Nhập hàng | Tài liệu, mặt hàng, nguyên liệu, phụ tùng | Chọn NCC → lặp các dòng → xác nhận → lưu/in/thanh toán theo đề |
| 4. Phiếu giao dịch | Mượn/trả, đặt hàng/món, tiếp nhận xe | Chọn đối tượng liên quan → đầu phiếu và chi tiết/liên kết → xác nhận |
| 5. Chỗ và thời gian | Đặt bàn, lịch hẹn, vé, lịch chiếu | Chọn thời gian/tài nguyên → kiểm tra điều kiện phù hợp → lưu |
| 6. Xử lý giao dịch có sẵn | Duyệt/xuất đơn; nhận thanh toán | Tải dữ liệu → kiểm tra → cập nhật có điều kiện → in/bàn giao theo đề |
| 7. Tạo nhóm đối tượng | Combo gồm các món | Đối tượng cha + tập đối tượng thành viên + lớp liên kết |
| 8. Báo cáo | Lượt mượn, doanh thu, lượng nhập | Menu báo cáo → loại báo cáo → kỳ → kết quả → xem các lần/phiếu theo đề |

Đây là nhóm để nhớ cấu trúc, không phải tám mô hình dùng nguyên cho mọi đề. Ví dụ trả tài liệu cần đối chiếu mượn, vé cần chống trùng ghế theo suất, tiếp nhận xe có thể dùng lớp liên kết thuần.

## 4. Các dạng chức năng và đề tương ứng

| Dạng chức năng | Đề có dạng đó | Khung và điểm cần nhớ | Bài tham khảo |
|---|---|---|---|
| Đăng ký thẻ/thành viên | 2, 4, 6, 7, 10, 12, 14, 16, 32, 35 | Biểu mẫu → kiểm tra → thêm hồ sơ; DAO kiểm tra trùng nếu cần. | [Đề 2](<đề 2.md>) |
| Thêm/sửa thông tin danh mục | 8, 13, 18, 19, 33 | Một View quản lý chứa phần nhập; thêm dùng INSERT, sửa chọn id rồi UPDATE. | [Đề 33](<đề 33.md>) |
| Tìm kiếm và xem chi tiết | 1, 3, 5, 9, 11, 15, 17, 20, 21, 22, 23, 24, 25, 26, 28, 30, 34, 36 | Từ khóa → List<X> → chọn id → X chi tiết; View giữ danh sách và đối tượng đang xem. | [Đề 3](<đề 3.md>) |
| Nhập hàng từ nhà cung cấp | 3, 7, 21, 26, 32 | Chọn/thêm danh mục → đầu hóa đơn + các dòng số lượng/đơn giá → lưu giao dịch → in/thanh toán theo đề. | [Đề 32](<đề 32.md>) |
| Cho mượn/nhận trả tài liệu | 1, 2 | Cho mượn lập phiếu; nhận trả phải đối chiếu tài liệu còn mượn và xử lý phạt nếu có. Học riêng cả Đề 1 và 2. | [Đề 2](<đề 2.md>) |
| Đặt hàng/đặt món | 8, 19, 33 | Giữ đầu phiếu nháp, lặp chọn hàng/món và số lượng, xác nhận mới lưu đầu cùng chi tiết. | [Đề 19](<đề 19.md>) |
| Đặt bàn/đặt lịch hẹn | 18, 27, 29, 31 | Thời gian + thông tin người đặt; thêm bàn/tài nguyên và kiểm tra trống khi nghiệp vụ yêu cầu. | [Đề 18](<đề 18.md>) |
| Mua vé/bán vé | 13, 14 | Chọn phim → suất → ghế → xác nhận; ghế trống xét theo suất chiếu. | [Đề 14](<đề 14.md>) |
| Duyệt đơn/xuất kho | 9, 34 | Chọn đơn chưa xuất → chọn người giao → cập nhật có điều kiện → in/bàn giao. | [Đề 34](<đề 34.md>) |
| Nhận thanh toán | 20, 28 | Tìm đối tượng → tải đủ hóa đơn → bổ sung theo đề → xác nhận/in/nhận tiền và ghi trạng thái. | [Đề 20](<đề 20.md>) |
| Lập lịch chiếu | 15 | Chọn phim/phòng/thời gian, kiểm tra lịch phù hợp rồi lưu suất chiếu; thêm phim khi đề yêu cầu. | [Đề 15](<đề 15.md>) |
| Tạo menu combo | 22 | Combo + MonAn + lớp liên kết ComboMon; chọn danh sách món rồi lưu combo và các liên kết. | [Đề 22](<đề 22.md>) |
| Tiếp nhận xe vào sửa | 27 | Chọn/thêm khách, chọn dịch vụ/phụ tùng và kỹ thuật viên; lưu phiếu cùng các liên kết. | [Đề 27](<đề 27.md>) |
| Theo dõi đơn/hóa đơn đang đặt | 37 | Danh sách của khách đăng nhập → chọn đơn → đủ chi tiết và trạng thái hiện tại; DAO kiểm tra chủ đơn. | [Đề 37](<đề 37.md>) |
| Thống kê số lần mượn | 4, 5 | Thống kê tài liệu/độc giả bằng số lần mượn; không thay bằng tổng số lượng tài liệu. | [Đề 4](<đề 4.md>) |
| Thống kê đối tượng theo doanh thu | 10, 16, 23, 29, 35 | Đối tượng: hàng/phim/món/dịch vụ/phụ tùng; cộng tiền theo dữ liệu bán đã ghi nhận. | [Đề 23](<đề 23.md>) |
| Thống kê khách hàng theo doanh thu | 12, 17, 24, 30, 36 | Gom tiền theo khách → các lần giao dịch trong kỳ → mở đủ hóa đơn. | [Đề 36](<đề 36.md>) |
| Thống kê nhà cung cấp theo lượng nhập | 6, 11, 25, 31, 37 | SUM số lượng theo nhà cung cấp/kỳ → các lần nhập → đủ hóa đơn nhập. | [Đề 37](<đề 37.md>) |

Bảng trên có **14 dạng ngoài thống kê và 4 dạng thống kê** để tra chi tiết; chúng được gom về tám nhóm cách làm ở mục 3. Không coi tìm kiếm nằm trong một kịch bản đặt hàng là thêm một chức năng chính thứ ba của đề.

## 5. Khung lớp thiết kế cho từng dạng

### 5.1. Quy tắc chung

- Xác định đúng hai chức năng được giao; mỗi chức năng có use case, kịch bản và hình lớp thiết kế riêng.
- Câu 2 lấy thực thể/thuộc tính nghiệp vụ trực tiếp dùng cùng constructor/getter tối thiểu; liên kết dùng association có bội số, giữ generalization khi có kế thừa. Id/tham chiếu/danh sách và setter thể hiện ở thiết kế và ERD khi cần; Câu 2 có constructor và getter/hàm tính kết quả tối thiểu.
- Thiết kế dùng Class thông thường, không tag entity/interface; có thuộc tính và phương thức phù hợp. Giữ aggregation/composition theo quy ước dự án, composition đầu–chi tiết khi chi tiết thuộc vòng đời đầu phiếu.
- View quản lý chứa luôn vùng thêm/sửa cùng đối tượng. Không tự thêm đủ CRUD vì tên lớp là QuanLy. Giữ riêng menu báo cáo, giỏ hàng hoặc màn hình chi tiết có trách nhiệm riêng.
- DAO nối các thực thể thực sự đọc/lưu. DAO đầu phiếu có thể lưu cả chi tiết trong một transaction; không bắt buộc có DAO chi tiết. Không giao hai DAO cùng tra một danh mục khi đã có DAO chuyên trách.
- Một thực thể có thể được nhiều DAO sử dụng ở những nghiệp vụ khác nhau; xét trách nhiệm thay vì cấm tuyệt đối hai DAO nối cùng Model. Không thêm tầng Service vào khung bài hiện tại.
- Phương thức View không tham số hợp lý khi đọc trạng thái View đang giữ. Nếu bỏ trạng thái đó, phải truyền dữ liệu cần dùng qua tham số. Private không cấm phương thức cùng lớp đọc thuộc tính.
- Chữ ký minh họa dưới đây là khung; khi dùng lại phải khớp phương thức/kiểu trả về của bài cụ thể, không mặc định mọi hàm lưu đều trả boolean.

### 5.2. Biểu mẫu, tìm kiếm và theo dõi

| Dạng | View | DAO | Model/quan hệ |
|---|---|---|---|
| Đăng ký | Ô nhập, nút xác nhận, tham chiếu DAO; hienThi/dangKy/báo kết quả | Kiểm tra trùng theo phương án chọn, them(doiTuong) | KhachHang/DocGia; chỉ trường hồ sơ cần nhập |
| Thêm/sửa | Một QuanLyXView chứa vùng nhập; sửa giữ đối tượng có id đang chọn | them hoặc capNhat; tìm/getById khi cần sửa | Đối tượng X cần quản lý, không thêm đối tượng nghiệp vụ khác |
| Tìm kiếm | Từ khóa, List<X>, đối tượng đang xem; timKiem/chon/hienThiChiTiet | timTheoTen(...):List<X>; getById(...):X | X có trường phục vụ tìm và chi tiết; không thêm lớp kết quả nếu List<X> đã đủ |
| Theo dõi đơn | Khách từ phiên, danh sách đơn, đơn đang xem | layDangDat(khachHangId); getById(donHangId,khachHangId) | DonHang + ChiTietDonHang + MatHang + khách; kiểm tra chủ đơn ở DAO |

Ở Đề 37, danh sách chỉ lấy đơn đang đặt; truy vấn chi tiết của đúng chủ đơn lấy trạng thái hiện tại, kể cả đơn vừa chuyển trạng thái. Không bắt buộc còn đang đặt ở truy vấn chi tiết.

### 5.3. Nhập hàng và các phiếu giao dịch

| Dạng | Thực thể/quan hệ cần xét | View và DAO |
|---|---|---|
| Nhập hàng | NCC, HoaDonNhap, ChiTietNhap, hàng/tài liệu/nguyên liệu/phụ tùng; đầu 1–1..* chi tiết, mỗi chi tiết tham chiếu đúng một đối tượng | View giữ hóa đơn nháp, NCC và mặt hàng chọn, lượng/giá; DAO danh mục tìm/thêm; DAO hóa đơn lưu đầu và mọi dòng cùng transaction |
| Cho mượn — Đề 1 | DocGia, TaiLieu, PhieuMuon, ChiTietMuon | Chọn độc giả, lặp tài liệu, xác nhận/lưu/in; áp dụng ngoại lệ hiện hành của Đề 1 theo AGENTS.md |
| Nhận trả — Đề 2 | DocGia, TaiLieu, ChiTietMuon, PhieuTra, ChiTietTra; không khôi phục PhieuMuon đã bỏ | Tải tài liệu còn mượn, chọn lượng trả, nhập phạt nếu có, lưu phiếu trả và đối chiếu số còn mượn |
| Đặt hàng | DonHang, ChiTietDonHang, MatHang, khách | View giữ nháp và các dòng; DAO mặt hàng tìm/chọn, DAO đơn lưu đầu/chi tiết |
| Đặt món — Đề 19 | PhieuDatBan, Ban, PhieuDatMon, ChiTietDatMon, MonAn | Tìm/chọn phiếu bàn đã có; lặp chọn món/lượng; DAO phiếu món chỉ lưu đầu và dòng, không tìm món thay MonAnDAO |
| Tiếp nhận xe | Phiếu tiếp nhận, khách, kỹ thuật viên, dịch vụ/phụ tùng và lớp liên kết trực tiếp cần dùng | View giữ phiếu và lựa chọn; tìm/thêm khách theo đề; lưu phiếu cùng liên kết trong giao dịch |

Nhớ phân biệt:

- Một lần xác nhận tạo một đầu phiếu theo phương án bài đang chọn. Phiếu đã lưu phải đủ các dòng hợp lệ; nháp tạm trong View có thể rỗng.
- Đề 19 đang chọn PhieuDatBan **1–0..*** PhieuDatMon; mỗi phiếu món thuộc đúng một phiếu bàn và có **1..*** dòng. Đây là phương án cho phép gọi thêm, không phải đề gốc ấn định phải có nhiều phiếu.
- Thuộc tính lượng/giá/ngày/trạng thái chỉ thêm khi module dùng. Không sao chép nguyên cấu trúc đơn hàng của đề khác: Đề 33 chưa cần đơn giá/trạng thái/ngày đặt, nhưng Đề 34/37 cần dữ liệu khác để in/theo dõi.
- Không tự thêm công thức tiền phạt hoặc hạn mượn. Ngày nhập cần cho báo cáo theo kỳ, không mặc định mọi module nhập đều phải có.

### 5.4. Đặt chỗ, vé và lịch chiếu

| Dạng | Thiết kế cần nhớ |
|---|---|
| Đặt bàn | View giữ thời gian, thông tin người đặt, bàn trống/bàn chọn; DAO tìm bàn phù hợp và lưu PhieuDatBan; kiểm tra theo thời gian của đề |
| Đặt lịch hẹn | View giữ ngày giờ và thông tin người hẹn, DAO lưu LichHen; không tự mang mô hình bàn/ghế sang hoặc đặt giới hạn năng lực chưa được mô tả |
| Mua/bán vé | Phim, SuatChieu, PhongChieu, Ghe, Ve và khách/hóa đơn khi luồng cần; View giữ suất/ghế chọn; DAO kiểm tra và ghi vé, tránh trùng cặp suất–ghế |
| Lập lịch chiếu | Chọn phim/phòng/thời gian → kiểm tra trùng lịch → lưu suất; giữ nhánh thêm phim nếu đề yêu cầu |

Ghế trống xét **theo suất chiếu**. Một ghế đã bán ở suất này không đồng nghĩa bị chiếm ở mọi suất. Không chỉ đặt một cờ trống/bận cố định trên Ghe để thay kiểm tra vé của suất.

### 5.5. Duyệt, thanh toán và combo

| Dạng | View | DAO và dữ liệu |
|---|---|---|
| Duyệt/xuất đơn | Danh sách đơn chưa xuất, đơn chọn, người giao chọn; xác nhận/in | DAO đơn tải đầu/chi tiết và cập nhật người giao + trạng thái có điều kiện; DAO danh mục đảm nhiệm danh mục đã phân công |
| Thanh toán | Đối tượng tìm, hóa đơn đang xem, danh sách dòng; xác nhận/in/ghi nhận thanh toán | Tải nguyên hóa đơn, bổ sung theo đề, tính theo đơn giá lịch sử, ghi trạng thái sau nhận tiền theo luồng |
| Combo | Vùng nhập combo, kết quả món, danh sách món chọn | ComboDAO lưu Combo và ComboMon; MonAnDAO tìm món; ComboMon biểu diễn thành viên của combo |

Lưu/in hóa đơn không tự đồng nghĩa đã nhận hoặc trả tiền. Cập nhật trạng thái phải kiểm tra kết quả; in lỗi sau lưu thì in lại cùng mã, không lưu thêm hóa đơn mới.

Liên kết thuần nhiều–nhiều: phân tích dùng Association Class theo quy ước hiện tại. Sang thiết kế có thể hiện thực Class liên kết độc lập và hai quan hệ 1–n, bảo toàn bội số và cặp FK duy nhất. Không tự thêm soLuong/donGia để hợp thức hóa cách vẽ. Lớp chi tiết có dữ liệu nghiệp vụ riêng được biểu diễn độc lập khi phù hợp.

### 5.6. Thống kê

Khung: **BaoCaoView → ThongKeXView → danh sách các lần phát sinh → ChiTietPhieuView**. Màn hình chi tiết cuối chỉ có khi đề yêu cầu mở nguyên phiếu/hóa đơn; không tự mở rộng Đề 10/35 sang nguyên hóa đơn.

| Lớp | Thuộc tính/phương thức điển hình |
|---|---|
| BaoCaoView | Nút/tham chiếu màn hình thống kê; hienThi, chonThongKe |
| ThongKeXView | tuNgay, denNgay, List<XThongKe>, đối tượng đang chọn, danh sách lần phát sinh, DAO và View chi tiết khi cần |
| ThongKeXDAO | thongKe(tuNgay,denNgay); layCacLan(xId,tuNgay,denNgay); getPhieuById(id) nếu có xem nguyên phiếu |
| XThongKe | Kế thừa X, chỉ thêm chỉ tiêu như soLanMuon/doanhThu/soLuongNhap; không khai báo lại thuộc tính cha |
| ChiTietPhieuView | Phiếu/hóa đơn đang xem, DAO cần đọc; hiển thị đủ toàn bộ dòng |

- **Lượt mượn:** đếm số lần/phiếu theo đối tượng; tài liệu dùng số phiếu phân biệt khi cần, độc giả đếm đầu phiếu; không SUM số lượng bản để thay lượt mượn.
- **Doanh thu:** cộng giá trị giao dịch theo tiêu chí từng bài. Hàng/món/phụ tùng thường SUM(lượng × giá lịch sử); phim có thể cộng giá vé. Xác định đúng ngày/trạng thái ghi nhận, không áp điều kiện thanh toán của một đề cho tất cả đề khác.
- **Lượng nhập:** SUM số lượng, không COUNT dòng/đầu hóa đơn và không cộng tiền. Tổng có thể cần long; nguyên liệu có thể cần lượng thập phân theo bài.
- Nhóm theo id, không chỉ tên. Giữ cùng khoảng ngày/đối tượng khi mở danh sách các lần; danh sách mỗi đầu phiếu một dòng, không bị nhân bản bởi join chi tiết.
- Mở một phiếu phải lấy tất cả dòng của phiếu, không chỉ dòng của đối tượng đang thống kê.
- Với DATE có thể lọc gồm hai đầu; với ngày giờ dùng >= đầu ngày bắt đầu và < đầu ngày sau kết thúc. Đây là cách triển khai lựa chọn, cần khớp kiểu dữ liệu bài.
- XThongKe là kết quả tính, không tạo bảng thống kê hoặc cột tổng lưu lặp chỉ vì có lớp kế thừa.

## 6. Tra cứu đủ hai chức năng của 37 đề

### Thư viện — LibMan

| Bài làm | Chức năng 1 | Chức năng 2 | Nguồn |
|---|---|---|---|
| [Đề 1](<đề 1.docx>) | Tìm thông tin tài liệu | Cho mượn tài liệu | [Đề gốc](../Bo_37_De/De_01/De_bai.md) |
| [Đề 2](<đề 2.md>) | Đăng ký thẻ bạn đọc | Nhận trả tài liệu | [Đề gốc](../Bo_37_De/De_02/De_bai.md) |
| [Đề 3](<đề 3.md>) | Tìm thông tin tài liệu | Nhập tài liệu từ nhà cung cấp | [Đề gốc](../Bo_37_De/De_03/De_bai.md) |
| [Đề 4](<đề 4.md>) | Đăng ký thẻ bạn đọc | Thống kê tài liệu theo số lần mượn | [Đề gốc](../Bo_37_De/De_04/De_bai.md) |
| [Đề 5](<đề 5.md>) | Tìm thông tin tài liệu | Thống kê độc giả theo số lần mượn | [Đề gốc](../Bo_37_De/De_05/De_bai.md) |
| [Đề 6](<đề 6.md>) | Đăng ký thẻ bạn đọc | Thống kê nhà cung cấp theo lượng nhập | [Đề gốc](../Bo_37_De/De_06/De_bai.md) |

### Siêu thị điện máy — QLST

| Bài làm | Chức năng 1 | Chức năng 2 | Nguồn |
|---|---|---|---|
| [Đề 7](<đề 7.md>) | Đăng ký thành viên | Nhập hàng từ nhà cung cấp | [Đề gốc](../Bo_37_De/De_07/De_bai.md) |
| [Đề 8](<đề 8.md>) | Sửa thông tin mặt hàng | Đặt hàng trực tuyến | [Đề gốc](../Bo_37_De/De_08/De_bai.md) |
| [Đề 9](<đề 9.md>) | Tìm thông tin mặt hàng | Duyệt đơn và xuất kho | [Đề gốc](../Bo_37_De/De_09/De_bai.md) |
| [Đề 10](<đề 10.md>) | Đăng ký thành viên | Thống kê mặt hàng theo doanh thu | [Đề gốc](../Bo_37_De/De_10/De_bai.md) |
| [Đề 11](<đề 11.md>) | Tìm thông tin mặt hàng | Thống kê nhà cung cấp theo lượng nhập | [Đề gốc](../Bo_37_De/De_11/De_bai.md) |
| [Đề 12](<đề 12.md>) | Đăng ký thành viên | Thống kê khách hàng theo doanh thu | [Đề gốc](../Bo_37_De/De_12/De_bai.md) |

### Rạp chiếu phim — CineMan

| Bài làm | Chức năng 1 | Chức năng 2 | Nguồn |
|---|---|---|---|
| [Đề 13](<đề 13.md>) | Thêm thông tin phim | Mua vé trực tuyến | [Đề gốc](../Bo_37_De/De_13/De_bai.md) |
| [Đề 14](<đề 14.md>) | Đăng ký thành viên | Bán vé tại quầy | [Đề gốc](../Bo_37_De/De_14/De_bai.md) |
| [Đề 15](<đề 15.md>) | Tìm thông tin phim | Lập lịch chiếu | [Đề gốc](../Bo_37_De/De_15/De_bai.md) |
| [Đề 16](<đề 16.md>) | Đăng ký thành viên | Thống kê phim theo doanh thu | [Đề gốc](../Bo_37_De/De_16/De_bai.md) |
| [Đề 17](<đề 17.md>) | Tìm thông tin phim | Thống kê khách hàng theo doanh thu | [Đề gốc](../Bo_37_De/De_17/De_bai.md) |

### Nhà hàng — RestMan

| Bài làm | Chức năng 1 | Chức năng 2 | Nguồn |
|---|---|---|---|
| [Đề 18](<đề 18.md>) | Thêm thông tin món ăn | Đặt bàn trực tuyến | [Đề gốc](../Bo_37_De/De_18/De_bai.md) |
| [Đề 19](<đề 19.md>) | Sửa thông tin món ăn | Đặt món trực tuyến cho bàn đã đặt | [Đề gốc](../Bo_37_De/De_19/De_bai.md) |
| [Đề 20](<đề 20.md>) | Tìm thông tin món ăn | Nhận thanh toán tại bàn | [Đề gốc](../Bo_37_De/De_20/De_bai.md) |
| [Đề 21](<đề 21.md>) | Tìm thông tin món ăn | Nhập nguyên liệu từ nhà cung cấp | [Đề gốc](../Bo_37_De/De_21/De_bai.md) |
| [Đề 22](<đề 22.md>) | Tìm thông tin món ăn | Tạo menu combo | [Đề gốc](../Bo_37_De/De_22/De_bai.md) |
| [Đề 23](<đề 23.md>) | Tìm thông tin món ăn | Thống kê món ăn theo doanh thu | [Đề gốc](../Bo_37_De/De_23/De_bai.md) |
| [Đề 24](<đề 24.md>) | Tìm thông tin món ăn | Thống kê khách hàng theo doanh thu | [Đề gốc](../Bo_37_De/De_24/De_bai.md) |
| [Đề 25](<đề 25.md>) | Tìm thông tin món ăn | Thống kê nhà cung cấp theo lượng nguyên liệu nhập | [Đề gốc](../Bo_37_De/De_25/De_bai.md) |

### Gara ô tô — GaraMan

| Bài làm | Chức năng 1 | Chức năng 2 | Nguồn |
|---|---|---|---|
| [Đề 26](<đề 26.md>) | Tìm thông tin dịch vụ/phụ tùng | Nhập phụ tùng từ nhà cung cấp | [Đề gốc](../Bo_37_De/De_26/De_bai.md) |
| [Đề 27](<đề 27.md>) | Đặt lịch hẹn sửa xe trực tuyến | Tiếp nhận xe vào sửa | [Đề gốc](../Bo_37_De/De_27/De_bai.md) |
| [Đề 28](<đề 28.md>) | Tìm thông tin dịch vụ/phụ tùng | Nhận thanh toán sửa xe | [Đề gốc](../Bo_37_De/De_28/De_bai.md) |
| [Đề 29](<đề 29.md>) | Đặt lịch hẹn sửa xe trực tuyến | Thống kê dịch vụ/phụ tùng theo doanh thu | [Đề gốc](../Bo_37_De/De_29/De_bai.md) |
| [Đề 30](<đề 30.md>) | Tìm thông tin dịch vụ/phụ tùng | Thống kê khách hàng theo doanh thu | [Đề gốc](../Bo_37_De/De_30/De_bai.md) |
| [Đề 31](<đề 31.md>) | Đặt lịch hẹn sửa xe trực tuyến | Thống kê nhà cung cấp theo lượng phụ tùng nhập | [Đề gốc](../Bo_37_De/De_31/De_bai.md) |

### Bách hóa trực tuyến — ShopMan

| Bài làm | Chức năng 1 | Chức năng 2 | Nguồn |
|---|---|---|---|
| [Đề 32](<đề 32.md>) | Đăng ký thành viên | Nhập hàng từ nhà cung cấp | [Đề gốc](../Bo_37_De/De_32/De_bai.md) |
| [Đề 33](<đề 33.md>) | Thêm thông tin mặt hàng | Đặt hàng trực tuyến | [Đề gốc](../Bo_37_De/De_33/De_bai.md) |
| [Đề 34](<đề 34.md>) | Tìm thông tin mặt hàng | Duyệt đơn và xuất kho | [Đề gốc](../Bo_37_De/De_34/De_bai.md) |
| [Đề 35](<đề 35.md>) | Đăng ký thành viên | Thống kê mặt hàng theo doanh thu | [Đề gốc](../Bo_37_De/De_35/De_bai.md) |
| [Đề 36](<đề 36.md>) | Tìm thông tin mặt hàng | Thống kê khách hàng theo doanh thu | [Đề gốc](../Bo_37_De/De_36/De_bai.md) |
| [Đề 37](<đề 37.md>) | Tra cứu hóa đơn đang đặt | Thống kê nhà cung cấp theo lượng nhập | [Đề gốc](../Bo_37_De/De_37/De_bai.md) |

Lưu ý Đề 11: đề nguồn có chỗ nhãn menu ghi doanh thu nhưng tên chức năng/Câu 1.a yêu cầu **lượng hàng nhập**; bài đang chọn lượng nhập làm chỉ tiêu chính.

## 7. Các phần chung khi làm một đề

1. Đọc hai chức năng, gạch tác nhân, bước chọn/nhập/lưu và đầu ra. Tách hai use case/hai hình lớp thiết kế theo phạm vi đã chốt.
2. Lấy đúng thực thể và thuộc tính cần cho các bước đó; phân biệt dữ liệu nghiệp vụ với id/tham chiếu kỹ thuật.
3. Vẽ association và bội số ở phân tích; thêm kế thừa thống kê ngay từ phần thực thể khi có.
4. Thiết kế View có trạng thái và phương thức đủ xử lý luồng; phân công DAO đọc/lưu; nối đúng thực thể liên quan.
5. ERD khớp PK/FK, bội số, lượng/giá/trạng thái cần dùng; không có bảng View/DAO/thống kê hoặc cột tổng suy dẫn dư thừa.
6. Gói theo View, Dao, Model; phần tử con vẫn là **Package chứa Class** theo quy ước dự án.
7. Triển khai J2EE: **Client PC (Web Browser) — HTTP/HTTPS — Application Server (J2EE Container/Tomcat, JSP/Servlet, DAO/Model) — JDBC — DB Server**. Đổi tên hệ thống/war/CSDL theo chủ đề, không để JVM/jar ở client web.
8. Hình cần vẽ/xuất bằng **Visual Paradigm**, có VPP chỉnh sửa được. Dùng lại bài/hình đã đúng khi khớp yêu cầu, nhưng lọc lại thuộc tính theo module và rà tên hệ thống/gói.

Tài liệu này là chỉ mục để ôn và tái sử dụng. Khi chọn mẫu, đọc cả ngoại lệ, bội số và chữ ký phương thức của bài liên quan; không chỉ đổi tên lớp rồi giữ nguyên mọi thuộc tính.
