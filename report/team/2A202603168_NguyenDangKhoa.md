# Báo cáo cá nhân Day 22 OMS

- Họ và tên: **Nguyễn Đăng Khoa**.
- Mã học viên / MSV: **2A202603168**.
- Thành viên: **E — người thứ 5**, reviewer và phụ trách tổng hợp hồ sơ.
- Nhóm: Top1IT, theo tên repository.
- Bộ dữ liệu: class-a, ca sáng. Level chính thức chưa được cung cấp.
- Ngày tổng hợp: 08/12/2026.
- Repository: https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS.
- Hồ sơ chung: [TEAM.md](../../TEAM.md), [báo cáo nhóm](group_report.md).

## Phần việc phụ trách

### Phạm vi và cách làm

Tôi phụ trách review và theo dõi chất lượng hồ sơ: kiểm các ca có trẻ, yêu cầu xử lý nhãn chưa đúng, tổng hợp QC và kết quả trước/sau. Phạm vi phối hợp gồm OMS task 52 (20 ảnh), Pose task 53 (8 ảnh); các bản độc lập của D ở task 54 và 55 dùng để đối chiếu.

Khi review, tôi dùng guideline của bài để kiểm nhãn person/child_seat, tuổi và cờ can_review. Trẻ cần có căn cứ từ ảnh và giữ can_review=true; cảnh báo R_PENDING không tự động có nghĩa nhãn sai. Các phần seat, belt, hình học box và scope pose cần có bằng chứng riêng trước khi chốt.

Tôi đã xác nhận các ảnh có trẻ ngồi đạt về nhận diện trẻ và có phát hiện trẻ trong ảnh tối. Tên ảnh tối trong lời xác nhận chưa được ghi cụ thể; wa05 được công cụ hỗ trợ kiểm thêm và vẫn có vấn đề bằng chứng belt cần xử lý. Báo cáo không đồng nhất xác nhận nhãn trẻ với xác nhận mọi thuộc tính đều đạt.

### Sản phẩm đã tập hợp

- Bốn XML before/after, đúng phạm vi 20 ảnh OMS và 8 ảnh Pose.
- [Phiếu QC 8 mục](../../qc/qc_form.csv) và [review log](../../qc/review_log.csv).
- [Báo cáo nhóm](group_report.md), thống kê checker và danh sách vấn đề cần xử lý tiếp.

Codex hỗ trợ thao tác kỹ thuật tạo task, export, chạy lệnh, kiểm ảnh và soạn hồ sơ theo thông tin tôi cung cấp. Tôi không tự nhận đã trực tiếp thực hiện mọi lệnh hoặc toàn bộ phần gán ban đầu của A–D.

## Đóng góp và kiểm chéo

### Kết quả review và ca đã sửa

Ca cụ thể: **d22_wa15.jpg**, người ở ghế **S5**. Bản before gán `age=adult`; sau review tôi thông báo đã sửa. Dữ liệu CVAT và bản after xác nhận đổi thành `age=child`, giữ `can_review=true`, belt=not_fastened và bbox `[600,230,814,569]`.

Đối tượng liên quan: CVAT shape **28111**; annotation before chuẩn hóa `74ee075b719f8332-b3`. Review log ghi **fixed** cho vấn đề tuổi. Người adult ở S3 trong cùng ảnh không bị thay đổi bởi thao tác này.

Bảy ca trẻ khác được ghi nhận chấp nhận nhãn trong review log: wa04, wa05, wa08, wa13, wa17, wa18, wa20. Cờ review được giữ theo guideline; không xóa cờ chỉ để giảm cảnh báo.

### Phối hợp với lượt độc lập

D đã có sản phẩm riêng: 14 box trên 5 ảnh OMS (wa08, wa11, wa13, wa15, wa17) và 4 skeleton trên 3 ảnh Pose (wa08, wa13, wa20), lưu cục bộ trong work/independent/.

Chưa có biên bản đối chiếu đầy đủ từng đối tượng/điểm, vì vậy tôi chưa xác nhận mọi nhãn giữa hai lượt đều thống nhất. Phần này cần bổ sung trước bàn giao. Tôi phụ trách review, không nhận là người gán độc lập lần hai.

### Lịch sử nhận xét và kết luận cuối

Trước xác nhận cuối, phiếu có 5 yes/3 no với các nhận xét sau:

1. **wa03 — seat:** OMS có person S3/S4, Pose có skeleton S3/S5. Cần xác định theo vị trí hông và thống nhất box/skeleton.
2. **wa05 — belt:** ảnh tối, person S3 đang not_fastened; nếu thiếu căn cứ quan sát phải cân nhắc unknown theo guideline.
3. **wa20 — box:** person S5 còn dư vùng đệm ghế dưới giày; cần chỉnh ôm phần người nhìn thấy và kiểm occluded.

Ngoài ra, wa09 thuộc danh sách 8 ảnh Pose nhưng hiện có 0 skeleton. Cần ghi căn cứ scope của người trong ảnh để kết luận có cần bổ sung hay không; chưa tự xác nhận bỏ sót hoặc hợp lệ.

Cập nhật cuối: tôi xác nhận cả 8 mục QC đều đạt. Seat wa03 trên CVAT đã khớp S3/S5 giữa OMS và Pose; bản after mới được xuất và verify-submission thành công. Tôi chấp nhận các nhận xét belt wa05/box wa20, review log đóng ignored; không tự ghi đã sửa hai nhãn này. Phiếu hiện có 8 yes, log có 9 ignored/2 fixed/0 open. Đề xuất bàn giao theo QC của tôi; chưa có điểm hoặc tỷ lệ lỗi gold để khẳng định Release theo grader.

## Bằng chứng

### Tệp và kết quả kiểm tra

- [Before OMS](../../exports/before/oms.xml), [After OMS](../../exports/after/oms.xml): đối chiếu tuổi person S5 trong d22_wa15.jpg.
- [Before Pose](../../exports/before/pose.xml), [After Pose](../../exports/after/pose.xml): 8 ảnh, 9 skeleton; seat wa03 đã khớp sau cập nhật.
- [Review log](../../qc/review_log.csv): 9 ignored, 2 fixed, 0 open; wa15 và wa03 là các mục fixed.
- [Phiếu QC](../../qc/qc_form.csv): đủ 8 dòng, 8 yes, có bằng chứng và xác nhận của tôi.
- Checker before và after: 20 ảnh, 40 box, 9 pose; **0 ERROR, 8 REVIEW**, đều R_PENDING.
- verify-submission mới nhất: **đạt về định dạng và schema** sau sửa seat wa03, xuất lại after và strip-metadata. Không coi đây là điểm gold.

Các lệnh được Codex hỗ trợ chạy gồm normalize, check, compare, strip-metadata và verify-submission; lệnh tái hiện có trong báo cáo nhóm. Không có SHA commit nộp cuối được xác nhận trong báo cáo này.

### Tự đánh giá và nguồn sử dụng

Đóng góp đã ghi nhận gồm review nhãn trẻ, báo sửa wa15 và phối hợp tổng hợp hồ sơ. Tôi đã xác nhận QC đạt; biên bản đối chiếu độc lập chi tiết và căn cứ scope pose vẫn cần được ghi đầy đủ để có thể truy vết. Việc phát hiện trẻ trong ảnh tối không đủ để kết luận nhãn belt đã đúng khi vùng dây thiếu bằng chứng.

Nguồn: [GUIDELINE.md](../../docs/GUIDELINE.md), [RUBRIC.md](../../RUBRIC.md), [SUBMISSION.md](../../SUBMISSION.md), ảnh gốc của gói class-a, XML before/after và kết quả checker. Codex hỗ trợ đọc lỗi, kiểm dữ liệu và soạn báo cáo; kết luận còn mở được giữ nguyên để nhóm rà soát, không điền thành đạt.