# Kim chỉ nam dự án ôn tập PTTKHTTT

Cập nhật: 11/12/2026.

Tài liệu này ghi lại các quyết định người dùng đã chốt. Áp dụng cho thư mục `ôn tập` và các bài làm Markdown/Word, mô hình VP, các ảnh biểu đồ, thư mục `src` tại đây. Không tự áp dụng thay đổi sang `Bo_37_De`, các bản Word khác hoặc file ZIP.

## Ưu tiên mới nhất — Câu 2 của cả 37 đề, ngày 11/12/2026

- Người dùng bổ sung: hình Câu 2 cần có một số phương thức khởi tạo/lấy kết quả. Bản hiện hành hiển thị constructor và getter/hàm tính kết quả tương ứng các thuộc tính nghiệp vụ đang dùng; không tự thêm setter, CRUD, phương thức DAO hoặc thao tác giao diện vào thực thể phân tích.
- Các yêu cầu cũ về ẩn toàn bộ phương thức hoặc chỉ hiện thuộc tính ở Câu 2 được thay bằng quyết định này. Vẫn giữ tối giản lớp/thuộc tính theo module, không thêm id/tham chiếu kỹ thuật vào ngăn thuộc tính phân tích.
- Câu 2 của cả Đề 1–37 dùng association thường có bội số cho quan hệ liên kết, **không aggregation/composition**. Quyết định này thay ngoại lệ cũ của hình phân tích Đề 1/2. Không đổi các hình thiết kế Câu 3; aggregation/composition ở phần thiết kế tiếp tục theo quy ước đã chọn.
- Giữ generalization của lớp thống kê và Association Class cho lớp nối thuần. Association Class không bị đổi thành dependency hoặc loại bỏ chỉ vì yêu cầu liên kết thường là association.
- Đề 2–37: dùng lại constructor/getter đã có trong model, chỉ đổi cách hiện ở view Câu 2 và đi lại bố cục/đường nối. Đề 2 đổi riêng năm quan hệ của hình Câu 2 về none; chúng không dùng chung model quan hệ với hình thiết kế.
- Đề 1 hiện là đề 1.docx. Thay đúng ảnh Câu 2 trong Word; giữ các phần còn lại. Mô hình chỉnh sửa của hình Câu 2 được bổ sung thành diagram **02 - Lớp thực thể Đề 1**, trong đúng file ôn tập.vpp; không đổi các diagram luyện tập sẵn có, không tạo một bản Word khác.
- Đề 1 giữ bốn lớp/thuộc tính của ảnh nguồn: TaiLieu(barcode,ten), DocGia(barcode), PhieuMuon(ngayMuon), ChiTietMuon(ngayTra,soLuong). NgayTra của ChiTietMuon là ngoại lệ dữ liệu cũ người dùng đã chấp nhận, không tự bỏ hoặc sửa các lỗi khác ngoài phạm vi lần này.
- Đồng bộ phương thức tối thiểu trong 6 hình tổng thể, hai tài liệu tổng hợp và các báo cáo Markdown. File [KIEM_TRA_CAU_2_37_DE.md](KIEM_TRA_CAU_2_37_DE.md) là chỉ mục kiểm tra/kết quả. Không cập nhật Word de 14.docx/de 22.docx do người dùng tự luyện, Bo_37_De hoặc ZIP.
- Kiểm tra constructor/getter thật trong ảnh VP, thuộc tính không tăng, các Class/diagram IDs của Đề 2–37 giữ nguyên, không hình thoi ở Câu 2, bội số/kế thừa/nét đứt giữ đúng, không giao ô/chồng đoạn. Toàn bộ diagram thiết kế/ERD/use case/gói/triển khai của các bài này giữ nguyên dữ liệu hiển thị.
- File ~$ có thể sót từ phiên Word cũ. Trước khi yêu cầu đóng Word phải kiểm tra handle/file lock thực tế, không suy đoán chỉ từ tên file khóa.

## Sơ đồ thực thể tổng thể 6 chủ đề — 11/12/2026

- Theo yêu cầu tổng hợp của người dùng, có [THUC_THE_TONG_THE_6_CHU_DE.md](THUC_THE_TONG_THE_6_CHU_DE.md), một [VPP chứa 6 diagram](THUC_THE_TONG_THE_6_CHU_DE.vpp), PNG/SVG trong thuc_the_tong_the_images. Đây là bản đồ lớp phân tích để ôn các module của từng chủ đề, không phải ERD tích hợp hoặc thay bài cũ.
- Sáu hình có tổng 86 Class theo scope từng Model: LibMan 12; QLST 13; CineMan 12; RestMan 17; GaraMan 18; ShopMan 14. Tách màu: xanh dương nghiệp vụ, xanh lá thống kê kế thừa, cam cách nhìn dữ liệu giao dịch báo cáo. Không coi tổng Class là số bảng.
- Mỗi hình hợp các thuộc tính đã dùng trong các bài cùng chủ đề. Khi làm đề cụ thể phải lọc lại lớp/thuộc tính theo hai module, không mang nguyên hình tổng thể sang. Câu 2 dùng association/bội số, generalization và Association Class khi phù hợp; không thêm View/DAO/Service/id/FK/phương thức.
- GiaoDichBan nguồn có đơn vị khác nhau: Đề 10/35 là dòng hàng, Đề 12/17 là lần mua của khách. Hình tổng hợp dùng tên GiaoDichBanMatHang/GiaoDichBanKhachHang để phân biệt cách nhìn; không tự ghép thuộc tính hoặc phát sinh các bảng lưu lặp.
- LibMan tổng thể dùng PhieuMuon để gom lần mượn và suy ra DocGia của ChiTietMuon, không thêm đường trực tiếp dư thừa. Đề 2 riêng vẫn giữ cách bỏ đầu phiếu đã chốt. PhieuTra.ngayTra được ghi LocalDate trong tổng thể, tương ứng Date của bản nguồn, không để mất vì bộ lọc kiểu.
- RestMan tổng thể cụ thể hóa khách ở HoaDon là 0..1 để không ép người đặt bàn phải có hồ sơ; tập hóa đơn báo cáo khách ở Đề 24 vẫn là tập đã xác định khách. Không tự thêm quan hệ công thức MonAn–NguyenLieu ngoài đề.
- Không tự nối lịch hẹn–phiếu tiếp nhận–hóa đơn Gara hoặc DonHang–HoaDon ShopMan bằng quan hệ 1–1 khi các đề chưa xác định quy tắc liên thông. Các nhánh được giữ theo dữ liệu thực sự dùng, ghi rõ giới hạn trong tài liệu tổng hợp.
- Kiểm tra đủ 6 hình, 86 Class, thuộc tính, bội số, kế thừa, 3 AssociationClass native, không giao hình/chồng đoạn quan hệ thường và neo nét đứt lên association. Các bài cũ, mô hình và ảnh của chúng được giữ nguyên.

## Đề 33–37 — hoàn thành ShopMan ngày 10/12/2026

- Giữ phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b; mỗi đề có Markdown, native VPP, 9 diagram và 18 ảnh PNG/SVG. Không tạo Word/ZIP. Đề 32 đã hoàn thành ở lượt trước.
- Nguồn tái sử dụng theo đúng nội dung: Đề 33 từ Đề 8; Đề 34 từ Đề 9; Đề 35 từ Đề 10 và đăng ký/triển khai Đề 32; Đề 36 từ Đề 24; Đề 37 dùng báo cáo Đề 31 và dựng lại tra cứu đơn. Không áp dụng ngược các lựa chọn của bài mới sang đề cũ.

| Đề | Hai chức năng | Thực thể / Class / Package | Bảng / FK |
|---|---|---|---|
| 33 | Thêm mặt hàng; đặt hàng trực tuyến | 4 / 9 / 12 | 4 / 3 |
| 34 | Tìm mặt hàng; duyệt đơn và xuất kho | 5 / 10 / 13 | 5 / 4 |
| 35 | Đăng ký; thống kê mặt hàng theo doanh thu | 4 / 9 / 12 | 3 / 1 |
| 36 | Tìm mặt hàng; thống kê khách hàng theo doanh thu | 5 / 11 / 14 | 4 / 3 |
| 37 | Tra cứu hóa đơn đang đặt; thống kê NCC theo lượng nhập | 8 / 14 / 17 | 7 / 6 |

- Đề 33: QuanLyMatHangView chứa phần thêm trực tiếp; MatHangDAO.them là INSERT mới, không capNhat. DatHangView/GioHangView giữ cùng nháp. MatHang chỉ ten/moTa; ChiTietDonHang chỉ soLuong; DonHang không tự thêm ngày/trạng thái/giá khi chưa cần. UNIQUE(donHangId,matHangId), thêm trùng cộng lượng. DonHangDAO.luu trả void, lỗi thì báo lỗi/rollback, commit mới gán id.
- Đề 34: tác nhân duyệt đơn là Nhân viên bán hàng. MatHang chỉ ten/moTa/giaBan, không mang hãng/thông số từ đồ điện tử. DonHangDAO đọc đầu/chi tiết/khách; DuyetDonView phối hợp MatHangDAO và NhanVienGiaoHangDAO để lấy danh mục, không để DonHangDAO truy vấn chồng việc hai DAO đó. XuatKho cập nhật có điều kiện cả người giao và DA_XUAT; FK người giao được NULL trước xuất. In tổng theo giá lịch sử ở ChiTietDonHang, không giaBan hiện tại.
- Đề 35: MatHangThongKe kế thừa MatHang, chỉ thêm doanhThu. GiaoDichBan là dữ liệu chiếu từng dòng hàng bán đã hoàn tất, giữ ngayGiaoDich:LocalDate, soLuong, donGia; không đầu hóa đơn vì đề chỉ mở các giao dịch của mặt hàng. SUM(soLuong*donGia), khoảng DATE gồm hai đầu, nhóm bằng id. Có BaoCaoView trước ThongKeMatHangView. KhachHang chỉ hoTen/soDienThoai phục vụ đăng ký, không liên kết thừa vào báo cáo.
- Đề 36: KhachHangThongKe kế thừa KhachHang. Chọn doanh thu hóa đơn DA_THANH_TOAN theo ngayThanhToan, lọc >= đầu ngày bắt đầu và < đầu ngày sau kết thúc. Có danh sách lần mua rồi mở toàn bộ hóa đơn. ThongKeKhachHangDAO đọc khách/đầu/chi tiết; ChiTietHoaDonView dùng MatHangDAO để lấy thông tin danh mục. Không mang theLoai của nhà hàng sang ShopMan; tên/miêu tả/giá bán cho tìm chi tiết, đơn giá dòng cho doanh thu cũ.
- Đề 37: DonHang là đơn/hóa đơn bán được theo dõi, không thêm HoaDonBan trùng vai trò. KhachHang lấy từ phiên. DonHangDAO.layDangDat(khachHangId) và getById(donHangId,khachHangId) đều kiểm tra chủ đơn. Danh sách chỉ CHUA_XUAT; chi tiết lấy trạng thái hiện tại kể cả vừa DA_XUAT. Giữ ChiTietDonHang để xem đầy đủ dòng. Không thêm ngày đặt/địa chỉ/nhân viên chưa dùng.
- Báo cáo Đề 37: NhaCungCapThongKe kế thừa NhaCungCap, soLuongNhap:long = SUM(ChiTietNhap.soLuong), không đếm dòng/phiếu hoặc cộng tiền. NgayNhap dùng ngày giờ và khoảng nửa mở; danh sách lần nhập mỗi đầu một dòng, mở chi tiết phải đủ hàng. Không mang trạng thái thanh toán nhập từ Đề 32 sang vì module báo cáo này không dùng. Giữ BaoCaoView/ThongKeNhaCungCapView/ChiTietHoaDonNhapView.
- Hai DAO của Đề 37 đọc hai aggregate bán/nhập có cùng MatHang để nhận diện dòng; không có MatHangDAO riêng bị chồng trách nhiệm. Quy tắc không phải cấm hai DAO cùng dùng một Class trong mọi trường hợp, mà phân công rõ trách nhiệm truy vấn/lưu theo module và DAO danh mục đã có.
- Khi chuyển nghiệp vụ nguồn, rà cả tên package con (datLichHen → traCuuHoaDon), không chỉ Class. Khi vẽ lại view cho quan hệ VP đã có, không setFrom/setTo nếu endpoint ID đã đúng, đặc biệt Generalization. So khớp kiểu thời gian trong Markdown với ERD native (TIMESTAMP cho ngày giờ).
- Đã kiểm tra đủ hai hình thiết kế mỗi bài, association/bội số, kế thừa, tối giản thuộc tính, package cha, FK/nullable/check, PNG/SVG, ảnh tái sử dụng và truy vấn có dữ liệu biên; không thay các bài cũ.

## Thời gian thi — xác nhận ngày 10/12/2026

- Người dùng xác nhận thời gian thi là **60 phút**. Khi tư vấn thứ tự và phân bổ thời gian, dùng mốc này; không mặc định 90 phút từ một bản tóm tắt đề.
- Phạm vi bài ôn tập vẫn là các phần đã chốt, trừ khi người dùng yêu cầu mở rộng. Không tự thêm giao tiếp hoặc Java vào bài mới chỉ vì tư vấn có nhắc cách dành thời gian cho các ý đó.

## Phân tích và thiết kế lớp liên kết — làm rõ khi chấm Đề 22 ngày 09/12/2026

- Người dùng làm rõ: ở mức phân tích biểu diễn quan hệ nhiều–nhiều kèm Association Class; khi sang thiết kế, có thể hiện thực lớp liên kết thành Class độc lập và thay bằng hai association 1–n. Không kết luận hình thiết kế sai chỉ vì đã chuyển cách biểu diễn này.
- Với ComboMon, thiết kế chỉ có combo:Combo và monAn:MonAn vẫn được chấp nhận trong cách hiện thực trên, không bắt buộc thêm soLuong/donGia hoặc thuộc tính nghiệp vụ khác để có cớ tách lớp. Quy tắc trước đó về liên kết thuần không được dùng để cấm phép chuyển mức phân tích → thiết kế này.
- Bảo toàn ý nghĩa/bội số: mỗi ComboMon tham chiếu đúng một Combo và một MonAn; một Combo hợp lệ có 1..* ComboMon; một MonAn có 0..* ComboMon. Trong ERD, cặp FK cần xác định duy nhất một liên kết. Không đồng thời vẽ thêm đường nhiều–nhiều dư thừa bên cạnh hai quan hệ đã thay thế trong cùng cách hiện thực.
- Khi chấm bản de 22.docx của người dùng, rút lại lỗi số 3 cho rằng việc tách ComboMon với hai quan hệ trong hình thiết kế tự nó sai. Vẫn cần bổ sung bội số đang thiếu. Các hình Association Class trong bản Markdown/VPP do trợ lý làm là phương án hiện có, không tự sửa lại mô hình chỉ vì điều chỉnh nhận xét chấm.
- Phần này được ưu tiên nếu các ghi chú trước đó yêu cầu giữ nét đứt Association Class ở mọi mức hoặc chỉ cho phép hai quan hệ 1–n khi lớp có thuộc tính nghiệp vụ riêng.

## Gộp View quản lý với phần thêm/sửa — quyết định ngày 09/12/2026

- Theo yêu cầu người dùng, các cặp Quản lý → Thêm/Sửa cùng đối tượng được gộp vào một View quản lý. View chung chứa trực tiếp biểu mẫu, trạng thái chọn/nhập, nút thao tác và tham chiếu DAO; các phương thức chonThem/chonSua kích hoạt hoặc khởi tạo phần nhập tại chỗ, không mở một View khác.
- Không thêm sửa/xóa chỉ vì lớp mang tên QuanLy. Mỗi đề vẫn chỉ có các thao tác thuộc chức năng được giao. Không gộp hai chức năng độc lập của đề thành một use case hoặc một hình thiết kế.
- Đã rà các bản ôn tập hiện có và sửa sáu đề: 8, 13, 15, 18, 19, 22. Các View chung lần lượt là QuanLyMatHangView, QuanLyPhimView, QuanLyLichView, QuanLyMonAnView (Đề 18/19), QuanLyComboView. Các bản khác không có cặp Quản lý → Thêm/Sửa cần gộp.
- Giữ màn hình báo cáo/thống kê, xem chi tiết, giỏ hàng và nhánh thêm đối tượng khác có trách nhiệm riêng. Ví dụ ThemPhimView ở Đề 15 vẫn dùng để bổ sung phim khi đang lập lịch, không phải View thêm lịch đã gộp.
- Đồng bộ hình thiết kế chức năng và hình gói, native VPP và Markdown/kịch bản. Giữ 9 diagram mỗi bài; dựng lại nguyên diagram gói để tránh luồng xác nhận xóa gói lồng ở chế độ headless nên ID của diagram gói thay đổi. Class biểu mẫu giữ ID cũ và đổi tên thành View chung, chuyển nút/thao tác có ích từ lớp menu, bỏ lớp menu trung gian và tham chiếu mở View con. Mỗi bài giảm một Class/một Package.
- Số lượng hiện hành sau gộp: Đề 8: 9 Class/12 Package; Đề 13: 13 Class/16 Package; Đề 15: 10 Class/13 Package; Đề 18: 7 Class/10 Package; Đề 19: 10 Class/13 Package; Đề 22: 7 Class/10 Package. Các số lượng/chuỗi hai View ghi trong lịch sử chỉnh sửa trước mốc này được thay thế bởi quyết định gộp trên.
- Phần thực thể, ERD, SQL, use case, triển khai và các hình thiết kế chức năng không bị ảnh hưởng giữ nguyên. Riêng Association Class ComboMon ở Đề 22 và PhieuDichVu/PhieuPhuTung ở Đề 27 tiếp tục theo quy tắc đã chốt, không đổi về hai quan hệ 1–n.

## Quyết định mới nhất — bản Markdown và Đề 2

Các quyết định mới dưới đây được ưu tiên khi nội dung cũ chỉ mô tả Đề 1:

- **Ưu tiên làm bài bằng Markdown (.md)** theo yêu cầu ngày 01/12/2026; chỉ tạo/cập nhật Word khi người dùng yêu cầu rõ.
- Bản hiện hành Đề 2 là `đề 2.md`, kèm `đề 2.vpp` và ảnh VP trong `de_02_images`.
- **Tách sơ đồ use case riêng cho từng chức năng** trong các bài ôn tập. Đề 2 có hai hình: đăng ký thẻ bạn đọc; nhận trả tài liệu. Không gộp trở lại một hình.
- **Đề 2 bỏ `PhieuMuon` và `ngayMuon`** vì đề không yêu cầu xem đầu phiếu/ngày mượn. Không tự tính phạt từ ngày mượn.
- Giữ `ChiTietMuon` để tra tài liệu/số lượng đang mượn và đối chiếu khi trả; liên kết trực tiếp với `DocGia` và `TaiLieu`. ERD dùng `docGiaId`, `taiLieuId`, không qua `phieuMuonId`.
- Năm thực thể Đề 2: `DocGia`, `TaiLieu`, `ChiTietMuon`, `PhieuTra`, `ChiTietTra`.
- Thuộc tính nghiệp vụ: DocGia = barcode, hoTen; TaiLieu = barcode, ten; ChiTietMuon = soLuong; PhieuTra = ngayTra; ChiTietTra = soLuong, tienPhat.
- Tiền phạt do nhân viên bổ sung theo đề; không tự thêm công thức, hạn mượn hoặc ngày hết hạn thẻ.
- Giữ aggregation ChiTietMuon—DocGia, ChiTietMuon—TaiLieu, PhieuTra—DocGia, ChiTietTra—ChiTietMuon; composition PhieuTra—ChiTietTra.
- Đồng bộ các quyết định trên trong bài Markdown, hình thực thể, thiết kế, ERD, gói và mô hình VP.
- Không tự áp dụng việc bỏ PhieuMuon ngược sang Đề 1; không lấy Word Đề 2 cũ để khôi phục lớp đã bỏ.
- Việc chuyển Đề 2 sang Markdown là yêu cầu rõ của người dùng, không phải tạo bản khác để né khóa Word.

## Yêu cầu đã chốt: Câu 3.b và bài học sai sót

- **Câu 3.b Đề 2 phải có biểu đồ lớp thiết kế cho cả đăng ký thẻ bạn đọc và nhận trả tài liệu.** Không chỉ làm nhận trả.
- Đọc đề gốc và đối chiếu từng ý/chức năng của phần được giao. Mẫu Đề 1 chỉ tham khảo cách trình bày; không tự mang việc bỏ bớt ở mẫu cũ sang đề mới.
- Trong phạm vi một câu được yêu cầu, làm đủ các chức năng câu đó nêu; không tự mở rộng sang câu khác.
- Trước khi báo hoàn thành, đối chiếu mỗi chức năng với hình thiết kế và phần mô tả tương ứng.
- **Mỗi lần có sai sót của trợ lý, ghi vào [BAI_HOC_KINH_NGHIEM.md](BAI_HOC_KINH_NGHIEM.md)**: sai sót, yêu cầu đúng, cách sửa và quy tắc phòng tránh. Chỉ ghi đã sửa sau khi kiểm tra bản hiện hành.

## Đề 3 — phạm vi đã xác nhận ngày 01/12/2026

- Người dùng chọn **giữ các phần như Đề 2 hiện tại**: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b. Không làm Câu 3.a (giao tiếp) hoặc 4.b (khung Java) trong lần này.
- Bản hiện hành: [đề 3.md](<đề 3.md>), mô hình [đề 3.vpp](<đề 3.vpp>), ảnh VP trong `de_03_images`.
- Hai chức năng: bạn đọc tìm thông tin tài liệu; nhân viên nhập tài liệu từ nhà cung cấp. Mỗi chức năng có use case, kịch bản và hình lớp thiết kế riêng.
- Mô hình hiện dùng bốn thực thể: `TaiLieu`, `NhaCungCap`, `HoaDonNhap`, `ChiTietNhap`. Đây là phương án bài làm hiện hành, không phải yêu cầu người dùng chốt riêng từng thuộc tính.
- Thuộc tính nghiệp vụ: TaiLieu = barcode, ten, tacGia, nhaXuatBan, namXuatBan, loaiTaiLieu; NhaCungCap = ten; HoaDonNhap = /tongTien (suy dẫn để in/thanh toán); ChiTietNhap = soLuong, donGia. Khóa kỹ thuật/tham chiếu chỉ hiện ở thiết kế và ERD.
- Không tự thêm ngày nhập, tồn kho, nhân viên, độc giả hoặc bản sao vào dữ liệu của hai chức năng.
- Cập nhật theo yêu cầu 02/12/2026: TaiLieu có thêm tacGia: String, nhaXuatBan: String, namXuatBan: int, loaiTaiLieu: String để xem chi tiết; đồng bộ trong bài, hình lớp, thiết kế, ERD và mô hình VP. Đây là phương án chi tiết được chọn cho bài làm vì đề không ấn định danh sách trường cụ thể.
- Nhập phải thể hiện đủ nhánh thêm nhà cung cấp/tài liệu khi chưa có; vòng lặp nhập số lượng, đơn giá; lưu, in hóa đơn và thanh toán.
- **Câu 2 dùng association thông thường cho cả ba quan hệ, giữ bội số, chưa dùng aggregation/composition.** Câu 3 thiết kế vẫn giữ aggregation HoaDonNhap—NhaCungCap, ChiTietNhap—TaiLieu; composition HoaDonNhap—ChiTietNhap theo quy ước dự án.
- Bội số HoaDonNhap—ChiTietNhap là 1—1..* trong lớp và ERD. Việc bắt buộc có ít nhất một dòng khi lưu được kiểm tra ở giao dịch ứng dụng; FK đơn lẻ không đủ bảo đảm điều kiện này.
- Trước khi hoàn thành, kiểm tra cả hình thiết kế tìm kiếm lẫn nhập, DAO nối đến thực thể tương ứng, thuộc tính tối giản, bội số và khóa ngoại thống nhất.

## Đề 4 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 4.md](<đề 4.md>), [đề 4.vpp](<đề 4.vpp>), ảnh VP trong de_04_images.
- Tiếp tục phạm vi của Đề 2–3: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b; đủ cả đăng ký thẻ và thống kê tài liệu theo số lần mượn.
- Câu 2 có năm lớp thực thể trong mô hình: DocGia (barcode, hoTen), TaiLieu (barcode, ten), TaiLieuThongKe kế thừa TaiLieu (chỉ thêm soLanMuon), PhieuMuon (ngayMuon), ChiTietMuon (soLuong). Bốn lớp có bảng lưu trữ; lớp thống kê không có bảng riêng. Khóa kỹ thuật/tham chiếu ở thiết kế/ERD.
- PhieuMuon cần ở Đề 4 vì đề trực tiếp yêu cầu mở chi tiết phiếu tương ứng với một lần mượn; không mang quyết định bỏ PhieuMuon của Đề 2 sang đây.
- Số lần mượn được cụ thể hóa là COUNT(DISTINCT phieuMuonId) theo tài liệu trong khoảng ngày bao gồm hai đầu. Không dùng SUM(soLuong). Báo cáo chọn hiển thị các tài liệu có lượt mượn.
- Danh sách lần mượn giữ khoảng ngày đã chọn. Khi mở một phiếu, phải tải tất cả các dòng của phiếu, không lọc còn mỗi tài liệu đang thống kê.
- Theo yêu cầu ngày 02/12/2026, TaiLieuThongKe kế thừa TaiLieu; lớp con chỉ bổ sung soLanMuon và phương thức tương ứng, dùng lại thuộc tính/phương thức lớp cha. Không dùng lớp bọc chứa taiLieu. Không tạo bảng riêng/cột tổng lưu lặp.
- Thẻ vẫn gộp trong DocGia. Không thêm thực thể nhân viên, trả tài liệu, nhà cung cấp hoặc bản sao. Bước chi tiết của đề này là chi tiết phiếu mượn, không phải chi tiết riêng của tài liệu như Đề 3.
- Câu 2: ba association có bội số và một generalization TaiLieuThongKe kế thừa TaiLieu. Thiết kế giữ quan hệ kế thừa đó, cùng aggregation PhieuMuon—DocGia, ChiTietMuon—TaiLieu và composition PhieuMuon—ChiTietMuon theo quy ước dự án.
- ERD có bốn bảng, ba khóa ngoại; unique ghép (phieuMuonId, taiLieuId) để một tài liệu có một dòng trên một phiếu. SoLuong thể hiện số bản.
- Khi rà lại, kiểm tra cả bước thống kê, danh sách lần mượn và nội dung đầy đủ của phiếu, không chỉ làm bảng tổng hợp.

## Quy tắc mới — lớp thống kê kế thừa lớp được thống kê

- Theo yêu cầu người dùng ngày 02/12/2026: **thống kê đối tượng/lớp nào thì lớp thống kê kế thừa lớp đó**. Áp dụng cho các bài thống kê tiếp theo của dự án ôn tập.
- Ví dụ: TaiLieuThongKe kế thừa TaiLieu, chỉ thêm chỉ tiêu thống kê trực tiếp dùng như soLanMuon. Không tạo lớp bọc độc lập chứa thuộc tính taiLieu để thay cho kế thừa; không khai báo lại thuộc tính sẵn có của lớp cha.
- Xác định lớp thống kê ngay trong danh sách lớp thực thể Câu 2.a; thể hiện lớp và quan hệ kế thừa ở hình Câu 2.b, rồi đồng bộ sang các hình thiết kế liên quan, DAO/View, biểu đồ gói và VP. Không chỉ bổ sung ở MVC/thiết kế rồi bỏ sót phần thực thể.
- Vẽ generalization bằng đường liền và tam giác rỗng hướng về lớp cha trong VP. Ở Câu 2, quy tắc dùng association áp dụng cho quan hệ liên kết; nếu có kế thừa thì vẫn dùng generalization, không đổi nó thành association.
- Đây là quy ước mô hình hóa người dùng yêu cầu cho bài học này. Kế thừa trong mô hình không tự phát sinh bảng thống kê hoặc cột tổng lưu lặp.

## Đề 5 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 5.md](<đề 5.md>), [đề 5.vpp](<đề 5.vpp>), ảnh VP trong de_05_images.
- Phạm vi tiếp tục như Đề 2–4: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b. Hai chức năng: tìm thông tin tài liệu và thống kê độc giả theo số lần mượn.
- Phần tìm kiếm dùng lại cách làm đã sửa ở Đề 3; phần thống kê đổi đối tượng so với Đề 4, là độc giả thay vì tài liệu.
- Câu 2 có năm lớp: TaiLieu, DocGia, DocGiaThongKe, PhieuMuon, ChiTietMuon. DocGiaThongKe kế thừa DocGia, chỉ thêm soLanMuon, có mặt từ danh sách/hình thực thể đến các hình thiết kế liên quan, gói và VP.
- Thuộc tính nghiệp vụ: TaiLieu = barcode, ten, tacGia, nhaXuatBan, namXuatBan, loaiTaiLieu để tìm và xem chi tiết; DocGia = barcode, hoTen; DocGiaThongKe = soLanMuon; PhieuMuon = ngayMuon; ChiTietMuon = soLuong.
- Thẻ vẫn gộp trong DocGia. Không thêm nhân viên, bản sao, lớp trả hoặc nhà cung cấp vào mô hình hai chức năng này.
- Đếm số đầu phiếu PhieuMuon theo docGiaId trong khoảng ngày bao gồm hai đầu. Không đếm dòng ChiTietMuon hoặc cộng số lượng; một phiếu nhiều tài liệu vẫn là một lần mượn. Truy vấn thống kê không nối bảng chi tiết để đếm lượt.
- Danh sách các lần độc giả mượn trả List<PhieuMuon>, giữ nguyên khoảng ngày. Mở một phiếu phải tải tất cả các dòng của phiếu.
- Câu 2 có ba association và generalization DocGiaThongKe—DocGia. Thiết kế giữ kế thừa, aggregation PhieuMuon—DocGia, ChiTietMuon—TaiLieu, composition PhieuMuon—ChiTietMuon.
- ERD có bốn bảng, ba FK; unique ghép (phieuMuonId, taiLieuId). Không tạo bảng DocGiaThongKe hoặc cột soLanMuon lưu lặp.
- Trước bàn giao phải đối chiếu đủ hai chức năng, đủ năm lớp ở phần thực thể và thiết kế chi tiết, sáu trường chi tiết của TaiLieu, hướng kế thừa và kết quả đếm phiếu độc giả.

## Ưu tiên tái sử dụng bài cũ

- Theo yêu cầu người dùng ngày 02/12/2026: **nếu tái sử dụng được phần đã làm ở đề trước thì ưu tiên dùng lại**, không mặc định dựng/vẽ/xuất lại từ đầu.
- Có thể dùng lại kịch bản, mô hình VP, hình biểu đồ và phần mô tả đã sửa đúng khi yêu cầu, dữ liệu và quy tắc của đề mới khớp nhau. Hình VP phù hợp có thể dùng lại trực tiếp; vẫn giữ mô hình VP nguồn chỉnh sửa được và liên kết ảnh hợp lệ trong bài mới.
- Chỉ chỉnh hoặc vẽ thêm phần khác: đối tượng thống kê, luồng nghiệp vụ, lớp/thuộc tính trực tiếp dùng, kiểu kết quả, quan hệ, bội số hoặc bảng dữ liệu. Với hình tổng hợp, kết hợp các phần dùng lại rồi kiểm tra toàn bộ hình.
- Đọc đề gốc mới để đối chiếu trước khi tái sử dụng. Không mang lỗi đã biết, ngoại lệ riêng hoặc phần bị lược bỏ của đề cũ sang đề mới.
- Ghi ngắn gọn phần lấy từ đề nào và phần đã điều chỉnh. Nguồn ưu tiên hiện tại: tìm tài liệu ở Đề 3/5; đăng ký thẻ ở Đề 2/4; thống kê tài liệu ở Đề 4; thống kê độc giả ở Đề 5 — dùng các bản đã sửa mới nhất.
- Đây là ưu tiên cho các bài tiếp theo; không tự sửa lại các bài đã hoàn thành chỉ để thay hình đang dùng bằng hình cũ.

## Đề 6 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 6.md](<đề 6.md>), [đề 6.vpp](<đề 6.vpp>), ảnh VP trong de_06_images. Phạm vi: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b.
- Hai chức năng: đăng ký thẻ bạn đọc và thống kê nhà cung cấp theo số lượng nhập.
- Tái sử dụng nguyên 3 hình và mô hình tương ứng từ Đề 4: use case đăng ký, lớp thiết kế đăng ký, triển khai. Giữ định danh các diagram/model và ảnh PNG/SVG gốc; không xuất lại 3 hình này. Chỉ tạo/xuất 6 hình thay đổi; bài ghi rõ nguồn tái sử dụng.
- Có 6 lớp thực thể trong mô hình: DocGia, NhaCungCap, NhaCungCapThongKe, HoaDonNhap, ChiTietNhap, TaiLieu. NhaCungCapThongKe kế thừa NhaCungCap và chỉ thêm soLuongNhap; có từ Câu 2 đến các hình thiết kế liên quan.
- Thuộc tính nghiệp vụ: DocGia = barcode, hoTen; NhaCungCap = ten; NhaCungCapThongKe = soLuongNhap; HoaDonNhap = ngayNhap, /tongTien suy dẫn; ChiTietNhap = soLuong, donGia; TaiLieu = barcode, ten.
- NgayNhap cần cho lọc khoảng ngày trong Đề 6; không mang việc bỏ ngày của Đề 3 sang đây. TaiLieu chỉ nhận diện dòng hóa đơn, không mang các trường xem chi tiết riêng từ Đề 3/5 sang.
- Chỉ tiêu là SUM(ChiTietNhap.soLuong) theo nhà cung cấp và khoảng ngày bao gồm hai đầu. Không đếm hóa đơn/dòng chi tiết, không dùng tổng tiền làm lượng nhập.
- Danh sách lần nhập lấy đầu HoaDonNhap của nhà cung cấp trong cùng khoảng, không nối chi tiết gây lặp. Mở hóa đơn phải tải tất cả các dòng để xem số lượng, đơn giá, thành tiền và tổng tiền.
- DocGia dùng cho đăng ký, đứng riêng với nhóm nhập; không tạo quan hệ nghiệp vụ giả giữa hai nhóm.
- Câu 2 có ba association và generalization NhaCungCapThongKe—NhaCungCap. Thiết kế giữ kế thừa, aggregation HoaDonNhap—NhaCungCap và ChiTietNhap—TaiLieu, composition HoaDonNhap—ChiTietNhap.
- ERD có 5 bảng, 3 FK; unique ghép (hoaDonNhapId, taiLieuId). Không tạo bảng thống kê, cột soLuongNhap hay tongTien lưu lặp. Đơn giá không âm, số lượng dương.

## Rà soát bổ sung — View chọn báo cáo (Đề 4–6)

- Luồng đề gốc Đề 4–6 đều có bước mở menu Xem báo cáo rồi chọn loại thống kê. Với cách tách lớp biên theo màn hình đang dùng, cần thể hiện BaoCaoView cho màn hình chọn báo cáo trước ThongKeTaiLieuView / ThongKeDocGiaView / ThongKeNhaCungCapView tương ứng.
- BaoCaoView nhận thao tác chọn báo cáo và mở View thống kê; nối association có hướng BaoCaoView → View thống kê. Thuộc tính/phương thức điều hướng chỉ thể hiện phần phục vụ chức năng của đề.
- Đây là lớp biên, đưa vào thiết kế Câu 3, gói View và mô hình VP; không thêm vào danh sách thực thể Câu 2 hoặc ERD.
- Đã sửa ngày 02/12/2026: Đề 4–6 có BaoCaoView với thuộc tính/phương thức chọn thống kê tương ứng, association điều hướng tới View thống kê và gói View.baoCao. Đã đồng bộ kịch bản, mô tả thiết kế, gói, mô hình VP và hai hình thiết kế thống kê/gói của mỗi đề; kiểm tra ảnh xuất và mô hình trước khi bàn giao.

## Đề 7 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 7.md](<đề 7.md>), [đề 7.vpp](<đề 7.vpp>), ảnh VP trong `de_07_images`. Phạm vi tiếp tục: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b.
- Hệ thống QLST điện máy; hai chức năng: khách hàng đăng ký thành viên và nhân viên kho nhập hàng từ nhà cung cấp. Hai use case và hai hình lớp thiết kế riêng.
- Tái sử dụng mô hình nhập từ Đề 3, giữ định danh 7 diagram phù hợp và 8 Class nền; điều chỉnh nội dung theo đề mới. Hai diagram đăng ký tạo riêng theo cách tổ chức đăng ký đã dùng. Cả 9 hình được xuất lại vì các hình dùng lại đều có nội dung đổi.
- Có 5 thực thể: KhachHang (hoTen, soDienThoai), MatHang (ten), NhaCungCap (ten), HoaDonNhap (/tongTien suy dẫn), ChiTietNhap (soLuong, donGia). KhachHang đứng riêng với nhóm nhập.
- Đề không liệt kê trường đăng ký: bài chọn họ tên/số điện thoại và dùng số điện thoại duy nhất để đối chiếu thành viên. Đây là phương án bài làm, chưa phải quyết định riêng của người dùng về từng trường.
- Tìm nhà cung cấp và mặt hàng theo tên, trả danh sách rồi chọn theo id; có đủ hai nhánh thêm mới khi chưa có. Không mang quét mã vạch, thuộc tính chi tiết tài liệu hoặc bước thanh toán của Đề 3 sang.
- Không thêm ngày nhập, tồn kho, tài khoản, lớp nhân viên hoặc lớp thống kê vào hai module. Khóa kỹ thuật/tham chiếu ở thiết kế và ERD.
- Câu 2 dùng 3 association có bội số. Thiết kế giữ aggregation HoaDonNhap—NhaCungCap, ChiTietNhap—MatHang; composition HoaDonNhap—ChiTietNhap.
- ERD có 5 bảng, 3 FK. Không lưu tongTien; giữ số lượng dương, đơn giá không âm. Không unique tên mặt hàng/nhà cung cấp. Cho phép nhiều dòng cùng mặt hàng với đơn giá khác nhau, không unique ghép (hoaDonNhapId, matHangId).
- HoaDonNhapDAO lưu đầu hóa đơn và các chi tiết trong cùng giao dịch, gán id sinh; chỉ báo thành công/in sau commit. In lỗi cho in lại hóa đơn đã lưu, không lưu thêm hóa đơn.
- Nguồn tái sử dụng cho các đề siêu thị tiếp theo: đăng ký thành viên và nhập hàng từ Đề 7; phải đối chiếu lại đề gốc trước khi dùng.

## Đề 8 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 8.md](<đề 8.md>), [đề 8.vpp](<đề 8.vpp>), ảnh VP trong `de_08_images`. Phạm vi: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b.
- Hai chức năng QLST: nhân viên kho sửa thông tin mặt hàng; khách hàng đặt hàng trực tuyến. Hai use case và hai hình thiết kế chức năng riêng.
- Dùng nguyên mô hình/ảnh triển khai từ Đề 7, giữ định danh diagram/model và hash PNG/SVG; giữ ba Class MatHang, MatHangDAO, KhachHang làm nền rồi điều chỉnh thành viên lớp theo đề mới. Tạo/xuất tám hình còn lại.
- Có bốn thực thể: MatHang (ten, moTa), KhachHang (hoTen), DonHang, ChiTietDonHang (soLuong). Ten/moTa là phương án tối thiểu cho nội dung sửa vì đề không liệt kê trường; KhachHang lấy từ phiên và hiện họ tên chủ giỏ.
- DonHang gom các dòng của một lần submit và liên kết khách hàng; Câu 2 không thêm thuộc tính nghiệp vụ độc lập. Thiết kế có id, khachHang và danh sách chiTiet; ERD có id và khachHangId. Không tự thêm ngày, trạng thái, tổng tiền chỉ để lấp ngăn thuộc tính.
- QuanLyMatHangView gộp phần sửa tại chỗ; vẫn giữ điều hướng DatHangView → GioHangView. Mỗi View có thuộc tính/phương thức phù hợp; association có hướng giữa các màn hình. View điều hướng không đưa vào danh sách thực thể/ERD.
- Sửa: tìm theo tên, chọn/đọc lại theo id, nhập tên/mô tả, capNhat theo id. Đặt: tìm/chọn mặt hàng, nhập số lượng, lặp, vào giỏ, submit, báo thành công sau lưu.
- Giỏ là DonHang tạm theo phiên, dùng GioHangView để hiển thị; không có lớp/bảng giỏ riêng. Bài chọn gộp số lượng khi thêm trùng MatHang.id, khớp unique ghép (donHangId, matHangId).
- Câu 2 có ba association có bội số; thiết kế giữ aggregation DonHang—KhachHang, ChiTietDonHang—MatHang, composition DonHang—ChiTietDonHang.
- ERD có bốn bảng, ba FK. MatHang.ten không unique; mô tả có thể chuỗi rỗng; số lượng dương. DonHangDAO lưu đầu đơn/các dòng trong cùng giao dịch và gán id sinh; một đơn tạm đã có id không submit lại như đơn mới.
- Trước bàn giao, xem ảnh xuất thực tế: nhãn bội số phải đọc đầy đủ, không đè lên hình thoi hoặc chữ lớp. Nếu cần, đổi đường nối trong VP và xuất lại hình liên quan rồi đối chiếu mô hình.
- Cập nhật gộp View ngày 09/12/2026: QuanLyMatHangView giữ các trường/phương thức của phần thêm/sửa, không tham chiếu View con đã gộp. Hiện có 9 Class/12 Package và 9 diagram.

## Làm rõ tái sử dụng — phạm vi thuộc tính của từng module

- Người dùng nhắc lại ngày 02/12/2026: tái sử dụng cấu trúc/quan hệ của đề cũ không đồng nghĩa dùng nguyên tập thuộc tính. Mỗi module chỉ có lớp và thuộc tính trực tiếp phục vụ các bước của module đó.
- Khi dùng lại Class/diagram, lập đối chiếu từng thuộc tính với bước nhập, đọc, hiển thị, tính hoặc cập nhật của đề mới; xét lại cả phương thức DAO/View/thực thể và ràng buộc ERD.
- Một tên lớp có thể có tập thuộc tính khác nhau ở hai bài ôn tập có phạm vi khác nhau. Việc dùng lại định danh mô hình VP chỉ phục vụ tái sử dụng phần phù hợp, không tự hợp nhất toàn bộ dữ liệu của các đề.
- Chỉ giữ trường bổ sung khi giải thích được bước sử dụng. Phân biệt yêu cầu nêu rõ trong đề với phương án trường được chọn cho “xem chi tiết” hoặc nội dung bản in.

## Đề 9 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 9.md](<đề 9.md>), [đề 9.vpp](<đề 9.vpp>), ảnh VP trong `de_09_images`. Phạm vi: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b.
- Hai chức năng QLST: khách hàng tìm kiếm/xem chi tiết mặt hàng; nhân viên kho duyệt đơn, xuất kho và bàn giao cho nhân viên giao hàng.
- Giữ 4 diagram từ Đề 8: thực thể, thiết kế thực thể, ERD và triển khai; ba hình đầu điều chỉnh nội dung. Giữ 6 Class nền (4 thực thể, MatHangDAO, DonHangDAO) rồi xét lại các thành viên lớp. Chỉ hình triển khai dùng nguyên PNG/SVG và mô hình; tám hình còn lại được xuất lại bằng VP.
- Có 5 thực thể: MatHang (ten, moTa, hangSanXuat, thongSoKyThuat, giaBan), KhachHang (hoTen), DonHang (trangThai, diaChiGiaoHang, /tongTien), ChiTietDonHang (soLuong, donGia), NhanVienGiaoHang (hoTen). Khóa/tham chiếu ở thiết kế/ERD.
- Năm trường mặt hàng là phương án thông tin chi tiết hàng điện máy; họ tên người nhận, địa chỉ của đơn, số lượng/đơn giá/tổng tiền và người giao phục vụ chọn đơn, in và bàn giao. Đề không liệt kê trường chi tiết/bản in; bài ghi rõ phần cụ thể hóa này.
- GiaBan hiện tại chỉ phục vụ xem chi tiết; hóa đơn dùng donGia đã lưu của từng dòng đơn. TongTien suy dẫn từ tất cả các dòng, không có cột tổng lưu lặp.
- Bỏ thao tác capNhat mặt hàng, tạo giỏ, themMatHang, luu đơn mới, submit của Đề 8. DonHangDAO có layDonChuaXuat, getById và xuatKho; MatHangDAO chỉ tìm/đọc. Đơn tồn tại được cập nhật trạng thái/người giao, không tạo đơn mới.
- Câu 2: 4 association có bội số. Quan hệ DonHang—NhanVienGiaoHang là 0..*—0..1; trước xuất có thể chưa gán người giao, khi DA_XUAT phải có một người giao. Thiết kế giữ aggregation theo các tham chiếu và composition DonHang—ChiTietDonHang.
- ERD có 5 bảng, 4 FK; nhanVienGiaoHangId cho phép null trước xuất. Không giữ unique ghép của giỏ Đề 8; đọc/in tất cả các dòng theo donHangId, mỗi dòng có id riêng.
- XuatKho gán người giao và đổi CHUA_XUAT sang DA_XUAT trong cùng cập nhật có điều kiện; số dòng cập nhật bằng 1 mới là thành công. Sau lưu đọc lại để in. In lỗi cho in lại đơn đã xuất đang chọn, không xuất lại đơn.
- Không tự thêm ngày đặt, số điện thoại đăng ký, tồn kho, lớp nhân viên kho, hóa đơn/chứng từ xuất độc lập hoặc quy trình thanh toán/giao hàng ngoài mô tả.

## Đề 10 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 10.md](<đề 10.md>), [đề 10.vpp](<đề 10.vpp>), ảnh VP trong `de_10_images`. Phạm vi: Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b.
- Hai chức năng QLST: khách hàng đăng ký thành viên; nhân viên quản lý thống kê mặt hàng theo doanh thu và xem các lần giao dịch.
- Dùng nguyên ba diagram/model và ảnh PNG/SVG từ Đề 7: use case đăng ký, thiết kế đăng ký, triển khai. Giữ bốn Class nền KhachHang, KhachHangDAO, DangKyThanhVienView, MatHang sau đối chiếu phạm vi; tạo/xuất sáu hình mới.
- Có 4 thực thể: KhachHang (hoTen, soDienThoai), MatHang (ten), MatHangThongKe kế thừa MatHang (doanhThu), GiaoDichBan (ngayGiaoDich, soLuong, donGia). Không lặp id/ten hoặc bọc matHang trong lớp thống kê.
- Đăng ký giữ phương án trường cá nhân và unique số điện thoại từ Đề 7. KhachHang đứng riêng với nhóm thống kê vì báo cáo này không dùng danh tính người mua.
- Bài chọn một GiaoDichBan là bản ghi bán một mặt hàng, giữ ngày/số lượng/đơn giá đã ghi nhận; giao dịch nhiều loại hàng có thể có nhiều bản ghi theo mặt hàng. Đề chỉ yêu cầu danh sách các lần giao dịch, không mở toàn bộ hóa đơn; mô hình không thêm đầu/chi tiết hóa đơn.
- Doanh thu = SUM(soLuong * donGia) theo mặt hàng và khoảng ngày bao gồm hai đầu. DonGia là giá đã lưu của lần bán; không lấy giá hiện tại hoặc số lần/số lượng thay doanh thu. Dữ liệu báo cáo là các giao dịch bán đã ghi nhận, không coi đơn đặt chưa hoàn tất là doanh thu.
- MatHang chỉ cần tên nhận diện trong báo cáo; không mang moTa, hangSanXuat, thongSoKyThuat, giaBan của Đề 9 sang. NgayGiaoDich trực tiếp dùng để lọc/xem các lần bán nên phải có trong thực thể và ERD.
- Đủ BaoCaoView → ThongKeMatHangView → ThongKeMatHangDAO. DAO trả List<MatHangThongKe> và List<GiaoDichBan>; danh sách giao dịch giữ cùng khoảng ngày và đúng id mặt hàng đang chọn.
- Câu 2 có association GiaoDichBan 0..*—1 MatHang và generalization MatHangThongKe—MatHang. Thiết kế dùng aggregation GiaoDichBan—MatHang, giữ kế thừa. Lớp thống kê có từ danh sách/hình Câu 2 đến các hình thiết kế/gói/VP.
- ERD có 3 bảng, 1 FK; không có bảng/cột doanhThu lưu lặp. Không unique ngày/mặt hàng vì có thể bán nhiều lần trong một ngày. Số lượng dương, đơn giá không âm; tiền dùng BigDecimal/DECIMAL.
- SQL tổng hợp và SQL danh sách chi tiết đã được đối chiếu: hai đầu khoảng ngày, nhiều đơn giá, trùng tên mặt hàng nhưng khác id, doanh thu bằng 0, mặt hàng không có giao dịch và tổng thành tiền danh sách bằng doanh thu báo cáo.

## Đề 11 — bài làm ngày 02/12/2026

- Bản hiện hành: [đề 11.md](<đề 11.md>), [đề 11.vpp](<đề 11.vpp>), ảnh trong `de_11_images`. Phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b.
- Hai chức năng QLST: khách hàng tìm mặt hàng/xem chi tiết; quản lý thống kê nhà cung cấp theo số lượng nhập, xem lần nhập và hóa đơn.
- Đã đối chiếu trang PDF 12: bước menu ghi doanh thu nhưng tên chức năng/Câu 1.a yêu cầu số lượng nhập. Chọn SUM(ChiTietNhap.soLuong), giải thích lệch đề trong bài; không dùng tiền làm chỉ tiêu thống kê.
- Dùng nguyên 3 diagram/model/ảnh PNG+SVG từ Đề 9: use case tìm hàng, lớp thiết kế tìm hàng, triển khai. Giữ nguyên 3 Class MatHang/MatHangDAO/TimMatHangView; 6 hình còn lại xuất mới. Phần thống kê tham khảo cấu trúc Đề 6 và điều chỉnh đúng QLST.
- 5 thực thể: MatHang (ten, moTa, hangSanXuat, thongSoKyThuat, giaBan), NhaCungCap (ten), NhaCungCapThongKe kế thừa NhaCungCap (soLuongNhap), HoaDonNhap (ngayNhap, /tongTien), ChiTietNhap (soLuong, donGia). Năm trường MatHang thực sự dùng trong xem chi tiết; hóa đơn chỉ đọc id/tên mặt hàng và đơn giá nhập của dòng.
- Có BaoCaoView → ThongKeNhaCungCapView; 3 DAO nối các thực thể/kết quả tương ứng. Câu 2 chỉ association + generalization; thiết kế aggregation HD—NCC, CT—MatHang và composition HD—CT. Thống kê kế thừa có trong C2/thiết kế/gói.
- 4 bảng, 3 FK; không bảng thống kê/cột tổng lưu lặp. Không unique ghép hóa đơn/mặt hàng vì đề không yêu cầu gộp dòng; cho phép cùng mặt hàng xuất hiện nhiều dòng/đơn giá.
- Báo cáo giữ khoảng ngày gồm hai đầu; chọn nhà cung cấp lấy đầu hóa đơn không lặp; chọn lần nhập tải toàn bộ dòng hóa đơn theo id. Tổng tiền hóa đơn dùng đơn giá nhập lịch sử, không dùng giá bán hiện tại. Đổi khoảng/người chọn phải xóa dữ liệu con cũ.
- 9 biểu đồ VP, 11 Class, 14 Package. Đã đối chiếu mô hình/ảnh/Markdown, thử SQL với ngày biên, trùng tên khác id, nhiều dòng cùng hàng/giá khác nhau, hóa đơn ngoài khoảng và hóa đơn nhiều mặt hàng.

## Đề 12 — hoàn thành nhóm quản lý siêu thị ngày 02/12/2026

- Người dùng yêu cầu làm tiếp các đề thuộc quản lý siêu thị. Đã rà cả 37 đề: nhóm QLST là Đề 7–12; Đề 7–11 đã có, phần còn lại là Đề 12. Đề 13 bắt đầu nhóm CineMan, không tự chuyển sang làm trong yêu cầu này.
- Bản hiện hành: [đề 12.md](<đề 12.md>), [đề 12.vpp](<đề 12.vpp>), ảnh trong `de_12_images`. Phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b; đã đối chiếu PDF trang 13.
- Hai chức năng: đăng ký thành viên; thống kê khách hàng theo doanh thu và xem các lần giao dịch. Dùng nguyên 3 diagram/model và PNG/SVG từ Đề 10: use case đăng ký, thiết kế đăng ký, triển khai; giữ nguyên 3 Class đăng ký, tạo/xuất 6 hình còn lại.
- 3 thực thể: KhachHang (hoTen, soDienThoai), KhachHangThongKe kế thừa KhachHang (doanhThu), GiaoDichBan (ngayGiaoDich, tongTien). Khóa/tham chiếu chỉ hiện thiết kế/ERD. Thống kê chỉ thêm metric, không lặp hoặc bọc lớp cha.
- Khác Đề 10: một GiaoDichBan là một lần mua hoàn tất của khách hàng, có tổng tiền lịch sử đã ghi nhận. Không dùng lại kiểu một dòng bán một mặt hàng; không mang MatHang, soLuong, donGia hoặc đầu/chi tiết hóa đơn vào báo cáo này. Đề không yêu cầu mở hóa đơn hay dòng hàng.
- Doanh thu = SUM(GiaoDichBan.tongTien) theo khachHangId và khoảng ngày gồm hai đầu. TongTien là tiền của từng lần mua, doanhThu là tổng theo khoảng; không JOIN dòng hàng gây nhân đôi tiền. Chỉ hiện khách hàng có giao dịch, cho phép tổng bằng 0.
- Đủ BaoCaoView → ThongKeKhachHangView → ThongKeKhachHangDAO; DAO nối KhachHangThongKe và GiaoDichBan. Danh sách giao dịch giữ cùng khách hàng/khoảng ngày; tổng các lần bằng doanh thu. Đổi ngày/khách hàng xóa dữ liệu con cũ.
- Câu 2: association GiaoDichBan 0..*—1 KhachHang và generalization thống kê—khách hàng. Thiết kế aggregation GiaoDichBan—KhachHang, giữ kế thừa. Không thêm composition khi không có quan hệ thành phần.
- 9 biểu đồ VP, 8 Class, 11 Package, 2 bảng, 1 FK. Số điện thoại unique như đăng ký nguồn; họ tên không unique. Không unique khách hàng/ngày. Tổng tiền không âm, DECIMAL/BigDecimal; không bảng/cột tổng thống kê lưu lặp.
- Đã kiểm tra mô hình/ảnh/Markdown, tái sử dụng đúng định danh và hash ảnh, SQL với nhiều giao dịch cùng ngày, trùng họ tên khác id, ngày biên, doanh thu bằng 0 và khoảng rỗng.

## Đề 13 — CineMan, ngày 02/12/2026

- Người dùng yêu cầu riêng Đề 13 sau khi hoàn thành nhóm QLST. Bản hiện hành: [đề 13.md](<đề 13.md>), [đề 13.vpp](<đề 13.vpp>), ảnh trong `de_13_images`. Phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b; đối chiếu PDF trang 14.
- Hai chức năng: nhân viên quản lý thêm thông tin phim; khách hàng mua vé trực tuyến. Hai use case/hình thiết kế riêng. QuanLyPhimView chứa trực tiếp phần thêm phim trên cùng giao diện.
- 7 thực thể: Phim (ten, moTa, thoiLuong), SuatChieu (thoiGianBatDau, giaVe), PhongChieu (ten), Ghe (soGhe), KhachHang (maThe), HoaDon (trangThaiThanhToan, /tongTien), Ve (donGia). Các trường phim/nội dung vé/giá là phương án cụ thể hóa, đề không liệt kê chi tiết.
- KhachHang chỉ phục vụ mã thẻ thân thiết tùy chọn, gộp thẻ trong khách hàng; không mang họ tên/số điện thoại đăng ký của đề siêu thị sang. HoaDon—KhachHang có 0..1 ở phía khách hàng. Không có thẻ vẫn mua được, không suy ra giảm giá/điểm vì đề không nêu.
- SuatChieu gắn phim/phòng, Ghe thuộc phòng, Ve gắn suất/ghế. Một vé cho một ghế trong một suất; hóa đơn có 1..* vé. Giờ xem cần cả ngày/giờ (LocalDateTime, TIMESTAMP trong mô hình VP), không DATE thuần.
- Câu 2 chỉ 7 association có bội số; thiết kế 6 aggregation theo tham chiếu và composition HoaDon—Ve. Không tag entity/interface. Mọi DAO nối đúng các thực thể đọc/ghi; lớp biên có thuộc tính/phương thức.
- Thêm dùng PhimDAO.them; mua dùng PhimDAO.layDanhSach, SuatChieuDAO.layTheoPhim/layGheTrong, KhachHangDAO.timTheoMaThe, HoaDonDAO.giuCho/xacNhanDaThanhToan/huyCho/getById. Theo yêu cầu sửa mới, MuaVeView gọi trực tiếp HoaDonDAO để ghi nhận thanh toán; bỏ ThanhToanService và tham chiếu dịch vụ trong View.
- Chốt đơn giá từ suất ở bước giữ chỗ, lưu Ve.donGia; /tongTien = tổng đơn giá vé, không lưu tổng lặp. Trạng thái CHO_THANH_TOAN/DA_THANH_TOAN được dùng trực tiếp khi giữ ghế, xác nhận và in.
- 7 bảng, 7 FK; HoaDon.khachHangId nullable. Unique (suatChieuId,gheId) chống giữ/bán trùng, unique (phongChieuId,soGhe) nhận diện chỗ; cùng ghế được dùng ở suất khác. Kiểm tra ghế thuộc đúng phòng của suất trong nghiệp vụ, FK riêng không đủ.
- Giữ chỗ lưu đầu hóa đơn/vé cùng giao dịch, xung đột rollback toàn bộ. Thất bại/hủy đã xác định: xóa hóa đơn chờ và vé cùng giao dịch để trả ghế. Thanh toán chưa rõ: giữ cùng hóa đơn để đối chiếu; không tự trả ghế hoặc thu tiền lại. In lỗi: in lại hóa đơn đã trả tiền, không tạo mua mới.
- Đã sửa theo yêu cầu mới: 9 hình, 13 Class, 16 Package gồm View/Dao/Model; không còn lớp/gói Service. Cập nhật hình lớp thiết kế mua vé, hình gói, nhãn triển khai và bài Markdown trong đúng file hiện hành. DAO ghi nhận kết quả thanh toán thành công, không coi cập nhật CSDL là thao tác thu tiền. Không thêm tầng/lớp dịch vụ chỉ để bài trông đầy đủ hơn.
- Tái sử dụng diagram/model triển khai của Đề 12, đổi QLST thành CineMan và xuất lại. 8 diagram nghiệp vụ tạo theo đề mới; cả 9 PNG/SVG xuất bằng VP. Không dùng nguyên ảnh QLST cho CineMan.
- API VP của mẫu không nhận chuỗi kiểu datetime; dùng kiểu timestamp được hỗ trợ và kiểm tra cả mô hình/ảnh. Phải kiểm tra log COMPLETE và đủ đầu ra, không chỉ mã thoát tiến trình.
- Đã đối chiếu lớp/thuộc tính, bội số/nullable, quan hệ DAO, gói, ảnh/Markdown và SQL: ghế theo đúng phòng/suất, chỗ chờ/đã bán, không thẻ, in chỉ sau trả tiền, tổng theo giá vé đã chốt; thử unique và rollback giữ chỗ.
- Cập nhật gộp View ngày 09/12/2026: QuanLyPhimView giữ các trường/phương thức của phần thêm/sửa, không tham chiếu View con đã gộp. Hiện có 13 Class/16 Package và 9 diagram.

## Đề 14 — CineMan, ngày 02/12/2026

- Bản hiện hành: [đề 14.md](<đề 14.md>), [đề 14.vpp](<đề 14.vpp>), ảnh `de_14_images`; phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b. Đã đối chiếu PDF trang 15.
- Hai chức năng: khách hàng đăng ký thành viên; nhân viên bán hàng bán vé tại quầy. Hỏi tên/tìm phim là bước bắt buộc trước chọn suất/ghế. Tác nhân bán là Nhân viên bán hàng, không phải khách hàng tự mua online.
- Dùng bản Đề 13 đã bỏ Service làm nền; giữ 5 diagram thực thể/thiết kế bán/thiết kế thực thể/ERD/triển khai, 12 Class nền; sửa 4 hình đầu, dùng nguyên triển khai và PNG/SVG. Tạo 4 diagram mới gồm hai use case, thiết kế đăng ký và gói. 8 hình xuất mới, 1 dùng nguyên.
- 7 thực thể giữ cấu trúc phim–suất–phòng–ghế–vé–hóa đơn–khách. Phim chỉ ten; bỏ moTa/thoiLuong vì không thêm/xem chi tiết phim. KhachHang có hoTen/soDienThoai phục vụ đăng ký và maThe phục vụ tra thẻ khi bán; không thêm dữ liệu nhân viên/tài khoản/ưu đãi.
- Đăng ký dùng họ tên/số điện thoại như phương án tối thiểu từ Đề 12; số điện thoại unique. MaThe unique khi có nhưng nullable lúc chưa xuất thẻ, đăng ký không tự cấp/in thẻ. Nhiều thành viên mới được phép maThe null. HoaDon.khachHangId vẫn nullable, không có thẻ vẫn mua được.
- BanVeView thay MuaVeView, thêm tuKhoa/timPhim, dùng PhimDAO.timTheoTen thay them/layDanhSach; KhachHangDAO có them/timTheoSoDienThoai/timTheoMaThe. Thêm DangKyThanhVienView, bỏ hai View quản lý/thêm phim.
- Thanh toán tại quầy: nhân viên nhận/kiểm tra thanh toán, View gọi thẳng HoaDonDAO.xacNhanDaThanhToan; chỉ in khi đã ghi nhận. Giữ chỗ/gỡ chỗ chờ/giá vé chốt như Đề 13; đã thu tiền nhưng lỗi lưu/in thì dùng cùng hóa đơn, không thu/tạo mới lần nữa. Không thêm Service.
- 13 Class, 16 Package (View/Dao/Model), 9 biểu đồ, 7 bảng/7 FK. Hai cột nullable là maThe ở KhachHang và khachHangId ở HoaDon; các unique suất–ghế và phòng–số ghế được giữ.
- Giữ association Câu 2, aggregation/composition ở thiết kế như Đề 13. DAO nối đúng thực thể; Ve một ghế/một suất, Ghế có vé qua nhiều suất; không gộp ghế/ve.
- Đã kiểm tra hình, member/phạm vi, tái sử dụng IDs, nguồn không đổi; thử truy vấn tìm phim, đúng phòng/suất, vé chờ/đã bán, không thẻ và giữ chỗ/unique/rollback; đăng ký nhiều khách chưa có thẻ, kiểm tra trùng số điện thoại/mã thẻ.

## Đề 15 — CineMan, ngày 02/12/2026

- Bản hiện hành: [đề 15.md](<đề 15.md>), [đề 15.vpp](<đề 15.vpp>), ảnh `de_15_images`; phạm vi tiếp tục Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b, đối chiếu PDF trang 16.
- Hai chức năng: khách hàng tìm/xem chi tiết phim; nhân viên quản lý lên lịch chiếu, có nhánh thêm phim khi chưa có. Hai use case/hình thiết kế riêng; nhánh thêm phim dùng extend có điều kiện.
- Ba thực thể: Phim (ten, moTa, thoiLuong, dangChieu), PhongChieu (ten), SuatChieu (thoiGianBatDau, thoiGianKetThuc). Các trường phim là phương án cụ thể hóa thông tin chi tiết/thêm mới; dangChieu trực tiếp phục vụ chọn phim đang chiếu. Không giữ giaVe, vé/ghế/hóa đơn/khách hàng/nhân viên từ bài trước.
- Khung giờ/ngày ghép thành hai LocalDateTime/TIMESTAMP; không tạo KhungGio riêng. Phim.thoiLuong tính theo phút, phải vừa khung giờ; kiểm tra bắt đầu < kết thúc.
- Câu 2 chỉ hai association SuatChieu 0..*—1 Phim/PhongChieu; thiết kế đổi sang aggregation theo tham chiếu, không có composition. Class thông thường, có thuộc tính/phương thức phù hợp, không entity/interface.
- TimPhimView → ChiTietPhimView, dùng PhimDAO.timTheoTen/getById. Tìm chứa từ khóa, chọn theo id, không tự lọc đang chiếu ở chức năng tìm.
- QuanLyLichView chứa phần nhập lịch, mở ThemPhimView khi cần bổ sung phim; PhimDAO.layDangChieu/them. Phim mới ở nhánh này dangChieu=true, lưu và trả id trước khi tạo lịch; hủy/lỗi lên lịch không tự xóa phim đã lưu.
- PhongChieuDAO.timPhongRanh đọc PhongChieu/SuatChieu; SuatChieuDAO.them đọc/kiểm tra phim/phòng/lịch và lưu suất. Mỗi DAO nối các lớp đọc/ghi tương ứng; không tạo Service.
- Rảnh theo [bắt đầu,kết thúc): xung đột nếu suất cũ bắt đầu < kết thúc mới và kết thúc cũ > bắt đầu mới. Hai suất sát nhau được phép, phòng khác được trùng giờ. Không tự thêm thời gian dọn phòng.
- Khi lưu dùng một giao dịch/kết nối InnoDB: khóa dòng phòng, đọc/khóa phim, kiểm tra lại bằng đọc hiện hành có khóa rồi INSERT/commit. Mọi luồng ghi lịch phải khóa cùng dòng phòng; chỉ kiểm tra trước hoặc unique phòng/giờ bắt đầu không đủ chống chồng giờ.
- 10 Class, 13 Package (View/Dao/Model), 9 diagram, 3 bảng/2 FK. NOT NULL, thời lượng dương, kết thúc > bắt đầu; dangChieu lưu INT có CHECK IN (0,1), Java boolean. Không unique tên hoặc unique khoảng để thay cho kiểm tra xung đột.
- Tái sử dụng 6 Class nền và diagram triển khai từ Đề 13 đã bỏ Service; dùng nguyên ảnh triển khai tương đương Đề 14. 8 hình nghiệp vụ mới xuất VP. Đã kiểm tra scope, DAO, quan hệ, bảng/ảnh, dùng lại định danh/hash và truy vấn với trùng tên, ký tự đặc biệt, lịch sát nhau/chồng nhau, ngày khác/phòng khác và trạng thái phim.
- Cập nhật gộp View ngày 09/12/2026: QuanLyLichView giữ các trường/phương thức của phần thêm/sửa, không tham chiếu View con đã gộp. Hiện có 10 Class/13 Package và 9 diagram.

## Quy tắc DAO sau trao đổi Đề 14

- Không bắt buộc một thực thể tương ứng một DAO. Tách theo trách nhiệm truy cập dữ liệu; DAO có thể đọc/ghi nhiều bảng để tải/lưu một đối tượng chính cùng các chi tiết.
- Chi tiết luôn đi cùng đầu phiếu/đơn có thể xử lý trong DAO của đầu phiếu/đơn, cùng giao dịch khi ghi. Ví dụ PhieuMuonDAO tải ChiTietMuon (Đề 5), HoaDonNhapDAO lưu ChiTietNhap (Đề 7), DonHangDAO lưu ChiTietDonHang (Đề 8), HoaDonDAO lưu các Ve (Đề 13–14).
- Tách DAO khi có tra cứu/thao tác độc lập, như KhachHangDAO.timTheoMaThe phục vụ bước nhập thẻ. Nếu chỉ lấy thông tin khách khi in hóa đơn, HoaDonDAO có thể JOIN để lấy kèm.
- Gộp truy cập dữ liệu không có nghĩa gộp các lớp thực thể; hình thiết kế phải nối DAO với các lớp dữ liệu mà nó thực sự đọc/ghi.
- Đây là hướng áp dụng cho bài tiếp theo; không tự sửa các bản cũ chỉ để đổi cách tách DAO.

## Hoàn thành nhóm CineMan — Đề 16–17, ngày 02/12/2026

- Người dùng yêu cầu làm nốt các đề cùng chủ đề sau Đề 15. Đã rà 37 đề: CineMan là Đề 13–17, còn Đề 16 và 17; Đề 18 chuyển sang RestMan. Không tự làm đề nhà hàng trong yêu cầu này.
- Hai bài giữ phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b; mỗi bài 9 diagram VP, 18 PNG/SVG và Markdown/VPP. Không tạo Word/ZIP.

### Đề 16 — đăng ký và thống kê phim

- Bản hiện hành: [đề 16.md](<đề 16.md>), [đề 16.vpp](<đề 16.vpp>), ảnh de_16_images; đối chiếu PDF trang 17.
- Giữ 3 diagram và 7 Class nền từ Đề 14; dùng nguyên use case đăng ký/triển khai và ảnh, xuất lại thiết kế đăng ký do bỏ maThe/timTheoMaThe. KhachHang = hoTen, soDienThoai, chỉ dùng đăng ký; không nối tới hóa đơn báo cáo.
- Báo cáo đủ Xem báo cáo → thống kê phim → chọn phim xem suất → chọn suất xem hóa đơn. Có BaoCaoView trước ThongKePhimView.
- 8 lớp thực thể gồm KhachHang, Phim (ten), PhimThongKe (doanhThu), SuatChieu (thoiGianBatDau), SuatChieuThongKe (doanhThu), HoaDon (ngayThanhToan, trangThaiThanhToan), HoaDonThongKe (doanhThuTheoSuat), Ve (donGia). Ba lớp thống kê kế thừa đúng lớp gốc, không bảng thống kê.
- Phạm vi ngày chọn theo ngày thanh toán, là phương án bài làm vì đề không ấn định ngày doanh thu. Chỉ DA_THANH_TOAN; cộng Ve.donGia lịch sử. Cùng khoảng [đầu ngày bắt đầu, đầu ngày sau kết thúc) ở cả ba cấp, không lọc thêm ngày chiếu.
- Hóa đơn của một suất hiển thị phần tiền vé thuộc suất đó; không lấy tổng toàn hóa đơn nhiều lần. GROUP BY id hóa đơn để nhiều vé không lặp dòng. Tổng hóa đơn theo suất bằng doanh thu suất, tổng các suất bằng doanh thu phim trên cùng dữ liệu.
- Giữ phim/suất/hóa đơn có vé trả tiền trong khoảng, kể cả đơn giá 0. Trùng tên phim hoặc giờ chiếu không làm gộp id. Đổi khoảng/phim/suất phải xóa dữ liệu con cũ.
- Một ThongKePhimDAO đọc nguồn Phim/SuatChieu/HoaDon/Ve và trả ba lớp kết quả thống kê. Không tạo thêm DAO từng lớp chỉ để tách ba truy vấn cùng báo cáo.
- Câu 2 ba association + ba generalization; thiết kế aggregation SuatChieu—Phim, Ve—SuatChieu; composition HoaDon—Ve, giữ kế thừa. Không tag entity/interface.
- 13 Class/16 Package, 5 bảng/3 FK. NgayThanhToan nullable cho hóa đơn chờ; CHECK trạng thái và ngày tương ứng, donGia không âm; số điện thoại đăng ký unique. Không maThe, phòng/ghế/giá hiện tại/chi tiết phim/nhân viên hay bảng thống kê.

### Đề 17 — tìm phim và thống kê khách hàng

- Bản hiện hành: [đề 17.md](<đề 17.md>), [đề 17.vpp](<đề 17.vpp>), ảnh de_17_images; đối chiếu PDF trang 18.
- Giữ 3 diagram/4 Class tìm phim từ Đề 15; dùng nguyên use case tìm/triển khai và ảnh. Thiết kế tìm xuất lại sau khi Phim chỉ còn ten, moTa, thoiLuong; PhimDAO chỉ timTheoTen/getById, không dangChieu/layDangChieu/them.
- Cách tổ chức báo cáo tham khảo Đề 12, nhưng KhachHang chỉ hoTen; bỏ số điện thoại/mã thẻ vì không đăng ký/tra thẻ trong Đề 17. KhachHangThongKe kế thừa KhachHang, chỉ thêm doanhThu.
- GiaoDichBan = ngayGiaoDich, tongTien và tham chiếu khách hàng ở thiết kế. Một bản ghi là một lần mua hoàn tất của một khách hàng, không phải dòng vé. DoanhThu = SUM(tongTien) trong khoảng ngày gồm hai đầu; không đếm giao dịch hoặc nhân thêm số vé.
- Đề không mở vé/hóa đơn của giao dịch nên không mang Ve/Ghe/SuatChieu/HoaDon vào mô hình. Phim phục vụ tìm/xem chi tiết, độc lập với nhóm báo cáo; không vẽ quan hệ giả giữa hai nhóm. Giao dịch ẩn danh không thuộc tập khách hàng xác định này.
- Có BaoCaoView → ThongKeKhachHangView → ThongKeKhachHangDAO; DAO đọc KhachHang/GiaoDichBan và ánh xạ KhachHangThongKe. Không KhachHangDAO riêng khi không có tra cứu hồ sơ độc lập.
- Câu 2 một association + một generalization; thiết kế aggregation GiaoDichBan—KhachHang, giữ kế thừa; không composition. 10 Class/13 Package, 3 bảng/1 FK, mọi cột NOT NULL, tongTien không âm/thoiLuong dương, không unique tên/khách hàng-ngày; không bảng thống kê.
- Hai bài đã kiểm tra scope, thuộc tính/phương thức, quan hệ/DAO, bội số, kế thừa, bảng/ảnh, tái sử dụng IDs/hash; chạy truy vấn với ngày biên, vé chờ/đã trả, hóa đơn nhiều vé/nhiều suất, tiền 0, trùng tên và các lần mua cùng ngày.

## Đề 18 — bắt đầu RestMan, ngày 03/12/2026

- Sau khi hoàn thành CineMan 13–17, người dùng yêu cầu làm đề tiếp theo. Bản hiện hành: [đề 18.md](<đề 18.md>), [đề 18.vpp](<đề 18.vpp>), ảnh de_18_images; đối chiếu PDF trang 19. Không tự làm cả nhóm nhà hàng trong yêu cầu tiếp một đề này.
- Phạm vi giữ Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b. Hai chức năng: nhân viên quản lý thêm món ăn, khách hàng đặt bàn trực tuyến. Hai use case và hai hình thiết kế riêng; QuanLyMonAnView chứa trực tiếp phần thêm món.
- Ba thực thể: MonAn (ten, moTa, donGia), Ban (soBan), PhieuDatBan (thoiGianDat, hoTen, soDienThoai, trangThai). Các trường món/thông tin cá nhân là phương án cụ thể hóa, không phải đề liệt kê sẵn. Không thêm số chỗ/số người/vị trí, nguyên liệu/combo/gọi món/hóa đơn/đặt cọc/thanh toán.
- Thông tin người đặt lưu trên từng PhieuDatBan; không có bước tra/tạo hồ sơ thành viên nên không thêm KhachHang/KhachHangDAO. Ban và MonAn độc lập trong hai chức năng, không nối giả với nhau.
- Giả thiết bài làm: ngày giờ đặt là mốc của khung giờ có sẵn, không chồng nhau, được chuẩn hóa/kiểm tra khi tìm và lưu. Đề không nêu thời lượng nên không tự thêm số giờ, giờ kết thúc hoặc lớp KhungGio. Unique bàn/ngày giờ chỉ đúng với giả thiết này; nếu nghiệp vụ đổi sang khoảng tùy ý phải bổ sung mô hình/kiểm tra chồng khoảng, không dùng unique này để tuyên bố giải quyết mọi kiểu đặt bàn.
- Phiếu mới CHO_XAC_NHAN: báo thành công là ghi nhận yêu cầu, không tự thay nghiệp vụ nhân viên duyệt phiếu của module khác. Cả CHO_XAC_NHAN/DA_XAC_NHAN đều giữ bàn. Đổi ngày giờ thì bỏ lựa chọn/danh sách bàn cũ. Một phiếu chọn một bàn.
- PhieuDatBanDAO gồm timBanTrong(thoiGian):List<Ban> và datBan(phieu):boolean, đọc/ghi Ban/PhieuDatBan, nối cả hai trên hình. Không tách BanDAO khi tìm trống chỉ là bước con của cùng chức năng; MonAnDAO chỉ them, không thêm CRUD ngoài đề. Không Service.
- Câu 2 một association PhieuDatBan 0..*—1 Ban; thiết kế aggregation theo tham chiếu, không composition/kế thừa. Class thường, có thuộc tính/phương thức, không entity/interface.
- 7 Class/10 Package, 9 diagram, 3 bảng/1 FK. Mọi cột NOT NULL; số bàn unique, đơn giá không âm; trạng thái giới hạn hai giá trị; unique (banId,thoiGianDat) chống hai phiếu cùng khung, kể cả dữ liệu tìm bàn đã cũ. Không unique điện thoại/tên người đặt/tên món.
- Dùng Đề 13 đã sửa làm nền: giữ 3 diagram và 5 Class thích hợp, đổi tên/thành viên. Tái sử dụng triển khai nhưng đổi CineMan → RestMan ở artifact/CSDL/System; cả 9 hình PNG/SVG xuất lại bằng VP.
- Đã kiểm tra scope, DAO, bội số/aggregation, bảng/ảnh và nhãn hệ thống; chạy SQL tìm/lưu bàn với phiếu chờ/đã duyệt, cùng bàn khác khung/ngày, bàn khác cùng khung, dữ liệu tìm cũ/xung đột unique, FK/giá/trạng thái và thông tin người đặt lặp hợp lệ.
- Cập nhật gộp View ngày 09/12/2026: QuanLyMonAnView giữ các trường/phương thức của phần thêm/sửa, không tham chiếu View con đã gộp. Hiện có 7 Class/10 Package và 9 diagram.

## Đề 19 — sửa món ăn và đặt món trực tuyến, ngày 03/12/2026

- Bản hiện hành: [đề 19.md](<đề 19.md>), [đề 19.vpp](<đề 19.vpp>), ảnh `de_19_images`; đối chiếu PDF trang 20. Phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b. Chỉ làm một đề tiếp theo.
- Dùng Đề 18 làm nền, giữ 3 diagram IDs (hai use case, triển khai) và 8 Class IDs sau khi đổi tên/thành viên; thêm 3 Class. Hai use case sửa/đặt món và sáu hình khác xuất lại bằng VP. Chỉ triển khai giữ nguyên mô hình/PNG/SVG vì cùng RestMan.
- Năm thực thể: MonAn (ten,moTa,donGia,theLoai), Ban (soBan), PhieuDatBan (thoiGianDat,hoTen,soDienThoai), PhieuDatMon (trangThai), ChiTietDatMon (soLuong). Id/tham chiếu/danh sách ở thiết kế. Thể loại dạng String trực tiếp dùng để tìm; không thêm lớp quản lý thể loại.
- Tìm phiếu đặt bàn có sẵn theo họ tên/điện thoại, hiển thị số bàn/ngày giờ/liên hệ, chọn theo PhieuDatBan.id; không chọn chỉ theo tên hoặc Ban.id. Không làm tìm bàn trống/tạo phiếu đặt bàn, không mang trạng thái/unique khung giờ của Đề 18 vào phạm vi này; không tự bắt buộc phiếu đã duyệt hoặc đặt thời hạn đặt món.
- Một PhieuDatMon gom ít nhất một ChiTietDatMon trong một lần xác nhận. Gộp số lượng khi chọn trùng MonAn.id trong nháp; unique (phieuDatMonId,monAnId). Một PhieuDatBan có thể có nhiều yêu cầu món, không unique phieuDatBanId trên PhieuDatMon. Phiếu mới CHO_XAC_NHAN, nhân viên duyệt ở module khác.
- Không giá chốt/tổng tiền/ngày thanh toán trong phiếu món/chi tiết, không KhachHang/KhachHangDAO, nguyên liệu/combo/hóa đơn/Service. Đơn giá món phục vụ sửa/hiển thị thông tin món, chưa thực hiện thu tiền.
- QuanLyMonAnView gộp phần tìm/chọn/sửa món tại chỗ; DatMonView giữ phiếu bàn chọn, món chọn, số lượng và phiếu nháp. Đổi phiếu bàn phải xác nhận bỏ nháp cũ; sau commit khóa/reset lần gửi hiện tại. Tìm tên sửa chỉ theo tên; tìm món đặt theo tên hoặc thể loại. Cập nhật đúng id đã chọn, dữ liệu không đổi của id còn tồn tại vẫn hợp lệ.
- Ba DAO: MonAnDAO (timTheoTen,timTheoTenHoacTheLoai,getById,capNhat); PhieuDatBanDAO (timTheoNguoiDat, đọc cả PhieuDatBan/Ban); PhieuDatMonDAO (luu, chỉ ghi đầu phiếu và chi tiết trong một giao dịch, nối tới PhieuDatMon/ChiTietDatMon; nhận các id tham chiếu đã chọn, FK kiểm tra tồn tại). Không tách BanDAO/ChiTietDatMonDAO khi chưa có thao tác độc lập.
- Câu 2 bốn association: PhieuDatBan 0..*—1 Ban; PhieuDatMon 0..*—1 PhieuDatBan; PhieuDatMon 1—1..* ChiTietDatMon; ChiTietDatMon 0..*—1 MonAn. Thiết kế ba aggregation theo tham chiếu và composition đầu phiếu—chi tiết; Class thường có thuộc tính/phương thức.
- 10 Class/13 Package, 9 diagram, 5 bảng/4 FK. Mọi cột NOT NULL; số bàn unique, giá không âm/số lượng dương, trạng thái phiếu món CHO_XAC_NHAN/DA_XAC_NHAN. Không unique tên/điện thoại. Danh sách không rỗng phải kiểm tra trước lưu; lỗi một dòng rollback cả phiếu, commit xong mới báo thành công/gán id.
- Khi tạo FK đầu phiếu–chi tiết bằng API VP, đặt bội số 1..* ngay ở quan hệ được tạo và kiểm tra giá trị đã lưu trong VPP/ảnh; không dùng phép so sánh đối tượng Java == để tìm lại các model element từ API. Tiện ích Python tránh tên trùng thư viện chuẩn như inspect.py, để không làm hỏng bước kiểm tra ảnh.
- Cập nhật gộp View ngày 09/12/2026: QuanLyMonAnView giữ các trường/phương thức của phần thêm/sửa, không tham chiếu View con đã gộp. Hiện có 10 Class/13 Package và 9 diagram.

## Phân công DAO — điều chỉnh theo người dùng ngày 03/12/2026

- DAO tập trung vào trách nhiệm dữ liệu đã giao; không lặp tìm/đọc/cập nhật món trong PhieuDatMonDAO khi đã có MonAnDAO.
- Đề 19 bỏ hai association PhieuDatMonDAO → MonAn và PhieuDatMonDAO → PhieuDatBan. DAO phiếu chỉ lưu PhieuDatMon/ChiTietDatMon, lấy id từ đối tượng đã chọn; FK kiểm tra tham chiếu trong giao dịch. Không đổi quan hệ giữa các thực thể/ERD.
- Không suy diễn mọi FK hoặc tham chiếu trong Model thành một đường nối trực tiếp từ DAO. Chỉ vẽ liên hệ trực tiếp thể hiện trách nhiệm thực sự, tránh vẽ dư và chồng chéo truy vấn.
- Không áp đặt cứng một DAO chỉ được dùng một Class: DAO đầu phiếu có thể quản lý cả chi tiết; DAO tra phiếu có thể đọc số bàn nếu chưa có DAO bàn độc lập. Khi một chức năng cần dữ liệu đã có DAO chuyên trách, View dùng DAO đó; DAO lưu phiếu không tự làm lại chức năng tra cứu.
- Áp dụng ngay cho Đề 20: MonAnDAO tìm/đọc món; HoaDonDAO đọc hóa đơn/chi tiết và ghi nhận đã nhận tiền, không truy vấn lại thông tin MonAn. ThanhToanView dùng MonAnDAO để lấy tên món của các id trên chi tiết.

## Đề 20 — tìm món ăn và nhận thanh toán tại bàn, ngày 03/12/2026

- Bản hiện hành: [đề 20.md](<đề 20.md>), [đề 20.vpp](<đề 20.vpp>), ảnh `de_20_images`; đối chiếu bản trích gốc/PDF trang 21. Phạm vi Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b.
- Dùng Đề 19 đã sửa DAO làm nền, giữ 3 diagram IDs và 10 Class IDs phù hợp rồi đổi tên/thành viên; chỉ triển khai giữ nguyên ảnh/mô hình. Tám hình nội dung đổi xuất lại bằng VP. Không mang sửa món/tìm theo thể loại/đặt món sang luồng Đề 20.
- Năm thực thể: MonAn (ten,moTa,donGia,theLoai) cho tìm/xem chi tiết; Ban (soBan); PhieuDatBan (thoiGianDat,hoTen); HoaDon (trangThaiThanhToan,/tongTien); ChiTietHoaDon (soLuong,donGia,/thanhTien). Bỏ điện thoại của Đề 19 vì tìm bàn chỉ theo tên; không ngày thanh toán/thành viên/nhân viên/nguyên liệu/combo/Service.
- Hóa đơn và món đã gọi có sẵn, danh sách đã chốt trước xác nhận. Bài chọn tối đa một hóa đơn cho một phiếu đặt bàn/lần phục vụ: HoaDon 0..1—1 PhieuDatBan, unique phieuDatBanId. Không tạo hóa đơn mới khi chọn bàn hoặc in lại. Tên trùng/nhiều lần đặt phân biệt bằng PhieuDatBan.id, số bàn, ngày giờ.
- ChiTietHoaDon.donGia là giá đã lưu của dòng gọi món; không tính theo MonAn.donGia hiện tại. ThanhTien=soLuong*donGia, tongTien=sum toàn bộ dòng, đều suy dẫn không cột lưu lặp. Không unique (hoaDonId,monAnId), không GROUP BY món làm mất dòng/đơn giá khác nhau.
- DAO phân công theo điều chỉnh mới: MonAnDAO timTheoTen/getById; PhieuDatBanDAO timTheoTen đọc phiếu kèm Ban; HoaDonDAO getTheoPhieuDatBan đọc đầu hóa đơn/chi tiết và xacNhanDaNhanTien cập nhật hóa đơn. HoaDonDAO chỉ nối HoaDon/ChiTietHoaDon, không truy vấn MonAn hoặc PhieuDatBan. ThanhToanView dùng MonAnDAO lấy tên từ monAnId trên chi tiết.
- Hai View TimMonAnView/ThanhToanView có thuộc tính và phương thức phù hợp. Đổi phiếu bàn xóa hóa đơn/cờ xác nhận/in cũ. Xác nhận nội dung → in giao khách → nhận tiền thực tế → ghi DA_THANH_TOAN; không đánh dấu đã trả khi mới xác nhận/in. In lỗi cho in lại đúng hóa đơn; lỗi ghi sau nhận tiền không yêu cầu trả lần nữa.
- XacNhanDaNhanTien UPDATE theo id và CHUA_THANH_TOAN, một dòng/commit mới thành công; gọi lặp đọc lại trạng thái, không ghi nhận một lần thu mới. Không tách ChiTietHoaDonDAO/BanDAO nếu chưa có thao tác độc lập.
- Câu 2 bốn association có bội số; thiết kế aggregation PhieuDatBan—Ban, HoaDon—PhieuDatBan, ChiTietHoaDon—MonAn; composition HoaDon—ChiTietHoaDon 1—1..*. Class thường, không tag entity/interface. 10 Class/13 Package, 9 diagram, 5 bảng/4 FK; mọi cột NOT NULL, số lượng dương/giá không âm/trạng thái hợp lệ.
- Khi tái sử dụng tác nhân, nếu tên đích đang được một Actor khác dùng thì đổi qua tên tạm duy nhất rồi đặt tên cuối trong lượt riêng; kiểm tra tên tác nhân trong cả mô hình VPP và ảnh xuất. Đề 20 tìm món là Khách hàng, nhận thanh toán là Nhân viên bán hàng.

## Hoàn thành nhóm RestMan — Đề 21–25, ngày 03/12/2026

- Người dùng yêu cầu làm hết các đề cùng chủ đề sau Đề 20. Đã đối chiếu bộ 37 đề: RestMan là Đề 18–25; lần này hoàn thành 21–25, Đề 26 chuyển sang GaraMan. Yêu cầu mới này mở rộng phạm vi một đề của các lần trước.
- Mỗi bài giữ Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b: hai use case riêng, hai hình lớp thiết kế theo chức năng, hình thực thể, thiết kế thực thể, ERD, gói, triển khai. Tổng 9 diagram, 18 PNG/SVG native VP, một Markdown và một VPP chỉnh sửa được; không Word/ZIP.
- Dùng Đề 20 đã sửa DAO làm nền; giữ 4 diagram IDs phù hợp, đổi nội dung use case thứ hai. Dùng nguyên ảnh tìm món/thiết kế tìm/triển khai khi tương đương; riêng Đề 22 xuất lại thiết kế tìm vì MonAnDAO thêm tìm theo tên hoặc thể loại. Mỗi bài xét lại thuộc tính/phương thức/ràng buộc, không sửa các bài 18–20.
- MonAn phục vụ tìm/xem chi tiết có ten, moTa, donGia, theLoai; đây là phương án cụ thể hóa thông tin chi tiết, không phải danh sách trường được đề liệt kê. Id/tham chiếu chỉ ở thiết kế/ERD; Câu 2 dùng association và kế thừa khi có. Thiết kế dùng aggregation/composition theo quy ước; View/DAO/Model đều Class thường có thuộc tính/phương thức phù hợp, không Service.

### Đề 21 — nhập nguyên liệu

- Bản hiện hành: [đề 21.md](<đề 21.md>), [đề 21.vpp](<đề 21.vpp>), `de_21_images`.
- Năm thực thể: MonAn độc lập với NhaCungCap (ten), NguyenLieu (ten), HoaDonNhap (trangThaiThanhToan,/tongTien), ChiTietNhap (soLuong,donGia,/thanhTien). Không ngày nhập/tồn kho/công thức/nhân viên/khách hàng trong module này.
- Đề ghi nhập số lượng nhưng kết thúc bằng in hóa đơn/thanh toán; bài chọn thêm đơn giá theo từng dòng do nhà cung cấp báo để xác định tiền, ghi rõ là phần cụ thể hóa. Lượng lẻ DECIMAL(12,3), giá DECIMAL(12,2); không đặt giá chung trên NguyenLieu.
- Đủ hai nhánh tìm/thêm nhà cung cấp và nguyên liệu: NhaCungCapDAO, NguyenLieuDAO chuyên trách; HoaDonNhapDAO chỉ lưu đầu/chi tiết và xác nhận trả tiền, nhận id đã chọn, FK kiểm tra tồn tại. Không nối DAO hóa đơn tới các danh mục chỉ vì có FK.
- Lưu đầu/ít nhất một dòng nguyên tử, CHUA_THANH_TOAN; in lại cùng id; thực trả tiền rồi mới ghi DA_THANH_TOAN, cập nhật có điều kiện. Cho nhiều dòng cùng nguyên liệu/giá khác nhau, không unique cặp hóa đơn–nguyên liệu. 13 Class/16 Package, 5 bảng/3 FK.

### Đề 22 — lên menu combo

- Bản hiện hành: [đề 22.md](<đề 22.md>), [đề 22.vpp](<đề 22.vpp>), `de_22_images`.
- Hai thực thể chính MonAn, Combo và lớp liên kết ComboMon (Association Class) theo cập nhật 09/12/2026. Đề chỉ chọn các món tạo combo nên không tự thêm tên/giá combo hoặc số lượng mỗi món; Combo không có thuộc tính nghiệp vụ riêng ở Câu 2, thiết kế có id/danhSachMon/phương thức cần dùng.
- QuanLyComboView gộp phần thêm combo/chọn món tại chỗ; MonAnDAO tìm theo tên hoặc thể loại; ComboDAO chỉ lưu Combo/ComboMon bằng các id món đã chọn, nối hai Class này, không truy vấn lại món.
- Một combo chứa ít nhất một món; một món thuộc 0..* combo, association kèm Association Class ở cả phân tích/thiết kế. ERD có bảng nối kỹ thuật ComboMon với PK ghép (comboId,monAnId), ComboMon được thể hiện là lớp liên kết, không tự thêm thuộc tính nghiệp vụ riêng; thiết kế có combo/monAn và getter/setter, Combo giữ List<ComboMon>. Chống lặp món trong nháp; lỗi một dòng rollback cả combo; FK không tự bảo đảm combo có món. 7 Class/10 Package, 3 bảng/2 FK.
- Cập nhật gộp View ngày 09/12/2026: QuanLyComboView giữ các trường/phương thức của phần thêm/sửa, không tham chiếu View con đã gộp. Hiện có 7 Class/10 Package và 9 diagram.

### Đề 23 — thống kê món ăn theo doanh thu

- Bản hiện hành: [đề 23.md](<đề 23.md>), [đề 23.vpp](<đề 23.vpp>), `de_23_images`.
- Bốn thực thể: MonAn, MonAnThongKe kế thừa MonAn chỉ thêm doanhThu; HoaDon (ngayThanhToan,trangThaiThanhToan,/tongTien), ChiTietHoaDon (soLuong,donGia,/thanhTien). Không phiếu đặt bàn/bàn/khách hàng.
- SUM số lượng × đơn giá lịch sử của từng dòng đã thanh toán, lọc ngày thanh toán. Một lần gọi được cụ thể hóa là một ChiTietHoaDon; không gộp mất các dòng cùng món/khác giá. Mở hóa đơn phải tải toàn bộ dòng, kể cả món khác; tổng hóa đơn có thể khác phần doanh thu của món đang chọn.
- BaoCaoView → ThongKeMonAnView → ChiTietHoaDonView. Một ThongKeMonAnDAO phụ trách tổng hợp/danh sách lần gọi/đọc hóa đơn; tên/thông tin món lấy qua MonAnDAO, không lặp truy vấn MonAn ở DAO báo cáo. 10 Class/13 Package, 3 bảng/2 FK.

### Đề 24 — thống kê khách hàng theo doanh thu

- Bản hiện hành: [đề 24.md](<đề 24.md>), [đề 24.vpp](<đề 24.vpp>), `de_24_images`.
- Năm thực thể: MonAn, KhachHang (hoTen), KhachHangThongKe kế thừa KhachHang chỉ thêm doanhThu, HoaDon (ngayThanhToan,trangThaiThanhToan,/tongTien), ChiTietHoaDon (soLuong,donGia,/thanhTien). Không thông tin đăng ký/thẻ/điện thoại/bàn.
- Một lần khách gọi được cụ thể hóa bằng một hóa đơn. Chỉ tập hóa đơn gắn khách hàng xác định; tổng chi tiết đã thanh toán theo khoảng ngày. Danh sách lấy đầu hóa đơn để tránh lặp do JOIN nhiều dòng; DAO tải đủ chi tiết khi tính /tongTien và mở hóa đơn.
- Có BaoCaoView, View thống kê và View chi tiết. ThongKeKhachHangDAO đọc khách hàng/hóa đơn/chi tiết và trả thống kê; MonAnDAO cung cấp nhãn món khi xem hóa đơn. Không tạo thêm KhachHangDAO/HoaDonDAO khi không có trách nhiệm tra cứu độc lập. 11 Class/14 Package, 4 bảng/3 FK.

### Đề 25 — thống kê nhà cung cấp theo lượng nhập

- Bản hiện hành: [đề 25.md](<đề 25.md>), [đề 25.vpp](<đề 25.vpp>), `de_25_images`.
- Sáu thực thể: MonAn phục vụ tìm riêng; NhaCungCap (ten), NhaCungCapThongKe kế thừa NhaCungCap chỉ thêm soLuongNhap; NguyenLieu (ten), HoaDonNhap (ngayNhap,/tongTien), ChiTietNhap (soLuong,donGia,/thanhTien).
- SUM soLuong DECIMAL(12,3), không đếm hóa đơn/dòng hay cộng tiền. Lọc ngayNhap; danh sách các lần nhập là các đầu hóa đơn duy nhất; mở hóa đơn đọc đủ dòng và tên nguyên liệu. Giữ dòng cùng nguyên liệu khác giá, không unique cặp.
- Ghi rõ giả thiết lượng được chuẩn hóa về cùng một đơn vị báo cáo; không cộng trực tiếp kg/lít hoặc tự dựng hệ thống quy đổi ngoài đề. Không trạng thái thanh toán vì thống kê lượng nhập không dùng.
- Một ThongKeNhaCungCapDAO đọc nhà cung cấp/đầu nhập/chi tiết/nguyên liệu và trả thống kê; không có DAO danh mục độc lập bị chồng chéo. Có BaoCaoView trước View thống kê. 12 Class/15 Package, 5 bảng/3 FK.

### Kiểm tra chung và bố cục

- Đề 23–25 dùng khoảng [đầu ngày bắt đầu, đầu ngày sau kết thúc); giữ đối tượng có phát sinh kể cả giá/chỉ tiêu bằng 0, tách đối tượng trùng tên theo id. Đề 23–24 chỉ DA_THANH_TOAN, ngày thanh toán nullable ở hóa đơn chờ và CHECK thống nhất ngày/trạng thái. Không bảng thống kê/cột tổng suy dẫn lưu lặp.
- Đã kiểm tra mô hình native: số diagram/Class/Package/bảng/FK, thuộc tính/phương thức, kế thừa, trách nhiệm DAO, bội số, hình ảnh và IDs/hash tái sử dụng. Đã chạy 32 truy vấn SQL trong Markdown bằng fixture SQLite với ngày biên, tên trùng/ký tự đặc biệt, trạng thái, giá lịch sử/dòng lặp, lượng lẻ, FK, rollback và bảng nối. Đây không phải kiểm thử ứng dụng Java/JDBC/MySQL hoàn chỉnh.
- Khi bố trí lại hình, không cho đường nối xuyên Class/bảng trung gian. Đường DAO–Model đi trong khoảng trống giữa các cột; các FK cùng vào một bảng phải có điểm neo khác nhau, để không chồng đoạn cuối hoặc che ký hiệu 1..*/0..*. Rà cả ảnh VP cuối và dữ liệu VPP; đổi tọa độ không đổi quan hệ/bội số.

## Đề 26 — bắt đầu GaraMan, ngày 03/12/2026

- Người dùng yêu cầu làm tiếp **một đề** sau nhóm RestMan 18–25. Bản hiện hành: [đề 26.md](<đề 26.md>), [đề 26.vpp](<đề 26.vpp>), ảnh `de_26_images`; đối chiếu bản gốc/PDF trang 27. Không tự làm cả nhóm GaraMan trong yêu cầu này.
- Phạm vi giữ Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b. Đề đặt tên tìm dịch vụ nhưng luồng nêu rõ dịch vụ/phụ tùng; làm đủ cả hai trong một use case tìm, use case còn lại là nhập phụ tùng. Tìm trả hai nhóm; chọn theo loại + id vì hai bảng có thể trùng id.
- Dùng Đề 21 làm nền, giữ 13 Class IDs sau đổi tên/thành viên và 4 diagram IDs phù hợp. Cả 9 hình xuất lại bằng VP vì đổi GaraMan/dữ liệu/chức năng; không giữ ảnh có nhãn RestMan. Có Markdown/VPP và 18 PNG/SVG; không Word/ZIP.
- Năm thực thể: DichVu (ten,moTa,donGia); PhuTung (ten,moTa,giaBan); NhaCungCap (ten); HoaDonNhap (trangThaiThanhToan,/tongTien); ChiTietNhap (soLuong:int,donGia,/thanhTien). Ba trường chi tiết dịch vụ/phụ tùng là phương án cụ thể hóa vì đề không liệt kê; giá bán dùng xem chi tiết và nhập khi thêm phụ tùng mới, khác giá nhập của từng dòng.
- PhuTung là cùng một Class/bảng dùng cho cả tìm kiếm và nhập; không tạo lớp/bảng danh mục riêng ở mỗi module. DichVu không liên quan nghiệp vụ tới hóa đơn nhập. Không thêm tồn kho/ngày nhập/xe/lịch hẹn/khách hàng/nhân viên kỹ thuật/hãng/Service ngoài hai chức năng.
- Số lượng được chọn theo chiếc, nguyên dương; giá dịch vụ/giá bán/giá nhập BigDecimal/DECIMAL(12,2), không âm. Nhiều dòng cùng phụ tùng khác giá nhập được phép, không unique cặp hóa đơn–phụ tùng. Tổng từ giá nhập lịch sử, không dùng/cập nhật giaBan khi nhập đơn giá của dòng.
- DichVuDAO timTheoTen/getById; PhuTungDAO timTheoTen/getById/them dùng chung hai chức năng; NhaCungCapDAO timTheoTen/them. HoaDonNhapDAO chỉ lưu đầu/chi tiết và xacNhanDaThanhToan, không tra lại danh mục thay DAO chuyên trách; không nối tới PhuTung/NhaCungCap chỉ vì FK.
- TimDichVuPhuTungView gọi hai DAO và đọc đúng loại đã chọn. NhapPhuTungView giữ nháp, mở đủ ThemNhaCungCapView/ThemPhuTungView; hai View thêm trả đối tượng có id. Thêm phụ tùng nhập cả tên/mô tả/giá bán vì dùng chung danh mục tìm kiếm. Lớp biên/DAO/Model có thuộc tính và phương thức, Class thường không tag entity/interface.
- Lưu đầu và ít nhất một dòng nguyên tử, CHUA_THANH_TOAN; lỗi rollback, commit mới gán id/báo thành công. In lại cùng id; thực trả tiền rồi mới cập nhật DA_THANH_TOAN có điều kiện; lỗi ghi sau chi tiền không trả lại lần nữa. Thêm danh mục là thao tác riêng, không tự xóa khi hủy nháp hóa đơn.
- Câu 2 ba association có bội số: HoaDonNhap 0..*—1 NhaCungCap; HoaDonNhap 1—1..* ChiTietNhap; ChiTietNhap 0..*—1 PhuTung. Thiết kế aggregation HD—NCC, CT—PhuTung và composition HD—CT. Id/tham chiếu chỉ thiết kế/ERD; suy dẫn không lưu thành cột.
- 13 Class/16 Package, 9 diagram, 5 bảng/3 FK; NOT NULL, không unique tên. Client Web Browser → HTTP/HTTPS → J2EE Container/Tomcat (GaraMan.war, JSP/Servlet, DAO/Model) → JDBC → MySQL/GaraMan; không JVM/JAR ở Client.
- Đã kiểm tra thuộc tính/phương thức, bội số/DAO, khóa/ràng buộc, IDs tái sử dụng, đủ 18 ảnh và liên kết Markdown; kiểm tra số hình Class theo từng diagram để bắt bản vẽ lặp, chồng hình, đường nối xuyên hình/tọa độ âm. Đã chạy 10 SQL minh họa bằng fixture SQLite: hai loại cùng id, một nhóm rỗng, trùng tên/ký tự LIKE, thêm rồi đọc, giá lịch sử/dòng lặp, rollback/FK/lượng/giá và thanh toán lặp. Không tuyên bố đã chạy Java/JDBC/MySQL hoàn chỉnh.
- Khi giữ diagram ID nhưng thay bố cục, không mặc định removeDiagramElement xóa hẳn view. Với hình Class không lồng gói, xóa connector view trước rồi shape view bằng deleteViewOnly; kiểm tra diagram rỗng trước khi dựng lại và đối chiếu số shape/ảnh cuối. Không áp dụng thao tác xóa riêng lẻ này cho Package lồng nhau ở chế độ headless.

## Hoàn thành nhóm GaraMan — Đề 27–31, ngày 04/12/2026

- Người dùng yêu cầu làm các đề còn lại cùng chủ đề sau Đề 26. Đã rà bộ 37 đề: GaraMan là Đề 26–31; lần này hoàn thành 27–31, không chuyển sang chủ đề Đề 32. Yêu cầu mới mở rộng phạm vi một đề đã ghi ở mục Đề 26.
- Mỗi bài giữ Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b: 9 diagram VP, 18 PNG/SVG, Markdown/VPP chỉnh sửa được; không Word/ZIP. Hai use case và hai hình lớp thiết kế chức năng riêng, có cả thiết kế thực thể, ERD, gói và triển khai. Các phần tử con trong gói vẫn là Package chứa Class.
- Tái sử dụng theo chuỗi: 27/28 lấy 26 làm nền; 29/31 lấy phần đặt lịch của 27; 30 lấy phần tìm của 28 đã bỏ thao tác thêm. Giữ 4 diagram IDs phù hợp ở mỗi bài, Class nguồn còn dùng sau đổi tên/xét lại thành viên. Dùng nguyên mô hình/PNG/SVG tương đương: 27 dùng triển khai; 28 dùng use case tìm và triển khai; 29–31 dùng use case/chức năng thiết kế đầu và triển khai. Các hình thay đổi xuất native VP; không sửa bài 26.

### Đề 27 — đặt lịch và nhận xe vào sửa

- Bản hiện hành: [đề 27.md](<đề 27.md>), [đề 27.vpp](<đề 27.vpp>), `de_27_images`. Sáu thực thể chính: LichHen (ngayGio,hoTen,soDienThoai), KhachHang (hoTen,soDienThoai), DichVu (ten), PhuTung (ten), NhanVienKyThuat (hoTen), PhieuTiepNhan (không thuộc tính nghiệp vụ riêng; thiết kế có id/tham chiếu/hai danh sách).
- Thông tin cá nhân họ tên/điện thoại là phương án cụ thể hóa. LichHen lưu thông tin liên hệ từng lần hẹn; luồng đặt lịch không tạo hồ sơ KhachHang và luồng nhận xe không tra lịch hẹn, nên không tự thêm FK giữa hai nhóm. Không unique ngày giờ hẹn vì đề không giới hạn suất phục vụ; không tự thêm trạng thái duyệt/thời lượng/lịch rảnh.
- Nhận xe: tìm/thêm khách, lặp tìm/chọn dịch vụ/phụ tùng theo tên, chọn một nhân viên kỹ thuật cho phiếu rồi lưu. Không thêm biển số/xe/giá/số lượng/ngày nhận vì luồng không nhập chúng; không diễn giải đây là hồ sơ xe đầy đủ. Tên trùng chọn theo id; dịch vụ/phụ tùng tách loại + id.
- Hai nhóm lựa chọn mỗi nhóm 0..*, tổng phải >= 1. Chọn lại cùng loại/id không lặp; không bắt buộc có cả hai nhóm. Bổ sung hai lớp liên kết PhieuDichVu/PhieuPhuTung bằng Association Class theo yêu cầu 05/12/2026, kể cả khi chưa có thuộc tính nghiệp vụ riêng. Câu 2 hiện tên lớp, thiết kế giữ hai tham chiếu; hai bảng nối có PK ghép + hai FK.
- KhachHangDAO, DichVuDAO, PhuTungDAO, NhanVienKyThuatDAO tra dữ liệu chuyên trách. PhieuTiepNhanDAO chỉ lưu đầu/hai bảng nối trong một transaction, nối PhieuTiepNhan/PhieuDichVu/PhieuPhuTung, không tra lại danh mục. FK/PK lỗi rollback toàn bộ. Có ThemKhachHangView trả khách có id; không Service.
- Câu 2 bốn association và hai nét đứt Association Class; thiết kế giữ hai aggregation tới khách/nhân viên kỹ thuật, hai association nhiều–nhiều với lớp liên kết. Không composition/kế thừa. Tám lớp ở phần thực thể gồm sáu lớp chính/hai lớp liên kết; 17 Class/20 Package, 8 bảng/6 FK.

### Đề 28 — tìm dịch vụ/phụ tùng và nhận thanh toán

- Bản hiện hành: [đề 28.md](<đề 28.md>), [đề 28.vpp](<đề 28.vpp>), `de_28_images`. Sáu thực thể: DichVu (ten,moTa,donGia), PhuTung (ten,moTa,giaBan), KhachHang (hoTen), HoaDon (trangThaiThanhToan,/tongTien), ChiTietDichVu (donGia), ChiTietPhuTung (soLuong:int,donGia,/thanhTien).
- Hai nhóm dòng hóa đơn tách rõ: dịch vụ tính đơn giá cho một lần dùng, phụ tùng tính số lượng × đơn giá. Mỗi nhóm 0..*, tổng ít nhất một dòng. Giá dòng là giá lịch sử; bổ sung trước xác nhận lấy giá hiện tại qua DAO chuyên trách và sao chép vào dòng mới, không định giá lại dòng cũ. Cho phép dòng cùng đối tượng/khác giá, không unique cặp.
- Một khách nhiều hóa đơn: tìm theo tên/chọn id khách, lấy danh sách hóa đơn chưa nhận tiền rồi chọn id hóa đơn. KhachHang chỉ họ tên, không điện thoại/xe/phiếu tiếp nhận/kỹ thuật/lịch hẹn trong module thu tiền.
- Trạng thái dùng trực tiếp: CHUA_THANH_TOAN còn được bổ sung; chotHoaDon khóa đầu, đọc đủ hai nhóm, kiểm tra không rỗng, cập nhật CHO_NHAN_TIEN và trả bản đã chốt sau commit để in. DA_THANH_TOAN chỉ sau thực nhận tiền. CHO_NHAN_TIEN chưa phải đã thanh toán; nội dung đã chốt không được bổ sung từ màn hình khác.
- Mọi luồng bổ sung/chốt khóa cùng đầu hóa đơn bằng SELECT ... FOR UPDATE trong một transaction InnoDB, đọc trạng thái hiện hành. Lỗi một dòng rollback phần bổ sung; chốt/in lại dùng cùng id; cập nhật nhận tiền có điều kiện từ CHO_NHAN_TIEN, gọi lặp đối chiếu trạng thái, không thu tiền lại sau lỗi ghi. Không tạo hóa đơn mới ở module này.
- HoaDonDAO quản lý đầu/hai nhóm dòng/chốt/ghi nhận, không tra lại khách hoặc danh mục; View dùng KhachHangDAO, DichVuDAO, PhuTungDAO. Không DAO chi tiết hoặc Service. Hai composition HD–chi tiết, ba aggregation theo tham chiếu; Câu 2 association. 12 Class/15 Package, 6 bảng/5 FK. Không ngày thanh toán vì đề không lọc ngày.

### Đề 29 — đặt lịch và thống kê dịch vụ/phụ tùng theo doanh thu

- Bản hiện hành: [đề 29.md](<đề 29.md>), [đề 29.vpp](<đề 29.vpp>), `de_29_images`. Tám thực thể: LichHen; DichVu/PhuTung chỉ ten; DichVuThongKe/PhuTungThongKe kế thừa lớp tương ứng, chỉ thêm doanhThu; HoaDon (ngayThanhToan,trangThaiThanhToan,/tongTien); hai loại chi tiết như Đề 28, có tham chiếu ngược hóa đơn để mở lần dùng.
- Doanh thu dịch vụ SUM(donGia dòng), phụ tùng SUM(soLuong*donGia); một lần dùng là một dòng chi tiết đúng loại. Hai nhóm riêng theo loại + id, không gộp id/tên giống nhau. Dùng giá lịch sử, không giá hiện tại, không đếm lượt thay tiền.
- Chọn ngày thanh toán làm mốc vì đề chưa ấn định. Chỉ DA_THANH_TOAN trong [đầu ngày bắt đầu, đầu ngày sau kết thúc), giữ đối tượng phát sinh giá 0; thống kê và các lần dùng giữ cùng phạm vi. Chọn lần dùng mở toàn bộ hai nhóm trên hóa đơn, không lọc còn đối tượng đang thống kê.
- BaoCaoView → ThongKeDichVuPhuTungView → ChiTietHoaDonView. Một DAO báo cáo đọc tên danh mục/hóa đơn/các dòng và trả hai lớp thống kê; không DAO danh mục độc lập để chồng chéo. Không bảng/cột thống kê lưu riêng. 14 Class/17 Package, 6 bảng/4 FK; bốn association + hai generalization ở Câu 2, thiết kế hai composition/hai aggregation và kế thừa.

### Đề 30 — tìm dịch vụ/phụ tùng và thống kê khách hàng theo doanh thu

- Bản hiện hành: [đề 30.md](<đề 30.md>), [đề 30.vpp](<đề 30.vpp>), `de_30_images`. Bảy thực thể: DichVu/PhuTung có ba trường chi tiết cho tìm kiếm; KhachHang chỉ hoTen; KhachHangThongKe kế thừa và chỉ thêm doanhThu; HoaDon (ngayThanhToan,trangThaiThanhToan,/tongTien); ChiTietDichVu, ChiTietPhuTung.
- Bài cụ thể hóa một lần sửa báo cáo bằng một hóa đơn gắn khách hàng xác định. Nếu thực tế một lần sửa có nhiều hóa đơn thì cần bổ sung định danh lần sửa; không suy diễn mô hình tối giản bao quát trường hợp đó. Không thêm điện thoại/thẻ/xe/phiếu tiếp nhận vào module.
- Cộng tiền hai nhóm bằng UNION ALL rồi nhóm theo khách/id trong cùng khoảng ngày thanh toán đã trả. Không JOIN đồng thời hai nhóm chi tiết gây nhân chéo, không UNION làm mất dòng có số tiền giống nhau. Danh sách lần sửa SELECT đầu hóa đơn để không lặp; tổng các lần bằng doanh thu khách. Mở hóa đơn đọc cả hai nhóm và tính theo giá dòng.
- Có BaoCaoView trước View thống kê và View chi tiết. ThongKeKhachHangDAO đọc khách/đầu/các dòng, không truy vấn tên dịch vụ/phụ tùng; View chi tiết dùng hai DAO danh mục đã có cho tìm kiếm. Không tạo DAO khách/hóa đơn độc lập cho cùng báo cáo. 14 Class/17 Package, 6 bảng/5 FK; Câu 2 năm association + generalization, thiết kế hai composition/ba aggregation và kế thừa.

### Đề 31 — đặt lịch và thống kê nhà cung cấp theo lượng nhập

- Bản hiện hành: [đề 31.md](<đề 31.md>), [đề 31.vpp](<đề 31.vpp>), `de_31_images`. Sáu thực thể: LichHen; NhaCungCap (ten); NhaCungCapThongKe kế thừa chỉ thêm soLuongNhap:long; HoaDonNhap (ngayNhap,/tongTien); ChiTietNhap (soLuong:int,donGia,/thanhTien); PhuTung chỉ ten.
- Chỉ tiêu SUM soLuong theo nhà cung cấp/ngayNhap trong khoảng gồm hai đầu ngày; không đếm phiếu/dòng, không cộng tiền. Số lượng theo chiếc như Đề 26, không trộn đơn vị; dùng long cho tổng để không giới hạn ở int của từng dòng. Đơn giá nhập dùng xem hóa đơn lịch sử, không giaBan hiện tại.
- Danh sách lần nhập lấy đầu duy nhất; mở hóa đơn tải đủ dòng, kể cả cùng phụ tùng khác giá; không unique cặp. NgayNhap cần cho module này, không mang quyết định bỏ ngày của chức năng nhập Đề 26 sang. Không trạng thái thanh toán vì thống kê lượng không phụ thuộc trả tiền.
- Một ThongKeNhaCungCapDAO đọc đủ nguồn/tên, không DAO danh mục độc lập. Có BaoCaoView và View chi tiết hóa đơn; lớp thống kê từ Câu 2 tới thiết kế/gói, không bảng riêng. LichHen độc lập với nhóm nhập. 12 Class/15 Package, 5 bảng/3 FK; ba association + generalization, thiết kế hai aggregation/một composition và kế thừa.

### Kiểm tra và hình xuất

- Đề 29/30 cho ngày thanh toán NULL khi CHUA_THANH_TOAN/CHO_NHAN_TIEN, bắt buộc có ngày khi DA_THANH_TOAN; CHECK đồng bộ ngày/trạng thái. Các tổng suy dẫn/thống kê không có cột/bảng lưu lặp. Các hình triển khai cùng GaraMan Browser → HTTP/HTTPS → J2EE/Tomcat → JDBC → MySQL, không JVM/JAR ở Client.
- Đã kiểm tra native VP: tập Class/thành viên, trách nhiệm DAO, bội số/kế thừa/aggregation/composition, bảng/PK/FK/check/nullability, số shape không lặp, nguồn IDs/hash ảnh tái sử dụng và 9 liên kết ảnh mỗi Markdown. Đã chạy 45 truy vấn minh họa bằng fixture SQLite: hai loại cùng id/tên, thêm/chọn/PK/FK/rollback, chốt–nhận tiền lặp, giá lịch sử, hóa đơn nhiều dòng cả hai nhóm, tiền 0, ngày biên, tổng lượng vượt int. Không coi đây là chạy ứng dụng Java/JDBC hoặc kiểm thử khóa đồng thời MySQL.
- Đường nối các quan hệ thực thể/ERD phải riêng biệt, không đi chung đoạn làm hiểu thành một nhánh, không xuyên hình hoặc ra tọa độ âm. Dùng điểm neo riêng theo từng cạnh và khoảng đi dây riêng; kiểm tra cả giao hình và chồng đoạn giữa các quan hệ. Việc chỉnh tọa độ không đổi dữ liệu/bội số hoặc hình thoi.

## Lớp liên kết nhiều–nhiều — Đề 27, yêu cầu ngày 05/12/2026

- Khi thể hiện bảng trung gian trên sơ đồ lớp theo yêu cầu này, dùng **Association Class**: một ô Class nối nét đứt vào đường association nhiều–nhiều. Không dùng dependency, không nối nét đứt trực tiếp giữa hai thực thể và không tự thêm thuộc tính để hợp thức hóa lớp liên kết.
- Đề 27 có PhieuDichVu gắn PhieuTiepNhan–DichVu và PhieuPhuTung gắn PhieuTiepNhan–PhuTung. Hai lớp xuất hiện đồng bộ ở danh sách/lớp thực thể, thiết kế chức năng, thiết kế thực thể và gói Model. Câu 2 chỉ tên lớp liên kết; thiết kế có hai tham chiếu, constructor/getter/setter; không id riêng/số lượng/đơn giá/ngày ngoài đề.
- PhieuTiepNhan giữ List<PhieuDichVu>/List<PhieuPhuTung>. PhieuTiepNhanDAO lưu cả đầu và hai loại liên kết, nối ba Class đó; việc này không thêm trách nhiệm đọc danh mục DichVu/PhuTung. Chưa cần DAO liên kết riêng khi mọi dòng đi cùng đầu phiếu.
- Hai association nhiều–nhiều dùng chung mô hình ở phân tích/thiết kế với Association Class; không thêm hai đường 1–n trùng nghĩa. Hai quan hệ tới KhachHang/NhanVienKyThuat vẫn dùng aggregation ở thiết kế. ERD giữ hai bảng nối và PK ghép đã có, không đổi dữ liệu/SQL.
- Sửa đúng đề 27.md/vpp và bốn cặp PNG/SVG hiện có: lớp phân tích, thiết kế nhận xe, thiết kế thực thể, gói. Giữ 9 diagram IDs, 15 Class IDs cũ; thêm hai Class và hai gói con Model, tổng 17 Class/20 Package. ERD, use case, đặt lịch, triển khai và các đề khác giữ nguyên.
- Kiểm tra native VP có model type AssociationClass nối từ Class tới Association, nét đứt không mũi tên gắn vào đường quan hệ. Đường phải bắt đầu ở cạnh gần quan hệ: lớp nằm trên đường thì nối từ cạnh dưới để không đi xuyên chính ô lớp. Không chỉ vẽ nét đứt bằng dependency hoặc chỉnh ảnh ngoài VP.

## ComboMon — cập nhật Đề 22 ngày 09/12/2026

- Theo yêu cầu người dùng, bổ sung **ComboMon bằng Association Class** trên quan hệ Combo—MonAn: ô Class nối nét đứt vào đường association. Bội số vẫn 0..* ở đầu Combo, 1..* ở đầu MonAn; dùng chung association/AssociationClass ở lớp phân tích, thiết kế combo và thiết kế thực thể. Thiết kế không giữ thoi aggregation trên quan hệ đã chuyển sang cách thể hiện này.
- Câu 2 có ba lớp: MonAn, Combo, ComboMon; ComboMon không có thuộc tính nghiệp vụ riêng. Thiết kế chỉ thêm hai tham chiếu combo/monAn, constructor/getter/setter; không id riêng/số lượng/giá. Combo giữ danhSachMon:List<ComboMon>, themMon(MonAn) tạo liên kết không trùng món.
- ComboDAO lưu Combo/ComboMon trong cùng transaction và nối hai Class này; không nối/tra lại MonAn thay MonAnDAO. Bảng ComboMon/PK ghép/hai FK và năm SQL minh họa giữ nguyên. Không tự thêm tên/giá combo, ưu đãi hoặc số lượng món.
- Đồng bộ Markdown, VPP và bốn cặp PNG/SVG hiện có: lớp thực thể, thiết kế combo, thiết kế thực thể, gói. Tổng 8 Class/11 Package, vẫn 9 diagram, 3 bảng/2 FK. Giữ 7 Class IDs/9 diagram IDs nguồn; các hình use case, thiết kế tìm, ERD và triển khai giữ nguyên. Không sửa ngược các đề khác trong yêu cầu này.

## Phân biệt lớp liên kết thuần và lớp chi tiết — chốt ngày 09/12/2026

- Quy ước trình bày người dùng vừa chốt áp dụng cho các bài hiện có và bài tiếp theo: nếu một lớp chỉ biểu diễn cặp liên kết nhiều–nhiều, chỉ có khóa/tham chiếu của hai bên và không có thuộc tính nghiệp vụ riêng, thể hiện bằng **Association Class** ở sơ đồ phân tích. Ô Class nối nét đứt vào đường association nhiều–nhiều. Khi chuyển sang thiết kế được phép hiện thực Class liên kết độc lập với hai quan hệ 1–n theo phần làm rõ khi chấm Đề 22 phía trên.
- Nếu lớp chi tiết có dữ liệu riêng trực tiếp dùng trong module như soLuong, donGia, tienPhat, giữ cách biểu diễn Class độc lập với hai quan hệ 1–n. Không tự thêm dữ liệu để có cớ giữ hai quan hệ này; không tính id, FK, tham chiếu, danh sách hoặc getter/setter là thuộc tính nghiệp vụ riêng.
- Phải xét vai trò nghiệp vụ, không chỉ đếm FK: đầu đơn/đầu phiếu quản lý một lần giao dịch và danh sách chi tiết không tự trở thành lớp liên kết thuần chỉ vì module không cần thêm trường nghiệp vụ vào đầu phiếu.
- Quy tắc này dành cho sơ đồ lớp. ERD vẫn giữ bảng nối và hai khóa ngoại đúng cấu trúc quan hệ; không thay FK bằng nét đứt UML trong ERD. Khi sửa hình lớp, đồng bộ các hình phân tích/thiết kế liên quan, DAO, gói, Markdown và mô hình VP; không vẽ nét đứt bằng Dependency.
- Đã rà thuộc tính của các lớp thực thể và cột PK/FK trong các bản Đề 2–31 hiện có sau khi người dùng làm rõ tiêu chí. Các liên kết thuần tìm thấy: ComboMon (Đề 22), PhieuDichVu và PhieuPhuTung (Đề 27), đều đã là Association Class native VP và không có hai đường 1–n thay thế. Các ChiTietMuon/Tra/Nhap/DonHang/DatMon/HoaDon/DichVu/PhuTung còn lại đều có thuộc tính nghiệp vụ riêng, vì vậy không có hình bổ sung cần chuyển trong lượt rà này.
- Nhận xét trước đó rằng dùng hai quan hệ 1–n là đủ đã thiếu điều kiện phân biệt liên kết thuần với lớp chi tiết theo quy ước của người dùng; không dùng nhận xét đó để giữ một lớp liên kết chỉ có khóa ở những bài sau.

## Đề 32 — bắt đầu ShopMan, ngày 10/12/2026

- Bản hiện hành: [đề 32.md](<đề 32.md>), [đề 32.vpp](<đề 32.vpp>), `de_32_images`. Giữ Câu 1.a–b, 2.a–b, 3.b, 4.a, 5.a–b; 9 diagram, 18 PNG/SVG, không Word/ZIP.
- Hai chức năng: khách hàng đăng ký thành viên; **nhân viên quản lý** nhập hàng từ nhà cung cấp. Đã đối chiếu Đề 32 gốc: khác Đề 7 ở hệ thống/tác nhân và có thanh toán sau lưu/in, không kết thúc ngay ở in hóa đơn.
- Dùng Đề 7 làm nền, giữ 11 Class IDs, 9 diagram IDs và cấu trúc 14 Package. Dùng nguyên hai cặp ảnh/mô hình 03a_design_register, 06_packages; xuất lại 7 hình khác bằng native VP. Không sửa bài nguồn.
- Năm thực thể: KhachHang (hoTen,soDienThoai), MatHang (ten), NhaCungCap (ten), HoaDonNhap (trangThaiThanhToan,/tongTien), ChiTietNhap (soLuong:int,donGia:BigDecimal). Họ tên/SĐT, SĐT unique và số lượng nguyên là phương án tối giản có ghi rõ vì đề không ấn định chi tiết trường. Không ngày nhập, tồn kho, giá bán, tài khoản/nhân viên/đơn bán hàng hoặc thống kê ngoài module.
- NhapMatHangView giữ hóa đơn nháp và các lựa chọn, thêm NCC/mặt hàng tại chỗ khi chưa có, không thêm View quản lý chỉ để mở form. Các hàm xacNhan/inHoaDon/xacNhanThanhToan không tham số lấy dữ liệu từ thuộc tính private trong cùng View. Giữ đúng hai chức năng độc lập với hai hình use case và hai hình thiết kế.
- KhachHangDAO có timTheoSoDienThoai/them; NhaCungCapDAO, MatHangDAO tìm/thêm danh mục và gán id; them trả void theo mô hình nguồn, báo lỗi khi lưu thất bại. HoaDonNhapDAO.luu trả boolean, lưu đầu và mọi chi tiết trong một transaction, nối HoaDonNhap/ChiTietNhap; không tra/ghi lại danh mục thay DAO chuyên trách.
- Lưu trạng thái CHUA_THANH_TOAN rồi in hóa đơn, nhân viên thực trả tiền, sau đó xacNhanDaThanhToan(id) cập nhật có điều kiện sang DA_THANH_TOAN. Không coi in/lưu/cập nhật trạng thái là tự thu/chi tiền. In lỗi dùng lại hóa đơn đã lưu; ghi nhận trạng thái lỗi thì đối chiếu cùng id, không trả tiền lần hai.
- Câu 2 ba association có bội số; thiết kế hai aggregation theo tham chiếu và composition HoaDonNhap–ChiTietNhap. ChiTietNhap có số lượng/đơn giá riêng nên giữ Class chi tiết với hai quan hệ 1–n. KhachHang độc lập với nhóm nhập.
- ERD 5 bảng/3 FK, thêm duy nhất trạng thái thanh toán so với nguồn Đề 7; NOT NULL, unique SĐT, số lượng dương/giá không âm, CHECK hai trạng thái. Không lưu tổng suy dẫn; cho nhiều dòng cùng mặt hàng/khác giá, không unique cặp hóa đơn–mặt hàng. FK đơn lẻ không đảm bảo đầu hóa đơn có dòng, phải kiểm tra ở giao dịch ứng dụng.
- Triển khai ShopMan: Browser → HTTP/HTTPS → Application Server/J2EE Container/Tomcat, ShopMan.war → JDBC → MySQL/ShopMan. Khi đổi tên kiểm tra cả Node mang stereotype executionEnvironment, không chỉ model type ExecutionEnvironment.
- Kiểm tra native: 9 diagram/11 Class/14 Package/5 bảng/3 FK, ID nguồn, thành viên lớp, bội số, DAO, hình học đường nối và hash ảnh dùng lại. Chín SQL minh họa được chạy bằng fixture SQLite với trùng SĐT, tên trùng/ký tự đặc biệt, dòng cùng mặt hàng khác giá, giá 0, FK/CHECK, rollback và cập nhật thanh toán lặp; không coi là chạy ứng dụng Java/JDBC/MySQL hoàn chỉnh.

## 1. Phạm vi người dùng đang làm

- Người dùng chủ động chỉ tập trung vào những phần đã chọn của bài ôn tập; không ép hoàn thiện toàn bộ đề.
- Riêng bản Đề 1 đã chốt, việc chưa làm tuần tự, thiết kế tìm kiếm hoặc Java Câu 4.b không bị coi là lỗi; không dùng ngoại lệ này để bỏ yêu cầu ở đề mới.
- Thư mục `src` đang trống không đồng nghĩa phải tự sinh thêm mã.
- Không tự bổ sung các phần còn thiếu của toàn bộ đề nếu người dùng chưa yêu cầu.

## 2. Quy tắc lớp thực thể

- Chỉ đưa vào các lớp thực thể trực tiếp được dùng trong module.
- Mỗi thực thể chỉ có những thuộc tính thực sự phục vụ module đó.
- Không thêm thuộc tính để mô hình trông đầy đủ hơn; không mở rộng sang nghiệp vụ khác hoặc cả hệ thống.
- Riêng Đề 1, các lớp hiện có: `TaiLieu`, `DocGia`, `PhieuMuon`, `ChiTietMuon`.
- Với Đề 1 không tự thêm nhân viên, thủ thư, bản sao tài liệu, thẻ riêng hoặc lớp trả; Đề 2 được dùng các lớp trả vì module trực tiếp cần.
- Các điểm đã được người dùng chấp nhận giữ nguyên tại mục 6 là ngoại lệ cụ thể của bản hiện tại; không tự sửa chúng khi rà theo quy tắc này.

## 3. Biểu đồ gói: giữ các gói con

- Các phần tử bên trong các gói `View`, `Dao`, `Model` được chủ ý mô hình hóa là **Package**.
- Mỗi gói con có thể chứa nhiều Class ở cấp chi tiết hơn.
- Không kết luận các phần tử này sai chỉ vì chúng đang dùng ký hiệu Package.
- Không tự đổi hàng loạt các gói con thành Class hoặc ép đưa toàn bộ lớp bên trong ra hình.
- Nhận xét trước đây rằng tất cả phần tử bên trong phải đổi thành Class không áp dụng cho cấu trúc người dùng đang chọn.

## 4. Quan hệ giữa các lớp: lựa chọn của Đề 1

- Giữ **aggregation** cho `TaiLieu—ChiTietMuon` và `DocGia—PhieuMuon` theo cách mô hình hóa người dùng đã chọn.
- Người dùng chọn cách này để biểu diễn việc lưu thông tin của một bên trong bên còn lại.
- Đây là quyết định mô hình của bài ôn tập này. Không tự đổi hai quan hệ đó sang association dựa trên nhận xét chung.
- Giữ **composition** giữa `PhieuMuon—ChiTietMuon` như bản hiện có.
- Không tự đổi hướng hình thoi, bội số hoặc cấu trúc quan hệ nếu công việc được yêu cầu chưa bao gồm những thay đổi đó.

## 5. Cách trình bày lớp và biểu đồ

- Yêu cầu ngày 02/12/2026: các quan hệ liên kết ở sơ đồ lớp thực thể/phân tích Câu 2 dùng association với bội số; aggregation/composition dành cho phần thiết kế. Nếu có kế thừa (như TaiLieuThongKe—TaiLieu ở Đề 4), vẫn vẽ generalization đúng nghĩa. Không tự sửa ngược các bản Đề 1/2 khi chưa được yêu cầu.
- DAO và thực thể hiển thị dạng Class thông thường, không gắn nhãn `«interface»` hoặc `«entity»`.
- Thuộc tính và phương thức phải phù hợp với trách nhiệm, phạm vi module; không thêm cho đủ các ngăn.
- Hình biểu đồ phải được vẽ và xuất bằng **Visual Paradigm**, có mô hình VP chỉnh sửa được khi thực hiện công việc vẽ.
- Nếu được yêu cầu vẽ tuần tự, dùng ký hiệu tròn của lớp biên/điều khiển theo cách đã thống nhất; không tự thay phần hiện có chỉ vì chưa có sơ đồ tuần tự.

## 6. Những điểm riêng Đề 1 đã biết nhưng không sửa

Người dùng đã thừa nhận các điểm 1, 2, 6, 7 trong lần rà soát trước, đồng thời nói rõ: **không cần sửa lại**. Giữ nguyên chúng trong bản hiện tại, trừ khi có yêu cầu mới:

| Nhóm nhận xét trước | Nội dung giữ nguyên |
| --- | --- |
| 1 | `ngayTra` trong `ChiTietMuon`, hình lớp thiết kế và ERD dù module hiện tại là tìm kiếm/cho mượn. |
| 2 | ERD chưa có `ten` ở `TaiLieu` và chưa có cột khóa ngoại `phieuMuonId` ở `ChiTietMuon`. |
| 6 | Kịch bản cho mượn đang ghi tên “Tìm tài liệu”; có ngoại lệ “thẻ hết hạn” ngoài nội dung đề gốc. |
| 7 | Use Case chưa nối tác nhân Nhân viên thư viện tới Cho mượn tài liệu; nhãn triển khai đang là `HTTP/HTTP`. |

Các mục này là **đã biết và được giữ nguyên**, không phải đã sửa xong. Không dùng chúng để mở rộng công việc hoặc tự thay đổi bài.

## 7. Cách làm việc với file

- Đọc tài liệu này trước khi kiểm tra hoặc sửa bài trong thư mục.
- Khi người dùng chỉ yêu cầu đọc/check, báo kết quả và phân biệt lỗi với lựa chọn mô hình, phạm vi đã chốt.
- Khi được yêu cầu sửa, cập nhật đúng file Word/VP hiện có; không tự tạo bản Word mới.
- Nếu tệp đang bị Word/VP khóa, báo người dùng lưu và đóng tệp; không tạo bản khác để né khóa.
- Không cập nhật hoặc tạo ZIP nếu chưa được yêu cầu.
- Không coi một nhận xét rà soát là sự cho phép sửa. Các yêu cầu mới, cụ thể của người dùng được ưu tiên; khi chúng thay đổi quy ước, cập nhật tài liệu này tương ứng.
