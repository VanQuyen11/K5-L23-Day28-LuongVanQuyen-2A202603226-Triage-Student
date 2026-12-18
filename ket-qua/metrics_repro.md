# T2 · Tái lập số liệu đánh giá v1 và v2

Nhóm `LVQ-2A202603226` · Phụ trách T2 theo phân công P1 — Lương Văn Quyến (2A202603226)

Trên cùng 6.816 hộp nhãn, v2 khớp ít hơn v1 **245 hộp**. Recall giảm 3,59 điểm phần trăm và số lần đổi ID tăng từ 49 lên 94. Kết quả gộp chưa đủ để xác nhận nhận định của đội mô hình rằng v2 ổn định hơn ở xe lớn. Cần kiểm tra riêng nhóm xe này ở T3.

## Cách tái lập

Chạy từ thư mục gốc của repo trong PowerShell với dữ liệu `student_pack/` do coach cung cấp.

```powershell
.\.venv\Scripts\python.exe -X utf8 -m evalkit --metrics all --v1
.\.venv\Scripts\python.exe -X utf8 -m evalkit --metrics all
```

## Đối chiếu kết quả gộp 5 sequence

Cột công bố lấy từ `student_pack/model_report.json`. Chênh lệch trong bảng bằng số nhóm đo trừ số công bố của cùng phiên bản. Các tỷ lệ hiển thị đến hai chữ số thập phân.

| Chỉ số | Bản | Công bố | Nhóm đo | Chênh lệch | Căn cứ |
| --- | --- | ---: | ---: | ---: | --- |
| Recall | v1 | 83,38% | 83,38% | 0,00 điểm % | 5683 / 6816 |
| Recall | v2 | 79,78% | 79,78% | 0,00 điểm % | 5438 / 6816 |
| Precision | v1 | 96,83% | 96,83% | 0,00 điểm % | 5683 / 5869 |
| Precision | v2 | 95,86% | 95,86% | 0,00 điểm % | 5438 / 5673 |
| IDSW | v1 | 49 | 49 | 0 | 18 + 0 + 12 + 10 + 9 |
| IDSW | v2 | 94 | 94 | 0 | 25 + 11 + 22 + 20 + 16 |
| Frag | v1 | 207 | 207 | 0 | 57 + 26 + 33 + 50 + 41 |
| Frag | v2 | 225 | 225 | 0 | 62 + 32 + 34 + 54 + 43 |

Cả 8 kết quả đều khớp ở độ chính xác công bố. Dòng lệnh hiển thị tỷ lệ đến một chữ số thập phân. Nhóm tính lại các tỷ lệ và mức thay đổi từ số đếm gốc để tránh sai số do làm tròn.

## Kết quả theo sequence

GT là số hộp nhãn, Pred là số hộp dự đoán và TP là số cặp khớp. Với mỗi dòng, Recall = TP / GT và Precision = TP / Pred.

### v1

| Sequence | GT | Pred | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,10% | 98,69% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,47% | 100,00% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,24% | 86,38% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,06% | 98,67% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,85% | 98,85% | 9 | 41 |

### v2

| Sequence | GT | Pred | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,23% | 97,97% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,28% | 98,94% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,43% | 85,14% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,32% | 97,45% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,18% | 98,06% | 16 | 43 |

Recall giảm ở cả 5 sequence. Mức giảm lớn nhất ở `sequence_02` với 56 hộp khớp ít hơn trên 1079 hộp nhãn (5,19 điểm phần trăm). Trong khi đó, `sequence_03` có Recall v2 thấp nhất (825/1155). Trên toàn bộ dữ liệu, số hộp bỏ sót (GT − TP) tăng từ 1133 lên 1378 và số dự đoán sai (Pred − TP) tăng từ 186 lên 235.

## Giao thức đã kiểm tra trong `evalkit/core.py`

- **Ghép hộp.** Trong từng frame, xét các cặp có BEV IoU ≥ 0,3 theo thứ tự IoU giảm dần, không xét class. Chỉ nhận cặp khi cả hai hộp còn chưa được ghép.
- **Gộp kết quả.** Cộng TP, GT và Pred qua 5 sequence rồi tính Recall và Precision. Cộng riêng số sự kiện IDSW và Frag.
- **IDSW.** Trên cùng track nhãn, đếm một lần đổi ID khi ID dự đoán hiện tại khác ID ở lần khớp gần nhất trước đó, kể cả khi có khoảng bỏ sót.
- **Frag.** Trên từng track nhãn, đếm số đoạn dòng nhãn liên tiếp được khớp, trừ một và lấy tối thiểu bằng 0. Cộng kết quả qua các track.
