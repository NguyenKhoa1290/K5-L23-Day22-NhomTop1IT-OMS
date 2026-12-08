# Báo cáo cá nhân Day 22 OMS

- Họ và tên: Lê Đức Lượng
- Mã học viên / MSSV: 2A202603137
- Nhóm / Level / ca: Top1IT / class-a (ca sáng)
- Vai trò: C — Sửa prelabel OMS (`d22_wa11.jpg`–`d22_wa20.jpg`)
- Ngày thực hiện: 2026-12-08
- URL fork / commit liên quan: https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS; nhãn OMS của tôi nằm trong export before/after tại commit [`313655d`](https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS/commit/313655d) do Reviewer E xuất và đẩy lên repo.
- Hồ sơ chung: [TEAM.md](../../TEAM.md), [báo cáo nhóm](group_report.md).

## Phần việc phụ trách

### 1. Phạm vi được giao

- OMS: sửa 10 ảnh có prelabel `d22_wa11.jpg`–`d22_wa20.jpg` từ `work_noisy.xml`. Pose: không trực tiếp gán, phối hợp với người B (Phạm Văn Hùng — `2A202603161`) để thống nhất `seat` cho `person` trên `d22_wa13.jpg` (`S3`) và `d22_wa20.jpg` (`S5`) khớp với skeleton Pose. Gán độc lập / review / QC: không phụ trách lượt độc lập; phối hợp xử lý phản hồi review từ người E.
- Task / job CVAT: task **52** `class-a-NhomTop1IT-OMS`, **job 60** (`d22_wa11.jpg`–`d22_wa15.jpg`) và **job 61** (`d22_wa16.jpg`–`d22_wa20.jpg`).
- Phạm vi thực tế hoàn thành:
  - **Job 60 (`d22_wa11.jpg`–`d22_wa15.jpg`):** 11 box trên 5 ảnh (7 `person` gồm 5 `adult` + 2 `child`, 2 `child_seat`, 2 `item`).
  - **Job 61 (`d22_wa16.jpg`–`d22_wa20.jpg`):** 12 box trên 5 ảnh (4 `person` gồm 1 `adult` + 3 `child`, 7 `child_seat` gồm cả ghế trống, 1 `item`).
  - **Tổng trong `exports/after/oms.xml` (10 ảnh `wa11`–`wa20`):** **23 box** (11 `person` gồm 6 `adult` + 5 `child`, 9 `child_seat`, 3 `item`).
- Phần chưa hoàn thành / thay đổi phân công: không đổi phân công. Còn 1 mục mở (`QC_BOX_TIGHTNESS` tại `d22_wa20.jpg`, box `person` S5) cần chỉnh lại mép dưới và kiểm lại cờ `occluded` theo review của E trước khi xuất lại `after`.

### 2. Cách thực hiện

- Guideline, seat map và quy tắc áp dụng: `docs/GUIDELINE.md`, `config/seat_maps/zoe_rear.json`. Camera hàng sau Renault Zoe chỉ dùng `S3` (trái ảnh), `S4` (giữa băng sau khi hông nằm giữa), `S5` (phải ảnh); không gán `S1`/`S2`. Trong 10 ảnh `wa11`–`wa20` không có đối tượng ngồi giữa nên chỉ dùng `S3` và `S5`.
- Cách xác định box, seat, age, belt, occluded, can_review:
  - Box ôm phần nhìn thấy; tách riêng 2 box `person` và `child_seat` cùng `seat` khi có trẻ ngồi/nằm trong ghế trẻ (ví dụ `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`, `d22_wa18.jpg`, `d22_wa20.jpg`).
  - Ghế trẻ em trống vẫn gán box `child_seat` (`d22_wa16.jpg` S5, `d22_wa17.jpg` S5, `d22_wa18.jpg` S5, `d22_wa20.jpg` S3).
  - `age=child` khi có căn cứ trẻ trên ghế trẻ/sơ sinh và bật `can_review=true` để tránh `R_CHILD_REVIEW_FLAG`.
  - `belt`: gán `not_fastened` khi vùng vai–ngực quan sát được không thấy dây chéo vai–hông; gán `unknown` khi thiếu căn cứ nhìn thấy (ví dụ `d22_wa12.jpg` person S3).
  - `item`: chỉ gán vật thể rời (hộp `wa12`, túi xách `wa13`, ba lô `wa19`), không gán bộ phận cố định của xe.
- Với prelabel: kiểm tra từng ảnh trên nền 19 box khởi tạo từ `work_noisy.xml` (giữ các box đúng nguồn `file` khi phù hợp, chỉnh sửa/bổ sung thủ công các box thiếu hoặc sai lớp, sai thuộc tính `seat`/`age`/`belt`/`can_review`).
- Với pose: không áp dụng trực tiếp; chỉ đối chiếu mã `seat` với người B trên `d22_wa13.jpg` và `d22_wa20.jpg`.
- Sản phẩm bàn giao / thời điểm / người nhận – mã học viên: nhãn job 60 và 61 đã lưu trên CVAT ngày 2026-12-08, bàn giao cho Reviewer **Nguyễn Đăng Khoa – `2A202603168` (E)** để xuất `exports/before/oms.xml` và `exports/after/oms.xml`.

## Đóng góp và kiểm chéo

### 3. Đóng góp thực tế

- Công việc 1 — Sửa OMS job 60 (`d22_wa11.jpg`–`d22_wa15.jpg`, 11 box):

  | Ảnh | Nhãn trong `exports/after/oms.xml` (lớp, seat, thuộc tính) |
  |---|---|
  | `d22_wa11.jpg` | `person` S3 (`adult`, `not_fastened`); `person` S5 (`adult`, `not_fastened`) |
  | `d22_wa12.jpg` | `person` S3 (`adult`, `unknown`); `item` S5 (hộp) |
  | `d22_wa13.jpg` | `child_seat` S3; `person` S3 (`child`, `not_fastened`, `can_review=true`); `item` S5 (túi xách) |
  | `d22_wa14.jpg` | `person` S3 (`adult`, `not_fastened`) |
  | `d22_wa15.jpg` | `person` S3 (`adult`, `not_fastened`); `child_seat` S5; `person` S5 (`child`, `not_fastened`, `can_review=true` — đã sửa từ `adult`) |

- Công việc 2 — Sửa OMS job 61 (`d22_wa16.jpg`–`d22_wa20.jpg`, 12 box):

  | Ảnh | Nhãn trong `exports/after/oms.xml` (lớp, seat, thuộc tính) |
  |---|---|
  | `d22_wa16.jpg` | `child_seat` S5 (ghế trống) |
  | `d22_wa17.jpg` | `child_seat` S3; `person` S3 (`child`, `not_fastened`, `can_review=true`); `child_seat` S5 (ghế trống) |
  | `d22_wa18.jpg` | `child_seat` S3; `person` S3 (`child`, `not_fastened`, `can_review=true`); `child_seat` S5 (ghế trống) |
  | `d22_wa19.jpg` | `item` S3 (ba lô); `person` S5 (`adult`, `not_fastened`) |
  | `d22_wa20.jpg` | `child_seat` S3 (ghế trống); `child_seat` S5; `person` S5 (`child`, `not_fastened`, `can_review=true` — đang mở `QC_BOX_TIGHTNESS`) |

- Hỗ trợ thành viên khác: phối hợp với Phạm Văn Hùng (`2A202603161` — B) đồng bộ `seat` của `person` trên `d22_wa13.jpg` (`S3`) và `d22_wa20.jpg` (`S5`) để liên kết với skeleton Pose; phối hợp với Nguyễn Đăng Khoa (`2A202603168` — E) rà soát các ca trẻ em trên job 60–61.

### 4. Gán độc lập hoặc kiểm chéo

- Tôi là người gán/sửa lần đầu trên job 60–61, không làm lượt gán độc lập.
- Người gán độc lập lần hai: thành viên D (task 54, job 64) thực hiện OMS độc lập trên 4 ảnh giao với phạm vi của tôi: `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg` (lưu cục bộ tại `work/independent/oms.xml`).
- Cách giữ riêng hai bản: không mở hay trao đổi nhãn với D trên 4 ảnh trên cho đến khi cả hai lượt đã export.
- Điểm thống nhất / bất đồng: theo [báo cáo nhóm](group_report.md), hiện chưa có biên bản đối chiếu đầy đủ từng box giữa lượt chính và bản độc lập của D, nên chưa khẳng định hai lượt hoàn toàn thống nhất.
- Reviewer – mã học viên / kết luận / lý do: **Nguyễn Đăng Khoa – `2A202603168` (E)** (cùng phần kiểm ảnh/XML hỗ trợ bởi Codex):
  - Chấp nhận nhãn trẻ (`R_PENDING`, trạng thái `ignored`, giữ `can_review=true`) trên 4 ảnh: `d22_wa13.jpg`, `d22_wa17.jpg`, `d22_wa18.jpg`, `d22_wa20.jpg`.
  - Xác nhận sửa lỗi tuổi (`fixed`) trên `d22_wa15.jpg` ghế S5.
  - Mở 1 vấn đề `open` (`QC_BOX_TIGHTNESS`) trên `d22_wa20.jpg` ghế S5 để chỉnh độ ôm sát mép dưới box `person` và kiểm lại `occluded`.

### 5. Các ca đã xử lý và tồn đọng

**Ca 1 — Sửa nhãn tuổi tại `d22_wa15.jpg` (đã `fixed` ở bản `after`)**

- Tên JPEG / annotation ID / seat: `d22_wa15.jpg`, CVAT shape **28111**, annotation before chuẩn hóa `74ee075b719f8332-b3`, ghế `S5`.
- Vấn đề before / mã rule: trong `exports/before/oms.xml`, box `person` (nguồn `file` từ prelabel, bbox `[600.00, 230.00, 814.00, 569.00]`) bị để `age=adult` dù đã bật `can_review=true`; checker báo `R_PENDING`.
- Bằng chứng trên ảnh và quy tắc áp dụng: đối tượng ngồi trong ghế trẻ em (`child_seat` S5), đủ căn cứ theo `docs/GUIDELINE.md` để gán `age=child` và giữ `can_review=true`.
- Thay đổi before → after: đổi thuộc tính `age` từ `adult` → **`child`**, giữ nguyên `can_review=true`, `belt=not_fastened` và bbox `[600.00, 230.00, 814.00, 569.00]` trong `exports/after/oms.xml`. Người lớn ở ghế `S3` trong cùng ảnh không thay đổi.
- Người kiểm lại – mã học viên: Nguyễn Đăng Khoa – `2A202603168` (E).
- Trạng thái và dòng review log: **`fixed`** tại dòng 6 của [qc/review_log.csv](../../qc/review_log.csv) (và mục *Ca 1* trong [group_report.md](group_report.md)).

**Ca 2 — Tách 2 box trẻ em và ghế trẻ trong vùng tối tại `d22_wa13.jpg`**

- Tên JPEG / annotation ID / seat: `d22_wa13.jpg` (job 60, frame 12), annotation `a227a59d85cedf62-b2`, ghế `S3`.
- Vấn đề before / mã rule: trẻ sơ sinh mặc yếm xanh nằm trong ghế trẻ trong vùng tối (dễ nhầm thành 1 box gộp hoặc khó phân biệt viền ghế trẻ); checker báo `R_PENDING` do bật `can_review=true`.
- Bằng chứng trên ảnh và quy tắc áp dụng: đối chiếu `docs/GUIDELINE.md` và ảnh mẫu `d22_d02.jpg`, tách thành 2 box riêng cùng `seat=S3`: `person` (`[124.99, 384.86, 318.50, 637.70]`, `age=child`, `belt=not_fastened`, `can_review=true`) và `child_seat` (`[87.00, 332.40, 387.00, 639.00]`), đồng thời giữ box `item` túi xách trên `S5` (`[577.00, 312.00, 821.00, 524.00]`).
- Thay đổi before → after: giữ nguyên trong `exports/after/oms.xml`.
- Người kiểm lại – mã học viên: Nguyễn Đăng Khoa – `2A202603168` (E).
- Trạng thái và dòng review log: **`ignored`** tại dòng 5 của [qc/review_log.csv](../../qc/review_log.csv) (E đã kiểm ảnh và chấp nhận nhãn trẻ, giữ `can_review=true`).

**Ca 3 — Độ ôm box chưa đạt tại `d22_wa20.jpg` (đang `open`, ảnh hưởng Hold)**

- Tên JPEG / annotation ID / seat: `d22_wa20.jpg` (job 61), annotation trẻ `693a2f20979fcd5f-b2`, ghế `S5`.
- Vấn đề before / mã rule: `QC_BOX_TIGHTNESS` — box `person` S5 (`[605.50, 228.60, 859.10, 590.07]`, `occluded=0`) có mép dưới còn dư vùng đệm ghế dưới phần giày nhìn thấy.
- Bằng chứng trên ảnh và quy tắc áp dụng: theo `docs/GUIDELINE.md`, box phải ôm sát phần người nhìn thấy và kiểm lại cờ `occluded` (mục QC 7).
- Thay đổi before → after: chưa chỉnh sửa trong `exports/after/oms.xml` hiện tại.
- Người kiểm lại – mã học viên: Codex (kiểm ảnh/XML), chờ Nguyễn Đăng Khoa – `2A202603168` (E) và người gán thống nhất chỉnh trên CVAT.
- Trạng thái và dòng review log: **`open`** tại dòng 11 của [qc/review_log.csv](../../qc/review_log.csv) (và mục QC 7 đang là `no` trong [qc/qc_form.csv](../../qc/qc_form.csv), *Ca 4* trong [group_report.md](group_report.md)). Đây là một trong các lý do hồ sơ nhóm hiện giữ trạng thái **Hold**.

## Bằng chứng

### 6. Sản phẩm và kiểm tra

- XML liên quan: [before OMS](../../exports/before/oms.xml) và [after OMS](../../exports/after/oms.xml) — 10 ảnh `d22_wa11.jpg`–`d22_wa20.jpg` (23 box). Sự khác biệt duy nhất giữa `before` và `after` trong phạm vi của tôi là `d22_wa15.jpg` ghế `S5` đổi `age=adult` → `age=child`.
- QC / review log:
  - [Phiếu QC](../../qc/qc_form.csv): mục 1 (nhận diện đủ trẻ ở `wa13`, `wa15`, `wa17`, `wa18`, `wa20`), mục 2 (ghế trẻ trống `wa16 S5`, `wa17 S5`, `wa20 S3`), mục 4 (`wa15` đã sửa `adult` → `child` và giữ `can_review=true`), mục 6 (3 `item` hợp lệ ở `wa12`, `wa13`, `wa19`, không dính `R_SMALL_ITEM`) đều đạt `yes`; mục 7 đang `no` do `QC_BOX_TIGHTNESS` ở `wa20`.
  - [Review log](../../qc/review_log.csv): 6 dòng liên quan đến phạm vi của tôi — 4 dòng `R_PENDING` (`ignored`) tại `d22_wa13.jpg` (`a227a59d85cedf62-b2`), `d22_wa17.jpg` (`1de5b86e08166adf-b3`), `d22_wa18.jpg` (`a9386ad6dd959ee4-b3`), `d22_wa20.jpg` (`693a2f20979fcd5f-b2`); 1 dòng `R_PENDING` (`fixed`) tại `d22_wa15.jpg` (`74ee075b719f8332-b3`); và 1 dòng `open` (`QC_BOX_TIGHTNESS`) tại `d22_wa20.jpg`.
- Báo cáo nhóm: [group_report.md](group_report.md), mục *Ca 1 — Sửa nhãn tuổi tại d22_wa15.jpg*, *Ca 4 — Độ ôm box tại d22_wa20.jpg*, và *Quyết định hiện tại: Hold* (việc 3).
- Lệnh trực tiếp chạy: tôi không tự chạy bộ lệnh `oms_lab` trên máy cá nhân. Theo báo cáo của Reviewer E ngày 2026-12-08, `normalize` và `check` trên `before`/`after` trả **0 ERROR, 8 REVIEW** (toàn bộ là `R_PENDING`, không có `R_CHILD_REVIEW_FLAG` hay `E_SEAT_LAYOUT` trong `wa11`–`wa20`); `verify-submission` hiện dừng ở lỗi liên kết seat Pose của `d22_wa03.jpg` (ngoài phạm vi của tôi).
- Commit có đóng góp: nhãn OMS xuất trong [`313655d`](https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS/commit/313655d); báo cáo cá nhân được merge qua PR #1 ([`02f1168`](https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS/commit/02f1168)) và cập nhật tiếp cùng `TEAM.md` sau khi kéo phần review của E.

### 7. Tự đánh giá và xác nhận

- Mức hoàn thành so với phân công: hoàn thành 10/10 ảnh OMS được giao (job 60–61, 23 box), qua schema 0 ERROR, đã sửa lỗi tuổi `d22_wa15.jpg`; còn 1 mục `open` (`QC_BOX_TIGHTNESS` tại `d22_wa20.jpg`) cần chỉnh trước khi nhóm chuyển từ **Hold** sang bàn giao cuối.
- Hạn chế / tồn đọng:
  - Cần thu gọn mép dưới box `person` S5 ở `d22_wa20.jpg` để đảm bảo độ khít `IoU ≥ 0.85` với cạnh ngắn `≥ 50 px`.
  - Một số box `person`/`child_seat` chạm mép ảnh (`ybr=639`/`640`, `xtl=0`, `xbr=960`) hiện đang để `occluded=0` (ví dụ `child_seat` S3 trên `wa13`, `wa17`, `wa18`, `wa20`); cần phối hợp E rà soát thống nhất cờ `occluded` toàn bộ tập.
  - Chưa đối chiếu chi tiết từng box với bản độc lập của D trên 4 ảnh `wa11`, `wa13`, `wa15`, `wa17` và chưa có kết quả gold của Coach.
- Điều rút ra từ một ca khó: không nên tin mặc định vào nhãn khởi tạo `work_noisy.xml` (như `d22_wa15.jpg` vẫn để `age=adult` dù là trẻ ngồi ghế trẻ, và cần chủ động tách 2 box `person` + `child_seat` cùng `seat` kèm `can_review=true` như ở `d22_wa13.jpg`), đồng thời cần zoom sát mép giày/cạnh dưới để giữ độ khít box đạt chuẩn IoU.
- AI / tài liệu / mã ngoài đã dùng: tham khảo `STUDENT_LAB.md`, `docs/GUIDELINE.md`, `SUBMISSION.md`, `RUBRIC.md`, ảnh mẫu `d22_d02.jpg`, `demo/checkpoints/D3_corrected.xml`; sử dụng trợ lý AI để giải thích quy ước nhãn (`can_review`, tách box `person`/`child_seat`), rà soát ca `d22_wa13.jpg` và hỗ trợ biên tập báo cáo cá nhân dựa trên các tệp XML/QC thực tế trong repo. Đã tự kiểm tra lại toàn bộ số liệu và nhãn.
- Người viết – mã học viên / ngày cập nhật: Lê Đức Lượng – 2A202603137 / 2026-12-08.
- Reviewer xác nhận – mã học viên / ngày: [Nguyễn Đăng Khoa – 2A202603168 điền sau khi đã kiểm].
