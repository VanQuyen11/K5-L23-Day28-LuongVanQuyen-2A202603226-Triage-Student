# T3 · Phân tích Recall theo lát dữ liệu và thời gian

Nhóm `LVQ-2A202603226` · Phụ trách T3 theo phân công P1 — Lương Văn Quyến (2A202603226)

**Ưu tiên kiểm tra class 5 ở khoảng cách 10–30 m.** Trong 215 hộp nhãn ở lát này, v1 khớp 196 hộp và v2 chỉ khớp 41 hộp. Riêng 155 hộp mất khớp ở đây chiếm 63,27% mức giảm 245 hộp trên toàn bộ dữ liệu.

## 1. Phương pháp

- Dùng `evalkit.load_seq` và `match_all` trên 5 sequence. Hai phiên bản có cùng 6816 hộp nhãn. Ghép từng frame ở BEV IoU ≥ 0,3, không xét class. Phân lát theo thuộc tính nhãn.
- Recall trong mỗi lát bằng số hộp có `lab_match >= 0` chia cho tổng số hộp nhãn trong lát. Mức giảm tính từ phân số gốc trước khi làm tròn.
- Tính khoảng cách BEV bằng `hypot(x, y)` từ tâm hộp nhãn tới xe ego. Lấy `n_points` từ `support.csv` với `src=label`, ghép theo frame và ID nhãn trong từng sequence.
- Mỗi sequence có 60 frame, chia thành các đoạn 0–19, 20–39 và 40–59. Một frame f được xem là gần khoảng đứt (gap) nếu có ít nhất một chỉ số g trong `seq["gaps"]` thỏa |f − g| ≤ 3. Chỉ đếm mỗi frame một lần dù các khoảng này chồng nhau.

## 2. Kết quả cắt lát

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
|---|---|---|---|---|
| 0–10 m | d < 10 m | 92,31% (492/533) | 91,18% (486/533) | Giảm 1,13 điểm % |
| 10–30 m | 10 ≤ d < 30 m | 86,89% (2121/2441) | 79,89% (1950/2441) | Giảm 7,01 điểm % |
| Từ 30 m | d ≥ 30 m | 79,91% (3070/3842) | 78,14% (3002/3842) | Giảm 1,77 điểm % |
| Class 1 | cls = 1 | 82,84% (3808/4597) | 82,38% (3787/4597) | Giảm 0,46 điểm % |
| Class 2 | cls = 2 | 90,99% (202/222) | 90,99% (202/222) | Không đổi |
| Class 3 | cls = 3 | 80,65% (125/155) | 80,65% (125/155) | Không đổi |
| Class 4 | cls = 4 | 83,86% (1107/1320) | 82,80% (1093/1320) | Giảm 1,06 điểm % |
| Class 5 | cls = 5 | 84,48% (441/522) | 44,25% (231/522) | Giảm 40,23 điểm % |
| Dưới 8 điểm LiDAR | n_points < 8 | 8,22% (73/888) | 8,00% (71/888) | Giảm 0,23 điểm % |
| Từ 8 điểm LiDAR | n_points ≥ 8 | 94,64% (5610/5928) | 90,54% (5367/5928) | Giảm 4,10 điểm % |
| Gần gap | Trong phạm vi ±3 frame | 87,60% (1448/1653) | 83,91% (1387/1653) | Giảm 3,69 điểm % |
| Xa gap | Ngoài phạm vi ±3 frame | 82,03% (4235/5163) | 78,46% (4051/5163) | Giảm 3,56 điểm % |
| Đầu sequence | 1/3 đầu | 88,00% (2427/2758) | 83,76% (2310/2758) | Giảm 4,24 điểm % |
| Giữa sequence | 1/3 giữa | 83,16% (1808/2174) | 79,21% (1722/2174) | Giảm 3,96 điểm % |
| Cuối sequence | 1/3 cuối | 76,86% (1448/1884) | 74,63% (1406/1884) | Giảm 2,23 điểm % |
| Class 1–4 | cls ≠ 5 | 83,29% (5242/6294) | 82,73% (5207/6294) | Giảm 0,56 điểm % |
| Class 5 ở 10–30 m | cls = 5 và 10 ≤ d < 30 m | 91,16% (196/215) | 19,07% (41/215) | Giảm 72,09 điểm % |
| Class 5 từ 8 điểm LiDAR | cls = 5 và n_points ≥ 8 | 94,54% (433/458) | 49,13% (225/458) | Giảm 45,41 điểm % |
| Tổng hợp | Toàn bộ hộp nhãn | 83,38% (5683/6816) | 79,78% (5438/6816) | Giảm 3,59 điểm % |

Mọi hộp nhãn đều có thông tin LiDAR. Mỗi lát có ít nhất 30 hộp. Các lát theo class, khoảng cách và số điểm có thể chứa cùng một hộp nên không cộng số lỗi giữa các cách chia này.

## 3. Lát nào làm thay đổi kết luận?

Đối chiếu từng hộp nhãn cho thấy 245 hộp được v1 khớp nhưng v2 bỏ sót. Không có hộp nào chuyển theo chiều ngược lại. **Class 5 chiếm 210/245 hộp mất khớp (85,71%)**. Khi loại class 5, Recall chỉ giảm 0,56 điểm phần trăm. Class 2 và 3 giữ nguyên số hộp khớp.

Trong dải 10–30 m, class 5 chiếm 155/171 hộp mất khớp. Do đó, khi xem các episode ở T4, cần ưu tiên kiểm tra những trường hợp thuộc cả hai điều kiện nếu có trong mẫu. Phép ghép bỏ qua class nên số liệu này chưa cho biết mô hình có dự đoán đúng loại vật thể hay không.

### Lát có Recall thấp ở cả hai phiên bản

Với dưới 8 điểm LiDAR, v1 chỉ khớp 73/888 hộp và v2 khớp 71/888 hộp. Tín hiệu thưa có thể góp phần làm cả hai bản khó phát hiện vật thể. Lát này chỉ chiếm 2/245 hộp mất khớp. Ngay trong class 5 có ít nhất 8 điểm, v2 vẫn mất 208 hộp so với v1 (433 − 225). Cần xem điểm LiDAR và vị trí nhãn từng frame trước khi quy lỗi cho cảm biến.

## 4. Phân tích theo thời gian

Recall thấp nhất ở cuối sequence trong cả hai bản. Tuy nhiên, đầu sequence có mức giảm lớn nhất (4,24 điểm phần trăm) và chiếm 117/245 hộp mất khớp, so với 86/245 ở giữa và 42/245 ở cuối.

Bảng dưới đếm các frame có ít nhất hai ID nhãn khác nhau cùng bị bỏ sót. Hai cột gần gap chỉ xét các frame trong cửa sổ đã định nghĩa ở mục 1.

| Sequence | Toàn bộ v1 | Toàn bộ v2 | Gần gap v1 | Gần gap v2 | Số track bỏ sót tối đa trong một frame (v1 / v2) |
| --- | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 47/60 | 53/60 | Không có gap | Không có gap | 14 / 16 |
| sequence_02 | 26/60 | 35/60 | 2/17 | 3/17 | 6 / 10 |
| sequence_03 | 36/60 | 43/60 | 9/14 | 10/14 | 33 / 33 |
| sequence_04 | 39/60 | 46/60 | 9/10 | 10/10 | 27 / 31 |
| sequence_05 | 45/60 | 48/60 | 19/30 | 22/30 | 22 / 22 |
| Tổng số frame | 193/300 | 225/300 | 39/71 | 45/71 | 33 / 33 |

Tại frame 22 của `sequence_03`, ngay sau mốc gap 21, cả hai bản cùng bỏ sót 33 track. Có thể kiểm tra đồng bộ dữ liệu ở đây bằng cách xem các frame liền kề. Trong `sequence_04`, v2 bỏ sót ít nhất hai track ở cả 10/10 frame gần gap, so với 36/50 frame xa gap.

Trên cả 5 sequence, tỷ lệ frame có nhiều track bị bỏ sót ở v2 là 45/71 (63,38%) gần gap và 180/229 (78,60%) xa gap. Ở v1, hai tỷ lệ tương ứng là 39/71 (54,93%) và 154/229 (67,25%). Recall theo hộp cũng giảm gần như nhau ở hai vùng (3,69 và 3,56 điểm phần trăm). Kết quả gộp chưa đủ để quy mức suy giảm chung cho khoảng đứt dữ liệu.
