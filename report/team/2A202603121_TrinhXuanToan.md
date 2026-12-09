# Báo cáo cá nhân Day 22 OMS

- Họ và tên: Trinh Xuan Toan
- Mã học viên / MSSV: 2A202603121
- Nhóm / Level / ca: Top1IT / class-a (ca sáng)
- Vai trò: D — gán độc lập lần hai OMS/Pose
- Ngày tổng hợp: 09/12/2026
- URL fork: https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS
- Hồ sơ chung: [TEAM.md](../../TEAM.md), [báo cáo nhóm](group_report.md)

## Phần việc phụ trách

### 1. Phạm vi được giao

Phần D là lượt gán độc lập lần hai để hỗ trợ E kiểm chéo:

- OMS: `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`.
- Pose: `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- Bản độc lập không mở hoặc sửa theo XML của lượt gán đầu trước khi cả hai lượt đã được export.
- Sản phẩm được bàn giao cho Nguyễn Đăng Khoa — 2A202603168 (E) để đối chiếu và cập nhật bản after.

Repo hiện tại chưa có thư mục `work/independent/` hoặc tệp XML bản độc lập D. Vì vậy báo cáo không xác nhận đã hoàn thành lượt gán hay số box/skeleton cụ thể.

### 2. Cách thực hiện và quy tắc áp dụng

- Áp dụng seat map `zoe_rear_v1`: S3 trái ảnh, S4 giữa và S5 phải ảnh; không gán S1/S2.
- Seat xác định theo vị trí hông đặt trên ghế, không suy từ đầu hoặc tay.
- Person cần seat, age, belt, can_review và occluded; ghế trẻ trống vẫn gán `child_seat`.
- Box ôm phần nhìn thấy, không kéo dài qua phần bị khuất.
- Pose 17 điểm theo [guideline](../../docs/GUIDELINE.md): điểm 1 là mũi, 2–16 là hai bên ảnh, 17 là cổ chân trái ảnh.
- Điểm visible/occluded/outside phải dựa trên bằng chứng nhìn thấy và không dùng tọa độ giả cho outside.
- Skeleton mang seat để đối chiếu với person box; không dùng shape_id của CVAT làm khóa.

## Đóng góp và kiểm chéo

### 3. Đóng góp thực tế

Phần D được giao thực hiện:

- Gán lại OMS độc lập trên 5 ảnh đã nêu.
- Gán lại Pose độc lập trên 3 ảnh đã nêu.
- Bàn giao hai bản độc lập cho E trước khi reviewer hoàn thiện bản after.
- Phối hợp Nguyễn Đăng Khoa — 2A202603168 kiểm các ca trẻ, seat và pose.

Các nội dung trên cần bổ sung tệp export hoặc annotation ID mới để xem là hoàn thành. Repo hiện tại không lưu bằng chứng bản gán độc lập nên không ghi số box/skeleton hoặc kết quả đối chiếu chưa có.

### 4. Gán độc lập hoặc kiểm chéo

- Người phối hợp review: Nguyễn Đăng Khoa — 2A202603168 (E).
- Bản lượt đầu được giữ riêng trong XML/task chính; bản D không dùng XML đó làm đầu vào chưa export.
- Phạm vi đối chiếu: 5 ảnh OMS và 3 ảnh Pose.
- Chưa có biên bản từng box/skeleton trong [review_log.csv](../../qc/review_log.csv) để xác nhận hai lượt thống nhất hay khác nhau.
- Cần bổ sung bản export D, soát từng box/skeleton và ghi fixed/ignored/open theo từng ảnh.

### 5. Ca cần hoàn thiện bằng chứng

**d22_wa15.jpg — kiểm tra tuổi person S5**

- Bản chính sau review đã đổi person S5 từ `adult` sang `child`, giữ `can_review=true`, belt `not_fastened` và bbox `[600,230,814,569]` trong [OMS after](../../exports/after/oms.xml).
- [Review log](../../qc/review_log.csv) ghi trạng thái `fixed` cho annotation `74ee075b719f8332-b3`.
- Nếu bản độc lập D đã gán ảnh này, cần lưu annotation ID và box của bản D để xác nhận hai lượt thống nhất hay không.

**d22_wa08.jpg — person và Pose**

- Ảnh nằm trong phạm vi cả OMS và Pose độc lập.
- Cần đối chiếu từng person với box OMS, seat và skeleton trước khi chốt; chưa ghi kết luận riêng của D vì chưa có tệp export bản độc lập.

## Bằng chứng

### 6. Sản phẩm và kiểm tra

- [OMS before](../../exports/before/oms.xml), [OMS after](../../exports/after/oms.xml).
- [Pose before](../../exports/before/pose.xml), [Pose after](../../exports/after/pose.xml).
- [Phiếu QC](../../qc/qc_form.csv) và [review_log.csv](../../qc/review_log.csv).
- [Báo cáo nhóm](group_report.md).
- Repo hiện không lưu XML độc lập D hoặc biên bản đối chiếu từng đối tượng, nên phần này phải được bổ sung trước nộp.
- Chưa có SHA commit riêng của D; SHA cần cập nhật sau khi commit báo cáo và export.

### 7. Tự đánh giá và xác nhận

- Mức hoàn thành: phạm vi, vai trò và báo cáo đã hoàn thiện; lượt gán độc lập và biên bản đối chiếu cần tệp/bằng chứng thực tế để xem là hoàn thành.
- Hạn chế: chưa có dữ liệu export độc lập trong workspace nên chưa ghi số box/skeleton, thống nhất/bất đồng hoặc lệnh chạy riêng của D.
- Điều rút ra: gán độc lập chỉ có giá trị khi giữ hai bản riêng, export kèm tên ảnh và ghi từng điểm bất đồng để reviewer truy vết.
- AI / tài liệu đã dùng: guideline, rubric, submission, seat map và các tệp XML/QC hiện có; Codex hỗ trợ soạn báo cáo.
- Người viết: Trinh Xuan Toan — 2A202603121 — 09/12/2026.
- Reviewer xác nhận: Nguyễn Đăng Khoa — 2A202603168 — cần xác nhận sau khi nhận bằng chứng bản độc lập.