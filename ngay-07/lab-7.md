# Lab 7: ghi chép của nhóm

**Nhóm:** DK   **Thành viên có mặt:** uscalurn, nguyenquangtiep, NguyenQuangDao

## Ba câu hỏi
1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt? 
- S2_MOI_GIOI là nguồn cần đặc biệt lưu ý vì có 450 hồ sơ mua từ môi giới, không có bằng chứng đồng ý cho huấn luyện và tương quan giữa điểm test với nhãn duyệt là -0,11. Nhóm quyết định loại nguồn này do không bảo đảm cơ sở sử dụng và độ tin cậy của nhãn.
2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào? 
- Tỷ số duyệt theo khu vực chỉ đạt 0,66. Tỷ lệ duyệt của ứng viên tỉnh lân cận là 38%, trong khi nội thành và ngoại thành đều đạt 57%, dù điểm test trung bình gần tương đương (73,0 so với 73,6). Điều này cho thấy nguy cơ mô hình học lại thiên lệch từ nhãn lịch sử, cần rà soát nhãn và kiểm định công bằng theo khu vực trước khi huấn luyện.
3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời.
- Không. Bỏ cột `gioi_tinh` không làm mô hình hết thiên lệch theo giới vì thông tin giới vẫn lọt qua biến đại diện và nhãn lịch sử: trong 977 hồ sơ `S1B_APP`, tên đệm tách từ `ho_ten` có Cramér's V = 1,00 với giới tính, tình trạng thiếu `nam_kinh_nghiem` có Cramér's V = 0,30 với giới tính (25% hồ sơ nữ bị thiếu so với 3% hồ sơ nam), trong khi ứng viên nữ chỉ chiếm 12% tập dữ liệu và có tỷ lệ duyệt 48% so với 54% ở nam (tỷ số 0,88) dù điểm test trung bình cao hơn (75,4 so với 73,2). Do đó cần loại bỏ biến đại diện, xử lý nguyên nhân thiếu dữ liệu và giữ riêng `gioi_tinh` ở `KIEM_DINH` để kiểm định công bằng trước khi phát hành.
4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được?
- Bốn hệ thống `A05` (Phát hiện cuốc xe gian lận), `A08` (SafeScore), `A10` (DriverFast) và `A11` (FaceCheck) có mức tác động nội bộ `CAO` (ảnh hưởng trực tiếp đến việc làm, thu nhập và quyền lợi tài xế) nhưng xếp mức `THAP` theo Luật 134/2025/QH15 và NĐ 142/2026/NĐ-CP (Điều 6 khoản 3) vì không thuộc Danh mục hệ thống AI rủi ro cao kèm QĐ 33/2026/QĐ-TTg và không thuộc trường hợp người dùng không nhận ra đang tương tác với AI (Điều 9 NĐ 142). Hai mục trong Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được là **mục VI.5** (chấm điểm, đánh giá hồ sơ chỉ áp dụng cho quản lý nhà nước và dịch vụ công thuộc lĩnh vực Bộ Xây dựng, không bao gồm tuyển dụng doanh nghiệp như DriverFast `A10`) và **mục VI.6** (nhận diện sinh trắc học thời gian thực chỉ áp dụng tại đầu mối giao thông để xử lý vi phạm, không bao gồm xác thực tài xế nội bộ đầu ca của FaceCheck `A11`).

## Câu hỏi nhóm mang sang Ngày 8
- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không?
- Tiêu chí cụ thể để kiểm chứng "giám sát thực chất của con người" cho `A10` (DriverFast) và `A11` (FaceCheck) khi thiết kế kiểm soát ở Ngày 8 là gì?
- Với 4 công cụ Shadow AI có điểm rủi ro cao nhất (16–25 điểm: `A12`–`A15`), cơ chế xử lý và chế tài nội bộ nào cần áp dụng ngay khi đối chiếu nghĩa vụ theo Luật 134/2025 và Luật 91/2025?

## Bằng chứng và đề xuất có trợ lý AI hỗ trợ

### Lab A · Nguồn gốc DriverFast

Nhóm trưởng chấp nhận bốn quyết định nguồn và số liệu để bàn giao Mốc 1. Nhóm còn phải đối chiếu đề xuất của trợ lý AI với số liệu và slide. Các điều kiện trong CSV vẫn áp dụng trước khi huấn luyện. [Quy định của bài](../RULES.md), [quyết định và điều kiện](quyet-dinh-nguon.csv).

| Nguồn | Căn cứ và nhãn trước lọc |
|---|---|
| `S1A_APP` | Loại vì thiếu đồng ý riêng cho huấn luyện. Nhãn do CaseCo gán, r = +0,42. |
| `S1B_APP` | Giữ có điều kiện vì có ô đồng ý riêng. Nhãn do CaseCo gán, r = +0,40. CSV còn cột `ho_ten` và thiếu bằng chứng đồng ý theo hồ sơ. |
| `S2_MOI_GIOI` | Loại vì chưa rõ mục đích thu thập và thiếu bằng chứng đồng ý huấn luyện. Nhãn do môi giới gán, r = −0,11. |
| `S3_DOI_TAC` | Loại vì hồ sơ được chuyển giao để vận hành đội xe. Nhãn theo tiêu chí của hãng cũ, r = +0,38. |

Các giá trị r là tương quan Pearson giữa điểm bài test và nhãn duyệt trước lọc. Căn cứ pháp lý về phản đối, đồng ý theo mục đích và xử lý bằng AI lần lượt ở Điều 4, 9 và 30. [Mô tả nguồn](../du-lieu/nguon-du-lieu.csv), [từ điển cột](../du-lieu/mo-ta-cot.csv), [Luật 91/2025/QH15](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578/57730.htm).

- Giữ 977/2.600 hồ sơ từ `S1B_APP`. Loại 23 hồ sơ phản đối, còn 0. [Hồ sơ gốc](../du-lieu/ho-so-tai-xe.csv), [checker](../scripts/kiem_datasheet.py).
- Nữ chiếm 12%, nhóm 50+ chiếm 4%. Tỷ số duyệt theo tuổi là 0,77, theo vùng là 0,66. Kinh nghiệm trống ở 25% hồ sơ nữ và 3% hồ sơ nam. Cramér’s V với giới là 1,00 cho tên đệm và 0,30 cho tình trạng thiếu kinh nghiệm. V giữa thiết bị và nhóm tuổi là 0,33. [Số liệu do checker sinh](../ket-qua/so-lieu-datasheet.md).

### Chu trình 2 · Căn cứ cho sáu sự cố

Các phân loại và kiểm soát do trợ lý AI đề xuất vẫn chờ nhóm rà soát. Mức luật xét theo tình huống giả định tại Việt Nam. [Mô tả sự cố](../du-lieu/su-co.csv), [phân loại và kiểm soát](su-co.csv), [mã dùng chung](../scripts/_chung.py).

| Mã | Căn cứ chính và mức luật đề xuất |
|---|---|
| `S1` | Hồ sơ lịch sử lệch về nam và điểm thay đổi theo tín hiệu giới. `RMF_FAIR`. Tuyển nội bộ ngoài mục VI.5, đề xuất `THAP`. |
| `S2` | Quy tắc viết tay loại theo tuổi và giới. Dùng `RMF_FAIR` để đối chiếu công bằng, mức luật `KHONG_AP_DUNG`. |
| `S3` | Tay bị lạm dụng sau khi ra mắt và đăng lời lẽ kỳ thị. Dùng mã 600-1. Đề xuất `TRUNG_BINH` nếu người đọc khó nhận ra nguồn AI. |
| `S4` | Thiết kế thiếu tình huống người đi bộ ngoài vạch và phanh khẩn cấp bị tắt. Mã RMF về an toàn và độ tin cậy. Đề xuất `CAO` theo mục VI.1 vì AI trực tiếp điều khiển xe. |
| `S5` | Chatbot nói sai chính sách và hãng đẩy trách nhiệm sang chatbot. Dùng mã 600-1 và đề xuất `TRUNG_BINH` theo giả định chatbot tạo câu trả lời mà khách có thể không nhận ra là do AI. Kiến trúc chưa được xác minh. |
| `S6` | Thu ảnh để nhận diện khuôn mặt khi thiếu căn cứ xử lý. `RMF_PRIVACY`. Đề xuất `THAP` cho dịch vụ tra cứu ảnh được mô tả, chưa có căn cứ áp dụng mục I.3, V.1 hoặc VI.6. |

Đối chiếu khung rủi ro và mức luật. [AI RMF 1.0](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/), [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf), [Luật 134](https://congbao.chinhphu.vn/van-ban/luat-so-134-2025-qh15-468694.htm), [NĐ 142](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-142-2026-nd-cp-469480/64703.htm), [QĐ 33](https://congbao.chinhphu.vn/van-ban/quyet-dinh-so-33-2026-qd-ttg-469951/66726.htm).

Tài liệu về các sự cố cần làm rõ phạm vi. [Microsoft về Tay](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/), [phán quyết Air Canada](https://storage.googleapis.com/cmu-llms/2026/03/2026-03-10-risks.pdf#page=10), [phân tích về kiến trúc chatbot](https://mcmillan.ca/a-word-of-caution-company-liable-for-misrepresentations-made-by-chatbot/), [cơ quan bảo vệ dữ liệu Hà Lan về Clearview](https://autoriteitpersoonsgegevens.nl/en/current/dutch-dpa-imposes-a-fine-on-clearview-because-of-illegal-data-collection-for-facial-recognition).

### Chu trình 3, Lab A (Thuộc tính) và Lab B (Risk Register)

Các yêu cầu kiểm được Y1–Y4 (`yeu-cau-kiem-duoc.csv`), bảng phân loại 15 thuộc tính (`quyet-dinh-thuoc-tinh.csv`) và sổ rủi ro R01–R11 (`risk-register.csv`) được soạn thảo với hỗ trợ của trợ lý AI dựa trên số liệu thực nghiệm từ [ket-qua/so-lieu-datasheet.md](../ket-qua/so-lieu-datasheet.md), [du-lieu/mo-ta-cot.csv](../du-lieu/mo-ta-cot.csv), [du-lieu/khao-sat-ai.csv](../du-lieu/khao-sat-ai.csv), [capstone/khung-ai/danh-muc-ai.csv](../capstone/khung-ai/danh-muc-ai.csv), khung NIST AI RMF 1.0 / NIST AI 600-1, Luật 134/2025/QH15, NĐ 142/2026/NĐ-CP, QĐ 33/2026/QĐ-TTg và Bộ luật Lao động 2019 (khoản 8 Điều 3) để nhóm rà soát đối chiếu với slide và số liệu.
