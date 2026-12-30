# CẨM NANG CHUẨN BỊ VẤN ĐÁP (Q&A PREP) CHO 4 THÀNH VIÊN

Tài liệu này tóm tắt chính xác **vị trí cell code**, **ý nghĩa tham số kỹ thuật** và **3 câu hỏi giảng viên dễ hỏi nhất kèm đáp án ngắn gọn** cho từng thành viên dựa trên số liệu thực tế trong [`mini_project_analysis.ipynb`](./mini_project_analysis.ipynb).

---

## 1. ĐỨC ANH (`@danhhh24`) — Phụ trách Phần 1: Dữ liệu & Tiền xử lý (Bước 1)

### A. Phần việc nằm ở Cell nào?
- **Markdown mở đầu & Phần 1 + các Code Cell đầu notebook:**
  - `Cell 1` (`exec=1`): Khởi tạo thư viện Python và cấu hình hiển thị tiếng Việt.
  - `Cell 2` (`exec=2`): Đọc 2 file CSV gốc, lập bảng đối chiếu cấu trúc cột (Schema) và kiểm tra mã hóa đơn trùng giữa `InvoiceNo` (Lab 1) và `OrderID` (Lab 2) → kết quả trùng = `0`.
  - `Cell 3` (`exec=3`): Làm sạch dữ liệu Lab 1 (`2,353` dòng thô → `2,260` dòng sạch trên **`600` hóa đơn**, **`20` mặt hàng chuẩn**), tạo bảng giỏ hàng `basket_matrix (600 x 20)` chuyển cho Nam.
  - `Cell 4` (`exec=4`): Làm sạch dữ liệu Lab 2 (`3,312` dòng thô → **`3,133` đơn hoàn tất**), tính bảng `rfm_df` cho **`560` khách hàng** tại mốc `snapshot_date = 2026-01-01` chuyển cho Hải Anh & Đức.
  - `Cell 5` (`exec=5`): Vẽ biểu đồ tổng quan dữ liệu sau làm sạch (`figures/fig1_ducanh_data_overview.png`).

### B. Kịch bản mở bài thuyết trình siêu ngắn cho Đức Anh (Slide 1 & 2 – khoảng 1 phút 30 giây)
> *"Chào thầy/cô và các bạn, em là Đức Anh phụ trách bước Chuẩn bị dữ liệu và mở đầu cho nhóm. Nhóm em sử dụng 2 bộ dữ liệu giả lập từ Lab 1 (quầy POS) và Lab 2 (khách hàng thành viên CRM). Qua kiểm tra schema bằng code, hai bảng không có mã hóa đơn hay mã khách hàng chung nên nhóm xử lý độc lập, tuyệt đối không ghép giả tạo. Ở Lab 1, sau khi lọc 28 hóa đơn hủy, 15 dòng thiếu tên sản phẩm, gộp 22 dòng quét trùng và chuẩn hóa 58 cách viết tên hàng về đúng 20 sản phẩm chuẩn, nhóm thu được **600 giỏ hàng sạch**. Ở Lab 2, sau khi bỏ 30 dòng trùng mã đơn, 64 đơn hủy/hoàn trả và tách 85 đơn khách mua vãng lai trên Web không có mã khách hàng, nhóm thu được **560 khách hàng thành viên** với tổng doanh thu **1.143 tỷ đồng** để chuyển sang bước khai phá 3 câu hỏi kinh doanh tiếp theo của Nam, Hải Anh và Đức."*

### C. Ý nghĩa 3 quy tắc tiền xử lý đã chọn (Rất dễ nhớ)
- **Không ghép bảng Lab 1 và Lab 2:** Lab 1 chỉ có `InvoiceNo` (`INV-...`) không có mã khách hàng; Lab 2 dùng `OrderID` (`ORD-...`) và `CustomerID` nhưng không có tên từng mặt hàng. Không chung khóa nên phải phân tích độc lập.
- **Giữ lại `102` hóa đơn chỉ mua 1 món (`17%`) trong Lab 1:** Tổng số hóa đơn thực tế tại quầy là `600`. Nếu tự ý xóa `102` hóa đơn 1 món (còn `498`), mẫu số bị nhỏ đi khiến tỷ lệ % `Support` ở phần sau bị phóng đại sai sự thật.
- **Mốc tính `Recency` = ngày cuối cùng (`2025-12-31`) + 1 ngày (`2026-01-01`):** Để khách vừa mua ngày cuối năm `31/12` được tính `Recency = 1 ngày` (số dương hợp lý thay vì bằng `0`).

### D. 3 Câu hỏi vấn đáp dễ gặp & Đáp án ngắn gọn
1. **Hỏi:** *Tại sao nhóm không nối dữ liệu giỏ hàng Lab 1 với bảng khách hàng Lab 2 để phân tích chung?*
   - **Đáp:** Ở `Cell 2` em đã chạy code kiểm tra giao thoa khóa giữa `InvoiceNo` và `OrderID`, kết quả bằng `0`. Hơn nữa Lab 1 không có `CustomerID` còn Lab 2 không lưu chi tiết mặt hàng. Nếu tự gán khóa nối hai bảng sẽ tạo ra số liệu bịa đặt, nên nhóm phân tích độc lập đúng nguyên tắc.
2. **Hỏi:** *Trong Lab 1 có 102 hóa đơn khách chỉ mua 1 mặt hàng, sao em không xóa luôn đi trước khi chạy Apriori?*
   - **Đáp:** Nếu xóa 102 hóa đơn đó thì tổng số giỏ hàng giảm từ `600` xuống `498`, làm mẫu số tính `Support` bị co nhỏ lại và thổi phồng tỷ lệ mua kèm cao hơn thực tế ngoài cửa hàng khoảng 20%. Giữ nguyên `N = 600` mới phản ánh đúng xác suất thực tế.
3. **Hỏi:** *Em đã phát hiện và xử lý những lỗi dữ liệu bẩn nào trong 2 file gốc?*
   - **Đáp:** Ở Lab 1 em xử lý 4 lỗi: bỏ `28` hóa đơn hủy (mã bắt đầu bằng chữ `'C'`, số lượng âm), bỏ `15` dòng trống tên hàng, chuẩn hóa khoảng trắng/chữ hoa-thường từ `58` biến thể về `20` tên chuẩn, và gộp `22` dòng quét trùng mã hàng. Ở Lab 2 em xử lý 3 lỗi: xóa `30` dòng log trùng `OrderID`, bỏ `64` đơn hủy/trả tiền âm, và tách riêng `85` đơn khách mua Guest thiếu `CustomerID`.

---

## 2. NAM (`@DangTrinhHaiNam`) — Phụ trách Phần 2: Luật kết hợp Apriori (Lab 1)

### A. Phần việc nằm ở Cell nào?
- **Phần 2 trong Notebook:**
  - `Cell 6` (`exec=6`): Khảo sát độ nhạy `min_support` (`0.03`, `0.04`, `0.05`, `0.08`) và chạy `apriori` + `association_rules` chính thức (`100` tập phổ biến, `228` luật).
  - `Cell 7` (`exec=7`): Tính tần suất nền của `Sữa tươi tiệt trùng` (`60.67%`), xuất **Bảng 2.1** (10 luật tiêu biểu có `Lift` từ `3.39` đến `6.98`) và **Bảng 2.2** (6 luật "bẫy Confidence cao" có `Confidence 58.6%–63.8%` nhưng `Lift ≈ 0.97–1.05`).
  - `Cell 8` (`exec=8`): Vẽ biểu đồ Scatter phân tách vùng nhiễu và Bar chart 10 luật hành động (`figures/fig2_nam_apriori_rules.png`).

### B. Ý nghĩa các tham số & chỉ số đã chọn
- **`min_support = 0.04` (tối thiểu `24/600` hóa đơn):** Tại `0.03` (`18` HĐ) số luật nhảy lên `365` chứa nhiều tổ hợp ngẫu nhiên mẫu nhỏ; tại `0.08` (`48` HĐ) chỉ còn `120` luật làm mất các combo 3 món giá trị cao như `{Dầu ăn + Gạo} -> {Nước mắm}` (`34` HĐ, `Support = 5.67%`). Mốc `0.04` là điểm cân bằng tốt nhất.
- **`min_confidence = 0.45`:** Đặt vừa phải để không bỏ sót các luật có vế phải ít phổ biến nhưng `Lift` rất cao, sau đó lọc chặt ở bước chọn luật hành động (`Confidence >= 78%`, `Lift >= 3.39`).
- **Bộ 3 chỉ số `Support` – `Confidence` – `Lift`:**
  - `Support(X -> Y) = P(X ∩ Y)`: Độ phổ biến thực tế trên toàn bộ hóa đơn (đảm bảo quy mô kinh doanh).
  - `Confidence(X -> Y) = P(Y | X)`: Xác suất khách mua thêm `Y` khi đã cầm `X`.
  - `Lift(X -> Y) = Confidence(X -> Y) / P(Y)`: Cho biết việc mua `X` làm tăng khả năng mua `Y` lên **gấp bao nhiêu lần** so với xác suất mua `Y` ngẫu nhiên (`Lift = 1`: độc lập; `Lift > 1`: tương quan thuận; `Lift < 1`: loại trừ nhẹ).

### C. 3 Câu hỏi vấn đáp dễ gặp & Đáp án ngắn gọn
1. **Hỏi:** *Tại sao luật `{Nước rửa chén} -> {Sữa tươi tiệt trùng}` có Confidence tới 63.04% (58 hóa đơn) mà em lại loại bỏ không đề xuất bán kèm?*
   - **Đáp:** Vì bản thân `Sữa tươi tiệt trùng` đã xuất hiện trong `60.67%` tổng số hóa đơn (`364/600` giỏ). Do đó `Lift = 0.6304 / 0.6067 = 1.039 ≈ 1`, nghĩa là khách mua Nước rửa chén cũng chỉ mua Sữa tươi ngang mức trung bình của mọi khách hàng khác, hai món hoàn toàn độc lập. Nếu chỉ nhìn Confidence mà xếp Sữa tươi cạnh Nước rửa chén sẽ vừa phản cảm vừa không tăng thêm doanh số.
2. **Hỏi:** *Ngược lại, nếu một luật có Lift cực cao (ví dụ Lift = 12) nhưng chỉ xuất hiện trong 3 hóa đơn thì em có chọn không?*
   - **Đáp:** Em không chọn ạ. Chỉ 3 hóa đơn trên 600 giỏ (`Support = 0.5%`) là hiện tượng trùng hợp ngẫu nhiên do cỡ mẫu nhỏ, không đủ quy mô khách hàng để tốn chi phí sắp xếp lại kệ hàng hay thiết kế chương trình khuyến mãi. Vì vậy nhóm luôn ràng buộc đồng thời `Support >= 5% (30+ HĐ)`, `Confidence >= 75%` và `Lift >= 3.0`.
3. **Hỏi:** *Từ luật `{Miếng rửa chén} -> {Nước rửa chén}` (Confidence 86.57%, Lift 5.65) và chiều ngược lại `{Nước rửa chén} -> {Miếng rửa chén}` (Confidence 63.04%, Lift 5.65), em áp dụng bán kèm chiều nào tại cửa hàng?*
   - **Đáp:** Hai chiều có cùng `Lift = 5.65`, nhưng `Nước rửa chén` là mặt hàng chủ đạo có tần suất mua cao hơn (`15.3%` HĐ so với `11.2%` của Miếng rửa chén). Khi trưng bày, ta treo dải `Miếng rửa chén` (nhỏ gọn, biên lợi nhuận cao, dễ mua ngẫu hứng) ngay trên kệ `Nước rửa chén` để kéo nhóm 37% khách mới chỉ nhặt Nước rửa chén lấy thêm Miếng rửa chén.

---

## 3. HẢI ANH (`@lha63029-cmyk`) — Phụ trách Phần 3: Phân khúc RFM & K-Means (Lab 2)

### A. Phần việc nằm ở Cell nào?
- **Phần 3 trong Notebook:**
  - `Cell 9` (`exec=9`): Chứng minh tỷ trọng phương sai trước vs sau `StandardScaler` và chạy bảng khảo sát K-Means với `k = 2, 3, 4, 5, 6` (`Inertia`, `% Giảm Inertia`, `Silhouette Score`, quy mô từng cụm).
  - `Cell 10` (`exec=10`): Vẽ biểu đồ kết hợp 2 trục `Elbow (Inertia)` và `Silhouette Score` (`figures/fig3_haianh_elbow_silhouette.png`).
  - `Cell 11` (`exec=11`): Huấn luyện `KMeans(n_clusters=4, random_state=42, n_init=10)`, ánh xạ tên 4 phân khúc và xuất **Bảng 3.1** (Số KH, % KH, % Doanh thu, `Mean` và `Median` của R, F, M **gốc**).
  - `Cell 12` (`exec=12`): Vẽ biểu đồ Pareto `% KH vs % Doanh thu` và `Snake Plot` chuẩn hóa Z-score (`figures/fig4_haianh_rfm_segments.png`).

### B. Ý nghĩa các tham số & kỹ thuật đã chọn
- **`StandardScaler` ($z = (x - \mu)/\sigma$):** Đưa cả `Recency`, `Frequency`, `Monetary` về trung bình `0` và độ lệch chuẩn `1` (mỗi biến đóng góp đúng `33.33%` phương sai). Nếu không chuẩn hóa, `Monetary` (hàng triệu VNĐ) chiếm xấp xỉ `100.0%` phương sai khoảng cách Euclid (`Cell 9`), làm hỏng hoàn toàn ý nghĩa 3 chiều RFM.
- **`n_clusters = 4`, `random_state = 42`, `n_init = 10`:** Khởi tạo tâm cụm `k-means++` mặc định với 10 lần chạy chọn `Inertia` tốt nhất và cố định hạt giống ngẫu nhiên `42` để kết quả tái lập 100%.
- **Báo cáo cả `Mean` và `Median` trên RFM gốc (`Cell 11`):** Chạy K-Means trên dữ liệu chuẩn hóa Z-score, nhưng khi diễn giải kinh doanh phải chiếu ngược về đơn vị gốc (ngày, số đơn, VNĐ) và xem cả `Median` vì `Monetary` toàn tập bị lệch phải (`skewness = 1.85`, Mean `2.04M` > Median `784k`).

### C. 3 Câu hỏi vấn đáp dễ gặp & Đáp án ngắn gọn
1. **Hỏi:** *Trong bảng `Cell 9`, `k = 3` có Silhouette Score = `0.6318` cao nhất, tại sao em lại chọn `k = 4` có Silhouette = `0.6288` thấp hơn?*
   - **Đáp:** Chênh lệch Silhouette giữa `k = 3` và `k = 4` chỉ là `0.0030` (không đáng kể về mặt thống kê), trong khi sang `k = 4` chỉ số `Inertia` giảm mạnh tới **`52.6%`** (`298.76` xuống `141.52` – đúng điểm khuỷu tay). Quan trọng nhất về mặt kinh doanh: ở `k = 3`, mô hình gộp chung `345` khách hàng vào 1 cụm, trộn lẫn nhóm `Trung thành` (chi trung vị `2.50 triệu`, 8 đơn) với nhóm `Khách mới/Mua thưa` (chi trung vị `494k`, 3 đơn). Chọn `k = 4` tách bạch được hai nhóm này để áp dụng hai mức ngân sách voucher hoàn toàn khác nhau.
2. **Hỏi:** *Nhóm VIP Chủ lực đang đóng góp tới 52.36% doanh thu, tại sao chiến lược của em lại ghi "tuyệt đối không phát mã giảm giá đại trà" cho họ?*
   - **Đáp:** Nhóm VIP (`74` KH) hiện mua trung vị `15` đơn/năm và mới quay lại cách đây `13` ngày — tức là họ đã có độ trung thành tự nhiên và mức sẵn sàng chi trả cao (`~7.95 triệu/năm`). Nếu phát voucher giảm giá trực tiếp đại trà cho họ sẽ làm giảm biên lợi nhuận trên phần doanh thu lớn nhất công ty mà không tạo thêm hành vi mới; thay vào đó giữ chân bằng đặc quyền dịch vụ (freeship nhanh, quà dùng thử, tích điểm x2) vừa bảo vệ lợi nhuận vừa tạo cảm giác được trân trọng.
3. **Hỏi:** *Tại sao khi chạy mô hình em dùng `X_scaled` (số âm, số dương quanh 0), nhưng trong Bảng 3.1 em lại thống kê trên dữ liệu RFM gốc?*
   - **Đáp:** `X_scaled` là không gian toán học Z-score để thuật toán K-Means đo khoảng cách Euclid công bằng giữa 3 biến khác đơn vị. Nhưng giám đốc kinh doanh hay nhân viên Marketing không thể ra quyết định trên con số *"Monetary = +2.34 độ lệch chuẩn"*, nên sau khi gán nhãn cụm xong, em chiếu nhãn cụm về bảng RFM gốc để báo cáo chính xác bằng **số ngày, số đơn hàng và tiền VNĐ** (kèm cả Trung vị để chống nhiễu ngoại lai).

---

## 4. ĐỨC (`@Vduc107`) — Phụ trách Phần 4: Insight mở rộng, Giới hạn & Tổng hợp HTTT

### A. Phần việc nằm ở Cell nào?
- **Phần 4 trong Notebook:**
  - `Cell 13` (`exec=13`): Xác định kênh mua sắm chủ đạo (`PrimaryChannel`) của từng khách hàng, lập **Bảng 4.1A** (cơ cấu kênh trong 4 cụm RFM), **Bảng 4.1B** (hiệu suất giữ chân theo kênh) và thống kê `85` đơn Guest ẩn danh trên Website (`20,347,000 VNĐ`).
  - `Cell 14` (`exec=14`): Tách dữ liệu POS Lab 1 theo 3 ca bán hàng (`Sáng`, `Chiều`, `Tối`), xuất **Bảng 4.2** chứng minh sự đảo chiều Support giữa combo bữa sáng và combo nấu lẩu.
  - `Cell 15` (`exec=15`): Vẽ biểu đồ đôi minh họa Insight 3 mở rộng (`figures/fig5_duc_extended_insights.png`).
  - `Cell 16` (`exec=16`): Lập **Bảng 4.3** – Ma trận tổng hợp Người sử dụng (Stakeholder) – Quyết định – Hành động – KPI theo dõi.

### B. Ý nghĩa các chiều phân tích mở rộng & chỉ số KPI
- **`PrimaryChannel` (Kênh mua sắm chủ đạo):** Kênh mà mỗi khách hàng phát sinh nhiều đơn hàng nhất trong năm, dùng để nối góc nhìn phân cụm khách hàng với kiến trúc kênh số của doanh nghiệp (`Mobile App`, `In-Store Member`, `Website`).
- **Phân tích giỏ hàng theo ngữ cảnh `Shift` (Ca bán hàng):** Khắc phục điểm mù "tĩnh" của Apriori toàn cục bằng cách đo độ hỗ trợ có điều kiện theo thời điểm mua sắm.
- **Các KPI vận hành đề xuất:**
  - `Attach Rate (%)`: Tỷ lệ hóa đơn có mua mặt hàng chính mà mua kèm thêm mặt hàng gợi ý.
  - `UPT` (*Units Per Transaction*): Số SKU trung bình trên một hóa đơn (hiện tại `3.77`).
  - `AOV` (*Average Order Value*): Giá trị trung bình mỗi giỏ hàng / đơn hàng.
  - `Web-to-App Conversion Rate (%)`: Tỷ lệ khách mua trên Website chuyển sang cài và đặt đơn tiếp theo trên Mobile App.

### C. 3 Câu hỏi vấn đáp dễ gặp & Đáp án ngắn gọn
1. **Hỏi:** *Thấy 68.92% khách VIP dùng Mobile App còn 58.57% khách Ngủ đông ở kênh Website, em kết luận "cài App giúp khách thành VIP". Liệu có bị ngụy biện nhân quả (tương quan không phải nhân quả) không?*
   - **Đáp:** Dạ rất chính xác ạ! Trong mục điều kiện giới hạn của Insight 3 em đã nêu rõ hiện tượng **thiên lệch tự lựa chọn (self-selection bias)**: khách vốn có nhu cầu mua nhiều sẽ tự muốn cài App hơn. Tuy nhiên, về mặt Hệ thống thông tin, kênh Website thực sự có lỗi thiết kế giữ chân (không có Push Notification nhắc mua lại và để lọt `85` đơn Guest không định danh SĐT), nên giải pháp khuyến khích chuyển đổi Web-to-App bằng voucher đơn thứ 2 vẫn rất hợp lý, chỉ lưu ý là **không ép cài App cưỡng bức** ngay bước thanh toán để tránh khách bỏ giỏ hàng, và cần đo kiểm bằng A/B Testing.
2. **Hỏi:** *Kết quả nào trong quá trình nhóm chạy dữ liệu làm em bất ngờ hoặc khác với suy nghĩ ban đầu nhất?*
   - **Đáp:** Có hai điểm bất ngờ lớn nhất ạ: Thứ nhất ở Lab 1, khi gộp cả ngày thì các luật có vẻ tĩnh, nhưng khi tách theo Ca bán ở `Cell 14` thì nhu cầu đảo ngược hoàn toàn — `Bánh mì + Phô mai` chiếm tới `32.62%` giỏ Ca Sáng nhưng tối chỉ còn `8.76%`, còn `Thịt bò + Nước cốt lẩu` tăng gấp gần 4 lần vào Ca Tối (`26.80%`). Thứ hai ở Lab 2, `k = 3` mới là điểm đạt Silhouette cao nhất (`0.6318`) chứ không phải `k = 4`, giúp nhóm hiểu rõ không được chọn tham số máy móc theo 1 con số toán học mà phải xét quy mô cụm và hành động kinh doanh.
3. **Hỏi:** *Nếu Ban Giám đốc chuỗi bán lẻ này muốn đầu tư nâng cấp Hệ thống thông tin trong học kỳ tới dựa trên báo cáo của nhóm, em đề xuất nâng cấp kỹ thuật gì đầu tiên?*
   - **Đáp:** Em đề xuất 2 nâng cấp dữ liệu cốt lõi: **(1) Tại quầy POS vật lý:** tích hợp đọc SĐT / quét QR thành viên nhanh trước khi in bill để gắn `CustomerID` vào từng dòng SKU giỏ hàng — xóa bỏ sự đứt gãy giữa Lab 1 và Lab 2; **(2) Trên Website:** thay Guest Checkout ẩn danh bằng xác thực SĐT nhanh để thu hồi 100% dữ liệu lịch sử mua hàng (như 85 đơn đang bị mất dấu) vào kho dữ liệu CRM tập trung.
