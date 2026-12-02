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
