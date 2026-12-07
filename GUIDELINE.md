# Guideline gán nhãn nhóm , Day 21 DMS

Tài liệu tra cứu cho nhóm dùng chung CVAT, được tổng hợp từ [STUDENT_LAB.md §4–5](STUDENT_LAB.md#4-guideline-nhãn-schema-lab-v11), [taxonomy v1.1](config/taxonomy.v1.1.yaml), [skeleton50](config/skeleton50.yaml) và [RULES.md](RULES.md). Không thay thế quy định của giảng viên. Schema v1.1 đang được repo ghi là đề xuất cần duyệt, xem [BLOCKERS.md, B2](BLOCKERS.md). Nếu có chỉ dẫn khác từ giảng viên, nhóm cần thống nhất trước khi gán tiếp.

## 1. Dữ liệu và tổ chức công việc của nhóm

Gói hiện tại là g01: 3 video, mỗi video 640 × 480, 480 frame, CFR 30 fps, dài 16 giây, 9 ảnh landmark tổng hợp và 3 ảnh mặt thật LaPa. Căn cứ: `data/manifests/clips.csv`, `data/README_day21-g01.md` và `data/ATTRIBUTION.md` trên máy nhóm.

- `g01-c1`: video tổng hợp RGB, tag kịch bản `fatigue`.
- `g01-c2`: video tổng hợp xám (`simulated_gray`), không gọi là NIR, tag `distraction`.
- `g01-c3`: video tổng hợp RGB, tag `occlusion`.

Tag kịch bản chỉ là metadata, không phải đáp án trạng thái hoặc khoảng sự kiện. Phải xem video/ảnh để quyết định nhãn.

Nhóm dùng 3 task video chính và một task landmark chính gồm 3 job, mỗi job 4 ảnh theo c1/c2/c3. Người thứ tư gán riêng bản c1 và 3 ảnh tổng hợp của c1 (`-r2`). Người này không xem nhãn của người gán chính trước khi hoàn thành. Mỗi người sửa đúng job được phân, ghi rõ người thực hiện trong báo cáo vì lịch sử cùng tài khoản không phân biệt được từng thành viên.

## 2. Gán trạng thái trên video

Tạo một rectangle track `face_state` quanh mặt tài xế, theo dõi từ frame 0 đến 479 khi mặt quan sát được. Đặt thuộc tính cố định `role=driver`, `driver_id=drv-g01`. Không tạo thêm track trùng cho cùng tài xế.

Đặt các thuộc tính sau trên keyframe, thuộc tính được giữ đến keyframe tiếp theo:

- `eye_left`, `eye_right`: `open`, `half`, `closed`, `occluded`, `unknown`. Trái/phải luôn theo ảnh, không theo giải phẫu tài xế. `open`: mí che <20%, `half`: từ 20% đến <80%, `closed`: ≥80%.
- `eye`: tổng hợp từ hai mắt theo quy tắc ở dưới.
- `mouth`: `closed`, `talk`, `yawn`, `other_open`, `occluded`, `unknown`. Phân biệt ngáp bằng cả đoạn chuyển động, mở miệng không tự động là ngáp. Khẩu trang che kín miệng  đến  `occluded`.
- `head`: `front`, `left`, `right`, `down`, `up`, `unknown`, trái/phải theo ảnh. Guideline không quy định ngưỡng góc số, không tự đặt ngưỡng như thể là quy định khóa học.
- `gaze`: `road`, `mirror`, `cluster`, `side`, `phone`, `other`, `unknown`. Chỉ chọn `phone` khi thấy rõ bằng chứng nhìn điện thoại. Cúi đầu nhìn đùi là `other` theo guideline.

Tổng hợp `eye`, theo thứ tự ưu tiên:

1. Một mắt `occluded`  đến  `eye=occluded`.
2. Nếu không có mắt occluded nhưng một mắt `unknown`  đến  `eye=unknown`.
3. Hai mắt open  đến  open, hai mắt closed  đến  closed.
4. Half kết hợp open/half  đến  half.
5. Closed kết hợp open/half  đến  unknown và `review_reason=asymmetric`.

Khi có trường unknown/occluded hoặc ca cần xem lại, điền `review_reason` thích hợp: `occlusion`, `blur`, `asymmetric`, `ambiguous_target`, `ambiguous_action`, `partial_event`, `missing_frame`, `other`. Khi không cần review dùng `none`. Bật `can_review` khi `review_reason != none`.

Mặc định select là unknown: chưa gán không có nghĩa là false. Khi mặt ra khỏi khung hình, đặt track outside, không kéo nhãn của đoạn trước qua khoảng mất quan sát. Tạo keyframe mới khi trạng thái thay đổi và kiểm tra lại frame ngay trước/sau biên.

## 3. Gán sự kiện theo khoảng frame

Các thuộc tính sự kiện có ba giá trị `unknown`, `true`, `false`:

- `eyes_closed_event`: bằng chứng `eye=closed` liên tục, ít nhất 16 frame (>0,5 giây).
- `yawn_event`: bằng chứng `mouth=yawn` liên tục, ít nhất 30 frame (≥1 giây).
- `phone_event`: bằng chứng `gaze=phone` liên tục, ít nhất 30 frame (≥1 giây).

Tính thời lượng inclusive: n = end − start + 1. Đặt true ở frame bắt đầu và false ở frame `end+1` nếu frame đó còn trong clip.

Ví dụ minh họa quy tắc, không phải nhãn của g01: nhắm mắt frame 100–115 có 16 frame  đến  true tại 100, false tại 116. Nhắm mắt 100–114 có 15 frame, không chạm biên clip  đến  state closed nhưng event false.

- Bằng chứng quan sát được nhưng chưa đủ ngưỡng, không chạm biên clip: giữ state thực tế, event false.
- Không quan sát được bằng chứng do che khuất: event unknown. Không nối event qua unknown/outside.
- Đoạn chạm frame 0 hoặc frame 479: vẫn đặt true cho đoạn có bằng chứng, nếu ngắn hơn ngưỡng thì thêm `review_reason=partial_event`. Công cụ ghi pending, không tính positive.
- Các loại sự kiện khác nhau có thể chồng lên nhau, cùng loại không được có khoảng chồng lặp.

## 4. Gán 50 landmark trên từng ảnh

Trên mỗi ảnh, tạo một box `face`, `role=driver`, `face_uid=<clip_id>-drv`, cùng 7 skeleton. Group box và cả 7 skeleton vào cùng một group. Ví dụ ảnh tổng hợp của c1 dùng `g01-c1-drv`, ảnh thật thuộc clip `g01-c1r` dùng `g01-c1r-drv`. Dùng clip ID trong manifest/frame map, không suy từ số thứ tự frame trong task chung.

Thứ tự điểm cố định, trái/phải theo ảnh:

- `longmaytrai`, p0–p4: từ đầu ngoài đến đầu trong, chia đều tại 0, ¼, ½, ¾, 1. Tối thiểu visible: 3.
- `longmayphai`, p5–p9: từ đầu trong đến đầu ngoài, chia đều. Tối thiểu visible: 3.
- `songmui`, p10–p13: từ đầu trên đến chóp mũi, chia đều. Tối thiểu visible: 2.
- `mattrai`, p14–p21: p14 góc ngoài, p15–17 trên mi trên tại ¼, ½, ¾ bề ngang, p18 góc trong, p19–21 trên mi dưới tại ¾, ½, ¼. Tối thiểu visible: 4.
- `matphai`, p22–p29: p22 góc trong, p23–25 trên mi trên tại ¼, ½, ¾, p26 góc ngoài, p27–29 trên mi dưới tại ¾, ½, ¼. Tối thiểu visible: 4.
- `moingoai`, p30–p41: p30 khóe trái, p31–35 viền trên tại 1/6 đến 5/6, p36 khóe phải, p37–41 viền dưới từ phải sang trái. Tối thiểu visible: 6.
- `moitrong`, p42–p49: p42 khóe trong trái, p43–45 viền trong trên tại ¼, ½, ¾, p46 khóe trong phải, p47–49 viền trong dưới từ phải sang trái. Tối thiểu visible: 4.

Visibility của từng điểm:

- Visible: thấy rõ vị trí điểm.
- Occluded: bị che nhưng vẫn có căn cứ để ước lượng, giữ tọa độ ước lượng và bật occluded.
- Outside: ngoài ảnh hoặc không còn căn cứ xác định, giữ điểm trong skeleton và đặt outside. Không xóa điểm, không dùng (0,0) để biểu diễn điểm mất quan sát.

Nếu cụm có điểm không visible, điền `visibility_reason`: `mask`, `glasses`, `sunglasses`, `hand`, `hair`, `out_of_image`, `blur`, `pose`, `other`, dùng `none` khi phù hợp. Mắt nhắm hoặc môi khép có thể làm điểm trên/dưới trùng nhau, đây là trường hợp hợp lệ.

Không đổi visibility chỉ để đủ số visible tối thiểu. Nếu xuất hiện `VISIBILITY_MIN`, reviewer xem ảnh và ghi quyết định có bằng chứng. Dung sai chấm ảnh tổng hợp theo guideline: visible ±5 px mỗi trục, occluded ±20 px mỗi trục, outside chỉ chấm trạng thái.

## 5. Ba ảnh LaPa

Mỗi job landmark chính có một ảnh LaPa. Chỉ gán mặt được chỉ định trong `data/README_day21-g01.md` trên máy nhóm, tài liệu đó có thông tin nhận diện mặt mục tiêu. Không gán tất cả người trong ảnh.

Gán box, 7 cụm, group và visibility như mục 4. Mặt nghiêng hoặc bị che vẫn phải giữ đủ các điểm, chọn occluded/outside theo bằng chứng.

Theo guideline khóa học, ảnh LaPa được chấm vị trí với dung sai 8% khoảng cách hai khóe mắt ngoài p14–p26. Điểm thiếu/outside tính sai vị trí, dữ liệu không có gold visibility. Dù vậy vẫn phải ghi visibility trung thực, không tự tạo tọa độ khi thiếu căn cứ và không tra nhãn gốc thay cho tự gán.

Ảnh chỉ dùng trong phạm vi bài lab theo attribution của gói. Không đưa ảnh vào báo cáo public, repo hoặc dịch vụ bên ngoài. Bài nộp dùng annotations-only.

## 6. Kiểm tra và review sau khi gán

Save trên CVAT rồi xuất nhãn. Các lệnh chạy từ gốc repo, sau khi hoàn thành lượt đầu:

```powershell
python -X utf8 -m dms_lab export --out exports/before
python -X utf8 -m dms_lab normalize --input exports/before --out work/before
python -X utf8 -m dms_lab check --input work/before --out reports/before
```

Mở `reports/before/report.html`. Flag là đề nghị xem lại, không tự động là lỗi thật. `check` trả mã 2 khi có blocker nhưng vẫn tạo report, mã 1 là lỗi chạy, mã 0 là không có blocker, không đồng nghĩa nhãn hoàn toàn đúng.

Ghi ít nhất 3 flag khác nhau vào `qc/review_log.csv`, đủ `status`, `decision`, `evidence_ref`. Status gồm `confirmed`, `fixed`, `false_positive`, `unresolved`. Ghi clip/frame hoặc ảnh/point ID làm bằng chứng. Một nguyên nhân có thể sinh nhiều flag, không cộng số flag thành số lỗi đã xác nhận.

Sửa trên CVAT, Save và xuất lại vào thư mục mới:

```powershell
python -X utf8 -m dms_lab export --out exports/after
python -X utf8 -m dms_lab normalize --input exports/after --out work/after
python -X utf8 -m dms_lab check --input work/after --out reports/after
python -X utf8 -m dms_lab export --replica 2 --out exports/overlap
python -X utf8 -m dms_lab normalize --input exports/overlap --out work/overlap
python -X utf8 -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

Xuất một lần cho mỗi thư mục đích mới, công cụ không ghi đè export cũ. Trước khi chuẩn hóa các ZIP dùng để nộp, kiểm tra và làm sạch metadata tên thật/email theo [SUBMISSION.md](SUBMISSION.md#kiểm-zip-trước-khi-chuẩn-hóa). Nếu thay ZIP, sinh lại đầu ra từ đúng ZIP đã làm sạch.

Với cấu hình dùng chung hiện tại, lượt chính có 4 ZIP (3 video + 1 landmark), overlap có 2 ZIP. [SUBMISSION.md](SUBMISSION.md) mô tả mô hình tách task theo thành viên nên yêu cầu 6 ZIP chính: đây là khác biệt bố cục bài nộp cần xác nhận với giảng viên trước khi nộp. Không đổi tên hoặc tách ZIP thủ công để giả lập task. Giữ đầy đủ coverage 3 video, 12 ảnh và bản độc lập.

## 7. Quyết định QC và báo cáo

Tính tỷ lệ lỗi đã xác nhận cho từng tầng riêng: frame state, điểm landmark, event. Không cộng mẫu số khác đơn vị.

- Hold: thiếu quyền/reference/guideline hoặc còn lỗi nghiêm trọng chưa phân xử.
- Rework toàn lô: có lỗi hệ thống hoặc tầng nào >10%.
- Rework một phần: tỷ lệ >5% đến 10%, khi không có điều kiện ưu tiên Hold/Rework toàn lô.
- Release: mọi tầng ≤5% và review hoàn tất, đủ điều kiện quyền/reference/guideline.

Hoàn thành `qc/qc_form.csv`, `qc/qc_summary.json`, review log và [khuôn báo cáo](submission/report.md). Đồng thuận không phải accuracy, giảm flag không tự chứng minh nhãn chính xác hơn.

Trước khi bàn giao job: đúng track/driver ID, đủ 50 điểm và cùng group, có lý do cho unknown/visibility, đúng biên event, đã Save, đã xem report và ghi bằng chứng cho các flag được review.
