# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: Danh mục hiện có 11 hệ thống AI (7 hệ thống chính thức và 4 công cụ shadow AI; 4 quy tắc cố định không phải AI), trong đó 8 hệ thống có mức tác động nội bộ CAO (`A05`, `A08`, `A10`, `A11` và 4 shadow AI `A12`–`A15`). Nhóm ưu tiên quản trị trước các công cụ shadow AI rủi ro nghiêm trọng (`A12` điểm 25 do lộ mã nguồn/chuỗi kết nối CSDL, `A13` điểm 20 do lộ PII khách hàng, `A14`–`A15` điểm 16) cùng `A10` DriverFast (điểm 20) và `A08`/`A11` vì đang vận hành ngoài phê duyệt hoặc tác động trực tiếp tới việc làm và thu nhập tài xế dù xếp THAP theo Luật 134/2025 và NĐ 142/2026. Xem [danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv) và [risk-register.csv](../../ngay-07/risk-register.csv).
- Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: K1, K2 tại DU_LIEU và XAY_DUNG; K3 tại DU_LIEU; K4 tại DU_LIEU và TRIEN_KHAI; K5, K8 tại DU_LIEU và THU_HOI; K6 tại DINH_HINH và DU_LIEU; K7 tại DINH_HINH và TRIEN_KHAI. Xem [vong-doi.csv](../../ngay-07/vong-doi.csv).
- Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): M1 kiểm định độ chính xác và công bằng trước phát hành tại KIEM_DINH. M2 giám sát trôi dạt, hiệu năng và chênh lệch giữa các nhóm tại GIAM_SAT. Owner phê duyệt phiên bản và có quyền tạm dừng khi vượt ngưỡng.
- Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: Datasheet phải đủ 7 mục, xác minh nguồn dữ liệu, xử lý yêu cầu phản đối, rà soát nhãn và biến đại diện. Owner nghiệp vụ phê duyệt với tham vấn Steward và DPO trước khi huấn luyện. Xem [datasheet.md](../../ngay-07/datasheet.md).
- Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: Giữ riêng 3 thuộc tính được bảo vệ (`gioi_tinh`, `tuoi`, `hon_nhan` theo Bộ luật Lao động 2019, khoản 8 Điều 3) cùng `khu_vuc` (tỷ số duyệt 0,66 < 0,80) ở nhóm `KIEM_DINH` để kiểm định công bằng trước phát hành và ở Ngày 10, không đưa vào mô hình; đồng thời loại `ho_ten` (Cramér's V tên đệm với giới tính = 1,00), `thiet_bi` (V với nhóm tuổi = 0,33) và tạm bỏ `nam_kinh_nghiem` (thiếu 25% ở nữ so với 3% ở nam, V = 0,30) ở v0. Xem [quyet-dinh-thuoc-tinh.csv](../../ngay-07/quyet-dinh-thuoc-tinh.csv).
- Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): Y1 (Quyền con người — công bằng): tỷ số tỷ lệ duyệt giữa các nhóm giới, tuổi, khu vực >= 0,80, Trưởng phòng Tuyển dụng tài xế kiểm `MOI_PHIEN_BAN`; Y2 (Minh bạch): 100% thông báo từ chối nêu >= 2 lý do chính và kênh khiếu nại trong 24 giờ, kiểm `HANG_THANG`; Y3 (An toàn): độ lệch F1-score <= 5 điểm phần trăm và PSI < 0,20, kiểm `HANG_TUAN`; Y4 (Trách nhiệm): 100% khiếu nại được con người rà soát trong 5 ngày làm việc, kiểm `HANG_THANG` (Owner: Trưởng phòng Tuyển dụng tài xế). Xem [yeu-cau-kiem-duoc.csv](../../ngay-07/yeu-cau-kiem-duoc.csv).
