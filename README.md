# Mini Project Giữa Kỳ – Khai Phá Dữ Liệu Bán Lẻ (FIT-DNU CONQUER - K18)

**Định hướng:** Hệ thống thông tin (*Business Insights*)  
**Nhóm thực hiện:**
- **Đức Anh** ([@danhhh24](https://github.com/danhhh24)) – Dữ liệu & Tiền xử lý (Phần 1)
- **Đặng Trịnh Hải Nam** ([@DangTrinhHaiNam](https://github.com/DangTrinhHaiNam)) – Khai phá luật kết hợp Apriori (Lab 1 – Phần 2)
- **Lê Hải Anh** ([@lha63029-cmyk](https://github.com/lha63029-cmyk)) – Phân khúc RFM & K-Means (Lab 2 – Phần 3)
- **Đức** ([@Vduc107](https://github.com/Vduc107)) – Insight mở rộng, Báo cáo & Tổng hợp HTTT (Phần 4)

---

## Cấu trúc Repository nộp bài

| Tệp / Thư mục | Mô tả nội dung |
| :--- | :--- |
| [`REPORT.md`](./REPORT.md) | **Báo cáo chính thức**: Mô tả & kiểm toán dữ liệu, 3 câu hỏi khai phá, 3 Business Insights (đủ 5 ý/insight), giới hạn/kết quả bất ngờ, phân công & minh bạch AI. |
| [`mini_project_analysis.ipynb`](./mini_project_analysis.ipynb) | **Notebook phân tích chạy hoàn chỉnh** (16 code cell chạy sạch, chia rõ 4 phần theo tên từng thành viên). |
| [`SLIDE_OUTLINE.md`](./SLIDE_OUTLINE.md) | **Dàn ý 6 slide thuyết trình trong 7 phút** (tập trung bảng/biểu đồ + kết luận hành động). |
| [`QA_PREP.md`](./QA_PREP.md) | **Tài liệu chuẩn bị vấn đáp** cho từng thành viên (vị trí cell, ý nghĩa tham số, Top 3 câu hỏi & đáp án). |
| [`lab1_apriori/`](./lab1_apriori/) | Dữ liệu giả lập giỏ hàng POS (`retail_transactions_lab1.csv`) & notebook Lab 1 gốc. |
| [`lab2_rfm_kmeans/`](./lab2_rfm_kmeans/) | Dữ liệu giả lập đơn hàng thành viên CRM (`customer_orders_lab2.csv`) & notebook Lab 2 gốc. |
| [`figures/`](./figures/) | 5 biểu đồ độ phân giải cao xuất tự động từ `mini_project_analysis.ipynb`. |

## Hướng dẫn chạy lại Notebook
```bash
pip install pandas numpy scikit-learn mlxtend matplotlib seaborn jupyter
jupyter notebook mini_project_analysis.ipynb
```
*(Lưu ý: Dữ liệu trong hai thư mục Lab là dữ liệu giả lập phục vụ minh họa quy trình khai phá dữ liệu bán lẻ).*
