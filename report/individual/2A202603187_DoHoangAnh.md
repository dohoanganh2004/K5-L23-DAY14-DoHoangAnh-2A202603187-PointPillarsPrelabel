# Báo cáo Day 14 — Đỗ Hoàng Anh — 2A202603187

- Mã học viên dùng với `--student`: `2A202603187`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Tôi xóa hộp thừa nhiều nhất.
## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 26 | 3 | 1 | 11.3 |
| `best_config.json` | 26 | 3 | 1 | 11.3 |

File `best_config.json` không thay đổi tham số nào so với cấu hình gốc, vẫn là score_thr 0.1 và min_points 0.

Kết quả leave-one-out:

```text
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s02f15: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 4.0 (tốt nhất có thể 4.0)
  s04f00: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 4.1 (tốt nhất có thể 4.1)
  s05f04: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 3.2 (tốt nhất có thể 2.8)
```

Cả ba lượt đều chọn cùng một cấu hình. Tôi giữ cấu hình này vì tổng công sửa của nó là 11.3, thấp nhất trong 15 cấu hình đã thử. Tuy vậy, nó chưa phải tốt nhất trên mọi frame: ở s05f04, công sửa là 3.2, cao hơn mức tốt nhất 0.4. Ngoài ra có tới 6 cấu hình cùng đạt 11.3 (score_thr bằng 0.1 hoặc 0.2), nên 3 frame này chưa đủ để phân biệt chúng.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603187/compare/s05f04.jpg)

Vì cấu hình được chọn trùng với cấu hình gốc, `pp_compare.py` báo giảm 0% công sửa trên tập A (vẫn là 11.3).

Dự đoán của tôi sai trong phạm vi các giá trị đã thử, vì chỉnh score_thr không làm công sửa giảm. Bảng dưới lấy từ `sweep.csv`. Đổi min_points giữa 0, 5 và 10 cho kết quả như nhau.

| score_thr | Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|---:|
| 0.1 (gốc) | 26 | 3 | 1 | 11.3 |
| 0.2 | 26 | 3 | 1 | 11.3 |
| 0.3 | 26 | 5 | 1 | 13.3 |
| 0.4 | 19 | 8 | 1 | 14.2 |
| 0.5 | 7 | 14 | 1 | 16.6 |

Khi tăng lên 0.2, kết quả không đổi. Ở 0.3, số hộp phải xóa không giảm mà phải thêm nhiều hơn 2 hộp. Từ 0.4 trở đi, số hộp phải xóa mới giảm, nhưng số hộp phải thêm tăng lên. Chẳng hạn ở 0.5, tôi bớt được 19 hộp phải xóa, tiết kiệm 5.7 điểm, nhưng phải thêm nhiều hơn 11 hộp, tốn 11 điểm. Tổng cộng công sửa tăng 5.3.

Đúng là hộp thừa chiếm số lượng nhiều nhất, với 26 hộp. Nhưng xóa một hộp chỉ tốn 0.3, còn thêm một hộp tốn 1.0, và lọc mạnh hơn làm mất cả những hộp đúng. Riêng s05f04 giảm từ 3.2 xuống 2.8 ở mức 0.5, còn s02f15 và s04f00 lại tăng lên 8.2 và 5.6. Tôi chưa thử các mức score_thr dưới 0.1.

## 4. Tập B

Số đo trên 12 frame tập B, so với `ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 181 | 14 | 2 | 69.3 |

Tốn công nhất ở tập B là xóa hộp thừa: 181 hộp, tương ứng 54.3 trên tổng 69.3 điểm.

## 5. Giới hạn

- Tôi chỉ dùng 3 frame tập A để chọn cấu hình. Số frame quá ít nên chưa thể kết luận cấu hình này tốt nhất cho các frame khác, kể cả khi đã kiểm bằng leave-one-out.
- Model được huấn luyện trên KITTI và chỉ có ba lớp Car, Cyclist, Pedestrian. Truck và Bus chỉ được suy ra từ kích thước hộp. Trên dữ liệu VF, model có thể bỏ sót hoặc gán sai lớp, nên hộp nào cũng cần người kiểm.
- Nhãn tham chiếu do một mình tôi sửa từ pre-label và chưa có người kiểm lại. Nếu nhãn còn sai hoặc sót, số đo công sửa và cấu hình được chọn cũng bị ảnh hưởng.
- Chi phí sửa được tính bằng công thức có trọng số, không phải thời gian đo thật, nên không thể đổi con số này ra số giờ làm việc.

