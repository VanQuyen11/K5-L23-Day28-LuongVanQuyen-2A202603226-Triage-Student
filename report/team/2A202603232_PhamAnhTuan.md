# Báo cáo cá nhân · Phạm Anh Tuấn

MSSV 2A202603232 · Nhóm LVQ-2A202603226 · P2, P4

## Việc đã thực hiện theo phân công nhóm

| Chặng | Phần việc phụ trách | Kết quả trong repo |
| --- | --- | --- |
| T4 | Phụ trách mẫu 21–40 và tổng hợp 40 mã tạm, cần phản biện ít nhất 5 mẫu của Quyến | [Mẫu](../../ket-qua/sample40.json), [phân loại](../../ket-qua/triage.json) |
| T6 | Tổng hợp bằng chứng, so sánh Recall có trọng số và đề xuất điều kiện phát hành | [Báo cáo nhóm](group_report.md), [quyết định](../../ket-qua/decision.md), [slide](../../ket-qua/present.pdf) |

## Kiểm chứng và điều đã học

Khi class 4 và 5 được tính hai lần, mẫu số tăng từ 6816 lên 6816 + 1320 + 522 = 8658. Đối chiếu với [bảng cắt lát](../../ket-qua/slices.md), tử số v1 là 5683 + 1107 + 441 = 7231, còn v2 là 5438 + 1093 + 231 = 6762. Recall có trọng số giảm 5,42 điểm phần trăm, lớn hơn mức giảm 3,59 điểm phần trăm của Recall thường.

Bài học rút ra là cần phân biệt đơn vị đếm khi trình bày nguyên nhân. Mẫu có 21/40 episode tạm gán MDL, nhưng một episode có thể kéo dài nhiều frame và mẫu có ưu tiên loại lỗi. Vì vậy chưa thể quy 52,5% mức giảm Recall cho mô hình.

Kiểm tra cục bộ đã đối chiếu danh sách với mẫu của nhóm và kiểm đủ 40 bằng chứng có số. 
