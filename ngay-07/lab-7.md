# Lab 7: ghi chép của nhóm

**Nhóm:** DK  
**Thành viên có mặt:** uscalurn, nguyenquangtiep, NguyenQuangDao

## Bốn câu hỏi

1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt?

- Nhóm tranh luận lâu nhất về nguồn S2_MOI_GIOI gồm 450 hồ sơ mua từ môi giới. Yếu tố khiến nhóm chốt loại nguồn này là không có bằng chứng đồng ý cho mục đích huấn luyện, đồng thời tương quan giữa điểm test và nhãn duyệt chỉ đạt -0,11, cho thấy độ tin cậy của nhãn cần được xem xét lại.

2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào?

- Số liệu khiến nhóm bất ngờ nhất là tỷ số duyệt
  theo khu vực chỉ đạt 0,66. Ứng viên tỉnh lân cận
  có tỷ lệ duyệt 38%, trong khi nội thành và ngoại
  thành đều đạt 57%, dù điểm test gần tương đương
  (73,0 so với 73,6).

  Sau khi xem số liệu, nhóm quyết định chuyển
  khu_vuc từ DAC_TRUNG sang KIEM_DINH để tránh
  mô hình học lại thiên lệch địa lý từ nhãn lịch sử.
  Đồng thời bổ sung nhóm tỉnh lân cận vào yêu cầu
  rà nhãn độc lập Y6 trước khi huấn luyện.

3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời.

- Không. Bỏ cột `gioi_tinh` không làm mô hình hết thiên lệch theo giới vì thông tin giới vẫn có thể lọt qua biến đại diện và nhãn lịch sử: trong mẫu 977 hồ sơ `S1B_APP`, tên đệm tách từ `ho_ten` có Cramér's V = 1,00 với giới tính, tình trạng thiếu `nam_kinh_nghiem` có Cramér's V = 0,30 với giới tính (25% hồ sơ nữ bị thiếu so với 3% hồ sơ nam), trong khi ứng viên nữ chiếm 12% mẫu và có tỷ lệ duyệt 48% so với 54% ở nam (tỷ số 0,88) dù điểm test trung bình cao hơn (75,4 so với 73,2). Các số liệu này cho thấy dấu hiệu tương quan trong mẫu, chưa đủ kết luận nhân quả; do đó đề xuất loại biến đại diện (`ho_ten`, `thiet_bi`, tạm bỏ `nam_kinh_nghiem` ở v0), rà nguyên nhân thiếu dữ liệu và giữ riêng `gioi_tinh` ở `KIEM_DINH` để kiểm định công bằng trước khi phát hành.

4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được?

- Theo phân loại sơ bộ trong phạm vi kịch bản và giả định nhận biết AI của bài Lab, bốn hệ thống `A05` (Phát hiện cuốc xe gian lận), `A08` (SafeScore), `A10` (DriverFast) và `A11` (FaceCheck) — cùng bốn công cụ shadow AI `A12`–`A15` — có mức tác động nội bộ `CAO` (ảnh hưởng trực tiếp đến việc làm, thu nhập, quyền lợi hoặc an toàn thông tin/dữ liệu) nhưng xếp sơ bộ `THAP` theo Luật 134/2025/QH15 (Điều 9) và NĐ 142/2026/NĐ-CP (Điều 6 khoản 3 điểm c) vì không thuộc Danh mục hệ thống AI rủi ro cao kèm QĐ 33/2026/QĐ-TTg và giả định không thuộc trường hợp người dùng không nhận ra đang tương tác với AI (Điều 9 NĐ 142). Hai mục trong Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được là **mục VI.5** (chấm điểm, đánh giá hồ sơ chỉ áp dụng cho quản lý nhà nước và dịch vụ công thuộc lĩnh vực Bộ Xây dựng, không bao gồm tuyển dụng doanh nghiệp như DriverFast `A10`) và **mục VI.6** (nhận diện sinh trắc học thời gian thực chỉ áp dụng tại đầu mối giao thông để xử lý vi phạm, không bao gồm xác thực tài xế nội bộ đầu ca của FaceCheck `A11` hay phát hiện gian lận `A05`; tương tự `A08` nằm ngoài phạm vi `VI.1` và `VI.2`). Khi triển khai thực tế, cần xác minh lại phạm vi tương tác/nhận biết AI và đề nghị Pháp chế hoặc Bộ KH&CN hướng dẫn phân loại (Luật 134 Điều 10 khoản 4) nếu còn nghi ngờ.

## Câu hỏi nhóm mang sang Ngày 8

- DriverFast không thuộc Danh mục QĐ 33/2026 nên xếp sơ bộ theo luật là `THAP` theo phạm vi và giả định của Lab, dù tác động lên ứng viên là `CAO`. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không?
- Tiêu chí cụ thể để kiểm chứng "giám sát thực chất của con người" cho `A10` (DriverFast) và `A11` (FaceCheck) khi thiết kế kiểm soát ở Ngày 8 là gì?
- Theo bảng điểm rủi ro mới nhất trong `risk-register.csv`, Shadow AI `A12` (tiện ích lập trình, `R08`) đứng đầu với `25` điểm; `A10` DriverFast (`R01`) và Shadow AI `A13` (ChatMau, `R09`) đồng hạng nhì với `20` điểm; còn hai Shadow AI `A14` (`R10`) và `A15` (`R11`) đạt `16` điểm (cùng mức `16` với `R02` của `A10` và `R05` của `A08`). Cần áp dụng cơ chế thu hồi, xác minh môi trường/dữ liệu và chế tài nội bộ nào ngay cho 4 Shadow AI (`A12`–`A15`) khi đối chiếu Luật 134/2025 và Luật 91/2025?

## Bằng chứng và kết luận

### Lab A · DriverFast

Giữ 977/2.600 hồ sơ từ `S1B_APP`, loại 23 hồ sơ phản đối và còn 0 phản đối trong mẫu. Kết luận `DUNG_CO_DIEU_KIEN` do dữ liệu còn chênh lệch về đại diện, nhãn lịch sử và biến đại diện.

- Y5: Kiểm tra căn cứ sử dụng từng hồ sơ, loại phản đối và giới hạn đặc trưng đầu vào.
- Y6: Rà nhãn độc lập đối với các nhóm ưu tiên trước khi huấn luyện.

Nhóm trưởng xác nhận kết luận và các điều kiện trên trong phạm vi bài Lab ngày 08/12/2026. Huấn luyện và triển khai thực tế cần phê duyệt riêng.

Căn cứ: Luật 91/2025/QH15, Điều 4, 9, 25 và 30.

Nguồn: [Quyết định nguồn](quyet-dinh-nguon.csv) · [Số liệu](../ket-qua/so-lieu-datasheet.md) · [Datasheet](datasheet.md) · [Yêu cầu kiểm được](yeu-cau-kiem-duoc.csv).

### Chu trình 2 · Sáu sự cố

Các mức luật được xác định theo kịch bản giả định tại Việt Nam.

| Mã | Căn cứ phân loại |
|---|---|
| S1 | Dữ liệu lịch sử thiên lệch giới (`RMF_FAIR`). Mức `THAP` với giả định công cụ tuyển dụng nội bộ, ngoài VI.5 QĐ 33. [Reuters](https://www.investing.com/news/stock-market-news/amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women-1637988). |
| S2 | Quy tắc tuổi và giới được lập trình sẵn. `KHONG_AP_DUNG` theo quy ước Lab, nhưng vẫn có rủi ro phân biệt đối xử. [EEOC](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit). |
| S3 | Thiếu kiểm soát lạm dụng từ giai đoạn xây dựng. Đối chiếu `INFO_SECURITY` và `DANGEROUS_CONTENT`. Mức `TRUNG_BINH` nếu người đọc có thể nhầm nội dung do người viết. [Microsoft](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/). |
| S4 | Lỗi nhận diện và thiết kế kiểm soát an toàn. Mức `CAO` theo VI.1 QĐ 33 do hệ thống điều khiển trực tiếp ảnh hưởng an toàn. [NTSB](https://www.ntsb.gov/investigations/accidentreports/reports/har1903.pdf). |
| S5 | Chatbot cung cấp thông tin sai, chưa xác minh kiến trúc tạo sinh. Mức `TRUNG_BINH` theo giả định khách hàng có thể không nhận biết AI. [Phán quyết](https://www.thesedonaconference.org/sites/default/files/meeting_paper/Moffet%20v%20AirCanada.pdf). |
| S6 | Thu thập ảnh phục vụ nhận diện gây rủi ro quyền riêng tư (`RMF_PRIVACY`). Mức `THAP` chỉ áp dụng cho kịch bản tra cứu có kiểm soát, ngoài I.3, V.1 và VI.6 QĐ 33. [Clearview](https://autoriteitpersoonsgegevens.nl/en/documents/decision-fine-clearview-ai). |

Nguồn: [Bảng sự cố](su-co.csv) · [NIST AI RMF 1.0](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/) · [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf).

### Lab B · Danh mục AI và Risk Register

Danh mục gồm 11 hệ thống AI và 4 quy tắc cố định. Phân loại sơ bộ: 10 `THAP`, 1 `TRUNG_BINH`, 4 `KHONG_AP_DUNG`.

A06 có mức `TRUNG_BINH` theo giả định chatbot tự trả lời và người dùng có thể không nhận biết AI. A12–A15 được đánh giá theo giả định hỗ trợ nghiệp vụ và không phát hành đầu ra trực tiếp ra công chúng.

DPIA Ngày 6 (`e914098`):

- A08: P2 tự đặt ưu tiên xếp chuyến; dự thảo DPIA yêu cầu dừng P3 dùng điểm để thưởng hoặc kỷ luật.
- A11: Thiết kế gốc khóa sau hai lần không khớp; dự thảo yêu cầu xác thực thay thế trước khi khóa và dừng P4 lưu ảnh để cải thiện mô hình.

A08 và A11 có tác động nội bộ `CAO` nhưng mức luật sơ bộ `THAP` theo phạm vi và giả định của Lab. DPIA vẫn chờ phê duyệt.

Căn cứ: [Luật 134/2025/QH15](https://congbao.chinhphu.vn/van-ban/luat-so-134-2025-qh15-468694.htm) · [NĐ 142/2026/NĐ-CP](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-142-2026-nd-cp-469480/64703.htm) · [QĐ 33/2026/QĐ-TTg](https://congbao.chinhphu.vn/van-ban/quyet-dinh-so-33-2026-qd-ttg-469951/66726.htm).

Nguồn: [Danh mục AI](../capstone/khung-ai/danh-muc-ai.csv) · [Risk Register](risk-register.csv) · [Charter](../capstone/van-hanh/charter-v0.md).

### Kiểm tra và rà soát

AI hỗ trợ phân tích, soạn thảo và đề xuất kiểm soát. Nội dung đã được kiểm tra kỹ thuật với dữ liệu gốc và tài liệu tham khảo; nhóm trưởng xác nhận phần việc cá nhân. Đọc chéo của các thành viên còn chờ cập nhật.

Kết quả: 11/11 lệnh kiểm tra Ngày 7 đạt, bao gồm Lab 7 và Capstone.

- **Lượt sửa và rà soát của `NguyenQuangDao`:** AI hỗ trợ rà soát và đề xuất chỉnh sửa cho các tệp thuộc phần `NguyenQuangDao` (`ngay-07/yeu-cau-kiem-duoc.csv` Y1–Y4, `ngay-07/quyet-dinh-thuoc-tinh.csv`, `ngay-07/risk-register.csv` R01–R11, câu 3–4 & câu hỏi Ngày 8 trong `ngay-07/lab-7.md`, các mục cá nhân trong `capstone/van-hanh/charter-v0.md` và `TEAM.md`), đối chiếu trực tiếp với `du-lieu/*`, `ket-qua/so-lieu-datasheet.md`, `docs/handouts/18-huong-dan-lab-7.md`, trích dẫn DPIA Ngày 6 (`e914098`), Luật 134/2025/QH15 (Điều 11 khoản 1, 5) và NĐ 142/2026/NĐ-CP (Điều 6, 9). Phần sửa này **chờ `NguyenQuangDao` tự kiểm tra, đối chiếu slide Ngày 7 (không có tệp slide trong repo) và tự xác nhận**; việc đọc chéo chính thức của `NguyenQuangDao` đối với Y5–Y6, sáu sự cố (`su-co.csv`), phân loại luật (`danh-muc-ai.csv`) và phần của `nguyenquangtiep` cũng **đang chờ xác nhận** (lưu ý khi đọc chéo: kiểm tra lại S5 trong `su-co.csv` về `CONFABULATION` vs `RMF_VALID_RELIABLE` theo slide Ngày 7, và các giả định nhận biết AI / trạng thái DPIA chờ phê duyệt trong `danh-muc-ai.csv`).

#### Rà soát audit – phần @nguyenquangtiep

- Đối chiếu K1–K8, M1–M2, 14 phản hồi khảo sát và 4 Shadow AI với dữ liệu gốc; đồng ý với cách phân loại và ánh xạ hiện tại.
- Datasheet khớp số liệu 977 hồ sơ và quyết định 15 thuộc tính. Chưa có bằng chứng hoàn thành tiền xử lý hoặc phê duyệt huấn luyện.
- Đã điều chỉnh A06, A08, A10, A11 theo khảo sát và DPIA Ngày 6; phân biệt thiết kế gốc, điều kiện đề xuất và trạng thái thực tế.
- Đồng ý với Y5–Y6 là điều kiện trước huấn luyện, nhưng không thay thế kiểm định công bằng theo Y1.
- Đồng ý với hướng kiểm soát sáu sự cố AI; mức rủi ro pháp lý còn phụ thuộc vào phạm vi và giả định sử dụng, cần nhóm trưởng xác nhận.
- ChatGPT hỗ trợ phân tích audit, đối chiếu nguồn và đề xuất chỉnh sửa. Thành viên chịu trách nhiệm kiểm chứng nội dung trước khi chốt.