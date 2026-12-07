# Các mục cần người review xác nhận

Snapshot: `submission/exports/after/`. Chưa ký hoàn tất, QC Hold. Không đổi visibility hoặc điền lý do chỉ để hết flag.

## Visibility , 14 flag, không phải 14 lỗi độc lập

- c2r, ảnh LaPa: longmaytrai, longmayphai, mattrai, matphai có 0 điểm visible, sinh 4 VISIBILITY_MIN. Xem đúng mặt mục tiêu theo tài liệu gói trên máy nhóm, xác nhận visibility/lý do theo ảnh. Không tra gold LaPa.
- c3 source frame 95: moingoai và moitrong có outside chưa có lý do, thiếu visible, 4 flag.
- c3 source frame 170: mattrai có outside chưa có lý do, thiếu visible, 2 flag.
- c3 source frame 217: mattrai và matphai có outside chưa có lý do, thiếu visible, 4 flag.

Mở [báo cáo sau sửa](after/report.html). Nếu không đủ điểm visible thực sự, giữ trạng thái trung thực, ghi lý do có bằng chứng và quyết định review. VISIBILITY_MIN có thể được chấp nhận sau review, không tự đánh dấu false_positive khi chưa xem.

## Gaze unknown , 2 flag

Video c2 frame 332 và 334–337 có gaze unknown nhưng review_reason none. Reviewer xác định lý do, điền đúng và bật can_review khi cần. Không đổi unknown thành road nếu thiếu bằng chứng.

## Đồng thuận c1

- Bản chính có eyes_closed 230–248, bản độc lập không có event tương ứng.
- Bản độc lập có eyes_closed 278–293, bản chính không có event tương ứng.
- Event đầu: 18–35 so với 18–33, lệch cuối 2 frame, trong tolerance của công cụ.
- 28/150 điểm landmark khác theo dung sai công cụ, bản chính không phải gold. Xem hai bản và ghi kết luận.
- Bản độc lập có một event partial ở biên clip được để review, chưa tính positive confirmed.

Ghi người phân xử, quyết định và bằng chứng, xác nhận người gán độc lập chưa xem bản chính trước khi xong. Nếu sửa nhãn, xuất lại và đo lại từ dữ liệu mới.

## Hoàn tất QC

Mẫu thủ công từng tầng chưa ghi nhận hoàn chỉnh nên QC input để sample_n=0, rate=null. Điền mẫu thực sự đã kiểm và số lỗi đã xác nhận, giữ riêng frame/point/event. Chỉ đổi reference_ok/review_complete khi đã có bằng chứng phân xử và review xong. Tên người phụ trách trong report không thay thế chữ ký hoàn tất.

## Phiếu đã hoàn thiện về hồ sơ

Phiếu qc_form.csv có đủ 54 dòng, gồm 26 pass và 28 fail, không còn ô kết quả trống. Fail nghĩa là chưa đạt điều kiện nghiệm thu do thiếu bằng chứng hoặc còn flag chưa phân xử, không tự kết luận nhãn sai. Codex kiểm tra hồ sơ snapshot final-01. Chưa có xác nhận hình ảnh thủ công hoặc quyết định Release của nhóm trưởng.
