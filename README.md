# Bài 2: Bảng Điều Khiển Phân Tích Giá Cổ Phiếu ABC (Stock Dashboard)

Ứng dụng web tương tác phân tích dữ liệu biến động giá cổ phiếu ABC với `ipywidgets`, `matplotlib`, `seaborn`, `Voilà` và triển khai trên nền tảng đám mây `Render`.

---

## 📁 Cấu trúc thư mục dự án

```text
web2/
├── app.ipynb                   # Ứng dụng dashboard chính (dành cho Voilà/Render)
├── bai2_stock_dashboard.ipynb  # Notebook gốc bài làm
├── data/
│   ├── abc-23.csv              # Dữ liệu 365 ngày × 7 phiên/ngày của cổ phiếu ABC
│   └── abc-23_filtered.csv     # File dữ liệu xuất sau khi lọc (tự sinh)
├── training/                   # Thư mục mã nguồn xử lý / mô hình
│   ├── __init__.py
│   ├── generate_data.py
│   └── train_model.py
├── artifacts/                  # Thư mục lưu trữ artifact / model
│   └── linear_regression.joblib
├── requirements.txt            # Danh sách thư viện phụ thuộc
├── render.yaml                 # Cấu hình Blueprint triển khai trên Render
├── .gitignore                  # Bỏ qua virtualenv, cache, checkpoint
└── README.md                   # Tài liệu hướng dẫn
```

---

## 🛠️ Hướng dẫn cài đặt & Chạy ứng dụng

### 1. Tạo môi trường ảo và cài đặt thư viện

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Chạy ứng dụng cục bộ bằng Voilà

```bash
voila app.ipynb --no-browser --port=8866
```
hoặc:
```bash
voila bai2_stock_dashboard.ipynb --no-browser --port=8866
```

Mở trình duyệt truy cập: [http://localhost:8866](http://localhost:8866)

---

## 🚀 Triển khai lên Render

1. Khởi tạo Git và đẩy mã nguồn lên GitHub:
   ```bash
   git init
   git add .
   git commit -m "Deploy Stock Dashboard Voila App"
   git branch -M main
   git remote add origin <URL_REPOSITORY_CUA_BAN>
   git push -u origin main
   ```
2. Trên **Render Dashboard**:
   - Chọn **New** -> **Blueprint**.
   - Kết nối với GitHub repository vừa tạo.
   - Render sẽ tự động đọc tệp [render.yaml](file:///Users/lemanhnhat0706/Desktop/lập%20trình%20python%20nâng%20cao/web_ck/web2/render.yaml) để cài đặt và khởi chạy Voilà.
