# Báo cáo nhóm Day 22 OMS — Top1IT

Bản tổng hợp cập nhật ngày 09/12/2026. E đã xác nhận cả 8 mục QC đều đạt; bản after được xuất lại và verify-submission thành công. Nhóm vẫn còn các dữ liệu nộp cần hoàn thiện: thông tin thành viên D, Level/hạn LMS, rà scope pose wa09 và xác nhận trạng thái cuối trước commit/tag.

Phần gold của Coach chưa có, nên báo cáo này không khẳng định kết quả điểm C2 hoặc quyết định Release theo tỷ lệ IoU/thuộc tính của gold.

## Seat map và bộ dữ liệu

### Thông tin nhóm và phạm vi

- Nhóm: Top1IT, theo tên repository `K5-L23-Day22-NhomTop1IT-OMS`.
- Repository: https://github.com/NguyenKhoa1290/K5-L23-Day22-NhomTop1IT-OMS. Quyền truy cập public cần kiểm trước khi nộp.
- Level chính thức và hạn nộp: chưa được cung cấp; lấy theo LMS.
- Bộ dữ liệu: `class-a-student.zip`, ca sáng/class-a; 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`.
- Trưởng nhóm, reviewer E và người phụ trách tổng hợp: **Nguyễn Đăng Khoa — 2A202603168**.
- A: **Bùi Văn Thắng — 2A202603150**; B: **Phạm Văn Hùng — 2A202603161**; C: **Lê Đức Lượng — 2A202603137**. Danh tính D còn chờ bổ sung tại [TEAM.md](../../TEAM.md).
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

Lượt verify-submission trước đây phát hiện lỗi seat wa03. Sau khi cập nhật CVAT, OMS đã có person S3/S5 khớp Pose; xuất lại after và verify-submission thành công. Không có gold của Coach nên chưa tính tỷ lệ lỗi, IoU theo gold hoặc điểm C2.

### Ca 1 — Sửa nhãn tuổi tại d22_wa15.jpg

Người ở S5 trong bản before mang `age=adult`, annotation chuẩn hóa `74ee075b719f8332-b3`. Sau review, người dùng thông báo đã sửa; đối chiếu CVAT xác nhận shape **28111** đã đổi sang `age=child`, giữ `can_review=true`, `belt=not_fastened`, bbox `[600,230,814,569]`.

Bản after đã chứa thay đổi này. Review log ghi **fixed** cho vấn đề tuổi. Việc giữ R_PENDING không phải nhãn tuổi chưa sửa; cờ review vẫn cần được giữ theo guideline.

### Ca 2 — Trẻ trong ảnh tối d22_wa05.jpg

Nguyễn Đăng Khoa xác nhận đã kiểm các ảnh có trẻ và phát hiện trẻ trong ảnh tối, nhưng chưa chỉ rõ tên ảnh tối trong lời xác nhận. Codex kiểm thêm `wa05`, thấy person child S3 và ghế trẻ trong ảnh tối. Không gán lời xác nhận về một ảnh cụ thể cho reviewer khi chưa có thông tin.

Sau góp ý về ảnh tối, Bùi Văn Thắng kiểm lại vùng dây an toàn và giữ `belt=not_fastened`. E đã xác nhận mục belt đạt; review log đóng **ignored — QC_BELT_DARK** theo kết quả review. Nhãn belt giữ nguyên sau khi kiểm lại.

### Ca 3 — Seat OMS/Pose tại d22_wa03.jpg

Before có person OMS ở S3/S4 nhưng skeleton ở S3/S5. Bùi Văn Thắng kiểm lại và sửa seat của person bên phải từ S4 sang S5 trên CVAT. Hai person hiện ở S3/S5, khớp Pose. E đã xác nhận seat đạt và xuất lại after; `verify-submission` thành công, review log ghi **fixed — QC_SEAT_LINK**.

### Ca 4 — Độ ôm box tại d22_wa20.jpg

Person child S5 có bbox `[605.50,228.60,859.10,590.07]`. Khi kiểm ảnh gốc, mép dưới box còn dư phần đệm ghế dưới giày. Cần reviewer kiểm lại độ ôm phần người nhìn thấy và cờ occluded. Đây là nhận xét kiểm ảnh, chưa phải kết quả đo IoU theo gold. E đã xác nhận box/Occluded đạt; review log đóng **ignored — QC_BOX_TIGHTNESS** theo quyết định E.

### Pose và giới hạn kiểm scope

Số skeleton theo ảnh trong bản after: wa01: 1; wa03: 2; wa04: 1; wa05: 1; wa08: 2; wa09: 0; wa13: 1; wa20: 1. Tổng cộng 9 skeleton.

`check` không báo lỗi ID điểm hoặc hình học pose, nhưng độ đầy đủ theo từng người và scope vẫn cần kiểm bằng mắt. Đặc biệt, `wa09` có trong phạm vi pose nhưng chưa có skeleton: cần reviewer xác định người trong ảnh đủ scope hay không và ghi căn cứ; không tự kết luận đây là bỏ sót hoặc hợp lệ khi chưa có bằng chứng.

## QC và quyết định bàn giao

### Phiếu QC và review log

[Phiếu QC](../../qc/qc_form.csv) có đủ 8 mục, bằng chứng và người kiểm: **8 yes, 0 no** theo xác nhận cuối của Nguyễn Đăng Khoa — 2A202603168 (E). Nhận xét kỹ thuật trước đó được giữ trong review log; lỗi seat wa03 đã sửa và kiểm lại bằng verify-submission.

[Review log](../../qc/review_log.csv) có **11 mục**: 9 ignored, 2 fixed, 0 open, 0 confirmed.

- 7 ignored: R_PENDING của trẻ ở wa04, wa05, wa08, wa13, wa17, wa18, wa20; E đã chấp nhận nhãn trẻ theo thông tin cung cấp.
- 2 fixed: wa15 sửa adult thành child; wa03 sửa seat OMS để khớp Pose.
- 2 ignored bổ sung: nhận xét belt wa05 và box wa20, E chấp nhận nhãn sau review. Không còn mục open.

Cả 8 nhãn trẻ trong after đều giữ can_review=true; không tắt cờ để làm mất cảnh báo. Không có R_CHILD_REVIEW_FLAG trong kết quả check hiện tại.

### Quyết định bàn giao sau xác nhận QC

Nguyễn Đăng Khoa — 2A202603168 (E) xác nhận cả 8 câu hỏi QC đều đạt. Các nhận xét belt wa05 và box wa20 được E chấp nhận; lỗi seat wa03 được sửa trên CVAT và kiểm lại. Không còn mục open trong review log. Đề xuất bàn giao theo kết luận kiểm ảnh của E; không đồng nhất đề xuất này với Release tự động theo tỷ lệ lỗi gold của Coach.

Bản after mới đã xuất; checker vẫn có 0 ERROR, 8 R_PENDING do giữ can_review=true. verify-submission trả “Submission format and final annotation schema OK”. E đã xác nhận QC hình ảnh; phần ghi căn cứ scope wa09 và biên bản so sánh chi tiết với D vẫn nên bổ sung để người chấm đối chiếu được, không tự ghi đã có tài liệu đó.

### Tình trạng bàn giao

Đã có bốn XML, hai CSV QC và manifest; tên/kích thước ảnh khớp manifest, metadata đã bỏ, verify-submission đạt về định dạng và schema. Hồ sơ trước xác nhận QC được lưu cục bộ trong work/before_final_qc_confirmation/ để truy vết.

Đã bổ sung danh tính và báo cáo cá nhân của A, B, C, E. D cần hoàn thiện thông tin và báo cáo; nhóm còn cần điền Level/hạn LMS, kiểm repo public, commit và tag day22-submission, rồi từng thành viên nộp LMS. Chưa xác nhận các bước nộp này hoàn tất.

## Phân công và lệnh chạy lại

### Phân công

- A: **Bùi Văn Thắng — 2A202603150**; OMS Job #58 trên wa01–wa05, Pose Job #62 trên wa01, wa03, wa04, wa05. Hoàn thành 8 box OMS (6 person, 2 child_seat) và 5 skeleton; sửa seat wa03, kiểm lại và giữ nhãn belt wa05. [Báo cáo cá nhân](2A202603150_BuiVanThang.md).
- B: **Phạm Văn Hùng — 2A202603161**; OMS wa06–wa10, Pose wa08, wa09, wa13, wa20. [Báo cáo cá nhân](2A202603161_PhamVanHung.md).
- C: **Lê Đức Lượng — 2A202603137**; sửa OMS wa11–wa20 từ prelabel. [Báo cáo cá nhân](2A202603137_LeDucLuong.md).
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

Các lượt normalize/check/compare và strip-metadata đã thực hiện; check before/after đều 0 ERROR, 8 REVIEW. Lượt verify-submission trước dừng ở seat Pose wa03; sau sửa và xuất lại after, lượt mới nhất thành công về định dạng và schema. Vì work/ và reports/ được gitignore, các số liệu cần thiết đã chép vào báo cáo; sau clone cần install-pack đúng gói trước khi chạy các lệnh dùng work/images.jsonl.

### Nguồn và hỗ trợ công cụ

- [Đề bài](../../STUDENT_LAB.md), [guideline](../../docs/GUIDELINE.md), [hướng dẫn nộp](../../SUBMISSION.md), [rubric](../../RUBRIC.md), cấu hình schema trong config/schema/.
- CVAT skeleton: https://docs.cvat.ai/docs/annotation/manual-annotation/shapes/skeletons/.
- Codex hỗ trợ tạo task/job, xuất XML, chạy checker, kiểm ảnh và soạn báo cáo/QC. Kết luận trẻ của E và sửa wa15 được ghi theo thông tin người dùng và đối chiếu dữ liệu. Nhóm chịu trách nhiệm rà soát trước khi nộp.
- Chưa có sản phẩm bonus được xác nhận. Không ghi điểm bonus hoặc kết quả gold chưa có.
