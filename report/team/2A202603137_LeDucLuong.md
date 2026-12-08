# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Lê Đức Lượng
- **MSSV:** 2A202603137
- **Ca học:** Ca sáng (`class-a`)
- **Vai trò:** Người C — Annotator (sửa nhãn OMS từ prelabel)
- **Phạm vi CVAT:** Job 60 (`d22_wa11.jpg`–`d22_wa15.jpg`) và Job 61 (`d22_wa16.jpg`–`d22_wa20.jpg`)

## Phần việc phụ trách

- Tham gia bước Calibration chung của nhóm trên 4 ảnh `d22_c01.jpg`–`d22_c04.jpg` để thống nhất seat map `zoe_rear_v1` (chỉ dùng `S3`, `S4`, `S5`; không gán `S1`, `S2`) và quy ước nhãn theo `docs/GUIDELINE.md`.
- Phụ trách gán và sửa toàn bộ nhãn **OMS (bounding box và thuộc tính)** cho **10 ảnh** thuộc phần prelabel (`work_noisy.xml`) của ca sáng trên CVAT:
  - **Job 60:** `d22_wa11.jpg`, `d22_wa12.jpg`, `d22_wa13.jpg`, `d22_wa14.jpg`, `d22_wa15.jpg`
  - **Job 61:** `d22_wa16.jpg`, `d22_wa17.jpg`, `d22_wa18.jpg`, `d22_wa19.jpg`, `d22_wa20.jpg`
- Loại nhãn thực hiện (CVAT for images 1.1, vẽ bằng Shape):
  - `person`: kiểm tra và gán đúng `seat` (`S3`/`S4`/`S5`), `age` (`adult`/`child`), `belt` (`fastened`/`not_fastened`/`unknown`), bật `can_review=true` cho các ca `age=child`, và đặt cờ `occluded` theo thực tế ảnh.
  - `child_seat`: gán đủ cả ghế trẻ có người ngồi (tách riêng với box `person`, cùng `seat`) lẫn ghế trẻ trống.
  - `item`: gán vật thể đặt trên ghế/`floor`/`other`, loại bỏ các box gán nhầm bộ phận cố định của xe.

## Đóng góp và kiểm chéo

- **Xử lý lỗi prelabel (`work_noisy.xml`):** Đối chiếu trực tiếp từng ảnh gốc từ `d22_wa11.jpg` đến `d22_wa20.jpg` để loại bỏ các lỗi cố ý trong prelabel (sửa mã ghế sai layout `S1`/`S2`, chỉnh lại box ôm sát phần nhìn thấy, bổ sung box `person`/`child_seat` bị thiếu, rà soát lại `age`, `belt` và bật `can_review=true` cho trẻ em).
- **Tuân thủ quy tắc gán độc lập:** Hoàn thành và lưu Job 60, 61 cho lượt xuất `exports/before/oms.xml` mà không trao đổi hay mở nhãn của Người D trên 4 ảnh gán độc lập (`d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`) trước khi cả hai lượt được export.
- **Phối hợp kiểm chéo & giải quyết ca khó:**
  - Phối hợp cùng Người E (Reviewer) rà soát kết quả checker (`reports/before/issues.csv`) và đối chiếu bất đồng với bản gán độc lập của Người D để chốt vào `exports/after/oms.xml`.
  - **Một ca tiêu biểu đã giải quyết (`d22_wa13.jpg` — Job 60):** Trên ghế `S3` có trẻ sơ sinh nằm trong ghế trẻ trong điều kiện vùng tối (dễ nhầm thành 1 box gộp hoặc khó thấy rõ viền ghế trẻ). Đã đối chiếu `docs/GUIDELINE.md` và ảnh mẫu `d22_d02.jpg`, tách thành **2 box riêng cùng `seat=S3`**: box `person` (ID #6, `age=child`, `can_review=true`, kiểm tra lại `belt` theo vùng ngực/vai quan sát được) ôm sát cơ thể trẻ và box `child_seat` (ôm sát viền ghế trẻ, bật `occluded=1` do mép ghế chạm cạnh dưới ảnh). Đồng thời gán túi xách trên ghế `S5` là `item` (ID #5, `seat=S5`). Vì `d22_wa13.jpg` thuộc tập gán độc lập lần 2 (`w13`), giữ kín kết quả để Người E đối chiếu với bản của Người D ở bước CP3.

## Bằng chứng

- **Ảnh bài làm phụ trách (10 ảnh OMS):**
  - Job 60: `d22_wa11.jpg`, `d22_wa12.jpg`, `d22_wa13.jpg`, `d22_wa14.jpg`, `d22_wa15.jpg`
  - Job 61: `d22_wa16.jpg`, `d22_wa17.jpg`, `d22_wa18.jpg`, `d22_wa19.jpg`, `d22_wa20.jpg`
- **Ảnh đối chiếu gán độc lập (OMS):** `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`
- **Tệp sản phẩm & kiểm tra liên quan:**
  - `exports/before/oms.xml` (bản export sau lần gán đầu)
  - `exports/after/oms.xml` (bản export cuối sau khi review và sửa lỗi)
  - `qc/qc_form.csv` và `qc/review_log.csv` (phiếu QC 4 và nhật ký đối chiếu/xử lý vấn đề)
  - `report/team/group_report.md` (mục *Before/after và ca khó* và *Phân công và lệnh chạy lại*)
- **Ghi chú mã annotation / ca sửa cụ thể:**
  - `d22_wa13.jpg` (Job 60, frame 12): 3 đối tượng — `item` (ID #5, `seat=S5`), `person` (ID #6, `seat=S3`, `age=child`, `can_review=true`), và `child_seat` (`seat=S3`, tách riêng với box `person` của trẻ).
  - *(Bổ sung thêm mã issue từ `reports/before/issues.csv` và `qc/review_log.csv` sau khi Người E chạy checker ở CP3.)*
