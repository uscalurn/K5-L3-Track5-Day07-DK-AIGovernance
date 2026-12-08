# Phân công công việc · Track 5 · Ngày 7 (Lab 7 & Capstone)

> **Lưu ý bảo mật trên fork công khai:** Chỉ dùng tên GitHub, không ghi họ tên thật hay MSSV vào file này hoặc `TEAM.md`.

## Thành viên nhóm

| STT | Tên GitHub | Vai trò |
|---:|---|---|
| 1 | `uscalurn` | Nhóm trưởng · Điều phối, Nguồn gốc, Luật 134, Kết luận & Nộp bài |
| 2 | `nguyenquangtiep` | Datasheet DriverFast + Khảo sát & Shadow AI |
| 3 | `NguyenQuangDao` | Biến đại diện / Thuộc tính + Risk Register |

---

## 1. Phần làm chung đầu giờ: 3 Chu trình (đổi vai sau mỗi chu trình)

Cả 3 thành viên thảo luận chung, xoay đều 3 vai (**Người gõ**, **Người đọc**, **Người chạy**) và chép bảng này vào `TEAM.md`:

| Phần | File & Script kiểm tra | Người gõ | Người đọc | Người chạy |
|---|---|---|---|---|
| **Chu trình 1** · Vòng đời AI | `ngay-07/vong-doi.csv` · `python3 scripts/kiem_vong_doi.py` | `nguyenquangtiep` | `NguyenQuangDao` | `uscalurn` |
| **Chu trình 2** · Rủi ro AI | `ngay-07/su-co.csv` · `python3 scripts/kiem_su_co.py` | `uscalurn` | `nguyenquangtiep` | `NguyenQuangDao` |
| **Chu trình 3** · Yêu cầu kiểm được (Y1–Y4) | `ngay-07/yeu-cau-kiem-duoc.csv` · `python3 scripts/kiem_yeu_cau_ai.py` | `NguyenQuangDao` | `uscalurn` | `nguyenquangtiep` |

---

## 2. Phân công chi tiết Lab A, Lab B, Ghi chép & Capstone

### `uscalurn` (Nhóm trưởng — Điều phối, Nguồn gốc, Luật 134, Kết luận & Nộp bài)
- [ ] **Trước buổi & Git:** Fork repo theo mẫu `K5-L3-Track5-DAY07-TenNhom-AIGovernance`, mời 2 thành viên vào repo, chạy `python3 check_setup.py`, giữ nhịp thời gian và quản lý push/pull sạch trên nhánh `main`.
- [ ] **Lab A · Bước 1 (8′ — làm đầu tiên):** Chủ trì thảo luận nguồn dữ liệu (`du-lieu/nguon-du-lieu.csv`), điền `ngay-07/quyet-dinh-nguon.csv`, chạy `python3 scripts/kiem_datasheet.py --bo-qua-datasheet` để xuất `ket-qua/so-lieu-datasheet.md` cho nhóm dùng tiếp.
- [ ] **Lab A · Bước 5 (8′):** Chốt dòng `**Kết luận:**` trong `ngay-07/datasheet.md` dựa trên số liệu nhóm thống nhất và viết thêm điều kiện **Y5, Y6** vào `ngay-07/yeu-cau-kiem-duoc.csv`; chạy `python3 scripts/kiem_yeu_cau_ai.py`.
- [ ] **Lab B · Bước 8 (10′):** Nhận `capstone/khung-ai/danh-muc-ai.csv` sau Bước 7, đối chiếu Luật 134/2025/QH15, NĐ 142/2026/NĐ-CP và Danh mục QĐ 33/2026/QĐ-TTg để điền cột `muc_rui_ro_luat` và `ly_do_phan_loai`; chạy `python3 scripts/kiem_danh_muc_ai.py`.
- [ ] **Kiểm cuối Lab 7:** Chạy `python3 -m labkit` cho tới khi báo `Sẵn sàng nộp`, đảm bảo đẩy đủ cả `ket-qua/so-lieu-datasheet.md` lên `main`.
- [ ] **Capstone (trước 23:59 cùng ngày):** Tổng hợp và rà soát mục `## Quản trị AI` trong `capstone/van-hanh/charter-v0.md` (chép các mục Ngày 2–6 từ fork Ngày 6 nếu chưa có), chạy `python3 -m labkit --capstone`.

### `nguyenquangtiep` (Datasheet DriverFast + Khảo sát & Shadow AI)
- [ ] **Lab A · Bước 2 & Bước 4 (20′):** Khi có `ket-qua/so-lieu-datasheet.md`, đọc số liệu thành phần nhóm, tỷ lệ duyệt, dữ liệu thiếu và viết đủ **mục 1–7** trong `ngay-07/datasheet.md` (mỗi câu 1–3 câu có dẫn số liệu, nêu rõ nhãn và ít nhất 2 mục đích không được dùng); chạy `python3 scripts/kiem_datasheet.py`.
- [ ] **Lab B · Bước 7 (10′):** Đọc 14 phản hồi trong `du-lieu/khao-sat-ai.csv`, điền `ngay-07/khao-sat-phan-loai.csv`, thêm các công cụ shadow AI vào `capstone/khung-ai/danh-muc-ai.csv` (`shadow_ai = CO`); chạy `python3 scripts/kiem_khao_sat.py` rồi push để `uscalurn` làm Bước 8.
- [ ] **Ghi chép (`ngay-07/lab-7.md`):** Viết câu 1 và câu 2.
- [ ] **Capstone (`capstone/van-hanh/charter-v0.md`):** Đóng góp nội dung về vòng đời AI, kiểm soát mới riêng cho AI và quy tắc bắt buộc datasheet trước khi huấn luyện vào mục `## Quản trị AI`.

### `NguyenQuangDao` (Biến đại diện / Thuộc tính + Risk Register)
- [ ] **Lab A · Bước 3 (8′ + rà soát):** Song song với `nguyenquangtiep`, đọc `du-lieu/mo-ta-cot.csv` và bảng Cramér's V trong `ket-qua/so-lieu-datasheet.md`, phân loại đủ 15 cột vào `ngay-07/quyet-dinh-thuoc-tinh.csv`, giải trình mọi cảnh báo `!` trong cột `ly_do`; chạy `python3 scripts/kiem_datasheet.py --bo-qua-datasheet`.
- [ ] **Lab B · Bước 9 (18′):** Lập sổ rủi ro trong `ngay-07/risk-register.csv` (≥ 8 rủi ro, bắt buộc có DriverFast `A10` dẫn số từ Lab A, ít nhất 1 hệ thống tác động CAO khác và 1 công cụ shadow; gắn mã `nhom_nist` theo `scripts/_chung.py`, `kha_nang`/`tac_dong` 1–5, `bang_chung`, `kiem_soat` cụ thể và `owner` là chức danh nghiệp vụ); chạy `python3 scripts/kiem_risk_register.py`.
- [ ] **Ghi chép (`ngay-07/lab-7.md`):** Viết câu 3, câu 4 và phần câu hỏi nhóm mang sang Ngày 8.
- [ ] **Capstone (`capstone/van-hanh/charter-v0.md`):** Đóng góp nội dung về thuộc tính nhạy cảm giữ riêng để kiểm định, tóm tắt danh mục/hệ thống ưu tiên và 4 yêu cầu kiểm được OECD vào mục `## Quản trị AI`.

---

## 3. Thứ tự bàn giao Git (tránh xung đột trên nhánh `main`)

1. **Mốc 1 (cuối Bước 1 Lab A):** `uscalurn` push `ngay-07/quyet-dinh-nguon.csv` + `ket-qua/so-lieu-datasheet.md` → `nguyenquangtiep` và `NguyenQuangDao` `git pull` để làm song song `ngay-07/datasheet.md` và `ngay-07/quyet-dinh-thuoc-tinh.csv`.
2. **Mốc 2 (cuối Bước 4 Lab A):** `nguyenquangtiep` push `ngay-07/datasheet.md` và `NguyenQuangDao` push `ngay-07/quyet-dinh-thuoc-tinh.csv` → `uscalurn` làm Bước 5 (chốt Kết luận + Y5, Y6) và kiểm `python3 -m labkit` cho Lab A.
3. **Mốc 3 (cuối Bước 7 Lab B):** `nguyenquangtiep` push `ngay-07/khao-sat-phan-loai.csv` + cập nhật shadow trong `capstone/khung-ai/danh-muc-ai.csv` → `uscalurn` pull và làm Bước 8 trên `danh-muc-ai.csv`, đồng thời `NguyenQuangDao` nháp `ngay-07/risk-register.csv` từ số liệu Lab A và danh sách shadow vừa có.
4. **Mốc 4 (2:38–2:45):** Hoàn thiện `ngay-07/lab-7.md` và `TEAM.md` → `uscalurn` chạy `python3 -m labkit` tới khi báo `Sẵn sàng nộp` rồi push bản cuối.

---

## 4. Việc cá nhân (cả 3 thành viên tự thực hiện)

- [ ] Điền mục `### @ten-github` trong phần `## INDIVIDUAL` của `TEAM.md` (ghi 1 việc cụ thể đã làm + 1 điều học được; không ghi họ tên/MSSV).
- [ ] Làm **Phiếu ra lớp** trên giấy (5 phút cuối giờ).
- [ ] Làm **bài cá nhân sau buổi** trên LMS trước buổi Ngày 8 (tối đa 400 chữ, chọn 1 hệ thống AI khác DriverFast trong danh mục của nhóm theo `docs/handouts/19-phieu-ra-lop-va-bai-ve-nha.md`).
- [ ] Mỗi thành viên tự nộp **link fork chung** của nhóm lên LMS theo `SUBMISSION.md`.

---

## 5. Lưu ý chung để không bị trừ điểm (`RULES.md` & `RUBRIC.md`)

- **Không sửa** bất kỳ file nào trong `du-lieu/`.
- **Owner** ở mọi file phải là **chức danh nghiệp vụ** (không ghi `IT`, `Data Engineering` hay tên phòng ban).
- Không dùng thuộc tính được bảo vệ (giới tính, tuổi, tình trạng hôn nhân) làm `DAC_TRUNG` đầu vào mô hình.
- Chỉ xếp `muc_rui_ro_luat = CAO` khi dẫn được mục cụ thể trong Danh mục QĐ 33/2026/QĐ-TTg; tác động nội bộ cao ghi ở `muc_tac_dong` và `risk-register.csv`.
- Mọi con số đưa vào `datasheet.md`, `risk-register.csv` và `lab-7.md` phải lấy trực tiếp từ `ket-qua/so-lieu-datasheet.md`, không ước lượng.
