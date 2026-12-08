# Báo cáo nhóm Day 22 OMS — Top1IT

Bản tổng hợp kết quả hiện có ngày 08/12/2026. Hồ sơ dùng để chia sẻ và rà soát trong nhóm; trạng thái bàn giao hiện là **Hold**, chưa phải bản xác nhận đạt cuối cùng.

## Seat map và bộ dữ liệu

### Thông tin nhóm và phạm vi

- Nhóm: Top1IT, theo tên repository `K5-L23-Day22-NhomTop1IT-OMS`.
- Repository: https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS. Quyền truy cập public cần kiểm trước khi nộp.
- Level chính thức và hạn nộp: chưa được cung cấp; lấy theo LMS.
- Bộ dữ liệu: `class-a-student.zip`, ca sáng/class-a; 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`.
- Reviewer, thành viên thứ 5 và người phụ trách tổng hợp: **Nguyễn Đăng Khoa — MSV 2A202603168**.
- Thành viên A: **Bùi Văn Thắng — 2A202603150**. Họ tên và MSV của B–D còn chờ bổ sung tại [TEAM.md](../../TEAM.md).
- Commit/tag nộp cuối: chưa xác nhận. Tag yêu cầu theo đề: `day22-submission`.

### Nguồn và cài đặt dữ liệu

Ảnh cabin render từ SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0. Quy định áp dụng tại [DATA_USAGE.md](../../docs/DATA_USAGE.md). Ảnh lớp, ZIP và prelabel giữ trên máy, không đưa vào fork public.

Gói được giải nén ngoài repository tại `../class-a-student`. Đã chạy `python -m oms_lab install-pack --pack "../class-a-student"` thành công: kiểm SHA-256 và cài 20 ảnh; sinh `work/images.jsonl` và [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl). Manifest demo/calibration được giữ riêng theo starter.

Pose chỉ áp dụng cho 8 ảnh: `wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20`. Trong các tên rút gọn này, `wa01` tương ứng `d22_wa01.jpg`. Không dùng demo/calibration làm ảnh nộp. Chưa có ghi chú calibration thực tế của nhóm để đưa vào báo cáo.

### Quy tắc gán nhãn áp dụng

Seat map `config/seat_maps/zoe_rear.json`: S3 trái ảnh, S4 giữa, S5 phải ảnh; S1/S2 không quan sát được. Xác định seat từ vị trí hông đặt lên ghế, không từ đầu hoặc tay. Box ôm phần nhìn thấy; ghế trẻ trống vẫn cần `child_seat`.

Tuổi trẻ cần có căn cứ từ ảnh và giữ `can_review=true`. Nhãn dây an toàn dựa trên bằng chứng nhìn thấy; trường hợp không đủ căn cứ dùng `unknown`. Pose dùng 17 ID theo phía ảnh: ID chẵn 2–16 bên phải ảnh, ID lẻ 3–17 bên trái ảnh, ID 1 là mũi. Điểm ngoài ảnh hoặc không suy được vị trí dùng outside theo guideline. Người đủ scope cần ít nhất 6 điểm visible và ít nhất một mốc đầu ID 1–5 visible/occluded. Ca chưa đủ căn cứ cần ghi lý do và reviewer quyết định.

### Thiết lập CVAT thực tế

Đã tạo trên CVAT cục bộ `http://localhost:8080`:

- OMS task **52**, `class-a-NhomTop1IT-OMS`: 20 ảnh, 4 job **58–61**, segment size 5, overlap 0. Đã nhập 19 box prelabel trên ảnh 11–20.
- Pose task **53**, `class-a-NhomTop1IT-Pose`: 8 ảnh, 2 job **62–63**, segment size 4, overlap 0; bắt đầu từ ảnh trống.
- OMS độc lập task **54**, job **64**: `wa08`, `wa11`, `wa13`, `wa15`, `wa17`; bắt đầu từ ảnh trống.
- Pose độc lập task **55**, job **65**: `wa08`, `wa13`, `wa20`; bắt đầu từ ảnh trống.

Nhãn lấy từ `config/cvat_oms_labels.json` và `config/cvat_pose_labels.json`; Pose có nhãn `person`, 17 điểm và thuộc tính seat. Việc tạo task, tải ảnh, export và kiểm bằng CLI được Codex hỗ trợ. Liên kết localhost chỉ mở được từ máy đang chạy CVAT.

## Before/after và ca khó

### Sản phẩm đã xuất

Đã export ở cấp task, định dạng CVAT for images 1.1, không kèm JPEG:

- [Before OMS](../../exports/before/oms.xml): 20 ảnh, 40 box.
- [Before Pose](../../exports/before/pose.xml): 8 ảnh, 9 skeleton.
- [After OMS](../../exports/after/oms.xml): 20 ảnh, 40 box.
- [After Pose](../../exports/after/pose.xml): 8 ảnh, 9 skeleton.

Tên ảnh và kích thước đã được đối chiếu manifest. Metadata CVAT đã được loại bỏ khỏi cả bốn XML, giữ nhãn và tọa độ. Before được giữ làm mốc trước sửa. ZIP export gốc before lưu cục bộ trong `work/cvat_exports/`.

Bản độc lập D lưu tại `work/independent/oms.xml` (5 ảnh, 14 box) và `work/independent/pose.xml` (3 ảnh, 4 skeleton). Chưa có biên bản đối chiếu đầy đủ từng box/điểm giữa lượt chính và D, nên báo cáo không xác nhận hai lượt hoàn toàn thống nhất.

### Kết quả kiểm tra trước/sau

Cả hai lượt đều có 20 ảnh được normalize, 40 box, 9 pose; checker `check` trả **0 ERROR và 8 REVIEW**, tất cả REVIEW mang mã `R_PENDING`. Số cảnh báo không giảm sau sửa tuổi vì `can_review=true` của trẻ vẫn được giữ.

Bản OMS after gồm 20 person, 15 child_seat và 5 item. Có 8 person mang age=child. Thuộc tính belt của person gồm 17 `not_fastened`, 3 `unknown`; đây là thống kê nhãn, không phải xác nhận mọi nhãn belt đều đúng.

Lượt `verify-submission` ban đầu phát hiện lỗi liên kết seat ở `wa03`, dù `check` không báo ERROR. Bùi Văn Thắng đã sửa S4 thành S5 trên CVAT; sau khi đồng bộ thuộc tính này vào XML after, `verify-submission` đã đạt. Việc kiểm định dạng không thay thế kiểm ảnh và căn cứ scope. Không có gold của Coach nên chưa tính tỷ lệ lỗi, IoU theo gold hoặc điểm C2.

### Ca 1 — Sửa nhãn tuổi tại d22_wa15.jpg

Người ở S5 trong bản before mang `age=adult`, annotation chuẩn hóa `74ee075b719f8332-b3`. Sau review, người dùng thông báo đã sửa; đối chiếu CVAT xác nhận shape **28111** đã đổi sang `age=child`, giữ `can_review=true`, `belt=not_fastened`, bbox `[600,230,814,569]`.

Bản after đã chứa thay đổi này. Review log ghi **fixed** cho vấn đề tuổi. Việc giữ R_PENDING không phải nhãn tuổi chưa sửa; cờ review vẫn cần được giữ theo guideline.

### Ca 2 — Trẻ trong ảnh tối d22_wa05.jpg

Nguyễn Đăng Khoa xác nhận đã kiểm các ảnh có trẻ và phát hiện trẻ trong ảnh tối, nhưng chưa chỉ rõ tên ảnh tối trong lời xác nhận. Codex kiểm thêm `wa05`, thấy person child S3 và ghế trẻ trong ảnh tối. Không gán lời xác nhận về một ảnh cụ thể cho reviewer khi chưa có thông tin.

Bùi Văn Thắng đã kiểm lại vùng dây an toàn và xác nhận giữ `belt=not_fastened`. Review log chuyển **QC_BELT_DARK** sang **ignored**, ghi rõ người kiểm là A. Nhãn belt giữ nguyên sau review.

### Ca 3 — Seat OMS/Pose tại d22_wa03.jpg

Before có person OMS ở S3/S4 nhưng skeleton ở S3/S5. Bùi Văn Thắng đã sửa seat của person bên phải từ S4 sang S5 và lưu trên CVAT. Codex đối chiếu Job #58, xác nhận S3/S5 rồi đồng bộ riêng giá trị seat vào XML after; các tọa độ và bản before giữ nguyên. Review log ghi **fixed — QC_SEAT_LINK**. `verify-submission` đã đạt sau cập nhật. Đây là đồng bộ thuộc tính đã kiểm trên CVAT, không phải thay toàn bộ XML bằng một lần tải export mới.

### Ca 4 — Độ ôm box tại d22_wa20.jpg

Person child S5 có bbox `[605.50,228.60,859.10,590.07]`. Khi kiểm ảnh gốc, mép dưới box còn dư phần đệm ghế dưới giày. Cần reviewer kiểm lại độ ôm phần người nhìn thấy và cờ occluded. Review log ghi **open — QC_BOX_TIGHTNESS**. Đây là nhận xét kiểm ảnh, chưa phải kết quả đo IoU theo gold.

### Pose và giới hạn kiểm scope

Số skeleton theo ảnh trong bản after: wa01: 1; wa03: 2; wa04: 1; wa05: 1; wa08: 2; wa09: 0; wa13: 1; wa20: 1. Tổng cộng 9 skeleton.

`check` không báo lỗi ID điểm hoặc hình học pose, nhưng độ đầy đủ theo từng người và scope vẫn cần kiểm bằng mắt. Đặc biệt, `wa09` có trong phạm vi pose nhưng chưa có skeleton: cần reviewer xác định người trong ảnh đủ scope hay không và ghi căn cứ. Pose wa05 đang có cả 5 điểm đầu outside; cần đối chiếu điều kiện có mốc đầu trong guideline. Những phần này vẫn cần E rà soát khi bàn giao.

## QC và quyết định bàn giao

### Phiếu QC và review log

[Phiếu QC](../../qc/qc_form.csv) có đủ 8 mục, bằng chứng và người kiểm: **7 yes, 1 no**. Seat wa03 đã sửa; belt wa05 được A kiểm lại và giữ nhãn. Mục còn chưa đạt là độ ôm box/occluded ở wa20. Nội dung ghi rõ phần kiểm của A và phần E duyệt khi bàn giao.

[Review log](../../qc/review_log.csv) có **11 mục**: 8 ignored, 2 fixed, 1 open, 0 confirmed.

- 8 ignored: 7 R_PENDING của trẻ ở wa04, wa05, wa08, wa13, wa17, wa18, wa20 đã được E chấp nhận; thêm QC_BELT_DARK ở wa05 do A kiểm lại và giữ nhãn.
- 2 fixed: wa15 sửa adult thành child; wa03 sửa seat OMS S4 thành S5.
- 1 open: QC_BOX_TIGHTNESS ở wa20.

Cả 8 nhãn trẻ trong after đều giữ can_review=true; không tắt cờ để làm mất cảnh báo. Không có R_CHILD_REVIEW_FLAG trong kết quả check hiện tại.

### Quyết định hiện tại: Hold

Giữ đề xuất **Hold** ở mức hồ sơ nội bộ vì còn vấn đề độ ôm box wa20 và bằng chứng scope pose chưa đầy đủ. `verify-submission` đã đạt về định dạng và schema. Quyết định Hold không dựa trên gold hoặc điểm của Coach.

Nguyễn Đăng Khoa phụ trách điều phối các phần còn lại:

1. Ghi nhận A đã sửa seat wa03 và XML after đã khớp Pose.
2. Ghi nhận kết quả A kiểm belt wa05, giữ not_fastened.
3. Kiểm/chỉnh độ ôm box wa20, kiểm lại occluded.
4. Bổ sung căn cứ scope wa05/wa09 và biên bản đối chiếu với D.
5. Sau sửa, export lại after, chạy normalize/check/compare, strip-metadata và verify-submission; cập nhật QC và review log theo kết quả mới.
6. Thu thập họ tên/MSV và báo cáo thật của B–D; bổ sung Level, hạn LMS, commit/tag cuối. A đã bổ sung danh tính và báo cáo cá nhân.

Chưa có thời hạn nội bộ do nhóm công bố. Không tự đề xuất Release khi các mục này chưa được kiểm lại. C1/C3/C4/C5 và C2 theo gold do Coach đánh giá theo [RUBRIC.md](../../RUBRIC.md).

### Tình trạng bàn giao

Đã có bốn XML, hai CSV QC và manifest; số ảnh/kích thước được đối chiếu; metadata đã bỏ. Sau cập nhật seat wa03, verify-submission đã đạt. Chưa xác nhận tag cuối đã push, fork public hoặc mọi thành viên đã nộp LMS. A đã bổ sung báo cáo cá nhân; ba báo cáo B–D hiện vẫn là khuôn cần thành viên hoàn thiện.

## Phân công và lệnh chạy lại

### Phân công

- A: **Bùi Văn Thắng — 2A202603150**; OMS Job #58 trên wa01–wa05, Pose Job #62 trên wa01, wa03, wa04, wa05. Có 8 box (6 person, 2 child_seat) và 5 skeleton trong XML hiện tại. [Báo cáo cá nhân](2A202603150_BuiVanThang.md) ghi đóng góp và các mục còn cần cập nhật theo review.
- B: OMS wa06–wa10; Pose wa08, wa09, wa13, wa20. Danh tính và đóng góp chi tiết chờ bổ sung.
- C: sửa OMS wa11–wa20 từ prelabel. Danh tính và đóng góp chi tiết chờ bổ sung.
- D: gán độc lập OMS wa08, wa11, wa13, wa15, wa17; Pose wa08, wa13, wa20. Danh tính và biên bản đối chiếu chờ bổ sung.
- E: **Nguyễn Đăng Khoa — 2A202603168**; review trẻ, theo dõi sửa wa15, điều phối QC và tổng hợp hồ sơ. [Báo cáo cá nhân](2A202603168_NguyenDangKhoa.md).

Phân công theo đề và các task đã tạo, không thay thế xác nhận đóng góp thực tế của từng người. Xem [TEAM.md](../../TEAM.md).

### Môi trường và tái hiện

Môi trường đã dùng: Windows, PowerShell, Python 3.11.9; CVAT cục bộ phiên bản 2.74.1. Codex hỗ trợ chạy lệnh; không ghi các lệnh này là do mọi thành viên trực tiếp chạy. 33 test của bộ starter đã đạt trong lần kiểm ban đầu.

Từ gốc repository, sau khi cài dependency theo README:

```powershell
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Các lượt normalize/check/compare và strip-metadata ban đầu đã thực hiện; check before/after đều 0 ERROR, 8 REVIEW. Lượt verify-submission mới nhất sau đồng bộ seat wa03 đã đạt (exit 0), chạy bằng môi trường .venv với sự hỗ trợ của Codex. Vì work/ và reports/ được gitignore, các số liệu cần thiết đã chép vào báo cáo; sau clone cần install-pack đúng gói trước khi chạy các lệnh dùng work/images.jsonl.

### Nguồn và hỗ trợ công cụ

- [Đề bài](../../STUDENT_LAB.md), [guideline](../../docs/GUIDELINE.md), [hướng dẫn nộp](../../SUBMISSION.md), [rubric](../../RUBRIC.md), cấu hình schema trong config/schema/.
- CVAT skeleton: https://docs.cvat.ai/docs/annotation/manual-annotation/shapes/skeletons/.
- Codex hỗ trợ tạo task/job, xuất XML, chạy checker, kiểm ảnh và soạn báo cáo/QC. Kết luận trẻ của E và sửa wa15 được ghi theo thông tin người dùng và đối chiếu dữ liệu. Nhóm chịu trách nhiệm rà soát trước khi nộp.
- Chưa có sản phẩm bonus được xác nhận. Không ghi điểm bonus hoặc kết quả gold chưa có.
