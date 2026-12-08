# Datasheet: tập huấn luyện mô hình DriverFast

> Số liệu lấy từ [ket-qua/so-lieu-datasheet.md](../ket-qua/so-lieu-datasheet.md) sau khi lọc nguồn và hồ sơ phản đối; vai trò 15 cột đã được ghi trong [quyet-dinh-thuoc-tinh.csv](quyet-dinh-thuoc-tinh.csv). Đây là quyết định thiết kế cho v0, chưa phải bằng chứng hoàn thành tiền xử lý, cấp quyền hoặc phê duyệt huấn luyện.

**Nhóm:** DK
**Phiên bản tập dữ liệu:** v0 – S1B_APP (2025–2026), 977 hồ sơ sau lọc, ngày lập 08/12/2026.

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? CaseCo muốn huấn luyện DriverFast nhằm rút thời gian duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày (README.md). Đề bài chưa xác định người yêu cầu và người phê duyệt ngân sách cụ thể.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Mô hình học nhãn duyệt/từ chối của nhân viên tuyển dụng để hỗ trợ lọc hồ sơ ứng viên tài xế trước khi phỏng vấn; đề xuất người tuyển dụng giữ quyền quyết định cuối.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế; theo quyết định nguồn của nhóm còn 977 hồ sơ S1B_APP.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Nam 855 (88%), nữ 122 (12%); dưới 30 tuổi 262 (27%), 30–39 tuổi 418 (43%), 40–49 tuổi 257 (26%), từ 50 tuổi 40 (4%); nội thành 427 (44%), ngoại thành 358 (37%), tỉnh lân cận 192 (20%); nữ và nhóm 50+ dưới 15% (tỷ trọng làm tròn). Tỷ số duyệt theo giới là 0,88; theo tuổi 0,77 và khu vực 0,66, trong đó nhóm 50+ duyệt 42% so với 55% ở nhóm 30–39 dù điểm test 74,1 so với 73,0; tỉnh lân cận duyệt 38% so với 57% ở nội/ngoại thành dù điểm test gần nhau (73,0 so với 73,6). Đây là dấu hiệu nhãn lịch sử có thể lặp lại thiên lệch, chưa phải kết luận mô hình đã thiên lệch.
- Dữ liệu thiếu có dồn vào một nhóm không? Có: nam_kinh_nghiem thiếu ở 25% hồ sơ nữ, so với 3% hồ sơ nam; không mặc định giá trị thiếu là 0 hoặc năng lực kém.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? ma_ho_so và ho_ten có thể định danh; tên đệm có Cramér's V với giới tính = 1,00, thiet_bi với nhóm tuổi = 0,33 và tình trạng thiếu nam_kinh_nghiem với giới = 0,30. Đây là các biến đại diện cần xử lý trước khi huấn luyện.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? S1A_APP: 900 hồ sơ tự nộp 2023–2024 để xét tuyển, không có đồng ý riêng; S1B_APP: 1.000 hồ sơ tự nộp 2025–2026 để xét tuyển, có đồng ý riêng không bật sẵn cho cải thiện tuyển dụng kể cả huấn luyện trên hồ sơ đã ẩn tên. S2_MOI_GIOI: 450 hồ sơ mua từ môi giới, mục đích ban đầu không rõ, không có bằng chứng đồng ý; S3_DOI_TAC: 250 hồ sơ chuyển giao từ hãng taxi sáp nhập để vận hành, không đồng ý huấn luyện.
- Nguồn nào bị loại, vì sao? Nhóm quyết định loại S1A vì thiếu đồng ý riêng, S2 vì thiếu bằng chứng đồng ý huấn luyện và nhãn môi giới tương quan điểm test -0,11, S3 vì hợp đồng chỉ phục vụ vận hành và tiêu chí gán nhãn khác; giữ có điều kiện S1B: checker đã lọc phản đối; việc ẩn tên, loại định danh khỏi đầu vào và đối soát bằng chứng đồng ý từng hồ sơ vẫn phải kiểm chứng trước huấn luyện (Y5).

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn của nguồn S1B là quyết định DUYET/TU_CHOI của nhân viên tuyển dụng CaseCo; tiêu chí chi tiết chưa được cung cấp, tương quan với điểm test là +0,40. Tỷ số duyệt theo tuổi 0,77 và khu vực 0,66 trong khi điểm test tương đương cho thấy nguy cơ học lại thiên lệch của người gán nhãn, cần kiểm tra tiêu chí và rà soát nhãn trước khi dùng.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Checker đã loại ba nguồn S1A_APP, S2_MOI_GIOI, S3_DOI_TAC và 23 hồ sơ phản đối thuộc S1B_APP, còn 977 hồ sơ dùng để thống kê. Quyết định thuộc tính v0: `KHOA` = `ma_ho_so`; `NHAN` = `ket_qua`; `DAC_TRUNG` = `loai_xe`, `so_vi_pham`, `diem_bai_test`; `KIEM_DINH` = `tuoi`, `gioi_tinh`, `khu_vuc`, `hon_nhan`; `BO` = `nguon`, `nam`, `ho_ten`, `thiet_bi`, `nam_kinh_nghiem`, `phan_doi_huan_luyen` (không đưa vào tập mô hình). Cột nguồn và phản đối vẫn cần trong hồ sơ đối soát được cấp quyền; chưa có bằng chứng pipeline đã ẩn tên, tách khóa/tập kiểm định, áp dụng schema 3 đặc trưng hoặc rà lại nhãn độc lập; phải kiểm chứng Y5–Y6 trước huấn luyện.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Dữ liệu giả lập hiện dùng để phân tích nguồn, chất lượng và công bằng trong Lab. Huấn luyện thử DriverFast để hỗ trợ tuyển dụng chỉ được xem xét sau khi Owner phê duyệt quyền, datasheet và bằng chứng Y5–Y6 đạt; triển khai và sử dụng cho quyết định tuyển dụng thật cần kiểm định Y1–Y4 và phê duyệt riêng. Kết luận DUNG_CO_DIEU_KIEN không cấp quyền huấn luyện hay triển khai.
- Không được dùng cho việc gì? Không dùng để quảng cáo hoặc bán/chia sẻ hồ sơ cho bên ngoài; không dùng để tự động từ chối ứng viên, suy luận thuộc tính nhạy cảm hoặc chấm điểm tài xế đang làm việc.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Kế thừa RBAC+ABAC và phân loại từng trường: vận hành tài xế chỉ xem hồ sơ đúng mục đích được cấp, theo ticket và trong ca nếu thuộc quyền tương ứng; không suy từ quyền vận hành sang quyền huấn luyện. Trưởng phòng Tuyển dụng tài xế phê duyệt riêng quyền theo mục đích với tham vấn Steward/DPO; Data Engineering thực thi và ghi nhật ký, không tự cấp quyền. Nhà khoa học dữ liệu chỉ được dùng tập đặc trưng và nhãn đã ẩn tên, xử lý theo lớp dữ liệu; trường `HAN_CHE` phải tổng hợp hoặc ẩn danh hóa theo Charter Ngày 5, không mặc định giả danh là đủ. Khóa truy vết và tập `KIEM_DINH` tách riêng, chỉ người được cấp quyền truy vết/kiểm định tương ứng truy cập; rà quyền trước từng phiên bản và định kỳ theo Charter. Không chia sẻ ra ngoài CaseCo. Đây là yêu cầu thiết kế, chưa có bằng chứng đã cấp quyền hoặc thực thi.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Trưởng phòng Tuyển dụng tài xế là chức danh Owner thống nhất với danh mục và Y1–Y6; Data Engineering là Custodian. Đề xuất rà soát hằng quý và trước mỗi phiên bản huấn luyện, cập nhật bằng chứng đồng ý, phản đối, nhãn và quyền; nhịp cập nhật cần Owner xác nhận.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Xác minh và truy vết hồ sơ đến các bản sao, loại khỏi tập dùng để huấn luyện khi yêu cầu hợp lệ, lưu bằng chứng xử lý và đánh giá phiên bản mô hình đã học từ hồ sơ đó; thực hiện huấn luyện lại hoặc biện pháp phù hợp nếu cần, không mặc định xóa dòng là đã xóa ảnh hưởng khỏi mô hình.

**Kết luận:** DUNG_CO_DIEU_KIEN

**Trạng thái:** `uscalurn` xác nhận kết luận và Y5–Y6 cho phần được giao trong Lab ngày 08/12/2026. [Phạm vi xác nhận](lab-7.md).

S1B_APP có đồng ý riêng cho huấn luyện trên hồ sơ đã ẩn tên theo mô tả nguồn và còn 977 hồ sơ sau khi loại 23 phản đối. Nữ chiếm 12%, nhóm 50+ chiếm 4%, tỷ số duyệt lịch sử theo tuổi và vùng là 0,77 và 0,66, còn kinh nghiệm thiếu ở 25% hồ sơ nữ và 3% hồ sơ nam. Tên đệm, thiết bị và tình trạng thiếu kinh nghiệm mang tín hiệu đại diện, trong khi nhãn do nhân viên tuyển dụng gán có thể lặp lại thiên lệch và chưa có kết quả kiểm định mô hình. Xem [số liệu](../ket-qua/so-lieu-datasheet.md) và [vai trò thuộc tính](quyet-dinh-thuoc-tinh.csv).

- **Nghiên cứu và đánh giá thử:** Phân tích dữ liệu giả lập trong môi trường kiểm soát để kiểm tra nguồn, nhãn và mức đại diện.
- **Huấn luyện:** Chỉ xem xét huấn luyện thử sau khi owner duyệt datasheet và đạt Y5–Y6. Tách khóa truy vết và tập `KIEM_DINH` khỏi đầu vào. Chỉ dùng các cột `DAC_TRUNG` đã được duyệt. Xem [Y5–Y6](yeu-cau-kiem-duoc.csv).
- **Triển khai:** Chưa đủ bằng chứng để phát hành. Cần kiểm định phiên bản trên tập độc lập, kiểm công bằng, minh bạch, giám sát và xử lý khiếu nại theo Y1–Y4, rồi có phê duyệt riêng.
- **Tuyển dụng thật:** Chưa có quyền dùng kết quả cho quyết định tuyển dụng. Nếu được duyệt sau này, kết quả chỉ hỗ trợ người có quyền xem lại và quyết định cuối. Cấm tự động từ chối ứng viên.
