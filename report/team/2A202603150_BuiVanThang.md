# Báo cáo cá nhân Day 22 OMS

- Họ và tên: **Bùi Văn Thắng**
- Mã học viên: **2A202603150**
- Nhóm: **Top1IT**
- Vai trò: **A — Gán nhãn OMS và Pose 17**
- Bộ dữ liệu: **class-a**, ca sáng
- Ngày thực hiện: **08/12/2026**
- Nhánh làm việc: `bvt`; nhánh bàn giao: `main`

## Phần việc phụ trách

Tôi phụ trách Job OMS **#58** của Task **#52**, gồm 5 ảnh `d22_wa01.jpg` đến `d22_wa05.jpg`. Với Pose, tôi làm Job **#62** của Task **#53** trên 4 ảnh `wa01`, `wa03`, `wa04`, `wa05`.

Các ảnh được giao bắt đầu từ ảnh trống. Tôi gán box cho người và ghế trẻ, điền các thuộc tính seat, age, belt, can_review, sau đó gán skeleton cho phần Pose.

| Ảnh | Person | Child seat | Skeleton |
|---|---:|---:|---:|
| d22_wa01.jpg | 1 | 0 | 1 |
| d22_wa02.jpg | 1 | 0 | Không yêu cầu |
| d22_wa03.jpg | 2 | 0 | 2 |
| d22_wa04.jpg | 1 | 1 | 1 |
| d22_wa05.jpg | 1 | 1 | 1 |
| **Tổng** | **6** | **2** | **5** |

Tôi đã hoàn thành **8 box OMS và 5 skeleton**, mỗi skeleton có đủ 17 điểm.

Khi gán box, tôi bám vào phần đối tượng nhìn thấy và kiểm vị trí hông để chọn seat. Camera nhìn hàng ghế sau nên tôi dùng S3, S4, S5 theo seat map. Với trẻ ngồi trên ghế trẻ, tôi gán riêng box `person` và `child_seat`, đồng thời bật `can_review` cho người có `age=child`.

Khi làm Pose, tôi dùng bảng 17 điểm để tránh nhầm thứ tự: điểm 1 là mũi, ID chẵn ở bên phải ảnh, ID lẻ từ 3 ở bên trái ảnh. Tôi phân biệt điểm nhìn thấy, bị che và ngoài ảnh bằng các trạng thái `visible`, `occluded`, `outside`.

## Đóng góp và kiểm chéo

Tôi hoàn thành hai job được giao, kiểm lại các ảnh và xử lý các ca được góp ý trong lượt review. Phần của tôi được tổng hợp cùng nhóm để Nguyễn Đăng Khoa, người phụ trách E, kiểm và hoàn thiện hồ sơ bàn giao.

### Ca sửa seat ở d22_wa03.jpg

Ban đầu tôi gán person bên phải là **S4**, trong khi skeleton của người đó là **S5**. Sau khi kiểm lại, tôi sửa seat của box OMS từ **S4 sang S5** và lưu trên CVAT. Hai người trong ảnh hiện có seat **S3 và S5**, khớp với phần Pose. Thay đổi này đã được đồng bộ vào XML after.

Qua ca này, tôi thấy cần kiểm cùng lúc box và skeleton của một người, vì gán đủ đối tượng vẫn có thể bị lệch thuộc tính giữa hai task.

### Ca trẻ và ghế trẻ ở d22_wa04.jpg

Tôi gán một box `person` cho trẻ và một box `child_seat` cho ghế, cùng seat **S3**. Với person, tôi chọn `age=child` và bật `can_review`. Khi xem cảnh báo `R_PENDING`, tôi giữ cờ này để reviewer kiểm nhãn trẻ theo guideline. Trong review log, ca này đã được E chấp nhận.

### Ca ảnh tối d22_wa05.jpg

Sau góp ý về ảnh tối, tôi kiểm lại vùng dây an toàn của person ở S3 và xác nhận không thấy dây trong vùng quan sát được. Tôi **giữ `belt=not_fastened`** sau khi kiểm lại. Nhãn `age=child`, `can_review=true` và box ghế trẻ được giữ nguyên.

Ca này giúp tôi chú ý hơn đến bằng chứng trên ảnh: ảnh tối cần được xem kỹ trước khi quyết định nhãn belt.

## Bằng chứng

- Công việc trên CVAT: **Task #52 / Job #58** và **Task #53 / Job #62**.
- [OMS before](../../exports/before/oms.xml) và [OMS after](../../exports/after/oms.xml): phần ảnh `wa01`–`wa05`. Seat của person bên phải ở `wa03` đổi từ S4 trong before sang S5 trong after.
- [Pose before](../../exports/before/pose.xml) và [Pose after](../../exports/after/pose.xml): phần ảnh `wa01`, `wa03`, `wa04`, `wa05`.
- [Review log](../../qc/review_log.csv): `QC_SEAT_LINK` ở wa03 đã sửa; `QC_BELT_DARK` ở wa05 đã kiểm và giữ nhãn.
- [Phiếu QC](../../qc/qc_form.csv), [báo cáo nhóm](group_report.md) và [phân công](../../TEAM.md).

Sau khi đồng bộ seat ở `wa03`, lệnh `python -m oms_lab verify-submission` đã chạy thành công. Tôi giữ bản before để nhóm đối chiếu với các thay đổi sau review.

Riêng phần Pose của `wa05`, bản XML đang lưu có cả 5 điểm đầu ở trạng thái outside; tôi cần đối chiếu lại phần này với E theo điều kiện scope trong guideline.

Tôi dùng [guideline của bài](../../docs/GUIDELINE.md) để tra seat map, thuộc tính nhãn và thứ tự 17 điểm. Tôi có sử dụng Codex để giải thích quy trình, tra tên điểm Anh–Việt, hỗ trợ box đầu tiên, kiểm số lượng nhãn và hỗ trợ viết báo cáo, thao tác Git.

Sau bài này, tôi rút ra rằng cần kiểm cả thuộc tính lẫn vị trí nhãn: seat OMS phải khớp Pose, trẻ cần giữ cờ review, còn điểm bị che hoặc ngoài ảnh phải được đánh dấu đúng trạng thái.
