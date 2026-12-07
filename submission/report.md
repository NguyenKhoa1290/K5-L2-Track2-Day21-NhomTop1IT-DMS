# BÁO CÁO NHÓM , DAY 21: GÁN NHÃN DMS VÀ KIỂM TRA CHẤT LƯỢNG

## 1. Thông tin nhóm

- Tên nhóm: Top1IT , Lớp/Level: L2A , Gói dữ liệu: g01.
- Lượt hoàn thiện: 07/12/2026, giờ Việt Nam.
- Nhóm trưởng: Nguyễn Đăng Khoa , Mã học viên: 2A202603168.
- Repository: https://github.com/NguyenKhoa1290/K5-L2-NhomTop1IT-Track2-Day21-DMS.
- Tag theo yêu cầu nộp: `day21-submission` (chưa tạo trong lượt này).

Phân công theo thông tin nhóm đã điền: A , Trịnh Xuân Toàn (2A202603121), c1 và landmark c1, B , Phạm Văn Hùng (2A202603161), c2 và landmark c2, C , Lê Đức Lượng (2A202603137), c3 và landmark c2, D , Bùi Văn Thắng (2A202603150), bản độc lập c1 và 3 ảnh tổng hợp. Nguyễn Đăng Khoa phụ trách review, phân xử và gom bài. Các sửa cấu trúc/event do coding agent hỗ trợ được ghi trong review log, nhóm chưa ký hoàn tất phân xử. Phân công landmark của C cần nhóm đối chiếu lại trước khi chốt.

## 2. Dữ liệu, môi trường và quy trình

Phạm vi gồm 3 clip tổng hợp, mỗi clip 16 giây, 480 frame, CFR 30 fps, 12 ảnh landmark (9 tổng hợp, 3 LaPa). c2 là simulated_gray, không phải NIR. Nhóm dùng CVAT chung, chia 3 job landmark theo clip. Mỗi lượt chính có 4 ZIP (3 video và 1 landmark), bản độc lập có 2 ZIP. Cách gộp khác bố cục 6 ZIP chính trong đề, cần giảng viên chấp nhận.

Môi trường: CVAT 2.74.1, Python 3.11.9, dms_lab 1.1.0, guideline dms-lab-v1.1. CVAT khác nhánh 2.75.x đã kiểm thử của repo. Quy trình: gán CVAT  đến  xuất annotations-only  đến  làm sạch metadata tài khoản  đến  normalize/check  đến  review và sửa CVAT  đến  xuất lại  đến  kiểm lại  đến  đo đồng thuận. Export gốc giữ riêng ngoài bài nộp, không nộp ảnh/video. Lệnh tái lập ở [README.md](README.md).

## 3. Ca khó, quyết định và phần chưa hoàn tất

1. Video c2, hành động ngắn: nhóm xác định tài xế đã hạ điện thoại xuống ở cuối đoạn 20–30. Giữ state và biên đã gán, đặt phone_event=false vì chỉ 11 frame, dưới ngưỡng 30. Tương tự, giữ state mắt ở 331–340, đặt eyes_closed_event=false vì đoạn event chỉ 10 frame. Không kéo dài hành động để đủ ngưỡng, các cờ thời lượng/xung đột đã hết.
2. Landmark c2/c3, group và tên cụm: đã sửa để mỗi ảnh có box mặt và 7 skeleton trong một group, sửa nhãn lông mày trùng ở LaPa c3 và role mặt LaPa c2. Giữ nguyên tọa độ điểm. Lượt cuối không còn BAD_GROUP, MISSING_POINT_ID, DUPLICATE_POINT_ID, MISSING_DRIVER.
3. Visibility chưa phân xử: c3 tại source frame 95 (môi ngoài/trong), 170 (mắt trái), 217 (hai mắt) còn outside chưa có lý do và thiếu visible. LaPa c2 có 4 cụm dưới mức visible tối thiểu. Nhóm xác nhận các ca khó này chưa hoàn tất, không tự đổi visibility hoặc gán lý do khi chưa có bằng chứng. Chi tiết ở [qc/pending_review.md](qc/pending_review.md).

Cờ MULTIPLE_DRIVER lượt đầu không chứng minh nhiều tài xế: API có tối đa một shape mỗi frame, biểu diễn shape/track khi export–normalize gây kết quả không phù hợp. Review log ghi false_positive cho cờ này. Giảm flag không thay thế đánh giá độ đúng bằng hình ảnh.

## 4. Kết quả trước và sau

Lượt đầu 18 flag (17 error, 1 review)  đến  cuối 16 flag (0 error, 16 review), cả hai không có blocker. Lượt cuối đủ 1.440 dòng state, 600 điểm landmark, 12 mặt, không có lỗi chuẩn hóa. Event rows giảm 6  đến  4 sau khi bỏ hai event ngắn, không đổi state hành động.

16 review gồm OUTSIDE_REASON 5, VISIBILITY_MIN 9, UNKNOWN_NO_REASON 2. Hai mục unknown thuộc gaze c2 ở frame 332 và 334–337. Chưa có mẫu review thủ công hoàn chỉnh theo từng tầng nên tỷ lệ lỗi đã phân xử và accuracy: chưa đánh giá. Không báo 0% từ việc checker hết error. Mẫu số QC thủ công bằng 0 biểu diễn rate=null, coverage tự động trên không phải mẫu đã chấm.

## 5. Đồng thuận và phân xử

So sánh c1 bằng compare --intersect: 123/480 frame khác ít nhất một thuộc tính (25,625%), event TP=1, FP=1, FN=1, F1=0,5, lấy bản chính làm reference. Landmark 28/150 điểm khác theo tiêu chí công cụ, 122 trong dung sai, NME≈0,01325, chuẩn hóa theo đường chéo box reference.

Bất đồng event cần xem lại ở 230–248 và 278–293, cặp cùng phát hiện 18–35 so với 18–33 lệch cuối 2 frame. Bản độc lập có một event partial được để review, chưa tính confirmed. Chưa hoàn tất phân xử/xác nhận tính độc lập. Đây là đồng thuận giữa người gán, không phải accuracy so với gold.

## 6. Quyết định QC và hạn chế

Trước: Hold. Sau: Hold. Chưa có reference đã phân xử, mẫu kiểm thủ công hoàn chỉnh và review chưa kết thúc, không có nghĩa mọi nhãn còn lại sai. Phiếu QC đã điền đủ 54 dòng, gồm 26 pass và 28 fail. Fail ghi rõ thiếu bằng chứng hoặc còn nội dung chưa phân xử, không tự kết luận nhãn sai. Chưa có chữ ký Release của nhóm trưởng. Nguồn: [qc/qc_summary.json](qc/qc_summary.json), [review log](qc/review_log.csv), [phiếu QC](qc/qc_form.csv).

Hạn chế: video ngắn/phần lớn tổng hợp, không có gold nhóm, cùng tài khoản khó xác định tác giả thay đổi, checker có giới hạn shape/track và chỉ yêu cầu review visibility. Tiếp theo: xử lý danh sách ca khó, phân xử c1, ghi mẫu số/lỗi từng tầng, bổ sung bằng chứng cho các dòng fail và chạy lại QC. Giữ ảnh LaPa trên máy theo attribution của gói.
