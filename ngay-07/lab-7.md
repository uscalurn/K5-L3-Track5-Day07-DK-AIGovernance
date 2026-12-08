# Lab 7: ghi chép của nhóm

**Nhóm:** …   **Thành viên có mặt:** …

## Ba câu hỏi
1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt? …
2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào? …
3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời. …
4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được? …

## Câu hỏi nhóm mang sang Ngày 8
- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không? …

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
