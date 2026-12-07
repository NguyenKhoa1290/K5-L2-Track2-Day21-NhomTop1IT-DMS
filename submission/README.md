# Day 21 DMS , Top1IT

Nhóm: Top1IT · Lớp: L2A · Gói: g01. Nhóm trưởng: Nguyễn Đăng Khoa , 2A202603168.

Trạng thái: gói kết quả đã gom, QC Hold, còn review thủ công và phân xử đồng thuận. Đọc [báo cáo](report.md), [QC sau sửa](qc/after/report.html) và [các mục cần review](qc/pending_review.md).

## Đóng góp theo thông tin nhóm cung cấp

| Thành viên | Mã học viên | Đóng góp |
|---|---|---|
| Nguyễn Đăng Khoa | 2A202603168 | Nhóm trưởng, phụ trách review/phân xử và QC/gom bài, chưa hoàn tất phân xử. |
| Trịnh Xuân Toàn | 2A202603121 | Gán c1 và landmark c1. |
| Phạm Văn Hùng | 2A202603161 | Gán c2 và landmark c2. |
| Lê Đức Lượng | 2A202603137 | Gán c3 và landmark c2 theo report đã điền, cần nhóm đối chiếu lại phân công landmark. |
| Bùi Văn Thắng | 2A202603150 | Gán độc lập c1 và 3 ảnh tổng hợp. |

Coding agent hỗ trợ xuất/chuẩn hóa/QC, sửa group, nhãn lông mày, role mặt và hai event ngắn theo yêu cầu nhóm. Không tự ký review hình ảnh hoặc đo accuracy từ gold.

## Môi trường và cấu trúc

- CVAT 2.74.1, Python 3.11.9, dms_lab 1.1.0, guideline dms-lab-v1.1.
- `manifest/`: clips và frame map g01.
- `exports/before/`, `exports/after/`: mỗi lượt 4 ZIP, do task landmark gộp 12 ảnh, chia 3 job.
- `exports/overlap/`: 2 ZIP c1 độc lập.
- `normalized/`: dữ liệu chuẩn hóa từ lượt after.
- `qc/`: báo cáo before/after/overlap, agreement, review log, phiếu và quyết định QC.

Đề mô tả 6 ZIP chính theo mô hình landmark tách task từng clip. Cách gộp ở đây cần giảng viên chấp nhận, không tách/đổi tên ZIP giả để đủ số lượng. ZIP chỉ chứa nhãn, đã loại owner/assignee khỏi metadata. Không có ảnh, video, gói đề hoặc thông tin đăng nhập trong bài nộp. Schema v1.1 vẫn được repo ghi là đề xuất cần giảng viên duyệt.

## Chạy lại từ ZIP bài nộp

Chạy từ gốc repo, dùng output mới nếu đã có kết quả trước. Không cần CVAT cho normalize/check/compare:

```powershell
python -m pip install -r requirements.txt
python -X utf8 -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/reproduce_before
python -X utf8 -m dms_lab check --input work/reproduce_before --out reports/reproduce_before
python -X utf8 -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/reproduce_after
python -X utf8 -m dms_lab check --input work/reproduce_after --out reports/reproduce_after
python -X utf8 -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/reproduce_overlap
python -X utf8 -m dms_lab check --input work/reproduce_overlap --out reports/reproduce_overlap
python -X utf8 -m dms_lab compare --ref work/reproduce_after --pred work/reproduce_overlap --intersect --out reports/reproduce_agreement.json
python -X utf8 -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out reports/reproduce_qc_summary.json
```

Kỳ vọng snapshot hiện tại: before 18 flag, after 16 review và 0 error/blocker, overlap 1 review. Overlap báo các clip/ảnh ngoài phạm vi chưa xuất là bình thường. Agreement: 123/480 frame bất đồng, event F1=0,5, landmark 28/150 điểm bất đồng. QC trước/sau Hold, rate=null do chưa có mẫu thủ công đã phân xử.

Review log gồm lịch sử nhiều lượt, issue có thể cùng nguyên nhân hoặc đổi ID khi đổi group. Không cộng số dòng thành số lỗi. Phiếu đã điền đủ 54 dòng, gồm 26 pass và 28 fail. Pass áp dụng bằng chứng tự động. Fail nghĩa là chưa đạt điều kiện nghiệm thu do thiếu bằng chứng hoặc còn mục chưa phân xử, không tự kết luận nhãn sai. Codex kiểm tra hồ sơ, chưa có xác nhận hình ảnh thủ công của nhóm.

## Trước khi nộp

1. Xử lý `qc/pending_review.md`, phân xử c1 và xác nhận tính độc lập.
2. Bổ sung bằng chứng cho các dòng fail, ghi mẫu số/tử số thực tế vào QC input và chạy lại. Không dùng 0% thay cho chưa đánh giá.
3. Đối chiếu phân công landmark của C, xác nhận bố cục ZIP và schema với giảng viên.
4. Nếu sửa CVAT tiếp, xuất snapshot mới và sinh lại after/normalized/QC từ đúng ZIP mới, giữ before nguyên vẹn.
5. Review nội dung public, commit/push, tạo tag `day21-submission` và nộp LMS. Lượt này chưa commit, push hoặc tạo tag.
