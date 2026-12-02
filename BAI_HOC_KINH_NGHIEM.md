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

## Quy trình ghi nhận từ nay

1. Khi người dùng chỉ ra sai sót hoặc trợ lý tự phát hiện sai sót ảnh hưởng bài làm, bổ sung một mục vào báo cáo này.
2. Ghi đủ: sai ở đâu, yêu cầu đúng là gì, đã sửa gì, quy tắc phòng tránh.
3. Chỉ ghi “đã sửa” khi bản hiện hành và hình/mô hình liên quan đã được cập nhật, kiểm tra.
4. Đồng bộ quy tắc phòng tránh vào AGENTS.md nếu cần áp dụng cho các lần làm sau.
