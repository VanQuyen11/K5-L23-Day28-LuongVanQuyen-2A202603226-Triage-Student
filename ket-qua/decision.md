# Quyết định phát hành · LVQ-2A202603226

**Hold v2.** Giữ v1 làm mốc so sánh trong khi đội mô hình điều tra 245 hộp mất khớp và 45 lần đổi ID tăng thêm. Tất cả số đo dưới đây dùng nhãn gốc.

## Điều kiện đánh giá lại mô hình

Nhóm đề xuất lấy v1 làm ngưỡng để xem xét Release. Đây là tiêu chí của nhóm cho bài lab. Đội mô hình chạy lại trên cùng 5 sequence với BEV IoU ≥ 0,3, ghép không xét class và giữ nguyên trọng số.

| Chỉ số | v2 hiện tại | Mốc cần đạt |
| --- | ---: | ---: |
| Recall thường | 5438/6816 | ≥ 5683/6816 |
| Recall có trọng số | 6762/8658 | ≥ 7231/8658 |
| Recall class 5 ở 10–30 m | 41/215 | ≥ 196/215 |
| IDSW | 94 | ≤ 49 |
| Frag | 225 | ≤ 207 |

Đội mô hình cần xác nhận tiêu chí xe lớn. Với ngưỡng tham khảo chiều dài nhãn trung vị ≥ 6 m, IDSW tăng từ 0 lên 3 trên 61 track. Nếu đổi nhãn hoặc định nghĩa lát, đo lại cả hai phiên bản trên cùng dữ liệu trước khi so sánh.

## Quyết định riêng cho bộ nhãn

Các mã LBL dưới đây là giả thuyết trong mẫu v2. Chờ đội nhãn kiểm tra từng trường hợp bằng LiDAR, đối chiếu các frame liền kề và ghi kết luận. Chuyển sang Rework khi xác nhận lỗi. Xem xét Release khi mọi nghi vấn đã được giải quyết và các sửa đổi đã qua kiểm tra độc lập.

| Bộ nhãn | Quyết định | Căn cứ | Việc cần hoàn tất |
| --- | --- | --- | --- |
| sequence_01 | Hold | 3/8 episode nghi LBL. 20/20 track tương đồng về kích thước thuộc class 1. | Xác minh class trong 10 frame của đề xuất số 1, kiểm tra các ID còn nghi vấn. |
| sequence_02 | Hold | 2/4 episode nghi LBL. IDSW toàn sequence tăng từ 0 lên 11. | Theo dõi hai trường hợp qua các frame trước và sau lần đổi để tách lỗi nhãn khỏi lỗi dự đoán. |
| sequence_03 | Hold | 2/9 episode nghi LBL. Cả hai bản từng bỏ sót 33 track trong một frame. | Kiểm tra hai nghi vấn trên BEV và đối chiếu thời điểm nhiều track mất khớp với dữ liệu chuyển động xe. |
| sequence_04 | Hold | 1/6 episode nghi LBL. Đề xuất số 2 có 5/5 hộp trống. | Kiểm tra che khuất và vị trí vật thể ở hai đầu đoạn trước khi xóa. |
| sequence_05 | Hold | 6/13 episode nghi LBL. Đề xuất số 3 có 5/5 hộp trống. | Kiểm tra đoạn trống và các track có ID chồng thời gian. Chỉ gộp nếu xác nhận cùng vật và không trùng frame. |

Các đề xuất trong [fixes.csv](fixes.csv) chưa có điểm từ coach. Không dùng kết quả khớp v2 làm căn cứ duy nhất để duyệt sửa.
