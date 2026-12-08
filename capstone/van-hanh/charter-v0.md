# Charter quản trị dữ liệu CaseCo · v0 · Nhóm DK

Các mục Ngày 2–5 kế thừa từ Charter nhóm DK, fork Ngày 5 (`K5-L3-Track5-Day05-DK-SecurityLifecycle@4da783d`). Chờ đối chiếu bản sửa theo phản hồi Checkpoint 1 nếu nhóm có bản mới hơn.

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

RACI 5 quyết định trọng yếu (từ `ngay-02/lab-hoi-dong.md` của Ngày 2).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến | | I | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | C | I | A | C | C | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | I | A | | R | C | C | C |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C | | R | C | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | C | C | C |

*(TGĐ: Tổng giám đốc · CT HĐ: Chủ tịch hội đồng dữ liệu · TK VH, TK TC: Trưởng khối Vận hành, Tài chính · MKT: Trưởng Marketing · DE: Trưởng Data Engineering.)*

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Giám đốc Quản trị dữ liệu (CDO)
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 (owner 11/11 · mô tả đã duyệt 11/11 · dữ liệu cá nhân 11/11 · đủ cả ba 11/11), đo ngày 02/12/2026
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Đạt tối thiểu 90% độ phủ "đủ cả ba" cho toàn bộ bộ dữ liệu trọng yếu trước ngày 02/03/2027 (sau 90 ngày), đi kèm chỉ số chất lượng: tỷ lệ sai lệch mô tả/CDE so với schema và đơn vị thực tế dưới 5% qua kiểm tra mẫu hàng tháng (20 bảng/tháng) và 0% bảng đã tính độ phủ còn nhãn `[AI, chưa duyệt]`
- Quy tắc mô tả do AI viết: Mô tả do AI tạo bắt buộc mở đầu bằng `[AI, chưa duyệt]` và không được tính vào độ phủ cho tới khi steward miền dữ liệu đọc, đối chiếu thực tế (schema, điều kiện lọc, đơn vị đo), sửa và tự xóa tiền tố; AI không được chọn Owner, Steward, Dữ liệu cá nhân hay CDE; cấm đưa giá trị dữ liệu cá nhân thật (họ tên, SĐT, tài khoản) vào prompt
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Thành viên nghiệp vụ hoặc kỹ thuật đề xuất → Steward miền dữ liệu rà đủ 3 thành phần (sự kiện, khoảng thời gian, hệ thống nguồn) và ngoại lệ → Người duyệt ký ban hành (dùng trong 1 khối do Giám đốc/Trưởng khối duyệt; dùng chung nhiều khối hoặc báo cáo quản lý do Chủ tịch Hội đồng dữ liệu ký thay mặt hội đồng) → Trạng thái: `Nháp` → `Chờ duyệt` → `Đã duyệt` (ghi phiên bản và ngày hiệu lực) → `Ngừng dùng`
- Nhịp rà lại catalog và glossary: Rà định kỳ 1 lần/quý (tuần đầu tiên mỗi quý, hoàn tất trong 5 ngày làm việc); rà ngoài lịch trong vòng 48 giờ khi có sự kiện kích hoạt: thay đổi schema/cột, đối tác đổi định dạng hoặc đơn vị dữ liệu, thêm nguồn dữ liệu mới, hoặc xảy ra sai lệch số liệu trên dashboard
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Có thể bị làm đẹp bằng cách dùng AI sinh hàng loạt mô tả rồi xóa nhanh tiền tố `[AI, chưa duyệt]` không kiểm chứng, viết mô tả rỗng nghĩa hoặc gán đại Owner là IT/DE để đẩy độ phủ lên 100%. Nhóm chặn bằng 2 lớp: (1) kiểm tra tự động `labkit` từ chối mô tả còn `[AI, chưa duyệt]`, cấm Owner là IT/DE/phòng ban/hội đồng và cấm Owner trùng Custodian; (2) kiểm toán chéo hàng tháng chọn ngẫu nhiên 10% bảng mới duyệt để steward khối khác đối chiếu với SQL/schema thật, nếu phát hiện sai đơn vị hoặc mô tả lặp tên bảng thì trả về trạng thái chưa duyệt

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Chủ tịch Hội đồng Dữ liệu (cùng Owner từng CDE: Giám đốc Vận hành, Giám đốc Tài chính, Giám đốc Marketing)
- CDE trọng yếu và số quy tắc của mỗi CDE: `chuyen_di.gia_cuoc_vnd` (3 quy tắc: DQ-R01, DQ-R02, DQ-R12), `chuyen_di.trang_thai` (2 quy tắc: DQ-R03, DQ-R04), `chuyen_di.tai_xe_id` (2 quy tắc: DQ-R05, DQ-R06), `thanh_toan.don_vi` (1 quy tắc: DQ-R07), `chuyen_di.kenh` (1 quy tắc: DQ-R08), `chuyen_di.chuyen_id` (1 quy tắc: DQ-R09), `chuyen_di.ghi_nhan_luc` (1 quy tắc: DQ-R10), `thanh_toan.so_tien` (1 quy tắc: DQ-R11) — tổng 12 quy tắc trong `capstone/chat-luong/quy-tac-cde.md` (fork Ngày 4).
- Mức sự cố 1/2/3 và SLA khoanh vùng: Mức 1 (2 giờ), Mức 2 (8 giờ), Mức 3 (24 giờ) theo `capstone/chat-luong/sla.csv` (fork Ngày 4).
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Chặn pipeline với lỗi làm sai lệch trực tiếp báo cáo tài chính hoặc đếm trùng doanh thu (DQ-R02 giá âm, DQ-R06 thiếu tài xế, DQ-R07 sai đơn vị `nghin_VND`, DQ-R09 trùng `chuyen_id`); cách ly với lỗi cần đối soát (DQ-R01, DQ-R04, DQ-R11); cảnh báo với lỗi chuẩn hóa hoặc trễ SLA không làm sập ngay bảng tổng hợp (DQ-R03, DQ-R05, DQ-R08, DQ-R10, DQ-R12).
- Lineage cột và thay đổi nguồn nguy hiểm nhất: Xem `capstone/chat-luong/lineage-cot.md` (fork Ngày 4); thay đổi nguy hiểm nhất là nguồn đổi đơn vị `thanh_toan.so_tien` sang `nghin_VND` hoặc đổi chuỗi `trang_thai` thành `'hoan thanh'` vì pipeline cộng thẳng hoặc lọc cứng bằng chuỗi.
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: 14 ngày theo `capstone/chat-luong/hop-dong-chat-luong.md` (fork Ngày 4).
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Với lỗi đơn vị `nghin_VND`, chi phí phòng ngừa ở cổng API là 1 (kiểm tra schema/đơn vị lúc nhập), sửa ở staging/kho là 10 (chạy lại pipeline và đối soát 17 giao dịch), để lọt lên dashboard Tài chính và chia thưởng sai là 100 (sai báo cáo doanh thu tuần và mất uy tín với đối tác/tài xế).
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill `caseco-dq-rule`, `caseco-dq-incident`): AI chỉ nháp thẻ quy tắc, câu SQL và chuỗi 5 Whys kèm nhãn "đề xuất"; người làm dữ liệu và Owner nghiệp vụ kiểm tra lại ngưỡng số, Owner trong `owners.md` và dữ kiện thực tế trước khi lưu.
- Nhịp rà quy tắc và ngưỡng: Rà soát định kỳ hằng tháng hoặc ngay sau mỗi sự cố mức 1.

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI):
  1. `CONG_KHAI`: Lưu không cần mã hóa riêng, truyền qua HTTPS, chia sẻ tự do theo công bố, được phép dán vào công cụ AI công cộng.
  2. `NOI_BO`: Lưu trên hạ tầng nội bộ có kiểm soát đăng nhập, truyền nội bộ qua TLS, không chia sẻ ra ngoài công ty khi chưa duyệt, chỉ dán vào AI doanh nghiệp đã ký bảo mật.
  3. `MAT`: Bắt buộc mã hóa khi lưu và khi truyền, chỉ chia sẻ theo đúng mục đích đã duyệt (hoặc bản đã che/token), tuyệt đối không dán bản thô vào công cụ AI công cộng.
  4. `HAN_CHE`: Mã hóa mức cao, tách kho/quyền truy cập nghiêm ngặt (chỉ xem khi có ticket hoặc tổng hợp), cấm xuất thô và cấm dán vào bất kỳ công cụ AI bên ngoài nào.
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): Đối chiếu theo Nghị định 356/2025/NĐ-CP: dữ liệu cá nhân cơ bản (họ tên, SĐT, email, biển số xe...) thường xếp lớp `MAT` hoặc `NOI_BO` (riêng `so_cccd`, `noi_dung_chat` nâng lên `HAN_CHE` theo mức tác hại); dữ liệu cá nhân nhạy cảm (ảnh CCCD, khuôn mặt sinh trắc học, số tài khoản ngân hàng, sức khỏe, vị trí/lịch sử chuyến) xếp vào lớp `HAN_CHE`; dữ liệu không có định danh cá nhân (bảng giá công bố, báo cáo doanh thu tổng hợp) xếp `CONG_KHAI` hoặc `NOI_BO`.
- Ai duyệt phân loại một trường mới, và trong bao lâu: Owner nghiệp vụ của bảng/miền dữ liệu đề xuất, DPO thẩm định mức độ dữ liệu cá nhân và Chủ tịch Hội đồng dữ liệu ký duyệt khi có tranh chấp hoặc nâng lên `HAN_CHE`, hoàn tất trong vòng 3 ngày làm việc trước khi đưa trường mới vào production.
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: Kết hợp **RBAC + ABAC** theo `ngay-05/ma-tran-truy-cap.csv` ở fork Ngày 5 (RBAC quy định quyền theo 4 vai trò `tong_dai_vien`, `nha_khoa_hoc_du_lieu`, `marketing`, `van_hanh_tai_xe`; ABAC gắn thêm điều kiện ngữ cảnh `co_ticket` và `trong_ca`, ví dụ tổng đài viên chỉ được xem dữ liệu `MAT`/`HAN_CHE` ở dạng đã che khi đồng thời thỏa `co_ticket` và `trong_ca`).
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: Owner nghiệp vụ của tập dữ liệu phê duyệt cùng xác nhận mục đích của DPO; Data Engineering (Custodian) thực thi cấp quyền. Rà soát lại toàn bộ danh sách quyền dữ liệu `MAT` và `HAN_CHE` định kỳ 1 lần/quý (và thu hồi ngay trong ngày khi nhân sự đổi vai trò hoặc nghỉ việc).
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: `CONG_KHAI` giữ nguyên; `NOI_BO` kiểm soát xác thực; `MAT` mã hóa khi lưu, che (`CHE`) trên giao diện vận hành/tổng đài và dùng `TOKEN` khi đưa sang phân tích nối bảng; `HAN_CHE` mã hóa tách khóa khi lưu, che hoặc chỉ mở theo `co_ticket` khi xử lý nghiệp vụ, và chỉ dùng `TONG_HOP` (hoặc ẩn danh hóa) khi huấn luyện mô hình.
- Khóa token và khóa mã hóa do ai giữ, ở đâu: Do Custodian độc lập với người nhận dữ liệu (Kỹ sư Dữ liệu / Quản trị hệ thống bảo mật) nắm giữ trong trình quản lý bí mật / biến môi trường (`CASECO_KHOA_TOKEN`), tuyệt đối không lưu trong mã nguồn hay commit lên repo Git.
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: Thực hiện theo `ngay-05/lich-luu-giu.csv` ở fork Ngày 5; Owner nghiệp vụ của tập dữ liệu ký lệnh xóa sau khi hết thời hạn (riêng Custodian chỉ thực thi lệnh xóa), lưu biên bản/nhật ký xóa (mã tập dữ liệu, thời điểm, số dòng, người ký) tối thiểu 5 năm để kiểm toán; chỉ DPO hoặc Trưởng bộ phận Pháp chế được quyền đặt hoặc gỡ lệnh giữ pháp lý (`giu_phap_ly.csv`).
- Câu hỏi cho Pháp chế ghi trong bản Ngày 5: Tọa độ điểm đón (`chuyen_di.diem_don_vi_do_kinh_do`) và lịch sử chuyến đi có bắt buộc xếp vào dữ liệu vị trí cá nhân nhạy cảm theo Điều 4 Nghị định 356/2025/NĐ-CP không, và bản dữ liệu chat đã che nhưng còn `token` SĐT có được xem là dữ liệu đã ẩn danh hay vẫn là giả danh hóa?

## Bảo vệ dữ liệu cá nhân

Kế thừa Charter Ngày 6 của nhóm ThreeThree (`K5-L3-Track5-DAY06-ThreeThree-PrivacyLaw@e914098`, `capstone/van-hanh/charter-v0.md` dòng 57–65). Điều kiện cho FaceCheck và SafeScore lấy từ `ngay-06/dpia.md` dòng 69–83 và `ngay-06/muc-dich.csv` dòng 2–6. DPIA đã điền và còn chờ Hội đồng dữ liệu, lãnh đạo phê duyệt.

- **Căn cứ theo mục đích.** Đặt xe và tính cước theo thỏa thuận. Xuất hóa đơn và lưu chứng từ theo nghĩa vụ pháp luật. SMS tiếp thị cần đồng ý riêng. Áp dụng Điều 9 và Điều 19 Luật 91/2025/QH15 theo từng mục đích.
- **Sự đồng ý.** Thông báo loại dữ liệu, mục đích, bên nhận và cách rút. Xin đồng ý tự nguyện bằng hành động xác nhận riêng cho từng mục đích. Lưu phiên bản thông báo, thời điểm và trạng thái. Cho rút qua ứng dụng hoặc CSKH và cập nhật các bên nhận liên quan theo Điều 9–10 Luật 91 và Điều 6 NĐ 356/2025/NĐ-CP.
- **Quyền của chủ thể.** Nhận qua ứng dụng, tổng đài hoặc DPO. Xác minh danh tính, mở ticket và truy vết bản sao. Owner chịu trách nhiệm, IT/Data Engineering thực thi. Với yêu cầu hợp lệ thuộc Điều 5 NĐ 356, phản hồi trong 2 ngày làm việc và áp thời hạn thực hiện theo loại yêu cầu. Giữ chứng từ còn nghĩa vụ lưu theo luật.
- **Chuyển dữ liệu.** Rà API FaceCheck và bản sao lưu kho tài xế tại Singapore, cùng luồng sao lưu và quảng cáo của nghiệp vụ đặt xe. Gỡ phần SDK thu thừa danh bạ và danh sách ứng dụng, xác minh nơi lưu. Chuẩn bị Mẫu 09 cho chuyển xuyên biên giới và Mẫu 10 cho đánh giá xử lý theo Điều 20–21 Luật 91 và Điều 18–19 NĐ 356. Chưa có bằng chứng đã nộp hồ sơ.
- **DPIA cho A08 và A11.** Kết luận dự thảo là `CHAP_NHAN_CO_DIEU_KIEN`. Dừng P3 dùng SafeScore để thưởng hoặc kỷ luật và P4 cho FaceCheck giữ ảnh 90 ngày, dùng ảnh cải thiện mô hình. Chỉ xem xét P1 xác thực, P2 xếp chuyến và P5 sao lưu sau khi gỡ SDK thu thừa, sửa hợp đồng xử lý dữ liệu, giảm quét mặt và thu GPS, áp lịch xóa, hoàn tất hồ sơ và xác nhận căn cứ với Pháp chế. Bổ sung phương án xác thực thay thế trước khi khóa và kênh khiếu nại có người rà. Rủi ro còn lại dự kiến cao nhất 4/9 nếu đủ điều kiện. Giám đốc Vận hành Tài xế và DPO là chức danh ký dự kiến.
- **Giảm nhận dạng.** Bài 12 dòng đạt k = 3, l = 1 sau khi khái quát tuổi. Dùng ngưỡng gộp tối thiểu 3 và giữ bảng nguyên trạng trong phạm vi kiểm soát vì l = 1 còn nguy cơ lộ thuộc tính.
- **Xử lý vi phạm.** DPO tiếp nhận và phối hợp Owner, Pháp chế và IT/Data Engineering. Báo cáo cơ quan chuyên trách bằng Mẫu 08 và thông báo người bị ảnh hưởng theo Điều 28–29 NĐ 356 khi thuộc diện áp dụng. Vai trò DPO trong Charter là đề xuất, còn chờ xác nhận bổ nhiệm.

## Quản trị AI

- Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: Danh mục hiện có 11 hệ thống AI (7 hệ thống chính thức và 4 công cụ shadow AI; 4 quy tắc cố định không phải AI), trong đó 8 hệ thống có mức tác động nội bộ CAO (`A05`, `A08`, `A10`, `A11` và 4 shadow AI `A12`–`A15`). Nhóm ưu tiên quản trị trước các hạng mục điểm rủi ro cao nhất trong sổ rủi ro: Shadow AI `A12` (25 điểm, `R08` — nguy cơ lộ mã nội bộ và chuỗi kết nối CSDL chưa rõ môi trường), `A10` DriverFast (`20` điểm, `R01` — thiên lệch nhãn lịch sử theo vùng/tuổi) và Shadow AI `A13` (`20` điểm, `R09` — nguy cơ rò rỉ PII khách hàng), tiếp theo là hai Shadow AI `A14` (`16` điểm, `R10`) và `A15` (`16` điểm, `R11`) cùng `A08` SafeScore (`16` điểm, `R05` — P3 thưởng/kỷ luật bị yêu cầu dừng trong dự thảo DPIA Ngày 6 chờ duyệt) và `A11` FaceCheck (`15` điểm, `R04` — thiết kế gốc khóa sau 2 lần không khớp, dự thảo DPIA Ngày 6 chờ duyệt đề xuất xác thực thay thế và dừng P4). Các hệ thống `A05`, `A08`, `A10`, `A11` và `A12`–`A15` đều mới xếp sơ bộ `THAP` theo Luật 134/2025 và NĐ 142/2026 theo phạm vi và giả định bài Lab. Xem [danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv) và [risk-register.csv](../../ngay-07/risk-register.csv).
- Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: K1, K2 tại DU_LIEU và XAY_DUNG; K3 tại DU_LIEU; K4 tại DU_LIEU và TRIEN_KHAI; K5, K8 tại DU_LIEU và THU_HOI; K6 tại DINH_HINH và DU_LIEU; K7 tại DINH_HINH và TRIEN_KHAI. Xem [vong-doi.csv](../../ngay-07/vong-doi.csv).
- Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): M1 kiểm định độ chính xác và công bằng trước phát hành tại KIEM_DINH. M2 giám sát trôi dạt, hiệu năng và chênh lệch giữa các nhóm tại GIAM_SAT. Owner phê duyệt phiên bản và có quyền tạm dừng khi vượt ngưỡng.
- Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: Datasheet phải đủ 7 mục, xác minh nguồn dữ liệu, xử lý yêu cầu phản đối, rà soát nhãn và biến đại diện. Owner nghiệp vụ phê duyệt với tham vấn Steward và DPO trước khi huấn luyện. Xem [datasheet.md](../../ngay-07/datasheet.md).
- Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: Đề xuất cấu hình thuộc tính v0 giữ riêng 3 thuộc tính được bảo vệ (`gioi_tinh`, `tuoi`, `hon_nhan` theo Bộ luật Lao động 2019, khoản 8 Điều 3) cùng `khu_vuc` (tỷ số duyệt trong mẫu 977 hồ sơ `S1B_APP` là 0,66 < 0,80; đây là chênh lệch quan sát trong mẫu, chưa đủ kết luận nhân quả) ở nhóm `KIEM_DINH` để kiểm định công bằng trước phát hành và ở Ngày 10, không đưa vào mô hình; đồng thời đề xuất loại `ho_ten` (Cramér's V tên đệm với giới tính trong mẫu = 1,00), `thiet_bi` (V với nhóm tuổi trong mẫu = 0,33) và tạm bỏ `nam_kinh_nghiem` (thiếu 25% ở nữ so với 3% ở nam, V = 0,30 trong mẫu) ở v0. Xem [quyet-dinh-thuoc-tinh.csv](../../ngay-07/quyet-dinh-thuoc-tinh.csv).
- Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): Y1 (Quyền con người — công bằng): tỷ số tỷ lệ duyệt giữa các nhóm giới, tuổi, khu vực >= 0,80 (thiếu `KIEM_DINH` hoặc mẫu số = 0 thì không đạt), kiểm `MOI_PHIEN_BAN` và chặn phát hành nếu trượt; Y2 (Minh bạch): 100% thông báo từ chối nêu >= 2 lý do chính và kênh khiếu nại gửi trong <= 24 giờ, kiểm `HANG_THANG`; Y3 (An toàn): độ giảm F1-score <= 5 điểm phần trăm và PSI < 0,20 cho mọi cột `DAC_TRUNG` (vượt ngưỡng thì tạm dừng khuyến nghị, chuyển duyệt thủ công), kiểm `HANG_TUAN`; Y4 (Trách nhiệm): 100% khiếu nại được nhân viên có thẩm quyền rà soát trong <= 5 ngày làm việc (0 hồ sơ quá hạn), kiểm `HANG_THANG` (Owner cả 4 yêu cầu: Trưởng phòng Tuyển dụng tài xế). Xem [yeu-cau-kiem-duoc.csv](../../ngay-07/yeu-cau-kiem-duoc.csv).

### Điều kiện phê duyệt và giám sát

Ngày 08/12/2026, `uscalurn` xác nhận phần tích hợp Charter Ngày 2–7 và các mức luật sơ bộ theo kịch bản của bài Lab. Khi xem xét triển khai thật, Owner xác minh chức năng, kênh công bố, khả năng can thiệp và căn cứ phân loại. Owner ghi sự cố, tạm dừng khi vượt ngưỡng và trình rủi ro còn lại cho Hội đồng dữ liệu. DPO tham gia khi sự cố liên quan dữ liệu cá nhân.

Với DriverFast, khóa truy vết và tập kiểm định được cấp quyền riêng. Owner chỉ duyệt huấn luyện thử sau khi datasheet và Y5–Y6 được nhóm rà và đạt kiểm tra. Nếu dữ liệu thuộc `HAN_CHE`, áp dụng quy tắc tổng hợp hoặc ẩn danh hóa của Ngày 5. Phát hành cần bằng chứng kiểm định độc lập, tiêu chí Y1–Y4 và phê duyệt riêng. Nếu được phép dùng trong tuyển dụng, người có thẩm quyền xem lại và quyết định cuối. Hồ sơ ngoài phạm vi duyệt chuyển về quy trình thủ công.
