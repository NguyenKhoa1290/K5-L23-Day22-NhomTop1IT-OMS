# Báo cáo nhóm và thành viên

## Trạng thái hoàn thiện

Báo cáo hiện đã có bản tổng hợp nhóm và báo cáo cá nhân A, B, C, D, E. Thành viên D là Trinh Xuan Toan — 2A202603121. Phần chưa xác nhận là bản gán độc lập và biên bản đối chiếu thực tế, cần bổ sung export/bằng chứng trước nộp.

## Danh sách hoàn thiện

1. Kiểm [TEAM.md](../../TEAM.md): đã đồng bộ thông tin A, B, C, D, E. Giữ tiêu đề `## Thành viên` và bốn cột bảng.
2. Hoàn thiện [báo cáo nhóm](group_report.md), giữ đủ bốn mục chính theo đề.
3. Mỗi người điền báo cáo đã chuẩn bị:
   - A: [2A202603150_BuiVanThang.md](2A202603150_BuiVanThang.md).
   - B: [2A202603161_PhamVanHung.md](2A202603161_PhamVanHung.md).
   - C: [2A202603137_LeDucLuong.md](2A202603137_LeDucLuong.md).
   - D: [2A202603121_TrinhXuanToan.md](2A202603121_TrinhXuanToan.md).
   - E: [2A202603168_NguyenDangKhoa.md](2A202603168_NguyenDangKhoa.md).
4. Đổi tên tệp thành `<MaHocVien>_<HoTenKhongDau>.md`, không có khoảng trắng; cập nhật mã bên trong và liên kết tại đây, TEAM.md. Mỗi mã có đúng một tệp, không giữ thêm bản mã tạm. Checker hiện chấp nhận mã gồm chữ cái Latin không dấu và chữ số; tên có thể ngăn bằng dấu gạch dưới.
5. [MSSV_HoTen.md](MSSV_HoTen.md) là mẫu chung, không tính là báo cáo thành viên.
6. Chỉ điền số liệu, quyết định và xác nhận có bằng chứng; không đánh dấu checklist trước khi thực hiện.
7. Làm theo [SUBMISSION.md](../../SUBMISSION.md): strip-metadata rồi verify-submission từ gốc repo trước nộp.

## Checklist trước nộp

- [ ] Điền Level, ca và hạn nộp chính thức tại LMS.
- [ ] Bổ sung export bản độc lập D và biên bản đối chiếu từng box/skeleton.
- [ ] Kiểm repo fork ở trạng thái public và xác nhận URL nộp đúng.
- [ ] Chạy lại preflight, normalize, check before/after, compare và verify-submission.
- [ ] Kiểm [QC form](../../qc/qc_form.csv) và [review log](../../qc/review_log.csv) không còn mục mở nếu nhóm quyết định kết thúc bàn giao.
- [ ] Rà soát wa09 để ghi căn cứ pose đủ/scope hoặc bổ sung skeleton theo guideline.
- [ ] Chạy strip-metadata sau khi export XML cuối cùng.
- [ ] Chạy git status/diff staged, commit và tạo tag `day22-submission`.
