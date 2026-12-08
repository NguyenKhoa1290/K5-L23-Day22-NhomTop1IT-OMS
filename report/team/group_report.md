# Báo cáo nhóm Day 22 OMS

> Mẫu cho nhóm 5 người. Thay [Điền] bằng thông tin thật. Phần chưa làm ghi “Chưa thực hiện”. Các lệnh, phân công và checklist trong mẫu chưa phải kết quả đã hoàn thành.

## Seat map và bộ dữ liệu

### 1. Thông tin chung

- Tên nhóm / Level / ca: [Điền]
- Mã gói đề / tiền tố ảnh: [Điền; d22_wa hoặc d22_wb]
- Ngày thực hiện / hạn nộp GMT+7: [Điền theo LMS]
- URL fork public: [Điền]
- Trưởng nhóm – mã học viên: [Điền]
- Reviewer – mã học viên: [Điền]
- Người tổng hợp – mã học viên: [Điền]
- Danh sách 5 thành viên: [TEAM.md](../../TEAM.md)
- Commit nộp cuối / tag: [SHA thực tế] / `day22-submission`

### 2. Nguồn dữ liệu và phạm vi

- Nguồn: SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0 theo [quy định dữ liệu](../../docs/DATA_USAGE.md).
- Gói ZIP đã nhận / thư mục giải nén: [Điền; không ghi thông tin tài khoản]
- Lệnh install-pack và kết quả kiểm checksum: [Điền bằng chứng thực tế]
- Manifest: [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl), giữ nguyên bản do install-pack tạo.
- Số ảnh bài làm đã kiểm: [Điền; yêu cầu 20].
- Pose trên 8 ảnh: w01, w03, w04, w05, w08, w09, w13, w20.
- Trong bằng chứng dùng tên JPEG đầy đủ của đúng ca. Demo/calibration không phải ảnh nộp.

### 3. Seat map và calibration

- Seat map: `config/seat_maps/zoe_rear.json`. S3 trái ảnh, S4 giữa, S5 phải ảnh; S1/S2 không quan sát được.
- Cách nhóm xác định ghế theo vị trí hông: [Điền].
- Kết quả calibration d22_c01–d22_c04: [Nhận định thống nhất, bất đồng và cách xử lý].
- Cách áp dụng box phần nhìn thấy, age, belt, occluded, can_review: [Dẫn quy tắc và ví dụ ảnh cụ thể].
- Pose: 17 ID theo phía ảnh; outside không dùng tọa độ để chấm. Ghi cách nhóm kiểm scope theo guideline: [Điền].

### 4. Thiết lập CVAT

- Task OMS / Pose: [Tên hoặc ID task; không ghi token].
- Nhãn cấu hình: `config/cvat_oms_labels.json`, `config/cvat_pose_labels.json`.
- Số ảnh / job thực tế: OMS [ ] / [ ]; Pose [ ] / [ ].
- Kiểm nhập work_noisy.xml trên w11–w20: [Kết quả].
- Người kiểm quyền sửa và export – mã học viên: [Điền, kết quả].

## Before/after và ca khó

### 1. Hồ sơ xuất trước và sau review

- [Before OMS](../../exports/before/oms.xml): [Người xuất – mã học viên; thời điểm; số ảnh].
- [Before Pose](../../exports/before/pose.xml): [Người xuất – mã học viên; thời điểm; số ảnh].
- [After OMS](../../exports/after/oms.xml): [Người xuất – mã học viên; thời điểm; số ảnh].
- [After Pose](../../exports/after/pose.xml): [Người xuất – mã học viên; thời điểm; số ảnh].
- Định dạng yêu cầu: CVAT for images 1.1; mỗi OMS 20 ảnh, mỗi Pose đúng 8 ảnh.

### 2. Kết quả checker

Điền từ summary.json của từng lượt và compare.json, không suy ra số liệu từ cảm nhận.

- Before: [Số ERROR, REVIEW và các chỉ số thực tế có trong output].
- After: [Số ERROR, REVIEW và các chỉ số thực tế có trong output].
- Mã rule đã xử lý / còn lại: [Điền].
- Diễn giải thay đổi: [Tên ảnh, lỗi, cách sửa và bằng chứng].
- Vị trí log cục bộ / người chạy – mã học viên / ngày: [Điền].
- `reports/` và `work/` được gitignore; chép số liệu và lý do cần thiết vào hồ sơ nộp để người chấm đọc được trên fork.
- Checker không xác nhận đầy đủ người bị bỏ sót; không dùng số cảnh báo để suy ra tỷ lệ lỗi so với gold của Coach.

### 3. Đối chiếu gán độc lập

- OMS độc lập: w08, w11, w13, w15, w17. Pose độc lập: w08, w13, w20.
- Người gán lần đầu / người gán độc lập / reviewer – mã học viên: [Điền].
- Hai bản được lưu ở đâu, thời điểm export trước khi mở bản còn lại: [Điền].
- Phạm vi thống nhất: [Tên JPEG, lớp/thuộc tính/điểm đã đối chiếu].
- Bất đồng: [Tên JPEG, hai nhận định và bằng chứng của mỗi bên].
- Kết luận reviewer: [Cách xử lý, người xác nhận, mục review log].
- Nếu không có bất đồng: [Nêu phạm vi và bằng chứng đã kiểm; không chỉ ghi “không lỗi”].

### 4. Ca khó — sao chép khối này cho mỗi ca

- Mã ca: [CASE-01].
- Tên JPEG đầy đủ / annotation ID / seat: [Điền].
- Người phát hiện – mã học viên: [Điền].
- Vấn đề hoặc mã rule: [Điền].
- Nhận định lượt 1 / lượt độc lập: [Điền].
- Bằng chứng trên ảnh và quy tắc guideline: [Điền].
- Thay đổi before → after: [Box, lớp, thuộc tính hoặc ID điểm cụ thể].
- Quyết định reviewer – mã học viên / lý do: [Điền].
- Trạng thái và dòng tương ứng trong review_log.csv: [Điền].

### 5. Pose và scope

- Với từng ảnh: [Tên JPEG; số người đủ scope theo kiểm ảnh; số skeleton thực tế].
- Kiểm 17 ID, phía ảnh và seat trùng box person: [Người kiểm – mã học viên; kết quả].
- Điểm occluded/outside cần giải thích: [Ảnh, person/seat, ID điểm, căn cứ].
- Ca UNCERTAIN_SCOPE hoặc không đủ scope: [Ảnh, số điểm visible, mốc đầu, quyết định và bằng chứng].
- Ca người lớn bế trẻ hoặc nhiều người cùng seat: [Nếu có, cách phân biệt person/skeleton; nếu không có, ghi đã kiểm].

## QC và quyết định bàn giao

### 1. Hồ sơ QC

- [qc_form.csv](../../qc/qc_form.csv): [Người hoàn thiện – mã học viên; ngày]. Đủ 8 câu, yes/no/N/A, bằng chứng và người kiểm.
- [review_log.csv](../../qc/review_log.csv): [Người quản lý – mã học viên].
- Số vấn đề open / confirmed / ignored / fixed: [Điền số thực tế].
- ERROR còn lại và cách xử lý: [Điền].
- REVIEW giữ lại: [Ảnh, rule, bằng chứng, lý do và người xác nhận].
- R_CHILD_REVIEW_FLAG: [Kiểm tuổi và can_review từng ca liên quan].
- Thiếu sót phát hiện bằng mắt nhưng checker không báo: [Điền].

### 2. Đề xuất bàn giao

- Quyết định nhóm đề xuất: [Release / Hold / Rework; chọn sau khi kiểm].
- Căn cứ từ ảnh, hai bản độc lập, checker, QC và review log: [Điền cụ thể].
- Tồn đọng / người phụ trách – mã học viên / thời hạn: [Điền hoặc xác nhận không còn sau khi kiểm].
- Kết quả gold từ Coach: [Chưa được cung cấp / kết quả thực tế có nguồn]. Không tự ghi tỷ lệ lỗi gold.
- Đối chiếu thứ tự trong [RUBRIC.md](../../RUBRIC.md): Rework nếu lỗi box >10%, có từ 3 đơn vị cùng kiểu lỗi, hoặc bỏ sót/gán sai trẻ trong gold; Hold nếu lỗi >5% đến 10% hoặc thuộc tính được chấm <98%; Release nếu lỗi ≤5% và thuộc tính được chấm ≥98%.
- Đây là đề xuất của nhóm; hồ sơ thiếu bằng chứng vẫn có thể cần Hold dù box đạt Release.

### 3. Checklist trước nộp

- [ ] Bốn XML đúng tên, phạm vi và kích thước ảnh gốc.
- [ ] Bản after qua schema; độ đầy đủ pose được kiểm bằng mắt.
- [ ] Đã chạy strip-metadata sau lần export cuối.
- [ ] verify-submission thành công. Output thực tế: [Điền].
- [ ] TEAM.md có 5 mã thật và đúng một báo cáo cho mỗi mã.
- [ ] QC đủ 8 mục, review log có lý do và người kiểm.
- [ ] Không stage JPEG lớp, ZIP, prelabel hoặc thông tin đăng nhập.
- [ ] Commit và tag day22-submission đã push, xem được khi chưa đăng nhập.
- [ ] Cả 5 thành viên nộp URL fork trên LMS.

## Phân công và lệnh chạy lại

### 1. Đóng góp thực tế

Dẫn [TEAM.md](../../TEAM.md), cập nhật theo công việc đã làm.

- A — [Họ tên / mã học viên]: [Ảnh, sản phẩm, liên kết báo cáo cá nhân].
- B — [Họ tên / mã học viên]: [Ảnh, sản phẩm, liên kết báo cáo cá nhân].
- C — [Họ tên / mã học viên]: [Ảnh, sản phẩm, liên kết báo cáo cá nhân].
- D — [Họ tên / mã học viên]: [Phạm vi độc lập, sản phẩm, liên kết báo cáo cá nhân].
- E — [Họ tên / mã học viên]: [Review, QC, kiểm hồ sơ, liên kết báo cáo cá nhân].

### 2. Môi trường và lệnh tái hiện

- Hệ điều hành / Python / môi trường ảo: [Điền].
- Chạy từ gốc repo trong môi trường đã cài dependency.
- Các lệnh dưới đây là quy trình; ghi riêng người chạy – mã học viên, ngày, output và exit code thực tế.

```powershell
python -m pip install -r requirements.txt
python -m pytest -q
python -m oms_lab preflight --config config/lab.yaml
# Thay đường dẫn bằng thư mục giải nén của đúng ca:
python -m oms_lab install-pack --pack "DUONG_DAN_GOI_DA_GIAI_NEN"
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

### 3. Nguồn, công cụ và bonus

- Tài liệu: [STUDENT_LAB.md](../../STUDENT_LAB.md), [GUIDELINE.md](../../docs/GUIDELINE.md), [RUBRIC.md](../../RUBRIC.md), [SUBMISSION.md](../../SUBMISSION.md).
- AI / tài liệu / mã ngoài đã dùng: [Nguồn truy cập được, mục đích, phần nhóm đã tự kiểm lại].
- Bonus: [Không thực hiện / công cụ hoặc thí nghiệm, mã src/, lệnh chạy, test, kết quả, giới hạn].
- Người rà soát báo cáo cuối – mã học viên / ngày: [Điền].