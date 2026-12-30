# DÀN Ý SLIDE THUYẾT TRÌNH MINI PROJECT (6 SLIDE – 7 PHÚT)

- **Chủ đề:** Từ Dữ liệu Giao dịch đến Quyết định Bán lẻ: Khai phá Giỏ hàng (Apriori) & Phân khúc Khách hàng Đa kênh (RFM/K-Means)
- **Thời lượng chuẩn:** **7 phút 00 giây** | **Số lượng:** **6 Slide** (nằm trong khung chuẩn 5–7 slide)
- **Nguyên tắc thiết kế:** Mỗi slide tối đa 1 bảng/biểu đồ cốt lõi + 1 thông điệp kết luận đóng khung; **tuyệt đối không đưa code Python lên slide**.

---

## Slide 1: Bối cảnh Bài toán & Chuẩn hóa Dữ liệu Bán lẻ
- **Người trình bày:** **Đức Anh** | **Thời lượng:** `0:50` (0:00 – 0:50)
- **Tiêu đề thông điệp (Action Title):** *Hai nguồn dữ liệu POS và CRM độc lập đòi hỏi quy trình làm sạch riêng biệt, tuyệt đối không ghép khóa giả tạo*
- **Hình ảnh / Bảng đưa lên slide:**
  - Sơ đồ 2 luồng dữ liệu + Bảng Audit tóm tắt trước/sau làm sạch (4 dòng):
    - **Luồng 1 – Quầy POS (`Lab 1`):** `2,353` dòng thô → Loại `28` HĐ hủy (`56` dòng), `15` dòng thiếu tên, chuẩn hóa `58` chuỗi về **`20` SKU**, gộp `22` dòng trùng → **`600` giỏ hàng sạch** (giữ `102` HĐ 1 món trong mẫu số).
    - **Luồng 2 – Thành viên CRM (`Lab 2`):** `3,312` dòng thô → Khử `30` dòng trùng `OrderID`, tách `85` đơn Guest ẩn danh, loại `64` đơn hủy/trả → **`560` khách hàng sạch** (`3,133` đơn, doanh thu `1.143 tỷ VNĐ`).
- **Kết luận chốt 1 câu trên slide:** *Chất lượng đầu vào quyết định độ tin cậy của mô hình: làm sạch chuẩn xác giúp ngăn chặn sai lệch Support (Lab 1) và méo tâm cụm Monetary (Lab 2).*

---

## Slide 2: Khung 5 Bước Khai phá & 3 Câu hỏi Nghiệp vụ Trọng tâm
- **Người trình bày:** **Đức Anh** | **Thời lượng:** `0:45` (0:50 – 1:35)
- **Tiêu đề thông điệp:** *Đặt câu hỏi kinh doanh trước khi chọn tham số mô hình*
- **Hình ảnh / Sơ đồ đưa lên slide:**
  - Lưu đồ ngang 5 bước (`Chuẩn bị dữ liệu -> Đặt câu hỏi -> Khai phá -> Kiểm chứng -> Hành động HTTT`) gắn với 3 câu hỏi:
    1. **Q1 (Giỏ hàng POS):** Mua kèm món gì là liên kết thật (`Lift` cao), món gì chỉ là nhiễu do sản phẩm phổ biến? → *Apriori (`min_support = 0.04` = 24 HĐ, `min_confidence = 0.45`)*.
    2. **Q2 (Khách hàng CRM):** Phân bổ ngân sách ưu đãi ra sao giữa các nhóm khách hàng? → *RFM + `StandardScaler` + K-Means (`k = 4`)*.
    3. **Q3 (Mở rộng HTTT):** Kênh bán nào đang làm khách rời bỏ và khung giờ nào quyết định loại combo? → *Phân tích chéo Đa kênh & Ca bán hàng*.
- **Kết luận chốt 1 câu trên slide:** *Mọi tham số (`min_support = 4%`, `k = 4`) đều được chọn dựa trên cả kiểm chứng thống kê lẫn khả năng triển khai thực tế tại cửa hàng.*

---

## Slide 3: Insight 1 (Apriori) – Tách "Liên kết mua kèm thật" khỏi "Bẫy Confidence ảo"
- **Người trình bày:** **Nam** | **Thời lượng:** `1:30` (1:35 – 3:05)
- **Tiêu đề thông điệp:** *Không nhìn Confidence đơn lẻ: Các tổ hợp Bếp, Pha chế & Lẩu có Lift 3.4x – 7.0x, trong khi luật ghép với Sữa tươi chỉ là nhiễu (Lift ≈ 1.0)*
- **Biểu đồ đưa lên slide:** Biểu đồ đôi **`figures/fig2_nam_apriori_rules.png`** (Scatter phân tách vùng nhiễu `Lift < 1.2` vs vùng luật thật + Top 10 luật hành động).
  - Điểm nhấn số liệu gọi tên nhanh:
    - *Bẫy cần tránh:* `Nước rửa chén -> Sữa tươi` có `Confidence = 63.0%` nhưng **`Lift = 1.04`** (do `Sữa tươi` vốn có mặt ở `60.7%` hóa đơn).
    - *Luật hành động:* `Dầu ăn + Gạo -> Nước mắm` (**`Lift = 6.98`**, `Conf = 79%`); `Sữa đặc -> Cà phê` (**`Lift = 5.67`**, `Conf = 82%`); `Miếng rửa chén -> Nước rửa chén` (**`Lift = 5.65`**, `Conf = 87%`); `Nấm kim châm -> Thịt bò` (**`Lift = 4.23`**, `Conf = 91%`).
- **Kết luận hành động ngắn:** *Treo chéo Miếng rửa chén tại kệ Nước rửa chén, đặt Nước cốt lẩu sát tủ mát Thịt bò/Nấm và gợi ý Combo trên màn hình POS để nâng số món/giỏ từ `3.77` lên `>= 4.20`.*

---

## Slide 4: Insight 2 (RFM/K-Means) – Quy luật Tập trung Doanh thu 83/38 trên 4 Phân khúc
- **Người trình bày:** **Hải Anh** | **Thời lượng:** `1:30` (3:05 – 4:35)
- **Tiêu đề thông điệp:** *Chọn k = 4 (Silhouette = 0.6288, giảm 52.6% Inertia): 38% khách hàng VIP & Trung thành mang lại 83.2% doanh thu toàn hệ thống*
- **Biểu đồ & Bảng mini đưa lên slide:** Biểu đồ **`figures/fig4_haianh_rfm_segments.png`** (% Khách hàng vs % Doanh thu & Snake Plot Z-score) kèm 4 dòng số liệu Trung vị (Median):
  - **VIP Chủ lực (`74` KH – `13.2%`):** **`52.4%` DT** (`R = 13` ngày, `F = 15` đơn, `M = 7.95M`) → *Đặc quyền freeship & tích điểm x2, không giảm giá đại trà*.
  - **Trung thành Tiềm năng (`139` KH – `24.8%`):** **`30.9%` DT** (`R = 40` ngày, `F = 8` đơn, `M = 2.50M`) → *Voucher bậc thang đơn `>= 450k` để Upsell lên VIP*.
  - **Khách mới & Mua thưa (`207` KH – `37.0%`):** `11.0%` DT (`R = 45` ngày, `F = 3` đơn, `M = 494k`) → *Thẻ tích tem 3 đơn/45 ngày khóa thói quen mua lại*.
  - **Ngủ đông (`140` KH – `25.0%`):** `5.8%` DT (`R = 268` ngày, `F = 2` đơn, `M = 482k`) → *Giới hạn 1 luồng ZNS/Email tự động giá rẻ, cắt chi phí quảng cáo*.
- **Kết luận hành động ngắn:** *Tái phân bổ ngân sách CRM từ diện rộng sang tập trung giữ 100% nhóm VIP và chuyển hóa nhóm Khách mới trước mốc 90 ngày.*

---

## Slide 5: Insight 3 (Mở rộng HTTT) – Lỗ hổng Giữ chân Kênh Website & Nhịp Ca Bán hàng
- **Người trình bày:** **Đức** | **Thời lượng:** `1:15` (4:35 – 5:50)
- **Tiêu đề thông điệp:** *Website chiếm 58.6% lượng khách Ngủ đông (Recency 177 ngày), trong khi Mobile App nắm giữ 68.9% khách VIP (Recency 30 ngày)*
- **Biểu đồ đưa lên slide:** Biểu đồ đôi **`figures/fig5_duc_extended_insights.png`** (Stacked Bar Kênh chủ đạo theo Cụm RFM + Đảo chiều Combo Sáng/Tối tại POS).
  - Điểm nhấn số liệu:
    - `52.2%` khách kênh Website rơi vào Ngủ đông + thất thoát định danh `85` đơn Guest (`20.35 triệu VNĐ`); chi tiêu TB trên App (`3.25M`) gấp **`3.17 lần`** Website (`1.03M`).
    - Tại quầy POS: Ca Sáng bùng nổ `Bánh mì + Phô mai` (**`32.6%`**), Ca Tối đảo chiều sang `Thịt bò + Nước cốt lẩu` (**`26.8%`**, kéo giỏ hàng TB lên `223k`).
- **Kết luận hành động ngắn:** *Nhúng OTP định danh Guest trên Web + tặng voucher 30k chuyển đổi Web-to-App; luân chuyển kệ đầu dãy tại cửa hàng theo 2 khung giờ Sáng (6h–10h) và Tối (16h–21h).*

---

## Slide 6: Khung Quyết định Hệ thống Thông tin, Giới hạn & KPI Thực thi
- **Người trình bày:** **Đức** | **Thời lượng:** `1:10` (5:50 – 7:00)
- **Tiêu đề thông điệp:** *Chuyển hóa kết quả khai phá thành quyết định vận hành có chủ sở hữu và KPI đo lường rõ ràng*
- **Bảng đưa lên slide:** Ma trận Hành động & KPI (3 dòng gọn + Hộp lưu ý giới hạn):

| Bộ phận sử dụng | Quyết định được hỗ trợ | Hành động trọng tâm | KPI theo dõi mục tiêu |
| :--- | :--- | :--- | :--- |
| **Cửa hàng trưởng / Ngành hàng** | Trưng bày kệ chéo & Combo theo ca | Kệ phụ Nước lẩu cạnh Thịt bò/Nấm; đảo quầy Sáng/Tối | `Attach Rate %`, `UPT` (`3.77` → `4.20`), `AOV` ca tối |
| **Phòng CRM / Marketing** | Phân bổ ngân sách ưu đãi 4 cụm | Đặc quyền VIP; Voucher `>= 450k` cụm Trung thành; Thẻ tích 3 đơn cụm Mới | `VIP Retention >= 95%`, `% Nâng hạng VIP`, `CRM ROI` |
| **Product Owner / HTTT** | Khắc phục rò rỉ khách kênh Web | Xác thực SĐT OTP ở Checkout Web; Voucher 30k tải Mobile App | `% Web-to-App`, `Đơn Guest < 1%`, `Churn Web < 35%` |

- **Lưu ý giới hạn minh bạch (1 dòng chân trang):** *Dữ liệu POS và CRM hiện chưa thông khóa định danh; bước nâng cấp tiếp theo của HTTT là tích hợp tích điểm SĐT ngay tại quầy POS để hợp nhất phân tích Giỏ hàng × Phân khúc RFM.*
