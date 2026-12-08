# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm dùng gói ca chiều `class-b-student` gồm 20 ảnh JPEG tổng hợp
`d22_wb01.jpg` đến `d22_wb20.jpg`. Phạm vi Pose gồm `wb01`, `wb03`,
`wb04`, `wb05`, `wb08`, `wb09`, `wb13` và `wb20`.
Nguồn ảnh là SVIRO / DFKI, Renault Zoe, camera hàng ghế sau, giấy phép
CC BY-NC-SA 4.0. Chi tiết bộ ảnh nằm trong [manifest của ca](../../qc/pack_manifest.jsonl).

Theo [seat map Zoe](../../config/seat_maps/zoe_rear.json), S3 nằm bên trái
ảnh, S4 ở giữa và S5 bên phải. Xác định ghế theo vị trí hông trên bệ ghế.
Camera chỉ quan sát hàng sau, nên S1 và S2 nằm ngoài phạm vi gán.

## Before/after và ca khó

Cả hai lượt có 20 ảnh OMS, 8 ảnh Pose, 41 box và 9 skeleton. After sửa
seat của trẻ `wb20` từ S3 sang S5, khớp ghế và skeleton. Ở `wb11` và
`wb15`, đối chiếu ảnh để giữ S5 cho người ở phía phải. Với `wb13`,
thành ghế và vùng tối che thân trẻ S3 nên after bật `occluded` và
đặt `belt=unknown`.

- `wb08`: rà gối ID 15 của trẻ S3 và đánh dấu hông ID 13 của người
  S5 là `occluded` do áo che mốc khớp.
- `wb20`: rà gối ID 15 và hông ID 12 của trẻ S5. Hông bị tay và áo
  che nên dùng `occluded`.
- `wb13`: chốt trẻ S3 chưa đủ scope Pose. Đầu trẻ quay xuống và chìm
  trong bóng ghế, nên không đủ căn cứ xác nhận mốc đầu ID 1–5 theo
  guideline. Giữ ảnh trong XML Pose và box OMS của trẻ trong after.
- `wb01`: skeleton S3 có 4 điểm visible, mốc đầu occluded. Ghi
  `UNCERTAIN_SCOPE` theo kết luận TV4 đã ghi trong review log, giữ
  skeleton hiện có và box OMS để Coach đối chiếu.

## QC và quyết định bàn giao

Đối chiếu [phiếu QC](../../qc/qc_form.csv) và
[nhật ký review](../../qc/review_log.csv). Checker ghi 0 ERROR ở cả
hai lượt. Có 9 REVIEW gồm 8 cờ `can_review` của trẻ và 1 ca scope `wb01`.

**Đề xuất Release để bàn giao chấm.** Hai ca Pose `wb01` và `wb13`
đã có kết luận và bằng chứng, phiếu QC đã điền đủ tám mục, và review
log không còn mục `open`. Hồ sơ qua `verify-submission`. Coach sẽ
đối chiếu với gold để đánh giá tỷ lệ lỗi và quyết định theo rubric.

## Phân công và lệnh chạy lại

Xem [phân công nhóm](../../TEAM.md). Chạy các lệnh sau từ gốc fork sau khi
lưu đủ hai lượt export.

```text
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
