# BÁO CÁO MINI PROJECT GIỮA KỲ: KHAI PHÁ DỮ LIỆU BÁN LẺ HỖ TRỢ RA QUYẾT ĐỊNH KINH DOANH

- **Học phần:** Khai phá dữ liệu (`FIT-DNU CONQUER - K18` | Định hướng Hệ thống thông tin – *Business Insights*)
- **Nhóm thực hiện:** **Đức Anh**, **Nam**, **Hải Anh**, **Đức**
- **Notebook phân tích chạy thực tế:** [`mini_project_analysis.ipynb`](./mini_project_analysis.ipynb)

---

## 1. Mô tả dữ liệu & Kiểm toán chất lượng dữ liệu (Phụ trách: Đức Anh)

> **Lưu ý nguồn dữ liệu:** Hai bộ dữ liệu sử dụng trong dự án là dữ liệu giả lập bán lẻ kế thừa từ học liệu thực hành **Lab 1 (Apriori)** và **Lab 2 (RFM/K-Means)** nhằm minh họa trọn vẹn quy trình 5 bước Khai phá dữ liệu hướng Hệ thống thông tin. Toàn bộ con số dưới đây được trích xuất trực tiếp từ kết quả chạy [`mini_project_analysis.ipynb`](./mini_project_analysis.ipynb) (`Cell 2` – `Cell 5`).

### 1.1. Nguồn, phạm vi và đơn vị phân tích
| Tiêu chí | Dữ liệu Lab 1 (Giỏ hàng quầy POS) | Dữ liệu Lab 2 (Đơn hàng thành viên CRM) |
| :--- | :--- | :--- |
| **File nguồn** | `lab1_apriori/retail_transactions_lab1.csv` | `lab2_rfm_kmeans/customer_orders_lab2.csv` |
| **Phạm vi thời gian** | Quý 4/2025 (`2025-10-01` → `2025-12-31`, 3 cơ sở) | Cả năm 2025 (`2025-01-01` → `2025-12-31`, mốc chụp `2026-01-01`) |
| **Quy mô dữ liệu thô** | `2,353` dòng chi tiết trên `628` mã hóa đơn | `3,312` dòng lịch sử đơn hàng đa kênh (`Mobile App`, `In-Store Member`, `Website`) |
| **Khóa định danh** | `InvoiceNo` (VD: `INV-10001`), **không có** `CustomerID` | `OrderID` (VD: `ORD-20001`) & `CustomerID` (`CUS-1001`), **không có** chi tiết SKU |
| **Đơn vị phân tích chuẩn** | **Hóa đơn / Giỏ hàng (`InvoiceNo`)**: **`600` giỏ hàng sạch** (`20` SKU) | **Khách hàng thành viên (`CustomerID`)**: **`560` khách hàng sạch** (`3,133` đơn) |

- **Quyết định về tính tương thích dữ liệu (`Cell 2`):** Phép kiểm tra giao thoa mã giao dịch giữa `InvoiceNo` (Lab 1) và `OrderID` (Lab 2) trả về **`0` bản ghi trùng khớp**. Lab 1 là dữ liệu quầy POS ẩn danh, trong khi Lab 2 là dữ liệu định danh CRM cấp đơn hàng. Nhóm **thực hiện 2 luồng phân tích độc lập, tuyệt đối không ghép khóa giả tạo**.

### 1.2. Các vấn đề chất lượng dữ liệu đã phát hiện và xử lý
1. **Trên bộ dữ liệu Lab 1 (`Cell 3`):**
   - **Hóa đơn hủy / trả hàng:** Loại bỏ `56` dòng thuộc `28` hóa đơn hủy có mã bắt đầu bằng `'C'`, `Status = Cancelled` và `Quantity = -1`.
   - **Thiếu tên mặt hàng:** Loại bỏ `15` dòng bị `NaN` ở cột `ItemName` (lỗi quét mã vạch).
   - **Không đồng nhất chuỗi văn bản:** Chuẩn hóa khoảng trắng thừa và chữ hoa/thường, gom `58` biến thể chuỗi thô về đúng **`20` mã sản phẩm (SKU) chuẩn**.
   - **Trùng lặp dòng SKU trong cùng hóa đơn:** Gộp `22` dòng quét lặp cùng mặt hàng trên một hóa đơn, thu được `2,260` dòng hợp lệ thuộc **`600` hóa đơn** (trung bình `3.77` mặt hàng/giỏ, trung vị `3.0`).
   - **Quy tắc giữ hóa đơn 1 mặt hàng:** Có `102/600` hóa đơn (`17.00%`) khách chỉ mua 1 mặt hàng. Nhóm **giữ nguyên trong mẫu số $N = 600$** để phản ánh đúng xác suất xuất hiện thực tế tại quầy, tránh thổi phồng `Support` giả tạo.
2. **Trên bộ dữ liệu Lab 2 (`Cell 4`):**
   - **Trùng lặp bản ghi hệ thống:** Khử `30` dòng bị ghi lặp cùng mã `OrderID`.
   - **Đơn hàng vãng lai thiếu định danh:** Tách riêng `85` đơn hàng Guest trên Website bị khuyết `CustomerID` (tổng giá trị `20,347,000 VNĐ`) khỏi bảng RFM định danh, đồng thời lưu vết để phân tích lỗ hổng hệ thống ở Phần 4.
   - **Đơn hủy / hoàn trả:** Loại bỏ `64` đơn `Cancelled` / `Returned` có `OrderAmount <= 0`, giữ lại **`3,133` đơn hoàn tất** của **`560` khách hàng** (tổng doanh thu **`1,142,555,000 VNĐ`**).

![Tổng quan dữ liệu sau tiền xử lý](./figures/fig1_ducanh_data_overview.png)

---

## 2. Câu hỏi khai phá & Lý do chọn phương pháp / tham số

Trước khi chạy mô hình, nhóm xác lập **3 câu hỏi khai phá nghiệp vụ** gắn với lý do chọn thuật toán và tham số kiểm soát:

1. **Câu hỏi 1 (Tối ưu giỏ hàng tại quầy POS – Lab 1):** *Những tổ hợp sản phẩm nào có mối liên kết mua kèm thực chất để bố trí kệ chéo và đóng gói combo, đồng thời làm sao tránh bẫy ghép nhầm các mặt hàng chỉ vì chúng xuất hiện phổ biến?*
   - **Phương pháp & Tham số (`Cell 6`):** Sử dụng thuật toán **Apriori (`mlxtend`)**. Qua bảng khảo sát độ nhạy `min_support` trên lưới `{0.03, 0.04, 0.05, 0.08}`, nhóm chọn **`min_support = 0.04`** (tương đương tối thiểu **`24/600` hóa đơn** – đủ lớn để loại nhiễu ngẫu nhiên nhưng vẫn giữ được các combo bữa ăn 3 món; sinh ra `100` tập phổ biến) và **`min_confidence = 0.45`** (`228` luật), sau đó dùng **`Lift >= 3.0`** kết hợp **`Support Count >= 30`** để chọn luật hành động.
2. **Câu hỏi 2 (Phân khúc khách hàng thành viên – Lab 2):** *Tập 560 khách hàng thành viên hiện phân hóa thành bao nhiêu nhóm giá trị – hành vi RFM có quy mô đủ lớn để thiết kế chính sách giữ chân và phân bổ ngân sách ưu đãi riêng biệt?*
   - **Phương pháp & Tham số (`Cell 9` – `Cell 11`):** Kết hợp mô hình **RFM** với **`StandardScaler`** và **`KMeans(n_clusters=4, random_state=42, n_init=10)`** của `scikit-learn`.
   - **Lý do bắt buộc chuẩn hóa (`Cell 9`):** Trước chuẩn hóa, `Monetary` ($\sigma = 2,584,047$ VNĐ) chiếm **xấp xỉ `100.0%`** tổng phương sai khoảng cách Euclid so với `Recency` ($\sigma = 104.45$ ngày) và `Frequency` ($\sigma = 4.57$ đơn). Sau `StandardScaler`, 3 chiều đóng góp cân bằng đúng **`33.33%`** mỗi chiều.
   - **Lý do chọn `k = 4` (`Cell 9`, `Cell 10`):** Khảo sát `k = 2..6` cho thấy `k = 3` đạt `Silhouette = 0.6318` nhưng gộp chung `345` khách hàng (cả khách trung thành lẫn khách mới) vào 1 cụm. Tại **`k = 4`**, `Inertia` giảm mạnh **`52.6%`** (từ `298.76` xuống `141.52` – đúng điểm gãy khuỷu tay Elbow), `Silhouette = 0.6288` gần như ngang đỉnh (chỉ chênh `0.0030`), đồng thời chia tập khách hàng thành 4 cụm có quy mô cân đối (`74`, `139`, `207`, `140` KH) với hành động CRM tách biệt hoàn toàn.
3. **Câu hỏi 3 (Mở rộng góc nhìn HTTT – Đa kênh & Ngữ cảnh thời gian):** *Kênh mua sắm chủ đạo (`Mobile App`, `In-Store Member`, `Website`) ảnh hưởng thế nào đến nguy cơ rơi vào cụm Ngủ đông, và các luật mua kèm tại POS có thay đổi theo Ca bán hàng (`Sáng`, `Chiều`, `Tối`) hay không?*
   - **Phương pháp:** Phân tích bảng chéo đa chiều (*Cross-tabulation* giữa Phân khúc RFM × `PrimaryChannel`) trên Lab 2 và phân tách độ hỗ trợ giỏ hàng theo ngữ cảnh ca bán (`Shift`) trên Lab 1 (`Cell 13` – `Cell 15`).

---

## 3. Ba Insight trọng tâm từ kết quả khai phá

### INSIGHT 1 (Từ Lab 1 – Apriori | Phụ trách: Nam): Khách hàng mua sắm theo "tổ hợp nhiệm vụ bữa ăn & gia dụng đôi" với Lift cao gấp 3.4–7.0 lần ngẫu nhiên, trái ngược hẳn với nhóm luật "Confidence cao giả tạo" xoay quanh Sữa tươi

1. **Phát hiện gì?**
   Hành vi mua kèm thực chất tại cửa hàng tập trung vào các tổ hợp giải quyết trọn vẹn một nhu cầu sử dụng: **Bếp gia đình** (`Dầu ăn + Gạo -> Nước mắm`), **Pha chế sáng** (`Sữa đặc -> Cà phê hòa tan`), **Vệ sinh bếp** (`Miếng rửa chén -> Nước rửa chén`), **Nấu lẩu** (`Nước cốt lẩu + Thịt bò -> Nấm kim châm`) và **Bữa sáng nhanh** (`Phô mai lát -> Bánh mì sandwich`). Ngược lại, mọi luật ghép mặt hàng gia dụng/ăn vặt với `Sữa tươi tiệt trùng` tuy có `Confidence` tới `58.6% – 63.8%` nhưng thực chất độc lập thống kê (`Lift ≈ 0.97 – 1.05`).
2. **Bằng chứng / số liệu ở đâu?** (`Cell 7`, `Cell 8` – Bảng 2.1 & Bảng 2.2)
   - Luật liên kết thực chất: `{Dầu ăn 1L + Gạo thơm 5kg} -> {Nước mắm truyền thống}` (`34` HĐ, `Support = 5.67%`, `Confidence = 79.07%`, **`Lift = 6.98`**); `{Sữa đặc có đường} -> {Cà phê hòa tan}` (`60` HĐ, `Support = 10.00%`, `Confidence = 82.19%`, **`Lift = 5.67`**); `{Miếng rửa chén} -> {Nước rửa chén}` (`58` HĐ, `Confidence = 86.57%`, **`Lift = 5.65`**); `{Nấm kim châm} -> {Thịt bò ba chỉ}` (`101` HĐ, `Support = 16.83%`, `Confidence = 90.99%`, **`Lift = 4.23`**); `{Phô mai lát} -> {Bánh mì sandwich}` (`112` HĐ, `Support = 18.67%`, `Confidence = 90.32%`, **`Lift = 3.39`**).
   - Bằng chứng bẫy Confidence ảo: `Sữa tươi tiệt trùng` có tần suất nền `60.67%` (`364/600` HĐ), khiến `{Nước rửa chén} -> {Sữa tươi tiệt trùng}` đạt `Confidence = 63.04%` (`58` HĐ) nhưng **`Lift = 1.039`**; `{Snack khoai tây} -> {Sữa tươi tiệt trùng}` đạt `Confidence = 58.62%` (`68` HĐ) nhưng **`Lift = 0.966 < 1`**.
3. **Vì sao đáng quan tâm?**
   Giúp bộ phận trưng bày tránh sai lầm tốn kém khi xếp hàng theo cảm tính hoặc chỉ nhìn `Confidence`, đồng thời khai thác đúng các cặp sản phẩm bổ trợ có xác suất mua kèm `78% – 91%` để tăng số món trên mỗi hóa đơn (UPT hiện tại là `3.77` SKU/giỏ) mà không cần giảm giá sâu.
4. **Hành động đề xuất (kèm đối tượng sử dụng & KPI theo dõi):**
   - *Đối tượng sử dụng:* **Cửa hàng trưởng & Trưởng ngành hàng (Merchandising)**.
   - *Hành động:* (a) Treo dải `Miếng rửa chén` (biên lợi nhuận cao) ngay tại kệ `Nước rửa chén`; (b) Đặt kệ phụ `Nước cốt lẩu` sát tủ mát `Thịt bò ba chỉ & Nấm kim châm`; (c) Triển khai *Combo Pha chế sáng* (`Cà phê + Sữa đặc`) và *Combo Bữa sáng nhanh* (`Bánh mì + Phô mai + Trứng`) giảm `5%` trên món phụ kiện thứ 3, kèm gợi ý nhắc thu ngân trên màn hình POS.
   - *KPI theo dõi:* **Tỷ lệ mua đính kèm (Attach Rate %)** của các cặp mục tiêu, **Số mặt hàng trung bình/hóa đơn (UPT)** (mục tiêu tăng từ `3.77` lên `>= 4.20`), và **Giá trị giỏ hàng trung bình (AOV)**.
5. **Điều kiện khiến kết luận có thể không còn đúng:**
   Khi cửa hàng chạy chương trình xả kho/khuyến mãi sâu cho một cặp sản phẩm cụ thể làm bóp méo hành vi mua tự nhiên, khi bước sang mùa hè nắng nóng (nhu cầu nấu lẩu giảm mạnh), hoặc khi mặt hàng chủ lực bị đứt gãy tồn kho trên kệ (out-of-stock).

![Phân tích luật kết hợp Apriori](./figures/fig2_nam_apriori_rules.png)

---

### INSIGHT 2 (Từ Lab 2 – RFM/K-Means | Phụ trách: Hải Anh): Quy luật tập trung giá trị 83/38 — 38.04% khách hàng nhóm VIP & Trung thành tạo ra tới 83.21% tổng doanh thu, trong khi 36.96% khách Mới/Mua thưa đang ở ngưỡng quyết định trước khi trượt sang Ngủ đông

1. **Phát hiện gì?**
   Doanh thu khách hàng thành viên phân bố bất đối xứng rất mạnh (Pareto): hai cụm đầu bảng (`VIP Chủ lực` và `Trung thành Tiềm năng`) chỉ chiếm **`38.04%` lượng khách hàng nhưng đóng góp `83.21%` tổng doanh thu**. Đặc biệt, cụm đông nhất là `Khách mới & Mua thưa` (`36.96%` KH) vẫn còn tương tác gần đây (`Recency` trung vị `45` ngày) nhưng mới mua `2–3` đơn nhỏ — nếu không kích hoạt mua lặp lại kịp thời sẽ rơi xuống cụm `Ngủ đông` (`25.00%` KH, `Recency` trung vị `268` ngày, chỉ tạo ra `5.82%` doanh thu).
2. **Bằng chứng / số liệu ở đâu?** (`Cell 11`, `Cell 12` – Bảng 3.1, tổng doanh thu `1,142,555,000 VNĐ` trên `560` KH)

| Phân khúc (k = 4) | Số KH (% KH) | % Doanh thu | Recency TB / TV (ngày) | Frequency TB / TV (đơn) | Monetary TB / TV (VNĐ) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. VIP Chủ lực (Champions)** | `74` (`13.21%`) | **`52.36%`** | `13.14` / `13.0` | `14.92` / `15.0` | `8,083,595` / `7,948,000` |
| **2. Trung thành Tiềm năng** | `139` (`24.82%`) | **`30.85%`** | `38.45` / `40.0` | `8.06` / `8.0` | `2,535,863` / `2,499,000` |
| **3. Khách mới & Mua thưa** | `207` (`36.96%`) | `10.97%` | `42.86` / `45.0` | `2.73` / `3.0` | `605,604` / `494,000` |
| **4. Ngủ đông / Rời bỏ** | `140` (`25.00%`) | `5.82%` | `266.89` / `268.0` | `2.44` / `2.0` | `475,171` / `482,000` |

3. **Vì sao đáng quan tâm?**
   Nếu cào bằng một mức mã giảm giá cho toàn bộ 560 khách hàng, doanh nghiệp vừa **lãng phí biên lợi nhuận** ở nhóm `VIP` (nhóm vốn mua đều 15 đơn/năm không cần giảm giá đại trà), vừa **đốt ngân sách vô ích** vào nhóm `Ngủ đông` đã ngừng mua 9 tháng, trong khi bỏ lỡ cơ hội nâng hạng `139` khách `Trung thành` và giữ chân `207` khách `Mới & Mua thưa`.
4. **Hành động đề xuất (kèm đối tượng sử dụng & KPI theo dõi):**
   - *Đối tượng sử dụng:* **Trưởng phòng CRM & Chuyên viên Marketing Giữ chân**.
   - *Hành động theo phân khúc:*
     - **VIP Chủ lực (`74` KH):** Chăm sóc bằng *đặc quyền phi giảm giá* (freeship ưu tiên đơn từ `300k`, nhân đôi tích điểm dịp lễ/sinh nhật, cảnh báo CSKH gọi chăm sóc nếu `Recency > 30` ngày).
     - **Trung thành Tiềm năng (`139` KH):** Upsell nâng giỏ hàng từ `~315k/đơn` lên `450k/đơn` bằng voucher bậc thang *"Giảm 40.000đ cho đơn từ 450.000đ"*.
     - **Khách mới & Mua thưa (`207` KH):** Chương trình *Thẻ tích tem 45 ngày* (*"Hoàn thành 3 đơn từ 200.000đ trong 45 ngày nhận thưởng 50.000đ"*) để khóa thói quen mua lặp lại.
     - **Ngủ đông (`140` KH):** Giới hạn tối đa 1 luồng tin nhắn Zalo ZNS/Email tự động chi phí thấp (ưu đãi `35.000đ` cho đơn từ `250.000đ` trong 7 ngày); nếu không phản hồi thì dừng chi quảng cáo.
   - *KPI theo dõi:* **Tỷ lệ giữ chân khách VIP (`>= 95%`)**, **Tỷ lệ nâng hạng từ Trung thành lên VIP (`%`)**, **Tỷ lệ mua lại đơn thứ 3–4 của cụm Khách mới (`%`)**, và **ROI chi phí khuyến mãi CRM**.
5. **Điều kiện khiến kết luận có thể không còn đúng:**
   Khi khách hàng thay đổi số điện thoại tạo tài khoản thành viên mới (làm khách VIP cũ bị ghi nhận nhầm thành một khách Ngủ đông + một khách Mới), hoặc với các ngành hàng chu kỳ mua dài tự nhiên (điện máy, nội thất) mà `Recency = 260` ngày chưa phải là rời bỏ.

![Khảo sát Elbow & Silhouette](./figures/fig3_haianh_elbow_silhouette.png)
![Hồ sơ 4 phân khúc khách hàng RFM](./figures/fig4_haianh_rfm_segments.png)

---

### INSIGHT 3 (Mở rộng HTTT Đa kênh & Thời điểm | Phụ trách: Đức): Kênh Website đang là "điểm rò rỉ khách hàng lớn nhất" (chiếm 58.57% nhóm Ngủ đông & thất thoát 85 đơn Guest), trái ngược với khả năng khóa chân vượt trội của Mobile App

1. **Phát hiện gì?**
   Khi kết nối kết quả phân cụm RFM với chiều **Kênh mua sắm chủ đạo (`PrimaryChannel`)**, nhóm phát hiện sự phân cực rất mạnh về hiệu quả giữ chân: **`Mobile App` là động cơ tạo khách hàng VIP**, trong khi **`Website` là nguồn phát sinh khách hàng Ngủ đông lớn nhất** và còn gây thất thoát dữ liệu định danh qua luồng mua hàng không đăng nhập (Guest Checkout). Bên cạnh đó, trên dữ liệu POS Lab 1, nhu cầu giỏ hàng đảo chiều rõ rệt giữa **Ca Sáng** (bữa sáng nhanh) và **Ca Tối** (nấu lẩu gia đình, giá trị giỏ hàng cao nhất ngày).
2. **Bằng chứng / số liệu ở đâu?** (`Cell 13`, `Cell 14`, `Cell 15` – Bảng 4.1A, 4.1B & 4.2)
   - **Phân hóa theo Kênh (Lab 2):** Trong cụm `VIP Chủ lực`, **`68.92%`** khách dùng `Mobile App` (chỉ `9.46%` dùng `Website`). Ngược lại, trong cụm `Ngủ đông`, tới **`58.57%`** là khách kênh `Website` (chỉ `12.14%` từ `Mobile App`). Tính trên toàn bộ `157` khách có kênh chính là `Website`, tỷ lệ rơi vào trạng thái Ngủ đông lên tới **`52.23%`** với `Recency` trung vị **`177.0` ngày** (cao gấp **`5.9` lần** `Mobile App` là `30.0` ngày), còn chi tiêu trung bình năm chỉ đạt `1,027,433 VNĐ` (bằng **`1/3.17`** mức `3,254,388 VNĐ` của `Mobile App`). Ngoài ra, `85/85` đơn thiếu `CustomerID` (`20,347,000 VNĐ`) đều nằm trên `Website`.
   - **Đảo chiều theo Ca bán (Lab 1):** Cặp `{Bánh mì sandwich + Phô mai lát}` đạt Support **`32.62%`** ở Ca Sáng (`233` HĐ) nhưng giảm còn **`8.76%`** ở Ca Tối (`194` HĐ). Ngược lại, `{Thịt bò ba chỉ + Nước cốt lẩu}` tăng vọt từ **`6.87%`** (Ca Sáng) lên **`26.80%`** (Ca Tối – gấp `3.90` lần), kéo AOV Ca Tối lên **`223,273 VNĐ`** (cao hơn Ca Sáng `187,979 VNĐ` và Ca Chiều `181,913 VNĐ`).
3. **Vì sao đáng quan tâm?**
   Chỉ ra đúng **nguyên nhân gốc rễ về mặt Hệ thống thông tin**: khách mua qua Website chỉ mua 1–2 lần theo quảng cáo/tìm kiếm rồi quên thương hiệu vì thiếu thông báo đẩy (Push Notification) và ví tích điểm tiện lợi như Mobile App; đồng thời cửa hàng vật lý nếu trưng bày một kiểu kệ cố định cả ngày sẽ bỏ lỡ nhịp cầu cao điểm theo ca.
4. **Hành động đề xuất (kèm đối tượng sử dụng & KPI theo dõi):**
   - *Đối tượng sử dụng:* **Quản trị sản phẩm số (Product Owner), Bộ phận HTTT & Quản lý vận hành cửa hàng**.
   - *Hành động:* (a) Nâng cấp trang Checkout trên Website: tích hợp xác thực OTP số điện thoại 1 chạm để xóa bỏ đơn Guest ẩn danh; (b) Nhúng ưu đãi **Web-to-App** ngay sau đơn Web đầu tiên (*"Cài Mobile App nhận ngay voucher 30.000đ cho đơn thứ 2"*); (c) Tại cửa hàng POS, luân chuyển bảng giá/rổ trưng bày đầu kệ (end-cap) theo ca: `6h–10h` ưu tiên *Combo Bữa sáng*, `16h–21h` ưu tiên *Combo Lẩu tối*.
   - *KPI theo dõi:* **Tỷ lệ chuyển đổi khách từ Web sang cài Mobile App (`%`)**, **Tỷ lệ đơn Guest không định danh (mục tiêu `< 1%`)**, **Tỷ lệ khách kênh Web rơi vào Ngủ đông (giảm từ `52.23%` xuống `< 35%`)**, và **Doanh thu theo ca tại POS**.
5. **Điều kiện khiến kết luận có thể không còn đúng:**
   Mối quan hệ giữa Mobile App và nhóm VIP có một phần **thiên lệch tự lựa chọn (self-selection bias)** — khách vốn có nhu cầu mua thường xuyên sẽ chủ động cài App nhiều hơn; do đó nếu ép cài App bằng trải nghiệm phiền hà ở bước thanh toán Web có thể làm tăng tỷ lệ bỏ giỏ hàng (Cart Abandonment Rate).

![Phân tích mở rộng Đa kênh & Ca bán hàng](./figures/fig5_duc_extended_insights.png)

---

## 4. Phân tích kết quả không như kỳ vọng & Giới hạn đáng chú ý

1. **Kết quả trái kỳ vọng 1 – Luật có Confidence trên 60% nhưng không có giá trị bán kèm (`Cell 7`):**
   Ban đầu nhóm giả định ngưỡng `Confidence >= 60%` là đủ tin cậy để ghép sản phẩm. Tuy nhiên kết quả thực nghiệm cho thấy `{Miếng rửa chén + Nước rửa chén} -> {Sữa tươi tiệt trùng}` có `Confidence = 63.79%` nhưng `Lift = 1.052`, thậm chí `{Snack khoai tây} -> {Sữa tươi tiệt trùng}` có `Confidence = 58.62%` nhưng `Lift = 0.966 < 1` (mua Snack còn hơi giảm xác suất mua Sữa tươi so với mức nền `60.67%`). Bài học rút ra là **bắt buộc kiểm chứng `Lift` đối chiếu với `Base Support` của vế phải**, và Apriori toàn cục cũng làm "pha loãng" các luật theo ca bán hàng nếu không tách lát thời gian.
2. **Kết quả trái kỳ vọng 2 & Giới hạn hệ thống – Nghịch lý Silhouette tại `k = 3` và Đứt gãy dữ liệu POS–CRM (`Cell 2`, `Cell 9`):**
   Chỉ số `Silhouette` đạt đỉnh toán học ở `k = 3` (`0.6318`) thay vì `k = 4` (`0.6288`), cho thấy chỉ số hình học ưu tiên việc gộp cụm lớn (`345` KH) hơn là tách bạch nhu cầu nghiệp vụ CRM. Ngoài ra, hạn chế lớn nhất về kiến trúc dữ liệu hiện tại là **hệ thống POS (Lab 1) và CRM (Lab 2) chưa liên thông khóa khách hàng – mặt hàng**, và bộ dữ liệu Lab là dữ liệu giả lập quy mô vừa (`600` giỏ hàng POS trong 3 tháng; `560` khách hàng CRM trong 1 năm) nên cần kiểm thử A/B thực địa trước khi nhân rộng toàn chuỗi.

---

## 5. Bảng phân công nhiệm vụ 4 thành viên

| Thành viên | Tài khoản GitHub | Vai trò chính | Vị trí trong Notebook | Sản phẩm bàn giao & Kiểm tra chéo |
| :--- | :--- | :--- | :--- | :--- |
| **Đức Anh** | [`@danhhh24`](https://github.com/danhhh24) | Dữ liệu & Tiền xử lý | `Cell 1` → `Cell 5` (Phần 1) | Kiểm tra schema & tính độc lập Lab 1 – Lab 2; làm sạch `600` giỏ hàng POS & tổng hợp bảng RFM `560` KH; vẽ `fig1`; viết Mục 1 `REPORT.md`. |
| **Nam** | [`@DangTrinhHaiNam`](https://github.com/DangTrinhHaiNam) | Khai phá Giỏ hàng (Lab 1 – Apriori) | `Cell 6` → `Cell 8` (Phần 2) | Khảo sát độ nhạy `min_support`; lọc 10 luật tiêu biểu đối chiếu 6 luật bẫy Confidence ảo; vẽ `fig2`; đề xuất bán kèm & viết Insight 1. |
| **Hải Anh** | [`@lha63029-cmyk`](https://github.com/lha63029-cmyk) | Phân khúc Khách hàng (Lab 2 – RFM/K-Means) | `Cell 9` → `Cell 12` (Phần 3) | Chứng minh vai trò `StandardScaler`; khảo sát `k = 2..6` (`Elbow` + `Silhouette` + quy mô cụm); lập bảng Mean/Median RFM gốc; vẽ `fig3`, `fig4`; mô tả Persona & viết Insight 2. |
| **Đức** | [`@Vduc107`](https://github.com/Vduc107) | Insight mở rộng & Tổng hợp HTTT | `Cell 13` → `Cell 16` (Phần 4) | Phân tích chéo RFM × Kênh mua & Giỏ hàng × Ca bán; vẽ `fig5`; viết Insight 3, mục Giới hạn/Kết quả trái kỳ vọng, Ma trận Quyết định – KPI, đồng bộ `SLIDE_OUTLINE.md` & `QA_PREP.md`. |

---

## 6. Ghi chú sử dụng AI hỗ trợ & Quy trình nhóm tự kiểm chứng

### 6.1. Phạm vi có sử dụng AI hỗ trợ
- Hỗ trợ gợi ý cú pháp trình bày biểu đồ kết hợp 2 trục (`Elbow` + `Silhouette`), biểu đồ `Snake Plot` và căn chỉnh bố cục bảng Markdown cho GitHub/Notion.
- Hỗ trợ rà soát cấu trúc lập luận 5 ý cho mỗi Insight và tổng hợp danh sách câu hỏi phản biện giả định trong `QA_PREP.md`.

### 6.2. Cách nhóm tự kiểm chứng độc lập (Verification Checklist)
1. **Kiểm chứng khả năng tái lập code (Reproducibility):** Chạy lại toàn bộ `mini_project_analysis.ipynb` từ đầu (*Restart Kernel & Run All*) đảm bảo 16/16 cell code chạy sạch không lỗi, cố định `random_state = 42` để kết quả phân cụm bất biến.
2. **Kiểm chứng công thức toán học thủ công:**
   - Kiểm tra ngẫu nhiên luật `{Sữa đặc có đường} -> {Cà phê hòa tan}` trên ma trận `basket_matrix`: số hóa đơn có cả hai = `60/600` (`Support = 0.1000`), số hóa đơn có `Sữa đặc` = `73` (`Confidence = 60/73 = 0.8219`), số hóa đơn có `Cà phê` = `87/600` (`0.1450`) $\Rightarrow$ `Lift = 0.8219 / 0.1450 = 5.668` (khớp 100% bảng xuất ra ở `Cell 7`).
3. **Đối soát bảo toàn dữ liệu (Data Reconciliation):** Kiểm tra tổng số khách hàng qua 4 cụm `74 + 139 + 207 + 140 = 560 KH` (`100%`) và tổng `Monetary` 4 cụm đúng bằng `1,142,555,000 VNĐ`, khớp tuyệt đối với bảng đơn hàng sạch `3,133` đơn ở `Cell 4`.
4. **Kiểm duyệt nghiệp vụ:** Nhóm chủ động từ chối mọi phương án gán ghép mã khách hàng giả tạo giữa Lab 1 và Lab 2 khi xác nhận hai nguồn dữ liệu không có khóa ngoại chung.
