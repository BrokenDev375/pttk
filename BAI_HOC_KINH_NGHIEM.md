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

**Áp dụng ở Đề 19:** bản thử có ba nhãn aggregation sát hình thoi khi nối ngang. Đã cho đường nối đi từ cạnh dưới lớp, đoạn đầu thẳng ra ngoài rồi mới rẽ; thu gọn các khoảng trống và xem lại hình VP xuất thực tế.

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

## 15. Không mặc định mọi phần tử trên biểu đồ VP đều có tên

**Sai sót ở bản thử Đề 18:** khi đổi nhãn CineMan sang RestMan trên các diagram dùng lại, gọi getName().replace(...) cho mọi model element. Association không đặt tên có thể trả null, làm phát sinh NullPointerException trước khi xuất bài.

**Đã sửa:** kiểm tra tên khác null trước khi thay nhãn; vẫn giữ association không tên cùng định danh/đầu nối. Chỉ thay tên các phần tử có tên và nội dung cần đổi; kiểm tra đủ 9 diagram/18 ảnh, nhãn RestMan và mô hình trước khi bàn giao.

**Phòng tránh:** khi duyệt phần tử VP, phân biệt shape và connector, kiểm tra model/name có tồn tại; không gán tên giả cho quan hệ chỉ để tránh null. Kiểm tra log hoàn thành và đủ đầu ra, không chỉ kết quả biên dịch plugin.

## 16. Bội số ERD phải được lưu thực sự trong quan hệ VP

**Sai sót phát hiện trước khi bàn giao Đề 19:** lớp PhieuDatMon—ChiTietDatMon ghi 1—1..*, nhưng bản ERD thử còn 1—0..*. Đoạn sửa FK sau khi tạo dùng so sánh đối tượng Java bằng == để nhận diện hai đầu lấy từ API VP, nên không áp dụng được thay đổi cần thiết.

**Đã sửa ngày 03/12/2026:** đặt TO_MULTIPLICITY_ONE_TO_MANY trực tiếp khi tạo FK phieuDatMonId, bỏ vòng nhận diện bằng ==. Xuất lại bằng VP, kiểm tra DEFINITION trong VPP có toMultiplicity="1..*" và ảnh ERD có vạch bắt buộc ở phía nhiều. Vẫn kiểm tra danh sách không rỗng và lưu toàn bộ trong một transaction; FK đơn lẻ không bảo đảm có ít nhất một dòng.

**Phòng tránh:** giữ tham chiếu quan hệ vừa tạo để cấu hình, hoặc nhận diện model qua getId thay vì object identity. Đối chiếu bội số ở phân tích, thiết kế, dữ liệu VPP và ảnh ERD, không chỉ đếm số FK hoặc tin rằng lời gọi setter đã chạy.

## 17. Không đặt tên tiện ích Python trùng thư viện chuẩn

**Sai sót khi kiểm tra Đề 19:** tạo tiện ích tạm inspect.py cạnh validate.py. Khi Pillow tải logging/dataclasses, Python import nhầm tiện ích này thay cho thư viện inspect, làm bước kiểm tra ảnh dừng với lỗi thiếu inspect.signature.

**Đã sửa:** đổi tiện ích thành check_fk_model.py, chạy lại kiểm tra đầy đủ. Bài/mô hình/ảnh không bị thay đổi bởi tiện ích đọc; kiểm tra native và SQL đã hoàn tất.

**Phòng tránh:** đặt tên script theo tác vụ cụ thể; tránh inspect.py, logging.py, json.py, sqlite3.py và các tên module chuẩn/đã dùng. Lỗi môi trường kiểm tra phải được xử lý và chạy lại trước khi công bố đã kiểm tra xong.

## 18. Giao thêm trách nhiệm tra cứu cho DAO lưu phiếu

**Sai sót người dùng chỉ ra ở Đề 19:** đã có MonAnDAO tìm/đọc món, nhưng thiết kế còn cho PhieuDatMonDAO đọc/đối chiếu MonAn và nối trực tiếp tới MonAn, PhieuDatBan. Việc kiểm tra tham chiếu bị diễn đạt thành tra cứu lại dữ liệu, khiến trách nhiệm chồng chéo và hình rườm rà.

**Yêu cầu đúng:** MonAnDAO phụ trách dữ liệu món; PhieuDatBanDAO tìm phiếu đặt bàn. PhieuDatMonDAO nhận đối tượng đã chọn, chỉ lưu đầu phiếu/chi tiết và dùng id để ghi FK. CSDL từ chối FK không còn tồn tại; lỗi thì rollback cả giao dịch.

**Đã sửa ngày 03/12/2026:** bỏ hai association dư trong mô hình VP Đề 19, xuất lại hình thiết kế đặt món; sửa mô tả DAO/quy trình lưu và kim chỉ nam. Giữ quan hệ thực thể, bảng, các phương thức và các diagram khác. Đã đối chiếu mô hình và ảnh sau sửa.

**Phòng tránh:** xác định từng DAO đọc/ghi gì trước khi nối hình; không nối tới mọi Model chỉ vì FK hoặc tham chiếu gián tiếp. Không coi đây là quy tắc cứng một DAO–một Class: đầu phiếu và chi tiết vẫn được lưu chung, nhưng không lặp chức năng của DAO chuyên trách khác. Khi làm Đề 20, tên món đọc qua MonAnDAO, HoaDonDAO chỉ xử lý hóa đơn/chi tiết.

## 19. Đổi tên tác nhân khi tên đích đang được dùng trong mô hình nguồn

**Sai sót phát hiện trước khi bàn giao Đề 20:** tái sử dụng use case sửa món của Đề 19 cho tìm món, đã đổi tên use case nhưng tác nhân ở bản xuất thử vẫn là Nhân viên quản lý. Trong lượt đổi tên, đích Khách hàng đang thuộc tác nhân của use case thứ hai; sau khi đổi tác nhân thứ hai sang Nhân viên bán hàng, tác nhân thứ nhất chưa được đặt lại tên.

**Đã sửa ngày 03/12/2026:** đổi các Actor qua tên tạm duy nhất trước, rồi đặt tên cuối theo từng use case: Khách hàng tìm món, Nhân viên bán hàng nhận thanh toán. Giữ định danh Actor/diagram/association, xuất lại bằng VP; kiểm tra tên đúng trong MODEL_ELEMENT, nội dung SVG và hình PNG.

**Phòng tránh:** khi đổi nhiều tên có thể trùng tên hiện có, thực hiện hai lượt tên tạm/tên cuối; không coi đổi tên use case là đã đổi đúng tác nhân. Đối chiếu từng tác nhân và chức năng theo đề gốc trên mô hình lẫn ảnh cuối.

## 20. Đường nối đúng mô hình nhưng đi xuyên lớp hoặc che ký hiệu ERD

**Sai sót ở bản thử Đề 21–25 trước bàn giao:** bố cục nhiều cột Model và đường gấp khúc DAO–Model có đoạn đi xuyên lớp trung gian. Đường FK của bảng nối ComboMon ở ERD Đề 22 còn vòng qua bên dưới và đi xuyên bảng; lượt chỉnh đầu tiên dùng chung điểm neo phía trên khiến hai FK chồng đoạn cuối, che bội số khác nhau. Nhánh View mở thêm nguyên liệu ở Đề 21 đi ra tọa độ âm nên một đoạn bị cắt khi xuất ảnh.

**Yêu cầu đúng:** giữ nguyên phân công DAO, quan hệ và bội số, nhưng mỗi đường phải theo được từ đầu đến cuối, không xuyên hình và không che ký hiệu bắt buộc/tùy chọn.

**Đã sửa ngày 03/12/2026:** xếp Model trong thiết kế chức năng thành một cột, đi dây DAO trong khoảng trống; nhánh View bỏ qua màn hình trung gian đi bên phải cột View và nằm trong vùng ảnh. ERD có khoảng trống dọc thì nối cạnh dưới–cạnh trên qua khoảng trống giữa hai bảng, với điểm neo riêng cho các FK vào cùng bảng. Xuất lại bằng Visual Paradigm, kiểm tra ảnh và mô hình; không đổi nội dung bảng, quan hệ hoặc bội số.

**Phòng tránh:** không dùng một công thức đường vòng cho mọi vị trí hình. Kiểm tra giao cắt với vùng trong các lớp/bảng và tọa độ nằm trong canvas, tách điểm neo của nhiều đường cùng đầu đích, rà nhãn/bội số trên PNG/SVG sau xuất. Kiểm tra dữ liệu mô hình không thay thế được kiểm tra hình vẽ thực tế.

## 21. Gỡ phần tử khỏi danh sách diagram chưa chắc đã xóa view cũ

**Sai sót ở bản thử Đề 26 trước bàn giao:** giữ diagram thiết kế tìm của Đề 21, gọi removeDiagramElement cho các phần tử rồi dựng bố cục mới. Ảnh VP vẫn có các view Class cũ chồng lên hình mới, dù tập Class trong mô hình không bị nhân đôi.

**Yêu cầu đúng:** một hình tìm kiếm có đúng năm view Class: TimDichVuPhuTungView, DichVuDAO, PhuTungDAO, DichVu, PhuTung; không hình cũ chồng lên và vẫn giữ định danh diagram/Class phù hợp từ nguồn.

**Đã sửa ngày 03/12/2026:** dùng deleteViewOnly cho connector trước rồi các shape Class của diagram tìm (không có Package lồng); kiểm tra diagram rỗng rồi dựng lại năm hình. Xuất lại bằng VP, kiểm tra PNG và số shape/MODEL_ELEMENT_ID trong VPP: đúng năm Class khác nhau, không chồng hình; đủ 9 diagram/18 ảnh.

**Phòng tránh:** phân biệt xóa view với gỡ khỏi tập hợp hoặc xóa model. Kiểm tra số hình theo từng diagram, không chỉ số Class toàn dự án; kiểm tra ảnh xuất thực tế. Khi có Package cha/con ở chế độ không giao diện, tiếp tục áp dụng cách xóa toàn diagram như bài học 13 để tránh luồng xác nhận.

## 22. Hai quan hệ đi chung đoạn nhìn thành một nhánh

**Sai sót ở bản thử Đề 27–31 trước bàn giao:** bộ đi dây tránh được hình Class/bảng, nhưng chọn cùng hành lang ngắn nhất cho nhiều quan hệ. Ở hình thực thể Đề 27, hai liên kết PhieuTiepNhan–DichVu và PhieuTiepNhan–PhuTung trùng đoạn ngang, dễ nhìn thành một đường tách nhánh dù mô hình VP có hai association riêng.

**Yêu cầu đúng:** có thể giao nhau ở một điểm, nhưng các quan hệ độc lập phải theo được từ đầu tới cuối và không dùng chung một đoạn che hướng/bội số. Kiểm tra không xuyên hình là chưa đủ để kết luận hình rõ.

**Đã sửa ngày 04/12/2026:** cấp điểm neo riêng theo từng cạnh của lớp/bảng, lưu các đoạn đã dùng trong từng diagram và chọn hành lang khác khi có đoạn trùng. Xuất lại bằng Visual Paradigm; kiểm tra ảnh và hình học cho lớp phân tích/thiết kế thực thể/ERD: không còn đoạn thẳng trùng giữa các quan hệ độc lập, không xuyên hình, không chồng shape hoặc tọa độ âm. Giữ nguyên thực thể/bội số/kiểu quan hệ.

**Phòng tránh:** khi tự bố trí đường VP, kiểm tra riêng ba nhóm: giao với hình, đi chung đoạn giữa hai quan hệ, nhãn/bội số/hình thoi. Dùng điểm neo và hành lang khác nhau, sau đó xem ảnh thực tế; đếm model/connector đúng không bảo đảm hình đọc rõ.

## 23. Thiếu ký hiệu lớp liên kết để đối chiếu bảng trung gian

**Sai sót người dùng chỉ ra ở Đề 27:** đã có PhieuDichVu/PhieuPhuTung trong ERD nhưng hình lớp mới chỉ có quan hệ nhiều–nhiều trực tiếp. Giải thích không có thuộc tính riêng để bỏ qua lớp liên kết chưa đáp ứng cách trình bày người dùng muốn.

**Yêu cầu đúng:** thể hiện PhieuDichVu/PhieuPhuTung là Association Class, nối nét đứt từ ô lớp vào quan hệ PhieuTiepNhan–DichVu/PhuTung. Không tự thêm dữ liệu ngoài module; lớp liên kết có thể chưa có thuộc tính nghiệp vụ riêng.

**Đã sửa ngày 05/12/2026:** thêm hai Class và hai AssociationClass native VP, dùng chung mô hình trong ba hình lớp; cập nhật hai danh sách của PhieuTiepNhan, DAO lưu đầu/liên kết, gói Model và bài Markdown. Có 17 Class/20 Package, vẫn 9 diagram và 8 bảng/6 FK; hai bảng nối/PK/SQL giữ nguyên. Đã kiểm tra mô hình, nét đứt và ảnh xuất trước khi ghi vào bản hiện hành.

**Phòng tránh:** đối chiếu thực thể, lớp liên kết và bảng nối ngay khi chọn cách trình bày. Phân biệt Association Class với dependency, với Class độc lập nối hai đường 1–n và với bảng trung gian trong ERD. Câu 2 không thêm khóa/tham chiếu hay thuộc tính cho đủ ngăn; thiết kế chỉ có hai tham chiếu cần dùng. Khi lớp nằm trên quan hệ, gắn nét đứt từ cạnh dưới; kiểm tra cả việc đường đi xuyên chính ô nguồn, không chỉ xuyên các ô khác.

**Áp dụng bổ sung ở Đề 22, ngày 09/12/2026:** bản cũ có bảng ComboMon trong ERD nhưng hình lớp vẫn chỉ có Combo—MonAn trực tiếp. Đã sửa theo yêu cầu bằng ComboMon + AssociationClass native VP, đồng bộ ba hình lớp, Combo.danhSachMon:List<ComboMon>, liên hệ ComboDAO và gói Model. Có 8 Class/11 Package, vẫn 3 bảng/2 FK; không thêm thuộc tính nghiệp vụ và giữ nguyên năm SQL. Quyết định sửa bài 27 trước đó không tự sửa ngược bài 22; từ yêu cầu mới này, bản 22 hiện hành cũng dùng cách biểu diễn lớp liên kết đã thống nhất.

## 24. Kết luận về hai quan hệ 1–n mà chưa xét thuộc tính của lớp liên kết

**Sai sót trong nhận xét rà soát ngày 09/12/2026:** nói chung rằng các lớp chi tiết nối hai quan hệ 1–n đã thể hiện đủ trung gian, nhưng chưa nói rõ phải phân biệt lớp chỉ có khóa/tham chiếu với lớp có dữ liệu nghiệp vụ riêng. Nhận xét quá chung dễ khiến các bài sau tiếp tục dùng cách trình bày người dùng không chấp nhận cho liên kết thuần.

**Yêu cầu đúng theo quy ước người dùng:** lớp chỉ biểu diễn cặp nối nhiều–nhiều, không có dữ liệu riêng ngoài khóa/tham chiếu, dùng Association Class với nét đứt nối ô Class vào đường association. Lớp chi tiết có soLuong, donGia, tienPhat… trực tiếp dùng trong module được giữ Class độc lập với hai quan hệ 1–n. Không thêm thuộc tính để hợp thức hóa cách vẽ.

**Đã xử lý:** rà lại thuộc tính mô hình VP và cột PK/FK của Đề 2–31, thay vì chỉ tìm đường nhiều–nhiều trực tiếp. Ba liên kết thuần là ComboMon ở Đề 22 và PhieuDichVu/PhieuPhuTung ở Đề 27 đã được sửa bằng AssociationClass native VP ở các lượt trước. Các lớp chi tiết còn lại đều có dữ liệu nghiệp vụ riêng; không phát hiện hình cần đổi thêm trong lượt này. Đã cập nhật tiêu chí vào AGENTS.md; lượt này sửa ghi chú, không xuất lại hình hoặc thay mô hình không bị ảnh hưởng.

**Phòng tránh:** lập danh sách thuộc tính và vai trò của từng lớp nghi là trung gian; bỏ khóa/tham chiếu/danh sách khi xét dữ liệu riêng; đối chiếu với bảng nối và chức năng thực sự dùng. Phân biệt đầu đơn/đầu phiếu với lớp nối thuần. Sơ đồ lớp dùng ký hiệu đã chốt, ERD vẫn giữ bảng nối và hai FK; không đổi cấu trúc CSDL chỉ để đổi ký hiệu UML.

## 25. Tách View quản lý và View thêm/sửa khi người dùng chọn một giao diện

**Điểm cần điều chỉnh:** trước đây mô hình hóa menu quản lý thành một Class riêng chỉ giữ nút/tham chiếu mở biểu mẫu. Đó là một phương án màn hình, không phải yêu cầu bắt buộc của MVC; không nên coi tên chức năng thêm/sửa tự buộc phải có View riêng.

**Quyết định người dùng ngày 09/12/2026:** gộp Quản lý và phần Thêm/Sửa cùng đối tượng vào một View. View quản lý có đầy đủ dữ liệu nhập và phương thức xử lý của phần được giao, gọi DAO trực tiếp; chọn thêm/sửa chỉ kích hoạt biểu mẫu tại chỗ. Không mở rộng thành đủ CRUD khi đề không yêu cầu.

**Đã áp dụng:** Đề 8, 13, 15, 18, 19, 22, mỗi bài giảm một Class và một Package; đồng bộ native VP, ảnh thiết kế chức năng/gói và Markdown. Giữ nhánh thêm phim khi lập lịch ở Đề 15 và những màn hình có trách nhiệm riêng khác. Giữ dữ liệu nghiệp vụ, ERD và SQL. Các lần tách View cũ được hiểu là lịch sử trước quyết định này.

**Phòng tránh:** chốt cách tổ chức màn hình trước khi tách lớp biên; đối chiếu đồng thời kịch bản, thuộc tính/phương thức, association tới DAO, gói và hình cuối. Khi gộp phải bỏ tham chiếu tới View đã bỏ, tránh constructor/phương thức trùng và giữ đủ thao tác/kiểm tra của biểu mẫu cũ.

## 26. So khớp phần tử VP bằng định danh và giữ khoảng trống khi gộp hình

**Sai sót trong bản thử trước bàn giao:** so sánh các wrapper API VP bằng Java == khiến không nhận được View nguồn dù chúng có cùng model ID. Lượt thử tiếp theo ép chiều rộng View tối thiểu 780 vào Đề 8, làm lấn cột DAO và bộ đi dây từ chối xuất hình.

**Đã sửa:** so sánh getId() cho các model wrapper; giữ chiều rộng biểu mẫu phù hợp bố cục từng đề, điều chỉnh chiều cao theo số thành viên và đi lại các đường View–DAO. Cả hai lỗi đều dừng ở thư mục tạm trước khi ghi vào bản gốc.

**Phòng tránh:** không dựa vào identity của đối tượng wrapper khi nhận diện phần tử VP. Kiểm tra khoảng cách cột và giao cắt hình/đường trước khi xuất; xem ảnh thật sau khi bộ kiểm tra mô hình đạt.

## 27. Trừ điểm phép chuyển lớp liên kết từ phân tích sang thiết kế

**Sai sót khi chấm de 22.docx:** yêu cầu người dùng bỏ hai quan hệ ở hình thiết kế và giữ nguyên nét đứt Association Class như hình phân tích, với lý do ComboMon chỉ có hai tham chiếu. Nhận xét đã áp dụng quy tắc mức phân tích quá cứng sang mức hiện thực thiết kế.

**Người dùng làm rõ:** thiết kế có thể biến lớp liên kết của quan hệ nhiều–nhiều thành Class độc lập với hai quan hệ 1–n. Lớp này không cần tự thêm dữ liệu nghiệp vụ ngoài hai tham chiếu. Phải bảo toàn ý nghĩa, bội số và ràng buộc cặp liên kết duy nhất.

**Đã điều chỉnh:** rút lại lỗi chấm số 3 về việc tách ComboMon tự nó sai; điểm còn cần sửa ở quan hệ là bội số chưa ghi. Cập nhật AGENTS.md để phân biệt phân tích với thiết kế. Không sửa Word hoặc hình của người dùng trong yêu cầu giải thích này.

**Phòng tránh:** xác định mức của từng biểu đồ trước khi đánh giá; đối chiếu ý nghĩa và ánh xạ thay vì yêu cầu hai mức phải giữ hệt ký hiệu. Không coi một phương án biểu diễn đã dùng ở bản mẫu là phương án thiết kế duy nhất.

## 28. Tư vấn phân bổ thời gian theo nhầm mốc 90 phút

**Sai sót:** đề xuất lịch 90 phút và dành 25 phút cho lớp thiết kế, trong khi người dùng xác nhận bài thi chỉ 60 phút.

**Đã điều chỉnh:** phân bổ lại đúng 60 phút, ưu tiên các phần đang luyện và chừa thời gian rà soát; ghi mốc 60 phút vào AGENTS.md. Không sửa nội dung đề nguồn để thay xác nhận thời gian thực tế của người dùng.

**Phòng tránh:** dùng thời lượng người dùng xác nhận, cộng kiểm tra tổng các khoảng trước khi tư vấn, không mang thời gian của bản đề khác sang.

## 29. Nhãn executionEnvironment có thể thuộc model type Node

**Sai sót trong bản thử Đề 32:** đã đổi System/Artifact/ExecutionEnvironment sang ShopMan nhưng hình deploy vẫn còn MySQL/QLST, vì phần tử đó thực tế là Node mang stereotype executionEnvironment.

**Đã sửa trước bàn giao:** xét thêm model type Node, đổi nhãn CSDL trong mô hình native rồi xuất lại bằng VP. Kiểm tra toàn bộ SVG không còn QLST và deploy có ShopMan.war/MySQL–ShopMan; không chỉnh chữ trực tiếp trên ảnh.

**Phòng tránh:** phân biệt stereotype hiển thị với model type API. Khi tái sử dụng phải tìm tên hệ thống cũ trong cả mô hình và nội dung ảnh xuất, không chỉ đổi artifact war.

## 30. Dùng tên encoding UTF-8 có BOM không được Python nhận

**Sai sót ở script chuẩn bị Đề 32:** read_text dùng utf8-sig gây LookupError và dừng ở thư mục tạm.

**Đã sửa:** dùng tên encoding chuẩn utf-8-sig cho script PowerShell có BOM, rồi chạy lại bước chuẩn bị. Chưa ghi vào tài liệu gốc khi lỗi xảy ra.

**Phòng tránh:** dùng utf-8 hoặc utf-8-sig theo BOM thực tế, không tự ghép tên alias encoding; kiểm tra bước chuẩn bị thành công trước chạy VP.

## 31. Tái sử dụng nhưng chưa tách lại trách nhiệm tra danh mục

**Sai sót trong bản thử Đề 34:** kế thừa hình Đề 9 còn cho DonHangDAO nối MatHang/NhanVienGiaoHang để tra danh mục trong khi đã có MatHangDAO/NhanVienGiaoHangDAO. Điều này không phù hợp cách phân công người dùng đã chọn.

**Đã sửa trước bàn giao:** DuyetDonView có tham chiếu MatHangDAO; dùng DAO mặt hàng lấy nhãn hàng và DAO nhân viên lấy danh sách. DonHangDAO giữ đầu đơn, chi tiết, khách và cập nhật id người giao/trạng thái. Bỏ hai liên kết chồng trách nhiệm, vẽ lại hình thiết kế bằng VP và đối chiếu với kịch bản/SQL. Không sửa ngược Đề 9 trong lượt làm bài mới này.

**Phòng tránh:** tái sử dụng không có nghĩa bỏ qua quy ước mới. Liệt kê DAO danh mục sẵn có, xác định ai tra/ai lưu aggregate và kiểm tra các association ở cả hai chức năng trước xuất.

## 32. Gán lại endpoint của Generalization đã tồn tại

**Sai sót ở script thử Đề 37:** helper dựng connector gọi setFrom/setTo vô điều kiện trên quan hệ kế thừa native đã có endpoint. API VP từ chối với Invalid connection và job dừng trước khi lưu bản mới.

**Đã sửa:** so khớp getId() trước khi thay endpoint, chỉ gán khi chưa có hoặc khác thật; tạo lại connector view trên Generalization nguồn. Xuất đủ chín diagram và kiểm tra kế thừa NhaCungCapThongKe → NhaCungCap, hướng tam giác, model và ảnh.

**Phòng tránh:** phân biệt tạo quan hệ model với tạo view của quan hệ đã tồn tại; không sửa model endpoint chỉ vì cần đổi bố cục.

## 33. Còn tên package cũ và khác tên kiểu thời gian giữa ERD với mô tả

**Sai sót phát hiện khi rà bản thử:** đổi LichHen thành DonHang nhưng gói View còn datDonHang, không đúng chức năng tra cứu. Bảng Markdown ban đầu gọi kiểu ngày giờ là DATETIME trong khi ảnh VP hiển thị timestamp.

**Đã sửa trước bàn giao:** đổi gói thành traCuuHoaDon trong native và xuất lại; bảng dữ liệu ghi TIMESTAMP khớp ERD. Giữ phạm vi tra cứu, không thêm thao tác đặt hàng. Kiểm tra lại gói chứa TraCuuHoaDonView và các hình ngày giờ.

**Phòng tránh:** rà tên gói con theo ngữ nghĩa sau thay tên Class; đọc kiểu cột từ mô hình thực tế, không suy đoán bằng tên kiểu tương đương.

## 34. Lọc thiếu kiểu ngày và kiểm tra chưa đủ đường nối khi tổng hợp

**Sai sót trong bản dựng tạm ngày 11/12/2026:** bộ lấy thuộc tính chỉ xét LocalDate/LocalDateTime làm mất ngayTra:Date của PhieuTra trong dữ liệu trích ban đầu. Ngoài ra hình ShopMan thử có một đoạn kế thừa NCC chồng lên đường NCC–hóa đơn nhập; bộ kiểm tra Association Class lúc đầu còn giả định đầu cuối là _toShape như association thường nên chưa đọc được neo vào connector.

**Đã sửa trước khi lưu bộ tổng thể:** đối chiếu lớp nguồn để giữ ngayTra, chuẩn hóa tên kiểu thành LocalDate trong hình tổng hợp; đổi vị trí lớp thống kê NCC để tách đoạn chồng; đọc _toConnector và tọa độ neo cuối toàn cục của Association Class. Kiểm tra lại đủ sáu hình native: không đường thường xuyên ô/chồng đoạn, nét đứt neo đúng association, lớp/thuộc tính và ảnh khớp.

**Phòng tránh:** không giới hạn bộ lọc thuộc tính vào một cách đặt tên kiểu ngày. Không coi xuất ảnh thành công là hình học đã đúng. Phân biệt đầu cuối Class–Class với Class–connector; kiểm tra cả đường đi trong ô, đoạn trùng và điểm neo, rồi xem ảnh VP thực tế. Script Markdown thử còn lỗi chuỗi chưa đóng đã được sửa và chạy lại trước khi lưu tài liệu.

## 35. Báo nhầm Word đang khóa chỉ từ tệp ~$ còn sót

**Sai sót ngày 11/12/2026:** thấy ~$đề 1.docx rồi yêu cầu người dùng đóng Word, trong khi người dùng không mở bản đó. Tệp khóa có thời gian cũ; sự tồn tại của nó không chứng minh tài liệu đang mở.

**Đã xử lý:** kiểm tra trực tiếp bằng mở đọc độc quyền và đóng handle ngay, xác nhận đề 1.docx và ôn tập.vpp đang truy cập được; báo lại người dùng không cần đóng gì. Thay ảnh Câu 2 vào đúng bản Word sau khi kiểm tra bản dựng, không tạo Word thay thế để né khóa và không tự xóa tệp khóa.

**Phòng tránh:** kiểm tra khóa thực tế trước hỏi người dùng; phân biệt file ~$ tồn dư với handle đang mở. Trước ghi vẫn so khớp hash nguồn và kiểm tra lại khả năng truy cập.

## 36. Tái mở dự án headless và đặt tên Class trước khi chuyển phạm vi

**Sai sót trong bản thử Câu 2:** gọi openProject trong phiên VP đã mở seed làm xuất hộp thoại và HeadlessException. Khi dựng Câu 2 Đề 1, đặt tên lớp trước khi đưa vào Model riêng khiến tên trùng phạm vi cũ bị VP đổi thành Class2/Class3/Class4 dù constructor mang tên nghiệp vụ.

**Đã sửa trước bàn giao:** dùng một phiên CLI cho mỗi dự án với seed được mở sẵn; đưa Class mới vào Model đích rồi mới đặt tên. Kiểm tra đủ bốn tên lớp trên native và ảnh, dựng lại ảnh Word từ kết quả đúng. Các lỗi dừng trong thư mục tạm.

**Bổ sung kiểm tra:** metadata _modelViews của Generalization/AssociationClass thay đổi khi tạo lại connector view, nhưng endpoint và quan hệ nghiệp vụ giữ nguyên; không coi byte metadata khác là kế thừa bị đổi. Log PowerShell có thể là UTF-16, phải đọc đúng BOM. Giữ khoảng cách hình tổng thể vừa đủ cho constructor/getter để tránh ảnh quá lớn do nhân tọa độ máy móc.

**Phòng tránh:** phân biệt thay model với đổi view, kiểm tra tên thật sau thao tác API, xem ảnh xuất và kiểm tra các diagram ngoài Câu 2 giữ nguyên. Quyết định hiện constructor/getter là yêu cầu mới của người dùng, không gọi việc ẩn phương thức trước đó là lỗi so với yêu cầu cũ.

## 37. Thay cụm từ máy móc làm lệch quy tắc ẩn khóa kỹ thuật

**Sai sót trong bản thử:** thay riêng cụm ẩn phương thức trong câu cũ có cả phương thức và khóa kỹ thuật khiến câu mới vô tình nói hiện cả khóa kỹ thuật, khác với hình đã dựng đúng.

**Đã sửa trước bàn giao:** sửa theo toàn bộ ngữ cảnh câu và kiểm tra lại báo cáo; Câu 2 chỉ hiện thuộc tính nghiệp vụ cùng constructor/getter cần dùng, tiếp tục ẩn id và tham chiếu kỹ thuật. Không đổi nội dung từ Câu 3 trở đi.

**Phòng tránh:** đối chiếu câu trước/sau mỗi thay thế và kiểm tra quy tắc chữ với ảnh, không chỉ kiểm tra hình.

## Quy trình ghi nhận từ nay

1. Khi người dùng chỉ ra sai sót hoặc trợ lý tự phát hiện sai sót ảnh hưởng bài làm, bổ sung một mục vào báo cáo này.
2. Ghi đủ: sai ở đâu, yêu cầu đúng là gì, đã sửa gì, quy tắc phòng tránh.
3. Chỉ ghi “đã sửa” khi bản hiện hành và hình/mô hình liên quan đã được cập nhật, kiểm tra.
4. Đồng bộ quy tắc phòng tránh vào AGENTS.md nếu cần áp dụng cho các lần làm sau.
