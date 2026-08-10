# Tiki-recommendation-system
A personalized product recommendation system built with collaborative and content-based filtering

# 🛒 Hệ Thống Gợi Ý Sản Phẩm Cá Nhân Hóa (Mô phỏng cho Tiki)

## 📌 Tổng quan dự án
- **Mục tiêu:** Xây dựng hệ thống đề xuất sản phẩm dựa trên dữ liệu đánh giá thực tế (Amazon Review 2018).
- **Công cụ & Thư viện:** Python, Pandas, Scikit-Surprise, Scikit-Learn.

## ⚙️ Pipeline thực hiện
1. **Data Collection & Preprocessing:** Làm sạch dữ liệu, xử lý các giá trị thiếu.
2. **Exploratory Data Analysis (EDA):** Phân tích hành vi đánh giá và phân phối sản phẩm.
3. **Content-Based Filtering:** Dùng TF-IDF và Cosine Similarity để gợi ý sản phẩm dựa trên nội dung/văn bản.
4. **Collaborative Filtering:** Thử nghiệm các mô hình (SVD, KNN, NormalPredictor...) và đánh giá qua RMSE, MAE.
5. **Hybrid System:** Kết hợp các mô hình để cho ra danh sách Top-N sản phẩm gợi ý tối ưu nhất.

## 📊 Kết quả đạt được
- Tìm ra mô hình Collaborative Filtering tốt nhất (ví dụ: SVD) với sai số tối thiểu.
- Giải quyết bài toán cá nhân hóa trải nghiệm khách hàng cho sàn thương mại điện tử.
