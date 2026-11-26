# Báo cáo Day 14 — Nguyễn Gia Huy — 2A202603215

- Mã học viên dùng với `--student`: `215`
- `seed_tag` trong `frames_A.txt`: `709740720d`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số em nghĩ giảm công sửa nhiều nhất: `score_thr`, theo hướng tăng ngưỡng.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Tập A có nhiều hộp thừa cần xóa. Kết quả đo ghi nhận 51 hộp cần xóa và 3 hộp cần thêm. Em dự đoán tăng `score_thr` sẽ loại bớt các hộp dự đoán có độ tin cậy thấp, từ đó giảm công xóa hộp. Tuy nhiên, ngưỡng quá cao có thể loại cả hộp đúng và làm tăng số vật bị bỏ sót.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 51 | 3 | 0 | 18.3 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao em vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_215/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_215/frames_B.txt --config d14_215/best_config.json --gt d14_215/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn:
  - Tập A chỉ có 3 frame nên cấu hình được chọn có thể chưa phù hợp với các cảnh khác.
  - Mô hình được huấn luyện trên KITTI, không học trực tiếp hai lớp Truck và Bus. Việc đổi lớp theo kích thước có thể gây nhầm lẫn.
  - Chi phí sửa được tính theo trọng số quy định, chưa phản ánh thời gian thao tác thực tế trên CVAT.
