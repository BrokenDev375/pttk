# Kim chỉ nam dự án ôn tập PTTKHTTT

Cập nhật: 02/12/2026.

Tài liệu này ghi lại các quyết định người dùng đã chốt. Áp dụng cho thư mục `ôn tập` và các bài làm Markdown/Word, mô hình VP, các ảnh biểu đồ, thư mục `src` tại đây. Không tự áp dụng thay đổi sang `Bo_37_De`, các bản Word khác hoặc file ZIP.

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
- Đủ điều hướng QuanLyMatHangView → SuaMatHangView và DatHangView → GioHangView. Mỗi View có thuộc tính/phương thức phù hợp; association có hướng giữa các màn hình. View điều hướng không đưa vào danh sách thực thể/ERD.
- Sửa: tìm theo tên, chọn/đọc lại theo id, nhập tên/mô tả, capNhat theo id. Đặt: tìm/chọn mặt hàng, nhập số lượng, lặp, vào giỏ, submit, báo thành công sau lưu.
- Giỏ là DonHang tạm theo phiên, dùng GioHangView để hiển thị; không có lớp/bảng giỏ riêng. Bài chọn gộp số lượng khi thêm trùng MatHang.id, khớp unique ghép (donHangId, matHangId).
- Câu 2 có ba association có bội số; thiết kế giữ aggregation DonHang—KhachHang, ChiTietDonHang—MatHang, composition DonHang—ChiTietDonHang.
- ERD có bốn bảng, ba FK. MatHang.ten không unique; mô tả có thể chuỗi rỗng; số lượng dương. DonHangDAO lưu đầu đơn/các dòng trong cùng giao dịch và gán id sinh; một đơn tạm đã có id không submit lại như đơn mới.
- Trước bàn giao, xem ảnh xuất thực tế: nhãn bội số phải đọc đầy đủ, không đè lên hình thoi hoặc chữ lớp. Nếu cần, đổi đường nối trong VP và xuất lại hình liên quan rồi đối chiếu mô hình.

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
- Hai chức năng: nhân viên quản lý thêm thông tin phim; khách hàng mua vé trực tuyến. Hai use case/hình thiết kế riêng. Giữ menu QuanLyPhimView → ThemPhimView trước biểu mẫu thêm.
- 7 thực thể: Phim (ten, moTa, thoiLuong), SuatChieu (thoiGianBatDau, giaVe), PhongChieu (ten), Ghe (soGhe), KhachHang (maThe), HoaDon (trangThaiThanhToan, /tongTien), Ve (donGia). Các trường phim/nội dung vé/giá là phương án cụ thể hóa, đề không liệt kê chi tiết.
- KhachHang chỉ phục vụ mã thẻ thân thiết tùy chọn, gộp thẻ trong khách hàng; không mang họ tên/số điện thoại đăng ký của đề siêu thị sang. HoaDon—KhachHang có 0..1 ở phía khách hàng. Không có thẻ vẫn mua được, không suy ra giảm giá/điểm vì đề không nêu.
- SuatChieu gắn phim/phòng, Ghe thuộc phòng, Ve gắn suất/ghế. Một vé cho một ghế trong một suất; hóa đơn có 1..* vé. Giờ xem cần cả ngày/giờ (LocalDateTime, TIMESTAMP trong mô hình VP), không DATE thuần.
- Câu 2 chỉ 7 association có bội số; thiết kế 6 aggregation theo tham chiếu và composition HoaDon—Ve. Không tag entity/interface. Mọi DAO nối đúng các thực thể đọc/ghi; lớp biên có thuộc tính/phương thức.
- Thêm dùng PhimDAO.them; mua dùng PhimDAO.layDanhSach, SuatChieuDAO.layTheoPhim/layGheTrong, KhachHangDAO.timTheoMaThe, HoaDonDAO.giuCho/xacNhanDaThanhToan/huyCho/getById. Theo yêu cầu sửa mới, MuaVeView gọi trực tiếp HoaDonDAO để ghi nhận thanh toán; bỏ ThanhToanService và tham chiếu dịch vụ trong View.
- Chốt đơn giá từ suất ở bước giữ chỗ, lưu Ve.donGia; /tongTien = tổng đơn giá vé, không lưu tổng lặp. Trạng thái CHO_THANH_TOAN/DA_THANH_TOAN được dùng trực tiếp khi giữ ghế, xác nhận và in.
- 7 bảng, 7 FK; HoaDon.khachHangId nullable. Unique (suatChieuId,gheId) chống giữ/bán trùng, unique (phongChieuId,soGhe) nhận diện chỗ; cùng ghế được dùng ở suất khác. Kiểm tra ghế thuộc đúng phòng của suất trong nghiệp vụ, FK riêng không đủ.
- Giữ chỗ lưu đầu hóa đơn/vé cùng giao dịch, xung đột rollback toàn bộ. Thất bại/hủy đã xác định: xóa hóa đơn chờ và vé cùng giao dịch để trả ghế. Thanh toán chưa rõ: giữ cùng hóa đơn để đối chiếu; không tự trả ghế hoặc thu tiền lại. In lỗi: in lại hóa đơn đã trả tiền, không tạo mua mới.
- Đã sửa theo yêu cầu mới: 9 hình, 14 Class, 17 Package gồm View/Dao/Model; không còn lớp/gói Service. Cập nhật hình lớp thiết kế mua vé, hình gói, nhãn triển khai và bài Markdown trong đúng file hiện hành. DAO ghi nhận kết quả thanh toán thành công, không coi cập nhật CSDL là thao tác thu tiền. Không thêm tầng/lớp dịch vụ chỉ để bài trông đầy đủ hơn.
- Tái sử dụng diagram/model triển khai của Đề 12, đổi QLST thành CineMan và xuất lại. 8 diagram nghiệp vụ tạo theo đề mới; cả 9 PNG/SVG xuất bằng VP. Không dùng nguyên ảnh QLST cho CineMan.
- API VP của mẫu không nhận chuỗi kiểu datetime; dùng kiểu timestamp được hỗ trợ và kiểm tra cả mô hình/ảnh. Phải kiểm tra log COMPLETE và đủ đầu ra, không chỉ mã thoát tiến trình.
- Đã đối chiếu lớp/thuộc tính, bội số/nullable, quan hệ DAO, gói, ảnh/Markdown và SQL: ghế theo đúng phòng/suất, chỗ chờ/đã bán, không thẻ, in chỉ sau trả tiền, tổng theo giá vé đã chốt; thử unique và rollback giữ chỗ.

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
- QuanLyLichView → ThemLichView → ThemPhimView ở nhánh thêm; PhimDAO.layDangChieu/them. Phim mới ở nhánh này dangChieu=true, lưu và trả id trước khi tạo lịch; hủy/lỗi lên lịch không tự xóa phim đã lưu.
- PhongChieuDAO.timPhongRanh đọc PhongChieu/SuatChieu; SuatChieuDAO.them đọc/kiểm tra phim/phòng/lịch và lưu suất. Mỗi DAO nối các lớp đọc/ghi tương ứng; không tạo Service.
- Rảnh theo [bắt đầu,kết thúc): xung đột nếu suất cũ bắt đầu < kết thúc mới và kết thúc cũ > bắt đầu mới. Hai suất sát nhau được phép, phòng khác được trùng giờ. Không tự thêm thời gian dọn phòng.
- Khi lưu dùng một giao dịch/kết nối InnoDB: khóa dòng phòng, đọc/khóa phim, kiểm tra lại bằng đọc hiện hành có khóa rồi INSERT/commit. Mọi luồng ghi lịch phải khóa cùng dòng phòng; chỉ kiểm tra trước hoặc unique phòng/giờ bắt đầu không đủ chống chồng giờ.
- 11 Class, 14 Package (View/Dao/Model), 9 diagram, 3 bảng/2 FK. NOT NULL, thời lượng dương, kết thúc > bắt đầu; dangChieu lưu INT có CHECK IN (0,1), Java boolean. Không unique tên hoặc unique khoảng để thay cho kiểm tra xung đột.
- Tái sử dụng 6 Class nền và diagram triển khai từ Đề 13 đã bỏ Service; dùng nguyên ảnh triển khai tương đương Đề 14. 8 hình nghiệp vụ mới xuất VP. Đã kiểm tra scope, DAO, quan hệ, bảng/ảnh, dùng lại định danh/hash và truy vấn với trùng tên, ký tự đặc biệt, lịch sát nhau/chồng nhau, ngày khác/phòng khác và trạng thái phim.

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
