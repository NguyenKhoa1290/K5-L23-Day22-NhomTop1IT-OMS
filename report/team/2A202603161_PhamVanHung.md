# Báo cáo cá nhân Day 22 OMS

- Họ và tên: Phạm Văn Hùng
- Mã học viên / MSSV: 2A202603161
- Nhóm / Level / ca: NhomTop1IT / L2 / class-a (ca sáng)
- Vai trò: B — Gán lần đầu OMS và pose
- Ngày thực hiện: 2026-12-08
- URL fork / commit liên quan: https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS; nhãn của tôi nằm trong export before/after tại commit [`313655d`](https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS/commit/313655dd7d2ca277081420287c2907a134f14a68).
- Hồ sơ chung: [TEAM.md](../../TEAM.md), [báo cáo nhóm](group_report.md).

## Phần việc phụ trách

### 1. Phạm vi được giao

- OMS `d22_wa06.jpg`–`d22_wa10.jpg`; pose `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`. Phối hợp người C để seat của pose wa13/wa20 trùng box person.
- Task / job CVAT: task 52 `class-a-NhomTop1IT-OMS`, job 59; task 53 `class-a-NhomTop1IT-Pose`, job 63.
- Phạm vi thực tế hoàn thành:
  - Job 59: 9 box trên 5 ảnh (4 `child_seat`, 3 `person`, 2 `item`).
  - Job 63: 4 skeleton trên 3 ảnh (wa08 ×2, wa13, wa20). wa09 chưa có skeleton, xem mục 5.
- Phần chưa hoàn thành / thay đổi phân công: không đổi phân công. Skeleton người S5 ở wa09 để `UNCERTAIN_SCOPE`, chờ reviewer (E) quyết.

### 2. Cách thực hiện

- Guideline, seat map và quy tắc áp dụng: `docs/GUIDELINE.md`, `config/seat_maps/zoe_rear.json`. Camera hàng sau chỉ dùng S3 (trái ảnh), S4 (giữa), S5 (phải ảnh); không gán S1/S2. Seat xác định theo chỗ hông đặt trên bệ ghế. Trong 5 ảnh không có ai ngồi giữa nên không dùng S4.
- Box, seat, age, belt, occluded, can_review:
  - Box ôm phần nhìn thấy, không vẽ nốt phần khuất; box chạm mép ảnh khi vật ra ngoài khung (ví dụ ghế trẻ em wa06, wa07).
  - Ghế trẻ em trống vẫn gán `child_seat` (wa06, wa07, wa09).
  - `age=child` chỉ khi có căn cứ: người nhỏ ngồi trên ghế trẻ em (wa08 S3), bật `can_review=true`.
  - `belt=fastened` chỉ khi thấy dây chéo vai–hông. wa08: không thấy dây ở vùng quan sát được → `not_fastened`. wa09: người S5 cúi gập, áo che vùng ngực → `unknown`.
  - `occluded=true` cho ghế trẻ em wa08 vì trẻ ngồi che phần lớn ghế.
- Với prelabel: không áp dụng (wa06–wa10 là ảnh trống, `prelabel=none`).
- Với pose: 17 ID theo phía ảnh (ID chẵn 2–16 bên phải ảnh, ID lẻ 3–17 bên trái ảnh, mũi = 1). Điểm còn căn cứ nhưng bị che gán `occluded`; điểm ra ngoài ảnh hoặc không suy được gán `outside`. Scope: ≥ 6/17 điểm visible và có ít nhất một mốc đầu (ID 1–5) visible hoặc occluded. Skeleton mang thuộc tính `seat` trùng box person.
- Sản phẩm bàn giao / thời điểm / người nhận – mã học viên: nhãn job 59 và 63 đã lưu trên CVAT ngày 2026-12-08, bàn giao cho reviewer Nguyễn Đăng Khoa – 2A202603168 (E), người export task 52 và 53 vào `exports/before/` và `exports/after/`.

## Đóng góp và kiểm chéo

### 3. Đóng góp thực tế

- Công việc 1 — OMS job 59:

  | Ảnh | Nhãn (seat, thuộc tính) |
  |---|---|
  | `d22_wa06.jpg` | `child_seat` S3, trống |
  | `d22_wa07.jpg` | `child_seat` S3 (ghế sơ sinh), trống |
  | `d22_wa08.jpg` | `child_seat` S3, occluded; `person` S3 child / not_fastened / can_review=true; `person` S5 adult / not_fastened |
  | `d22_wa09.jpg` | `child_seat` S3; `person` S5 adult / unknown |
  | `d22_wa10.jpg` | `item` S3 (thùng giấy); `item` S5 (túi) |

- Công việc 2 — Pose job 63:

  | Ảnh | Người | visible / occluded / outside |
  |---|---|---|
  | `d22_wa08.jpg` | trẻ S3 | 10 / 6 / 1 |
  | `d22_wa08.jpg` | người lớn S5 | 10 / 3 / 4 (gối, cổ chân ra ngoài khung) |
  | `d22_wa13.jpg` | em bé S3 | 14 / 3 / 0 |
  | `d22_wa20.jpg` | trẻ S5 | 14 / 3 / 0 |

  Sau lần đặt điểm đầu, đã soát lại skeleton trẻ S3 ở wa08: chuyển ID 5 (tai trái ảnh) sang `outside` vì đầu cúi, tai không còn căn cứ; chỉnh lại vị trí ID 1, 2, 3, 6, 12, 13.
- Hỗ trợ thành viên khác: báo người C seat của person ở wa13 là S3, wa20 là S5 để box OMS khớp skeleton. 

### 4. Gán độc lập hoặc kiểm chéo

- Tôi là người gán lần đầu, không làm lượt độc lập.
- Người gán độc lập lần hai – mã học viên: 2A202603121, trên OMS wa08 và pose wa08, wa13, wa20.
- Cách giữ riêng hai bản: không chia sẻ nhãn job 59/63 với D cho đến khi cả hai đã export.
- Điểm thống nhất / bất đồng: chưa có biên bản đối chiếu từng box/điểm giữa bản của tôi và bản độc lập của D (`work/independent/`). Báo cáo nhóm ghi rõ chưa xác nhận hai lượt hoàn toàn thống nhất.
- Reviewer – mã học viên / kết luận / lý do: Nguyễn Đăng Khoa – 2A202603168. Chấp nhận nhãn trẻ S3 ở wa08 (review log: `R_PENDING`, `ignored`, giữ `can_review=true`). Không yêu cầu sửa box hay skeleton nào trong phạm vi của tôi.

### 5. Một ca đã xử lý

**Ca 1 — pose wa09 chưa đủ scope**

- Tên JPEG / seat: `d22_wa09.jpg`, người S5 (box OMS id 28130).
- Vấn đề: người cúi gập về phía trước, ảnh rất tối. Thấy được tai/vùng đầu nhưng vai, khuỷu, cổ tay, hông phần lớn bị áo và thân che.
- Bằng chứng và quy tắc áp dụng: có mốc đầu nhưng đếm được dưới 6 điểm visible → `UNCERTAIN_SCOPE` theo guideline mục Pose 17; người phụ trách quyết, không xóa box OMS.
- Thay đổi before → after: không đổi; cả before và after đều không có skeleton cho wa09 (pose after: wa09 = 0 skeleton). Reviewer chưa chốt scope; báo cáo nhóm đưa wa09 vào việc còn lại của E.
- Người kiểm lại – mã học viên: Nguyễn Đăng Khoa – 2A202603168 (E).
- Trạng thái và dòng review log: chưa có dòng trong `qc/review_log.csv`. Đề xuất E thêm: `d22_wa09.jpg,UNCERTAIN_SCOPE: người S5 chưa có skeleton,open,"Có mốc đầu nhưng dưới 6 điểm visible do cúi người và ảnh tối",Nguyễn Đăng Khoa - 2A202603168`.

**Ca 2 — tuổi người S5 ở wa08**

- Tên JPEG / seat: `d22_wa08.jpg`, person S5 (id 28128).
- Vấn đề: người có vóc dáng nhỏ, trông khá trẻ.
- Bằng chứng và quy tắc áp dụng: ngồi trực tiếp trên băng ghế, không ngồi ghế trẻ em; guideline chỉ gán `child` khi có căn cứ và không đoán tuổi bằng pixel → giữ `adult`.
- Người kiểm lại – mã học viên: Nguyễn Đăng Khoa – 2A202603168. Trạng thái: giữ nguyên `adult` trong bản after; reviewer không mở vấn đề cho box này.

## Bằng chứng

### 6. Sản phẩm và kiểm tra

- XML liên quan: [before OMS](../../exports/before/oms.xml) và [after OMS](../../exports/after/oms.xml): 9 box ảnh wa06–wa10 (CVAT shape 28124–28132); [before Pose](../../exports/before/pose.xml) và [after Pose](../../exports/after/pose.xml): 4 skeleton wa08 ×2, wa13, wa20 (CVAT shape 28140–28143). Đã đối chiếu: toạ độ, lớp và thuộc tính phần của tôi giống hệt giữa before và after.
- QC / review log: [phiếu QC](../../qc/qc_form.csv) mục 2 dẫn ghế trống wa06 S3, wa07 S3; mục 6 dẫn hai item wa10; mục 4 các trẻ giữ `can_review=true`, gồm wa08. [Review log](../../qc/review_log.csv): `d22_wa08.jpg`, `R_PENDING`, child S3, `ignored`. Ba mục QC open (wa03, wa05, wa20) không thuộc phạm vi OMS của tôi.
- Báo cáo nhóm: [group_report.md](group_report.md), mục "Pose và giới hạn kiểm scope" (wa09 chưa có skeleton) và "Quyết định hiện tại: Hold", việc 4.
- Lệnh trực tiếp chạy: không tự chạy checker. Reviewer E chạy `normalize` và `check` trên before/after ngày 2026-12-08: 0 ERROR, 8 REVIEW (đều `R_PENDING`), không có lỗi thuộc ảnh wa06, wa07, wa09, wa10.
- Commit có đóng góp nếu có: nhãn nằm trong [`313655d`](https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS/commit/313655dd7d2ca277081420287c2907a134f14a68) (E push export); báo cáo này ở commit [`8e6d9a2`](https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS/commit/8e6d9a2).

### 7. Tự đánh giá và xác nhận

- Mức hoàn thành so với phân công: đủ 5 ảnh OMS và 3/4 ảnh pose; nhãn được giữ nguyên qua review. wa09 vẫn chờ reviewer quyết scope; bàn giao chung của nhóm đang ở trạng thái **Hold**.
- Hạn chế / tồn đọng:
  - Toạ độ box và điểm pose chưa đối chiếu gold; box cạnh ngắn ≥ 50 px cần IoU ≥ 0,85 nên mép box cần reviewer xem lại.
  - Ảnh wa09 tối, box ghế trẻ em S3 kém chắc chắn hơn các box khác.
  - Belt chưa có nhãn xác nhận trong gold; giá trị dựa trên quan sát.
- Điều rút ra từ một ca khó: với ảnh tối như wa09, cần tăng sáng/phóng to trước khi quyết có người hay không; và "thấy đầu" chưa đủ để gán skeleton nếu không đạt 6 điểm visible.
- AI / tài liệu / mã ngoài đã dùng: có sử dụng AI theo cho phép của giảng viên; đã khai báo riêng với giảng viên. Đã tự soát lại nhãn trên CVAT.
- Người viết – mã học viên / ngày cập nhật: Phạm Văn Hùng – 2A202603161 / 2026-12-08.
- Reviewer xác nhận – mã học viên / ngày: [Nguyễn Đăng Khoa – 2A202603168 điền sau khi đã kiểm].
