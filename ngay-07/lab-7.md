# Lab 7: ghi chép của nhóm

**Nhóm:** DK  
**Thành viên có mặt:** uscalurn, nguyenquangtiep, NguyenQuangDao

## Bốn câu hỏi

1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt?

- Chưa có biên bản xác nhận nguồn được tranh luận lâu nhất. Quyết định ghi nhận được: loại S2_MOI_GIOI (450 hồ sơ) vì mục đích thu thập chưa rõ, thiếu bằng chứng đồng ý huấn luyện và nhãn có tương quan điểm test -0,11. Xem [quyết định nguồn](quyet-dinh-nguon.csv) và [số liệu](../ket-qua/so-lieu-datasheet.md). Thành viên cần xác nhận nguồn thực sự tranh luận lâu nhất và yếu tố chốt trong buổi.

2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào?

- Số liệu nổi bật là tỷ số duyệt theo khu vực 0,66: tỉnh lân cận duyệt 38% so với 57% ở nội/ngoại thành, dù điểm test trung bình 73,0 so với 73,6. Quyết định cuối được ghi rõ tại [bảng thuộc tính](quyet-dinh-thuoc-tinh.csv): `khu_vuc` là `KIEM_DINH`, không đưa vào mô hình; Y6 yêu cầu rà nhãn độc lập nhóm tỉnh lân cận cùng nữ và 50+. Đây là kết quả có căn cứ trong repo; chưa có biên bản xác nhận số liệu nào làm nhóm bất ngờ nhất hoặc quyết định trước đó đã thay đổi ra sao.

3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời.

- Không. Bỏ cột `gioi_tinh` không làm mô hình hết thiên lệch theo giới vì thông tin giới vẫn lọt qua biến đại diện và nhãn lịch sử: trong 977 hồ sơ `S1B_APP`, tên đệm tách từ `ho_ten` có Cramér's V = 1,00 với giới tính, tình trạng thiếu `nam_kinh_nghiem` có Cramér's V = 0,30 với giới tính (25% hồ sơ nữ bị thiếu so với 3% hồ sơ nam), trong khi ứng viên nữ chỉ chiếm 12% tập dữ liệu và có tỷ lệ duyệt 48% so với 54% ở nam (tỷ số 0,88) dù điểm test trung bình cao hơn (75,4 so với 73,2). Do đó cần loại bỏ biến đại diện, xử lý nguyên nhân thiếu dữ liệu và giữ riêng `gioi_tinh` ở `KIEM_DINH` để kiểm định công bằng trước khi phát hành.

4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được?

- Bốn hệ thống `A05` (Phát hiện cuốc xe gian lận), `A08` (SafeScore), `A10` (DriverFast) và `A11` (FaceCheck) có mức tác động nội bộ `CAO` (ảnh hưởng trực tiếp đến việc làm, thu nhập và quyền lợi tài xế) nhưng xếp mức `THAP` theo Luật 134/2025/QH15 và NĐ 142/2026/NĐ-CP (Điều 6 khoản 3) vì không thuộc Danh mục hệ thống AI rủi ro cao kèm QĐ 33/2026/QĐ-TTg và không thuộc trường hợp người dùng không nhận ra đang tương tác với AI (Điều 9 NĐ 142). Hai mục trong Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được là **mục VI.5** (chấm điểm, đánh giá hồ sơ chỉ áp dụng cho quản lý nhà nước và dịch vụ công thuộc lĩnh vực Bộ Xây dựng, không bao gồm tuyển dụng doanh nghiệp như DriverFast `A10`) và **mục VI.6** (nhận diện sinh trắc học thời gian thực chỉ áp dụng tại đầu mối giao thông để xử lý vi phạm, không bao gồm xác thực tài xế nội bộ đầu ca của FaceCheck `A11`).

## Câu hỏi nhóm mang sang Ngày 8

- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không?
- Tiêu chí cụ thể để kiểm chứng "giám sát thực chất của con người" cho `A10` (DriverFast) và `A11` (FaceCheck) khi thiết kế kiểm soát ở Ngày 8 là gì?
- Với 4 công cụ Shadow AI có điểm rủi ro cao nhất (16–25 điểm: `A12`–`A15`), cơ chế xử lý và chế tài nội bộ nào cần áp dụng ngay khi đối chiếu nghĩa vụ theo Luật 134/2025 và Luật 91/2025?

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

#### Rà soát audit – phần @nguyenquangtiep (bản đối chiếu có ChatGPT hỗ trợ)

- Phạm vi hỗ trợ: ChatGPT đọc bản repo tại `a4c99c0` và ZIP tương ứng, đối chiếu audit, đề xuất sửa Datasheet mục 1–7, A06/A08/A10/A11, lý do khảo sát dòng 6, câu 1–2 và ba ý Charter được phân công. Không có xác nhận rằng thành viên đã tự đọc lại slide hoặc đồng ý với mọi đề xuất; cần người phụ trách kiểm chứng và ghi nhận kết quả đọc chéo thực tế.
- Vòng đời: K1–K8 khớp [kiểm soát gốc](../du-lieu/kiem-soat.csv); M1/M2 bao phủ KIEM_DINH/GIAM_SAT theo [Handout 18](../docs/handouts/18-huong-dan-lab-7.md) và [vòng đời](vong-doi.csv). Đây là kiểm soát đề xuất, chưa phải bằng chứng đã vận hành.
- Khảo sát: [14 phản hồi gốc](../du-lieu/khao-sat-ai.csv) và [bảng phân loại](khao-sat-phan-loai.csv) khớp 7 CHINH_THUC, 4 SHADOW (dòng 1/4/11/12), 2 TRUNG_LAP (9/13), 1 TRANH_LUAN (3). A12–A15 khớp danh mục; dòng 6 chỉ khớp danh mục, chưa xác minh trạng thái vận hành. A06 cần phân biệt soạn mẫu, tự trả lời và hỗ trợ tài xế; nguồn: F06 và khảo sát 5/7/13.
- Datasheet: [số liệu](../ket-qua/so-lieu-datasheet.md) xác nhận 977 hồ sơ S1B sau loại 23 phản đối, tỷ số duyệt theo khu vực 0,66 và thiếu kinh nghiệm nữ 25%/nam 3%. [Bảng thuộc tính](quyet-dinh-thuoc-tinh.csv) xác định 3 DAC_TRUNG, 4 KIEM_DINH, 1 KHOA, 1 NHAN, 6 BO. Checker lọc dòng và tính thống kê, chưa chứng minh đã tạo tập huấn luyện theo schema.
- Y5–Y6: nội dung tại [yêu cầu kiểm được](yeu-cau-kiem-duoc.csv) phù hợp với điều kiện nguồn và nhãn: Y5 đòi bằng chứng đồng ý từng hồ sơ, không phản đối, không có trường ngoài DAC_TRUNG; Y6 rà nhãn độc lập toàn bộ hồ sơ thuộc ít nhất một trong ba nhóm nữ/50+/tỉnh lân cận, không đếm trùng và không đạt nếu thiếu nhóm. Đồng tình về thiết kế; chưa có biên bản đối soát đồng ý, schema huấn luyện thực tế hoặc kết quả rà nhãn để kết luận đã đạt. Đây là đề xuất rà soát, không thay phê duyệt của Owner.
- A08/A11: [DPIA Ngày 6 tại e914098](https://github.com/nguyenquangtiep/K5-L3-Track5-DAY06-ThreeThree-PrivacyLaw/blob/e914098/ngay-06/dpia.md) mô tả P2 tự đặt ưu tiên xếp chuyến, P1 khóa sau hai lần không khớp và đề xuất xác thực thay thế trước khi khóa, dừng toàn bộ P3/P4. Khảo sát 2 báo xét thưởng, dòng 9 chỉ xem điểm; không suy ra P3 đã dừng hoặc vẫn hoạt động từ quyết định DPIA. Đề nghị Người 3 rà R04/R05: xác thực trước khóa, tách báo cáo xét thưởng khỏi xem điểm và xác minh trạng thái dừng.
- Phân loại luật: đối chiếu theo Handout 18, A06 giữ mức chung TRUNG_BINH cho kênh tự trả lời với giả định người dùng có thể nhầm AI; kênh chỉ dùng nội bộ có người duyệt là THAP nếu đủ điều kiện. A08/A10/A11 giữ mức luật THAP sơ bộ theo phạm vi và giả định đã ghi; chưa xác minh thông báo AI, trạng thái sử dụng và khả năng can thiệp. Đề nghị Người 1 xác nhận các giả định và đối chiếu văn bản chính thức; không coi mức tác động nội bộ CAO là mức luật CAO.
- Chu trình 2: đối chiếu [sáu sự cố gốc](../du-lieu/su-co.csv) với [bảng phân loại](su-co.csv). Đồng tình về hướng kiểm soát thiên lệch nhãn S1, quy tắc cố định S2, chống lạm dụng S3, kiểm định an toàn S4, kiểm chứng câu trả lời S5 và căn cứ thu thập ảnh S6. Mức luật chỉ là phân loại kịch bản giả định Việt Nam, không phải kết luận pháp lý cho sự kiện thật; S3/S5 cần xác minh người dùng có thể không nhận ra AI, S4 cần đúng phạm vi VI.1, S6 cần xác minh mục đích/địa điểm và phạm vi danh mục. Chưa đọc lại đầy đủ văn bản luật gốc và hồ sơ sự cố, cần thành viên phụ trách xác nhận.
- Câu 1–2: tài liệu chứng minh quyết định nguồn và vai trò thuộc tính, không chứng minh diễn biến tranh luận hoặc thay đổi quyết định. Thành viên cần bổ sung diễn biến thực tế sau khi xác nhận với nhóm. Không ghi nhận đọc chéo hoặc phê duyệt thay cho thành viên.
