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
| `best_config.json` | 15 | 6 | 0 | 10.5 |

- Tham số đã đổi trong `best_config.json`: Tăng `score_thr` từ 0.1 lên 0.5; `min_points` giữ ở 0.
- Kết quả leave-one-out:

  ```text
  s01f26: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.2 (tốt nhất có thể 6.2)
  s02f32: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.8 (tốt nhất có thể 2.8)
  s05f31: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.5 (tốt nhất có thể 1.5)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao em vẫn chọn (hoặc không chọn) nó: Cả ba lượt leave-one-out đều chọn cùng cấu hình và đạt chi phí thấp nhất trong lưới đã thử trên frame kiểm tra. Em chọn cấu hình này vì giảm được nhiều hộp thừa và giảm chi phí trên cả ba frame. Tuy nhiên, kết quả chưa hoàn toàn chính xác: vẫn còn 15 hộp cần xóa và 6 hộp cần thêm. Tập A chỉ có 3 frame nên chưa thể khẳng định cấu hình sẽ ổn định trên các cảnh khác.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã chọn trên frame s02f32](../../d14_215/compare/s02f32.jpg)

- `scripts/pp_compare.py` báo giảm 43% công sửa trên tập A (làm tròn), từ 18.3 xuống 10.5.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán tăng `score_thr` để giảm công xóa hộp phù hợp với kết quả trên tập A. Số hộp cần xóa giảm từ 51 xuống 15, số hộp cần thêm tăng từ 3 lên 6, còn số hộp cần sửa vẫn là 0. Chi phí xóa giảm 10.8 nhưng chi phí thêm tăng 3.0, nên tổng chi phí giảm 7.8. Kết quả cũng cho thấy tăng ngưỡng có thể làm mất hộp đúng, vì vậy cấu hình này vẫn cần được kiểm tra và sửa nhãn thủ công.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_215/frames_B.txt --config d14_215/best_config.json --gt d14_215/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 31 | 24 | 7 | 36.8 |

- Loại box tốn công sửa nhất ở tập B: Cyclist và Pedestrian, chủ yếu do khó xác định hướng của vật thể, đặc biệt là người đi bộ. Với một nhóm người đi cùng nhau, em phải đối chiếu ảnh camera 2–3 lần để kiểm tra từng người có cùng hướng di chuyển hay không, từ đó căn hướng cuboid cho từng người.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn:
  - Tập A chỉ có 3 frame nên cấu hình được chọn có thể chưa phù hợp với các cảnh khác.
  - Mô hình được huấn luyện trên KITTI, không học trực tiếp hai lớp Truck và Bus. Việc đổi lớp theo kích thước có thể gây nhầm lẫn.
  - Chi phí sửa được tính theo trọng số quy định, chưa phản ánh thời gian thao tác thực tế trên CVAT.
