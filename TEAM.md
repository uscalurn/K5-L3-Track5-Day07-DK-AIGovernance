# TEAM · Track 5 · Day 07

- **Tên nhóm** DK
- **Lớp** K5-L3-Track5
- **Nhóm đọc chéo datasheet của chúng tôi**

## Thành viên

Trên fork công khai, chỉ dùng tên GitHub. Để trống họ tên và MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub         | Họ và tên        | MSSV        | Phân công                                                                                                                                                                                   |
| --: | ------------------- | ------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | `uscalurn`        | Nguyễn Minh Nhân  | 2A202603723 | Nhóm trưởng, điều phối và nộp bài. Nguồn gốc, kết luận Lab A, phân loại theo Luật 134 và tổng hợp Charter.                                                                 |
|   2 | `nguyenquangtiep` | Nguyễn Quang Tiệp | 2A202603946 | Datasheet DriverFast, khảo sát và Shadow AI, câu 1–2 trong ghi chép. Đóng góp vòng đời AI, kiểm soát mới và quy tắc duyệt datasheet vào Charter.                           |
|   3 | `NguyenQuangDao`  | Nguyễn Quang Đạo | 2A202603614 | Biến đại diện và thuộc tính, sổ rủi ro, câu 3–4 và câu hỏi Ngày 8 trong ghi chép. Đóng góp thuộc tính kiểm định, danh mục ưu tiên và yêu cầu OECD vào Charter. |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần                                                                    | Người gõ         | Người đọc       | Người chạy       |
| ------------------------------------------------------------------------ | ------------------- | ------------------- | ------------------- |
| Chu trình 1 · vòng đời AI                                           | `nguyenquangtiep` | `NguyenQuangDao`  | `uscalurn`        |
| Chu trình 2 · rủi ro AI                                               | `uscalurn`        | `nguyenquangtiep` | `NguyenQuangDao`  |
| Chu trình 3 · yêu cầu kiểm được                                  | `NguyenQuangDao`  | `uscalurn`        | `nguyenquangtiep` |
| Lab 7 · phân công theo từng bước trong [PHAN-CONG.md](PHAN-CONG.md) |                     |                     |                     |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @ten-github

- Việc đã làm:
- Điều học được:

### @uscalurn

- Việc đã làm: Đánh giá bốn nguồn dữ liệu DriverFast, chạy checker, bàn giao số liệu cho nhóm và phân tích sáu sự cố AI.
- Điều học được: Dữ liệu có sự đồng ý sử dụng vẫn có thể chứa thiên lệch từ nhãn lịch sử và biến đại diện. Bỏ thuộc tính nhạy cảm chưa đủ để đảm bảo công bằng.

### @nguyenquangtiep

- Việc đã làm: Ánh xạ 8 kiểm soát quản trị dữ liệu vào vòng đời AI, bổ sung kiểm soát tại giai đoạn kiểm định và giám sát; xây dựng Datasheet DriverFast từ 977 hồ sơ sau lọc, phân loại 14 phản hồi khảo sát, nhận diện 4 Shadow AI và cập nhật danh mục AI.

- Điều học được: Dữ liệu có cơ sở sử dụng hợp lệ vẫn có thể chứa thiên lệch từ nhãn lịch sử và biến đại diện. Quản trị AI cần kết hợp kiểm soát dữ liệu, kiểm định công bằng, giám sát mô hình và quản lý cả những công cụ AI chưa được phê duyệt.

### @NguyenQuangDao

- Việc đã làm: Chuyển hóa 4 nguyên tắc OECD thành yêu cầu kiểm được Y1–Y4; phân loại 15 cột thuộc tính và xử lý biến đại diện cho tập huấn luyện DriverFast; lập sổ rủi ro 11 mục (`risk-register.csv`) cho DriverFast, các hệ thống tác động cao và 4 shadow AI; hoàn thiện câu 3–4, câu hỏi Ngày 8 trong `ngay-07/lab-7.md` và đóng góp các mục thuộc tính kiểm định, ưu tiên danh mục và yêu cầu OECD vào `capstone/van-hanh/charter-v0.md`.
- Điều học được: Bỏ thuộc tính nhạy cảm không đủ để chống thiên lệch vì biến đại diện (như tên đệm V = 1,00, thiết bị V = 0,33, dữ liệu thiếu V = 0,30) vẫn truyền thông tin nhạy cảm vào mô hình; đồng thời mức rủi ro theo Luật 134/2025 có thể khác xa mức tác động nội bộ và shadow AI mới là nguồn rủi ro cấp bách nhất cần kiểm soát ngay.