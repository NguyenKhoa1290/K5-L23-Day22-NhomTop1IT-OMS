# Báo cáo cá nhân Day 22 OMS — Bùi Văn Thắng

- Họ và tên: **Bùi Văn Thắng**.
- Mã học viên / MSSV: **2A202603150**.
- Nhóm: **Top1IT**; bộ dữ liệu **class-a-student.zip**, ca sáng. Level chính thức theo LMS do nhóm cập nhật trong TEAM.md.
- Vai trò: **A — Gán lần đầu OMS và Pose 17**.
- Ngày cập nhật: **08/12/2026**.
- Nhánh bàn giao: `bvt` tại [repository của nhóm](https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS/tree/bvt).
- Hồ sơ chung: [TEAM.md](../../TEAM.md), [báo cáo nhóm](group_report.md).

## Phần việc phụ trách

### 1. Phạm vi và sản phẩm

Tôi phụ trách **Job OMS #58 thuộc Task #52** và **Job Pose #62 thuộc Task #53**. Phần OMS gồm năm ảnh trống `d22_wa01.jpg`–`d22_wa05.jpg`; phần Pose gồm `wa01`, `wa03`, `wa04`, `wa05`. Tôi đã hoàn thành gán nhãn và thông báo đã kiểm lại phần được giao. Phần A không có công việc sửa prelabel hoặc lượt gán độc lập của D.

Số lượng dưới đây được đối chiếu với XML before/after đang có trong repository tại thời điểm viết báo cáo:

| Tên ảnh | person | child_seat | item | Skeleton |
|---|---:|---:|---:|---:|
| d22_wa01.jpg | 1 | 0 | 0 | 1 |
| d22_wa02.jpg | 1 | 0 | 0 | Không thuộc phạm vi Pose |
| d22_wa03.jpg | 2 | 0 | 0 | 2 |
| d22_wa04.jpg | 1 | 1 | 0 | 1 |
| d22_wa05.jpg | 1 | 1 | 0 | 1 |
| **Tổng** | **6** | **2** | **0** | **5** |

Tổng cộng có **8 box OMS và 5 skeleton**; mỗi skeleton có đủ 17 ID. Số lượng này mô tả sản phẩm, chưa xác nhận mọi tọa độ, trạng thái điểm hoặc phạm vi pose đều đúng.

### 2. Quy tắc thực hiện

Tôi dùng [guideline OMS/Pose](../../docs/GUIDELINE.md) và seat map `zoe_rear_v1`. Box theo định dạng XYXY `[x_min, y_min, x_max, y_max]` tính bằng pixel, ôm phần nhìn thấy. Seat xác định theo vị trí hông: S3 trái ảnh, S4 giữa, S5 phải ảnh; S1/S2 không quan sát được trên camera này.

Nhãn person có `seat`, `age`, `belt`, `can_review`; cờ `occluded` thuộc shape. Với ca trẻ ở `wa04` và `wa05`, bản XML ghi `age=child`, `can_review=true`; ghế trẻ được gán thành một box riêng. Belt cần dựa trên bằng chứng nhìn thấy và dùng `unknown` khi chưa đủ căn cứ.

Pose dùng ID 1–17: ID 1 là mũi, ID chẵn thuộc phía phải ảnh, ID lẻ từ 3 thuộc phía trái ảnh. Các trạng thái là `visible`, `occluded`, `outside`. Skeleton có thuộc tính seat để đối chiếu với box OMS. Điều kiện scope là ít nhất 6 điểm visible và có ít nhất một mốc đầu ID 1–5 visible hoặc occluded.

## Đóng góp và kiểm chéo

### 3. Đóng góp thực tế

- Gán mới OMS cho năm ảnh trong Job #58 và Pose cho bốn ảnh trong Job #62.
- Kiểm lại phần được giao; ghi nhận các quy tắc về seat, cờ review cho trẻ và thứ tự 17 điểm.
- Chuẩn bị báo cáo cá nhân, cập nhật danh tính và liên kết báo cáo để nhóm tổng hợp.
- Reviewer phụ trách hồ sơ chung là **Nguyễn Đăng Khoa — 2A202603168 (E)**. Tôi không nhận phần gán độc lập hoặc kiểm chéo các ảnh của B/C/D khi chưa có bằng chứng công việc đó.

### 4. Ca cụ thể và kết quả review đang lưu

**Trẻ và ghế trẻ tại `d22_wa04.jpg`:** XML có hai đối tượng riêng cùng S3: `child_seat` và `person` với `age=child`, `can_review=true`. Annotation person sau chuẩn hóa là `7fceb871ac636a18-b2`. [Review log](../../qc/review_log.csv) ghi `R_PENDING` ở trạng thái `ignored` với lý do E đã chấp nhận nhãn trẻ; cờ review vẫn được giữ theo guideline. Hai đối tượng cùng seat ở ca này là người và ghế trẻ, không phải hai person trùng ghế. Nhãn này giữ nguyên giữa before và after, không ghi nhận là một lỗi đã sửa.

**Seat tại `d22_wa03.jpg`:** hồ sơ hiện lưu person OMS ở S3/S4 nhưng skeleton ở S3/S5. Mục `QC_SEAT_LINK` vẫn `open`; skeleton `9a8d59567e9aa209-p2` chưa có box person cùng seat S5. Cần đối chiếu hông trên ảnh và export lại after khi đã thống nhất nhãn.

**Belt tại `d22_wa05.jpg`:** person S3 đang có `belt=not_fastened`. Mục `QC_BELT_DARK` vẫn `open` vì ảnh tối và bằng chứng vùng dây cần E kiểm lại. Việc chấp nhận nhãn trẻ trong `R_PENDING` không đồng nghĩa đã chấp nhận nhãn belt.

Tôi đã thông báo hoàn tất lượt kiểm, nhưng báo cáo ghi trạng thái có bằng chứng trong XML và review log hiện tại. Nếu CVAT đã được sửa sau lần export này, cần E xuất lại after và cập nhật log trước khi đánh dấu các mục trên là `fixed`.

## Bằng chứng

### 5. Tệp đối chiếu

- [OMS before](../../exports/before/oms.xml) và [OMS after](../../exports/after/oms.xml): tìm năm tên ảnh thuộc phần A.
- [Pose before](../../exports/before/pose.xml) và [Pose after](../../exports/after/pose.xml): tìm `wa01`, `wa03`, `wa04`, `wa05`.
- [Manifest](../../qc/pack_manifest.jsonl): tên ảnh gốc, kích thước và phạm vi Pose.
- [Phiếu QC](../../qc/qc_form.csv): các mục 3, 4, 5 liên quan đến seat, tuổi/cờ review và belt.
- [Review log](../../qc/review_log.csv): `R_PENDING` ở wa04/wa05, `QC_SEAT_LINK` ở wa03, `QC_BELT_DARK` ở wa05.
- [Báo cáo nhóm](group_report.md): kết quả checker và quyết định Hold của hồ sơ hiện có.

### 6. Kiểm tra và giới hạn

Codex hỗ trợ đối chiếu số lượng nhãn trên CVAT và đọc lại XML khi soạn báo cáo. Năm skeleton đều có 17 ID, nhưng kiểm số lượng không thay thế việc xem vị trí từng điểm. Đặc biệt, XML Pose `wa05` đang đặt cả ID 1–5 là outside, nên chưa đáp ứng điều kiện có mốc đầu của scope; cần reviewer đối chiếu ảnh và ghi căn cứ, không tự đổi các điểm sang visible để đạt ngưỡng.

Ngày 08/12/2026, khi hỗ trợ soạn báo cáo, Codex chạy `& .\.venv\Scripts\python.exe -m oms_lab verify-submission`. Lệnh chưa đạt, báo `d22_wa03.jpg (9a8d59567e9aa209-p2): no person box at seat S5 in final OMS`, khớp mục QC_SEAT_LINK còn mở. Kiểm cấu trúc báo cáo, ánh xạ MSSV với tên tệp, liên kết nội bộ và `git diff --check` đều đạt. Các lệnh do Codex hỗ trợ chạy được phân biệt với thao tác gán nhãn của tôi; báo cáo không nhận kết quả gold, điểm C2 hoặc quyết định Release khi chưa có.

### 7. Tự đánh giá và nguồn hỗ trợ

Tôi đã hoàn thành lượt gán nhãn phần A. Hồ sơ xuất hiện tại còn các mục seat/belt cần cập nhật theo review và căn cứ scope cần làm rõ. Bài học chính là số box/skeleton khớp nhau vẫn chưa đủ: seat phải thống nhất giữa hai task và trạng thái điểm phải phản ánh đúng phần nhìn thấy.

Tài liệu sử dụng: [STUDENT_LAB.md](../../STUDENT_LAB.md), [GUIDELINE.md](../../docs/GUIDELINE.md), [SUBMISSION.md](../../SUBMISSION.md) và cấu hình nhãn trong `config/`. Có sử dụng Codex để giải thích quy trình và 17 điểm Anh–Việt, hỗ trợ thao tác box ban đầu, kiểm số lượng, đối chiếu XML và soạn báo cáo/Git. Tôi chịu trách nhiệm kiểm lại sản phẩm trước khi nộp.

Người viết: **Bùi Văn Thắng — 2A202603150**, ngày 08/12/2026. Xác nhận bàn giao cuối của E thực hiện theo hồ sơ QC sau khi các mục còn mở được xử lý.
