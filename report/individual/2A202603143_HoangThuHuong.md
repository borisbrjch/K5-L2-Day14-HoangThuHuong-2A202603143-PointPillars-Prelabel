# Báo cáo Day 14 — Hoàng Thu Hương — 2A202603143

- Mã học viên dùng với `--student`: `143`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên ảnh BEV của s04f25 và s05f37 có nhiều box điểm thấp ở xa, không có xe thật, nên tôi phải xóa nhiều hơn thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 56 | 2 | 1 | 19.3 |
| `best_config.json` | 12 | 6 | 1 | 10.1 |

> Ghi chú thứ tự: `best_config.json` được tạo lần đầu lúc 18:23 ngày 2026-11-26, trước commit dự đoán `3736bce` (18:38). Commit `b7d6612` (18:16) trước đó chỉ chứa template trống. Sweep đã được chạy lại sau commit dự đoán, ra cấu hình giống hệt lần đầu. Mục 1 giữ nguyên như đã commit.

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 → 0.5` (các tham số khác giữ nguyên như cấu hình gốc).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```text
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s01f51: cấu hình chọn {'score_thr': '0.5'} → 4.3 (tốt nhất có thể 3.8)
  s04f25: cấu hình chọn {'score_thr': '0.5'} → 2.4 (tốt nhất có thể 2.4)
  s05f37: cấu hình chọn {'score_thr': '0.4'} → 4.6 (tốt nhất có thể 3.4)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Chỉ ổn định một phần. Ở 2/3 lần leave-one-out, cấu hình được chọn vẫn là `score_thr 0.5`. Khi bỏ s05f37 ra, sweep lại chọn 0.4 và chấm trên s05f37 được 4.6, so với mức tốt nhất 3.4. Như vậy frame s05f37 (frame có nhiều box thừa nhất, 36 lần xóa ở cấu hình gốc) kéo lựa chọn lên ngưỡng cao. Tôi vẫn chọn 0.5 vì tổng chi phí giảm từ 19.3 xuống 10.1, chủ yếu nhờ số box phải xóa giảm từ 56 xuống 12. Đổi lại, số box phải thêm tăng từ 2 lên 6 vì một số xe thật có điểm tin cậy thấp bị lọc mất. Lưu ý: 0.5 là giá trị lớn nhất trong lưới sweep, nên điểm tối ưu thật có thể nằm cao hơn. Ngoài ra, cấu hình chỉ được tune trên 3 frame.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm 48% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán đúng, số box xoá/thêm/sửa lần lượt là 12/6/1

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 42 | 29 | 3 | 43.1 |

- Loại box tốn công sửa nhất ở tập B: Car

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
