# Báo cáo bài học và sai sót của trợ lý

Tổng hợp ngày 01/12/2026. Ghi sai sót thực tế, cách sửa và quy tắc phòng tránh; không coi lựa chọn mô hình hay giới hạn phạm vi do người dùng chốt là lỗi.

## 1. Suy phạm vi đề mới từ phần đã chọn làm của đề cũ

**Sai sót:** khi làm Đề 2, trợ lý lấy phạm vi của mẫu Word Đề 1 làm căn cứ để chỉ vẽ thiết kế nhận trả, bỏ chức năng đăng ký thẻ ở Câu 3.b.

**Yêu cầu đúng:** Câu 3.b Đề 2 yêu cầu biểu đồ lớp thiết kế cho cả hai chức năng: đăng ký thẻ bạn đọc và nhận trả tài liệu. Mẫu Đề 1 chỉ giúp tham khảo cách trình bày; ngoại lệ không làm đủ của Đề 1 không tự chuyển sang Đề 2.

**Đã sửa:**

- Có hình thiết kế đăng ký thẻ: DangKyTheView → DocGiaDAO → DocGia.
- Có hình thiết kế nhận trả với View/DAO và các thực thể tương ứng.
- Có hình chi tiết thực thể dùng trong hai chức năng.
- Bài Markdown và dự án VP cùng phản ánh đủ hai chức năng.

**Phòng tránh:** trước khi làm một câu, liệt kê các chức năng câu đó yêu cầu; trước khi báo hoàn thành, đối chiếu từng chức năng với hình và phần mô tả. Không dùng “mẫu trước làm thiếu” làm lý do bỏ bớt câu/chức năng của bài mới.

## 2. Thêm lớp và thuộc tính theo cấu trúc hệ thống quen thuộc

**Sai sót:** đưa PhieuMuon và ngayMuon vào Đề 2 để gom lịch sử mượn dù chức năng không trực tiếp yêu cầu xem đầu phiếu hay ngày mượn.

**Đã sửa:** bỏ PhieuMuon/ngayMuon khỏi bài, thực thể, thiết kế, ERD, gói và mô hình VP. ChiTietMuon nối trực tiếp với DocGia và TaiLieu.

**Phòng tránh:** mỗi lớp/thuộc tính phải gắn với bước đọc/ghi cụ thể của module. Không thêm ngày tháng, tài khoản, nhân viên, bản sao hay đầu phiếu chỉ để mô hình “đầy đủ”.

Không chỉ căn cứ việc đề có gọi đúng tên lớp hay không: ChiTietMuon có thể được suy ra từ bước lấy danh sách tài liệu đang mượn và đối chiếu số lượng khi trả.

## 3. Nhận xét mô hình mà chưa phân biệt cấp độ và quy ước dự án

**Sai sót:** nhận xét các phần tử trong View/Dao/Model phải đổi thành Class, trong khi người dùng chủ ý tạo Package con để chứa nhiều Class ở mức chi tiết hơn; đề nghị đổi quan hệ đã được người dùng chốt.

**Đã đính chính:** giữ Package con; giữ aggregation/composition theo quy ước trong AGENTS.md. Đây là lựa chọn mô hình của dự án ôn tập.

**Phòng tránh:** xác định cấp độ hình và đọc các quyết định đã chốt trước khi đề nghị sửa. Phân biệt lỗi, lựa chọn mô hình và phần ngoài phạm vi hiện tại.

## 4. Bội số ERD chưa khớp biểu đồ lớp khi rà Đề 3

**Sai sót phát hiện trước khi bàn giao:** hình lớp quy định một HoaDonNhap chứa 1..* ChiTietNhap, nhưng bản ERD xuất đầu tiên dùng 0..* do dùng chung thiết lập quan hệ khóa ngoại.

**Đã sửa:** quan hệ HoaDonNhap—ChiTietNhap trong mô hình VP và ảnh ERD đã chuyển thành 1—1..*. Hai quan hệ nhà cung cấp—hóa đơn và tài liệu—chi tiết vẫn giữ 1—0..*.

**Phòng tránh:** kiểm tra bội số theo từng quan hệ, không dùng một cấu hình mặc định cho tất cả FK. Phân biệt điều kiện nghiệp vụ “hóa đơn đã lưu phải có chi tiết” với khả năng ràng buộc bằng FK; ứng dụng cần lưu đầu phiếu và các dòng trong cùng giao dịch.

## 5. Tối giản quá mức thông tin tài liệu ở Đề 3

**Sai sót:** giới hạn TaiLieu ở barcode/ten và khẳng định tác giả/nhà xuất bản không được hai module sử dụng, trong khi đề có bước xem thông tin chi tiết tài liệu.

**Đính chính:** thuộc tính được đọc để hiển thị chi tiết cũng là thuộc tính trực tiếp dùng trong module. Có thể đề xuất tác giả, nhà xuất bản, năm xuất bản, loại tài liệu để phần chi tiết có ý nghĩa; đây là lựa chọn thiết kế vì đề không liệt kê cụ thể các trường.

**Đã sửa ngày 02/12/2026:** bổ sung tacGia, nhaXuatBan, namXuatBan, loaiTaiLieu vào TaiLieu; cập nhật bước xem chi tiết/thêm mới, hình thực thể, lớp thiết kế tìm kiếm, thiết kế nhập, chi tiết thực thể, ERD và mô hình VP. Theo yêu cầu mới của người dùng, Câu 2 chỉ dùng association có bội số; các quan hệ aggregation/composition được giữ ở phần thiết kế. Đã kiểm tra hình xuất từ VP và đồng bộ bản hiện hành.

**Phòng tránh:** đối chiếu cả bước nhập, tìm kiếm, hiển thị chi tiết, tính toán và in; không coi “chỉ dùng thuộc tính phục vụ module” là “chỉ lấy từ khóa được đề gọi tên”. Không bắt buộc tách tác giả/nhà xuất bản thành lớp riêng nếu chức năng không cần quản lý riêng các đối tượng đó.

## 6. Lớp thống kê chưa theo mô hình kế thừa người dùng yêu cầu

**Sai sót trong Đề 4:** trợ lý chọn DongThongKeTaiLieu độc lập, chứa taiLieu và soLanMuon, rồi giải thích theo cách dùng lớp bọc kết quả. Người dùng yêu cầu mô hình lớp thống kê kế thừa lớp được thống kê.

**Yêu cầu đúng của dự án:** thống kê lớp nào thì lớp thống kê kế thừa lớp đó; với bài này là TaiLieuThongKe kế thừa TaiLieu. Lớp con chỉ bổ sung soLanMuon, dùng lại id, barcode, ten và các phương thức của TaiLieu.

**Đã sửa ngày 02/12/2026:** thay lớp bọc bằng TaiLieuThongKe; bỏ thuộc tính taiLieu trong lớp con, vẽ generalization hướng tới TaiLieu trong VP, đổi kiểu kết quả DAO/View và cập nhật bài Markdown, gói, mô hình VP cùng các ảnh liên quan. Bốn bảng dữ liệu vẫn phục vụ nghiệp vụ; lớp thống kê không có bảng riêng. Chỉ công bố trạng thái đã sửa sau khi kiểm tra các đầu ra.

**Kiểm tra hướng kế thừa:** bản xuất thử đầu tiên có tam giác ngược do hiểu chiều from/to của API VP theo chiều mũi tên. Đã đảo đúng chiều, xem lại ảnh và kiểm tra generalization trong mô hình trước khi bàn giao. Các lần sau phải kiểm tra tam giác rỗng hướng về lớp cha trên ảnh xuất thực tế.

**Phòng tránh:** đọc quy ước lớp thống kê trước khi vẽ; xác định lớp cha, chỉ tiêu bổ sung và hướng tam giác kế thừa. Không lấy lựa chọn lớp kết quả độc lập làm mặc định cho các bài thống kê tiếp theo trong dự án.

## 7. Sửa lớp thống kê ở thiết kế nhưng bỏ sót phần thực thể

**Sai sót:** sau yêu cầu TaiLieuThongKe kế thừa TaiLieu, trợ lý chỉ sửa hình thiết kế thống kê, gói và mô tả thiết kế; danh sách thực thể Câu 2.a, hình Câu 2.b và hình thiết kế chi tiết thực thể vẫn thiếu lớp thống kê.

**Yêu cầu đúng của dự án:** lớp thống kê phải xuất hiện từ phần xác định lớp thực thể và biểu đồ thực thể, chỉ khai báo chỉ tiêu bổ sung, kế thừa lớp được thống kê. Đồng bộ cùng tập lớp ở các hình thiết kế liên quan.

**Đã sửa ngày 02/12/2026:** bổ sung TaiLieuThongKe với soLanMuon vào Câu 2.a; thêm lớp và generalization hướng về TaiLieu trong hình Câu 2.b và hình thiết kế chi tiết thực thể; dùng chung một quan hệ kế thừa trong mô hình VP cho ba hình. Câu 2 có năm lớp; ERD vẫn có bốn bảng do chỉ tiêu thống kê được tính theo khoảng ngày. Các quan hệ liên kết của Câu 2 vẫn là association, chưa dùng aggregation/composition.

**Phòng tránh:** khi thêm/đổi lớp, đối chiếu lần lượt danh sách thực thể, hình phân tích, hình thiết kế chức năng, hình chi tiết thực thể, gói và mô hình VP. Phân biệt số lớp trong mô hình với số bảng lưu trữ; không bỏ lớp khỏi phân tích chỉ vì lớp không có bảng riêng.

## 8. Thiếu View chọn báo cáo trước View thống kê

**Sai sót trong Đề 4–6:** kịch bản có bước chọn menu Xem báo cáo rồi chọn loại thống kê, nhưng thiết kế chỉ có View thống kê cụ thể, chưa thể hiện màn hình chọn báo cáo theo cách tách lớp biên từng màn hình đang dùng.

**Hướng bổ sung:** BaoCaoView nhận thao tác chọn loại báo cáo và mở ThongKeTaiLieuView (Đề 4), ThongKeDocGiaView (Đề 5) hoặc ThongKeNhaCungCapView (Đề 6). Dùng association điều hướng từ View chọn báo cáo đến View thống kê, không dùng kế thừa.

**Đã sửa ngày 02/12/2026:** bổ sung BaoCaoView vào mô hình VP của cả Đề 4–6, có thuộc tính nút chọn báo cáo, tham chiếu View đích và phương thức điều hướng. Đồng bộ kịch bản, bảng trách nhiệm lớp, luồng điều hướng và gói View.baoCao trong bài Markdown; xuất lại hình thiết kế thống kê và hình gói bằng VP. Đã đối chiếu ảnh xuất, association điều hướng và các nội dung được giữ lại trước khi bàn giao.

**Phòng tránh:** trước khi vẽ thiết kế, đối chiếu từng màn hình và chuyển màn hình của luồng chính với lớp biên tương ứng. Phân biệt View điều hướng, View thao tác nghiệp vụ và lớp thực thể; bổ sung View ở thiết kế/gói, không đưa vào phần thực thể hoặc ERD.

## 9. Nhãn bội số sát hình thoi ở ảnh lớp thiết kế

**Sai sót phát hiện trước khi bàn giao Đề 8:** quan hệ aggregation trong mô hình có bội số đúng, nhưng ảnh xuất thử đặt nhãn 0..* quá sát hình thoi, khiến ký tự cuối khó đọc.

**Đã sửa ngày 02/12/2026:** chỉnh hai đường aggregation trong VP sang các đoạn gấp khúc đi từ cạnh dưới lớp, giữ nguyên quan hệ và bội số; xuất lại hình thiết kế thực thể, đối chiếu nhãn trên ảnh thực tế và kiểm tra mô hình trước khi bàn giao.

**Phòng tránh:** kiểm tra cả dữ liệu mô hình và khả năng đọc của ảnh xuất; rà nhãn bội số, hình thoi, mũi tên, tên/thuộc tính/phương thức. Tái sử dụng bố cục cũ vẫn cần xem lại nhãn sau khi đổi tên, kích thước lớp hoặc kiểu quan hệ.

**Áp dụng lại ở Đề 15:** bản xuất thử có nhãn 0..* sát hình thoi khi nối ngang từ SuatChieu. Đã đổi sang đường gấp khúc đi từ cạnh dưới trước khi bàn giao; giữ nguyên bội số/quan hệ.

**Áp dụng ở Đề 16:** bản thử có hai nhãn bội số sát nhau ở lớp thực thể và nhãn 0..* sát hình thoi khi đường rẽ ngang ngay tại cạnh dưới lớp Ve. Đã đổi đường nối sang phía khác và cho đoạn đầu đi thẳng ra ngoài lớp trước khi rẽ; giữ nguyên quan hệ/bội số.

## 10. Tái sử dụng phải xét lại cả ràng buộc của module nguồn

**Làm rõ từ người dùng:** dùng lại cấu trúc đơn hàng không có nghĩa dùng nguyên thuộc tính của đề cũ; từng lớp chỉ giữ những trường liên quan trực tiếp tới module mới. Quy tắc này cũng áp dụng cho phương thức và ràng buộc dữ liệu.

**Sai sót phát hiện ở bản thử Đề 9 trước khi bàn giao:** ERD lấy từ Đề 8 còn unique ghép (donHangId, matHangId), vốn phục vụ lựa chọn gộp dòng của giỏ hàng. Module Đề 9 đọc đơn có sẵn để xuất/in, không cần áp đặt quy tắc giỏ đó.

**Đã sửa ngày 02/12/2026:** loại ràng buộc unique ghép khỏi mô hình VP/ERD Đề 9, xuất lại ảnh; đọc và tính trên tất cả các dòng theo donHangId. Danh sách thuộc tính, phương thức và bảng dữ liệu đã được rà theo từng bước tìm/xem chi tiết, chọn đơn, gán người giao, cập nhật trạng thái và in hóa đơn. Các thao tác tạo giỏ/submit/cập nhật mặt hàng của đề nguồn không được giữ trong thiết kế mới.

**Phòng tránh:** dùng bảng đối chiếu trường–bước sử dụng trước khi vẽ. Sau tái sử dụng, kiểm tra thuộc tính, phương thức, quan hệ, bội số, nullability, unique/check và nội dung in. Ghi rõ phần đề yêu cầu và phần bài chọn cụ thể hóa; dùng lại tên lớp/định danh VP không thay thế việc rà phạm vi.

## 11. Kiểm tra kiểu ngày giờ mà API VP thực sự hỗ trợ

**Sai sót ở bản thử Đề 13:** truyền tên kiểu `datetime` vào API tạo cột VP theo cách tạo bảng chung, khiến quá trình tạo ERD dừng trước khi lưu/xuất bộ hình. Không thể lấy tên kiểu quen thuộc của CSDL làm bảo đảm API mô hình chấp nhận kiểu đó.

**Đã sửa:** dùng `timestamp` được API hỗ trợ, giữ ngày và giờ bắt đầu của SuatChieu, đồng bộ TIMESTAMP trong bài và hình ERD; kiểm tra đủ 9 diagram, 18 ảnh và log hoàn thành trước khi bàn giao. Lớp thiết kế vẫn dùng LocalDateTime.

**Phòng tránh:** với kiểu mới so với mẫu nguồn, kiểm tra kết quả setType và dữ liệu mô hình; không đổi sang DATE chỉ để công cụ chạy vì sẽ mất giờ chiếu. Kiểm tra log/đủ đầu ra, không chỉ dựa mã thoát tiến trình.

## 12. Thêm lớp Service khiến bài ôn tập phức tạp không cần thiết

**Sai sót trong Đề 13:** tách ThanhToanService và gói Service cho luồng mua vé, trong khi mức thiết kế View–DAO–Model mà người dùng muốn có thể thể hiện đủ bước ghi nhận thanh toán qua HoaDonDAO.

**Đã sửa theo yêu cầu:** bỏ lớp/gói Service và thuộc tính tham chiếu trong MuaVeView; View gọi trực tiếp HoaDonDAO.xacNhanDaThanhToan sau kết quả thành công, gọi huyCho khi thất bại/hủy đã xác định. Đồng bộ kịch bản, bảng trách nhiệm, luồng thiết kế, gói và nhãn triển khai trong bài/vpp/ảnh hiện hành. Còn 14 Class, 17 Package; giữ đủ 9 biểu đồ.

**Phòng tránh:** chọn mức thiết kế phù hợp bài tập trước khi thêm tầng/lớp. Một bước thanh toán không tự buộc có lớp Service riêng. Phân biệt phương thức DAO ghi nhận kết quả trong CSDL với việc thu tiền thực tế; việc chưa tách Service không cho phép coi cập nhật trạng thái là đã thu được tiền.

## 13. Xóa hình gói chứa gói con trong VP ở chế độ không giao diện

**Sai sót ở bản thử Đề 14:** xóa từng hình gói bằng deleteViewOnly khi biểu đồ có gói cha/con. VP mở luồng xác nhận xóa, gây HeadlessException và không xuất được bản hoàn chỉnh.

**Đã sửa:** bỏ toàn bộ diagram gói nguồn trước khi chuyển các Class còn dùng ra gốc; xóa mô hình Package cũ sau đó dựng lại biểu đồ gói cho tập lớp Đề 14. Các diagram/class phù hợp khác vẫn dùng lại, mô hình và file Đề 13 không bị thay đổi.

**Phòng tránh:** khi thao tác VP không giao diện, xác định API có thể mở xác nhận; không lặp thử cùng cách xóa gói lồng nhau. Nếu phải dựng lại một hình để tránh luồng tương tác, giữ các mô hình phù hợp còn lại và kiểm tra đủ diagram/ảnh trước bàn giao.

## 14. Kiểu boolean của Java không bảo đảm là tên kiểu cột được VP chấp nhận

**Sai sót ở bản thử Đề 15:** truyền `boolean` cho IDBColumn.setType của mẫu VP hiện tại; API trả false, quá trình tạo ERD dừng trước khi xuất đủ hình.

**Đã sửa:** thuộc tính Phim.dangChieu vẫn là boolean trong lớp Java; cột CSDL/ERD dùng INT với CHECK dangChieu IN (0,1), DAO ánh xạ true/false ↔ 1/0. Đồng bộ bài và mô hình, kiểm tra đủ 9 diagram/18 ảnh và log hoàn thành.

**Phòng tránh:** kiểm tra kiểu cột API thực sự hỗ trợ, không mặc định kiểu Java có cùng tên kiểu CSDL/VP. Khi dùng kiểu thay thế phải giữ ý nghĩa, ràng buộc miền giá trị và mô tả ánh xạ; không bỏ thuộc tính cần cho nghiệp vụ chỉ để công cụ chạy.

## Quy trình ghi nhận từ nay

1. Khi người dùng chỉ ra sai sót hoặc trợ lý tự phát hiện sai sót ảnh hưởng bài làm, bổ sung một mục vào báo cáo này.
2. Ghi đủ: sai ở đâu, yêu cầu đúng là gì, đã sửa gì, quy tắc phòng tránh.
3. Chỉ ghi “đã sửa” khi bản hiện hành và hình/mô hình liên quan đã được cập nhật, kiểm tra.
4. Đồng bộ quy tắc phòng tránh vào AGENTS.md nếu cần áp dụng cho các lần làm sau.
