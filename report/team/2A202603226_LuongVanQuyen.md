# Báo cáo cá nhân · Lương Văn Quyến

MSSV 2A202603226 · Nhóm LVQ-2A202603226 · P1, P3, P5

## Việc đã thực hiện theo phân công nhóm

| Chặng | Phần việc phụ trách | Kết quả trong repo |
| --- | --- | --- |
| T1–T2 | Điều phối nhóm, tái lập số liệu v1 và v2 | [Phân công](../../TEAM.md), [chỉ số](../../ket-qua/metrics_repro.md) |
| T3 | Tìm lát có mức giảm Recall lớn và kiểm tra theo thời gian | [Phân tích lát](../../ket-qua/slices.md) |
| T4 | Phụ trách mẫu 1–20, cần kiểm tra lại mã tạm và phản biện ít nhất 5 mẫu của Tuấn | [Phân loại](../../ket-qua/triage.json) |
| T5 | Kiểm tra căn cứ LiDAR cho 3 đề xuất sửa | [Bảng sửa](../../ket-qua/fixes.csv), [căn cứ](group_report.md) |

## Kiểm chứng và điều đã học

Đối chiếu cùng hộp nhãn qua hai phiên bản cho thấy v1 khớp 5683 hộp và v2 khớp 5438 hộp. Cộng mức giảm của từng class cũng cho 245 hộp, gồm 21 ở class 1, 14 ở class 4 và 210 ở class 5. Riêng class 5 chiếm 210/245, tức 85,71% số hộp mất khớp.

Bài học rút ra là cần kiểm tra cả số hộp và tỷ lệ trong từng lát. Dưới 8 điểm LiDAR, Recall của v2 chỉ đạt 71/888 nhưng v1 cũng chỉ đạt 73/888. Lát khó nhất cho cả hai bản chỉ giải thích chênh lệch 2 hộp.

Kết quả nhóm đã được đối chiếu với số đếm của evalkit.
