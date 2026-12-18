# Đề xuất giữ lại v2 để kiểm tra class 5 và theo dõi ID

**Gửi đội mô hình · LVQ-2A202603226 · Day 28**

**Hold v2.** Trong 245 hộp v1 khớp nhưng v2 bỏ sót, 210 hộp thuộc class 5. Số lần đổi ID gần gấp đôi, kể cả nhóm xe lớn cũng chưa cho thấy theo dõi ổn định hơn.

## So sánh trên 5 sequence

| Chỉ số | v1 | v2 | Thay đổi |
| --- | ---: | ---: | ---: |
| Recall | 5683/6816 = 83,38% | 5438/6816 = 79,78% | −3,59 điểm % |
| Recall có trọng số | 7231/8658 = 83,52% | 6762/8658 = 78,10% | −5,42 điểm % |
| Precision | 5683/5869 = 96,83% | 5438/5673 = 95,86% | −0,97 điểm % |
| IDSW | 49 | 94 | +45 lần |
| Frag | 207 | 225 | +18 lần |

Cả hai bản ghép từng frame theo BEV IoU giảm dần từ ngưỡng 0,3, bỏ qua class. Trọng số 2 cho class 4 và 5 nhấn mạnh rủi ro bỏ sót vật thể nhỏ (chiều dài trung vị 2,30 m và 0,80 m). Các class còn lại có trọng số 1. Recall có trọng số bằng tổng trọng số nhãn khớp chia tổng trọng số nhãn. Chênh lệch tính trước khi làm tròn.

**Kiểm tra nhận định về xe lớn.** Nhóm tạm dùng chiều dài nhãn trung vị ≥ 6 m để chọn 61 track. Hai bản cùng khớp 231/273 hộp và có 6 lần gián đoạn. IDSW tăng từ 0 lên 3. Đội mô hình cần xác nhận định nghĩa xe lớn và đo lại trên tập rộng hơn.

## Ưu tiên điều tra từ 40 episode v2

| Ưu tiên và mã tạm | Bằng chứng | Việc cần làm |
| --- | --- | --- |
| 1 · MDL 21/40 | Class 5 ở 10–30 m giảm từ 196/215 xuống 41/215 hộp khớp. | Kiểm tra 155 hộp mất khớp và các lần đổi ID. |
| 2 · LBL 14/40 | Có 3 đề xuất sửa. Các cặp ID xét gộp có frame chung. | Kiểm tra class và che khuất trước khi duyệt sửa. |
| 3 · SNS 5/40 | Dưới 8 điểm LiDAR, hai bản khớp 73/888 và 71/888 hộp. | So mật độ điểm trong và quanh hộp. |
| 4 · PRC 0/40 | v2 bỏ sót nhiều track ở 45/71 frame gần gap và 180/229 frame xa gap. | Kiểm tra đồng bộ ở các frame lỗi đồng thời. |

Mẫu ưu tiên lỗi cấu trúc và lỗi kéo dài. Mã tạm chưa qua phản biện chéo. Tỷ lệ trong mẫu v2 không cho biết từng nguyên nhân đóng góp bao nhiêu vào mức giảm 3,59 điểm phần trăm.

## Căn cứ cho 3/30 thao tác trong `fixes.csv`

| Dòng | Đề xuất | Bằng chứng |
| --- | --- | --- |
| 1 | Đổi class 2 sang 1 | 10/10 hộp có ≥ 30 điểm, 9/10 thấp hơn 1,85 m. Cả 20 track gần nhất về kích thước trung vị thuộc class 1. |
| 2 | Xóa 5 nhãn | 5/5 hộp và hình chiếu BEV trống. Vành ngoài có 1487 điểm cộng dồn. |
| 3 | Xóa 5 nhãn | 5/5 hộp và hình chiếu BEV trống. Vành ngoài có 686 điểm cộng dồn. |

Kiểm tra cục bộ đối chiếu `evalkit` với số công bố, so log kích thước trung vị giữa các track và đối chiếu `support.csv` với BEV trong hộp và vành ngoài 6 m. Kích thước có thể chồng lấn giữa các class và che khuất có thể làm hộp trống. Chờ coach đánh giá mức cải thiện. Xem [điều kiện phát hành](../../ket-qua/decision.md).
