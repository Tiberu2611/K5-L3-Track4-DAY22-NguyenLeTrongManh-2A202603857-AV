# Báo cáo Day 22 · Nhánh AV · Nguyen Le Trong Manh · 2A202603857

Môi trường: Python 3.12.16, numpy 2.5.5, máy Intel Core i5-10210U 1.60GHz (Windows 11). Lệnh đã chạy: `python run_all.py all`, `python run_all.py reliability`, `python run_all.py select`, `python run_all.py latency` (đo lại, đặt `OPENBLAS_NUM_THREADS=1`), `python verify.py --rerun`.

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---|---|---|---|---|---|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

Giai đoạn mất vật nhiều nhất là `box_or_merge` (40/42 FN ở easy, 125/149 ở hard): vật còn điểm và có hộp gần đó, nhưng hộp lệch tâm quá 2 m hoặc bị gộp với vật khác. Tách mặt đường không làm mất vật nào.

Precision thấp (0.0694 ở easy khi không có lỗi) dù recall cao (0.8333) vì pipeline không phân loại: mọi cụm qua được bộ lọc kích thước đều thành hộp, trong khi cột, tường, cây không có nhãn. Ở easy, 2710/2815 FP là `clutter`.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Trung bình seed 0–4, `ground_dist` 0.15 m, gom cụm grid (`results.json["sweep"]["mean_over_seeds"]`):

| Mức | Ô lưới (m) | P | R | mean IoU |
|---|---|---|---|---|
| easy | 0.2 | 0.0462 | 0.8748 | 0.4130 |
| easy | 0.3 | 0.0691 | 0.8303 | 0.6281 |
| easy | 0.5 | 0.0850 | 0.7604 | 0.8253 |
| hard | 0.2 | 0.0604 | 0.7943 | 0.3316 |
| hard | 0.5 | 0.0784 | 0.5721 | 0.6887 |

Đổi `ground_dist` (easy, grid 0.3 m): 0.08 m cho R 0.8303, IoU 0.6284; 0.30 m cho R 0.8303, IoU 0.6270. Gần như không đổi.

Khoảng cách gom cụm quan trọng hơn nhiều. `ground_dist` trong sweep chỉ là ngưỡng inlier của RANSAC; điểm vật được lọc bằng `h_min` = 0.25 m cố định, và mặt đường tổng hợp là mặt phẳng nên RANSAC khớp đúng ở cả ba ngưỡng. Khoảng cách nhỏ làm một xe bị tách thành nhiều mảnh (IoU thấp, nhiều hộp thừa nên precision giảm). Khoảng cách lớn làm các vật gần nhau bị gộp (IoU của hộp còn khớp cao hơn nhưng recall giảm, rõ nhất ở hard).

## 3. Grid và DBSCAN

Easy, `ground_dist` 0.15 m, cấu hình mặc định của mỗi thuật toán, trung bình seed 0–4:

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---|---|---|---|---|
| grid | 0.3 | 0.0691 | 0.8303 | 0.6281 | 76.62 |
| dbscan | 0.5 | 0.0751 | 0.8229 | 0.6737 | 132.34 |

Ở hai cấu hình này DBSCAN cho precision và IoU cao hơn một chút, recall gần bằng, nhưng chậm hơn khoảng 1,7 lần. Hai tham số khoảng cách không tương đương hoàn toàn (ô lưới 0.3 m còn nối sang ô kề), nên khác biệt chất lượng nhỏ này không đủ để kết luận thuật toán nào tốt hơn. Về tốc độ, grid có lợi thế rõ.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---|---|
| easy | 0.6295 | 0.6075 |
| hard | 0.4838 | 0.4839 |

L-shape chỉ hơn khoảng 0.022 ở easy và không hơn ở hard. Lý do: xe trong dữ liệu tổng hợp gần như thẳng trục, nên hộp AABB đã gần đúng hướng. Ở hard, nhiễu lớn (0.06 m so với 0.02 m) và cụm bị tách hoặc gộp làm hỏng hộp trước khi đến bước tìm góc. L-shape không giúp khi vật thẳng trục, khi cụm chỉ thấy một cạnh hoặc quá ít điểm, hoặc khi cụm gom sai. Test `todo4` với xe xoay 0.6 rad cho thấy L-shape hơn hẳn AABB khi góc lệch lớn.

## 5. Lỗi cảm biến

Recall theo loại lỗi (`results.json["faults"]`, không lỗi: 0.8333):

| Lỗi | Mức | Recall | mean IoU |
|---|---|---|---|
| nhiễu Gauss | 0.05 / 0.10 / 0.20 m | 0.8214 / 0.7976 / 0.6230 | 0.5836 / 0.5107 / 0.3581 |
| rơi điểm | 25 / 50 / 75 % | 0.8294 / 0.7381 / 0.4246 | 0.5641 / 0.4788 / 0.2951 |
| mất cung | 90° | 0.6071 | 0.6044 |

Mất 75 % số điểm làm recall giảm mạnh nhất (giảm 0.4087). Vật xa vốn đã ít điểm, khi rơi thêm thì cụm dưới số điểm tối thiểu hoặc hộp không qua bộ lọc kích thước. Mất cung 90° giảm recall 0.2262 nhưng IoU gần như giữ nguyên: vật trong cung mất hẳn, vật ngoài cung không bị ảnh hưởng.

**Q5b (Bonus C).** Ngưỡng chọn trên seed 0–2 (`results.json["reliability"]["thresholds"]`), dạng DEGRADED / UNRELIABLE: `point_retention` 0.7515 / 0.6, `ground_inlier_ratio` 0.2825 / 0.2311, `fusion_match_rate` 0.558 / 0.558.

Tỉ lệ khung bị gắn cờ trên seed 3–4 (12 khung mỗi điều kiện):

| Điều kiện | Gắn cờ | Trong đó UNRELIABLE |
|---|---|---|
| sạch | 0.1667 | 0.1667 |
| nhiễu 0.05 / 0.10 / 0.20 m | 0.1667 / 0.4167 / 1.0 | 0.1667 / 0.1667 / 1.0 |
| rơi điểm 25 / 50 / 75 % | 0.5 / 1.0 / 1.0 | 0.1667 / 1.0 / 1.0 |
| mất cung 90° | 0.5833 | 0.3333 |
| lệch ngoại tham số (0.1 m, 2°) / (0.2 m, 5°) | 0.5833 / 0.9167 | 0.5833 / 0.9167 |

Báo động giả trên dữ liệu sạch: 0.1667 (easy) và 0.25 (hard), trong khi trên seed 0–2 dữ liệu sạch không bị gắn cờ. Cờ bắt chắc lỗi nặng (nhiễu 0.2 m, rơi từ 50 %), yếu với lỗi nhẹ, và tỉ lệ báo động giả còn quá cao để dùng làm điều kiện dừng xe. Mỗi điều kiện chỉ có 12 khung nên các tỉ lệ này dao động lớn.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn (chỉ dùng seed 0–2): F1 cao nhất, F1 tính từ precision và recall trung bình (`python run_all.py select`).
- Cấu hình chọn: easy DBSCAN `eps` 0.8 m, `ground_dist` 0.15 m; hard grid 0.5 m, `ground_dist` 0.30 m.
- Số đo held-out seed 3–4 (P / R / F1 / mean IoU): easy 0.0941 / 0.8154 / 0.1687 / 0.8220; hard 0.0713 / 0.5000 / 0.1247 / 0.6813.

Lưu ý về tiêu chí: precision bị clutter chi phối nên F1 giữa các cấu hình đầu bảng chênh rất ít, và hơn kém giữa chúng có thể chỉ là dao động theo seed. Ở hard, recall giảm từ 0.6202 (dev) xuống 0.5000 (held-out). Nếu ưu tiên không bỏ sót vật, nên chọn khoảng cách gom cụm nhỏ hơn và chấp nhận IoU thấp hơn.

- Một rủi ro còn lại khi đưa lên xe thật: pipeline dùng một mặt phẳng duy nhất cho mặt đường. Trên dốc, đường cong hoặc có lề cao, mặt đường còn sót lại thành vật giả hoặc phần thấp của vật bị cắt. Dữ liệu tổng hợp có đường phẳng nên lab không đo được rủi ro này.

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 30 × tan 2° = 30 × 0.03492 = 1.048
- Số đo thực nghiệm: easy (0.1 m, 2°): lệch pixel trung vị 39.87 px, IoU 2D 0.4392, recall sau hợp nhất 0.5285, precision 0.7831. Easy (0.2 m, 5°): 97.08 px, IoU 0.1650, recall 0.2683, precision 0.4177. Không lệch: IoU 1.0, recall 0.7805, precision 0.9231.

Quay làm điểm chiếu lệch khoảng f·tan(góc) pixel, gần như không đổi theo khoảng cách (yaw 2°: 34.98 px ở cả dưới và trên 20 m). Tịnh tiến t chỉ lệch khoảng f·t/Z, giảm theo khoảng cách Z (t = 0.1 m: 6.83 px dưới 20 m, 3.14 px từ 20 m). Vật xa có hộp ảnh nhỏ, nên vài chục pixel đủ làm IoU xuống dưới ngưỡng 0.3. Chỉ tịnh tiến 0.2 m thì IoU vẫn 0.8292.

## 8. Hợp nhất camera và LiDAR

Từ `results/fusion.csv` (phạm vi trong tầm nhìn camera):

| Mức | Precision trước → sau | Recall trước → sau |
|---|---|---|
| easy | 0.0872 → 0.9231 | 0.8455 → 0.7805 |
| hard | 0.0963 → 0.9167 | 0.7431 → 0.6087 |

Camera ở đây là camera giả lập từ nhãn thật, cộng nhiễu pixel (sigma 4 px) và bỏ sót 10 %, không có phát hiện sai. Vì vậy precision sau hợp nhất là cận trên lạc quan: detector ảnh thật có dương tính giả và sai số lớn hơn. Hợp nhất chỉ lọc bớt hộp LiDAR nên recall chỉ có thể giữ hoặc giảm. Tính trên toàn cảnh, precision easy chỉ tăng từ 0.0694 lên 0.1043 vì hộp ngoài tầm nhìn camera được giữ nguyên.

Độ trễ (`results.json["latency"]`, p50 / p95 ms):

| Mức | grid | DBSCAN |
|---|---|---|
| easy | 134.3 / 173.6 | 252.7 / 397.9 |
| hard | 152.2 / 215.8 | 292.8 / 518.1 |

Các số này dao động mạnh giữa các lượt đo trên laptop này (cùng một cấu hình có lúc p50 khoảng 100 ms, có lúc trên 250 ms), nên chỉ dùng để so grid với DBSCAN, không coi là độ trễ triển khai.

## Bonus (nếu làm)

Chọn Bonus C (cờ tin cậy), hàm `reliability_flag` trong `lidarlab/reliability.py`. Số đo ở mục Q5b và `results/reliability.csv`.

## Ghi nhận hỗ trợ

Dùng Claude Code (AI) để viết mã TODO 1–8 và Bonus C, chạy thí nghiệm, kiểm tra lại và soạn bản nháp báo cáo.
