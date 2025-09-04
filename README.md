# Project 03: Linear Regression - Student Performance Prediction

## Mô tả dự án

Đây là đồ án Project 03 về Linear Regression, tập trung vào việc dự đoán Performance Index (chỉ số hiệu suất) của học sinh dựa trên các đặc trưng khác nhau. Dự án sử dụng phương pháp Ordinary Least Squares (OLS) để xây dựng mô hình hồi quy tuyến tính.

## Dữ liệu

### Tập dữ liệu
- **Tập huấn luyện**: `p03.train.csv` (9,000 mẫu)
- **Tập kiểm tra**: `p03.test.csv`

### Đặc trưng (Features)
1. **Hours Studied**: Số giờ học
2. **Previous Scores**: Điểm số trước đó
3. **Extracurricular Activities**: Hoạt động ngoại khóa (0/1)
4. **Sleep Hours**: Số giờ ngủ
5. **Sample Question Papers Practiced**: Số đề thi thử đã làm

### Biến mục tiêu (Target)
- **Performance Index**: Chỉ số hiệu suất học tập

## Cấu trúc dự án

```
Linear-Regression/
├── 23127516.ipynb          # Notebook chính chứa toàn bộ code
├── 23127516.pdf           # Báo cáo đồ án
├── p03.train.csv          # Tập dữ liệu huấn luyện
├── p03.test.csv           # Tập dữ liệu kiểm tra
└── README.md              
```

## Phân tích khám phá dữ liệu

### Thống kê mô tả
- **Tổng số mẫu**: 9,000
- **Số đặc trưng**: 6 (5 features + 1 target)
- **Giá trị thiếu**: 0
- **Bản ghi trùng lặp**: 103

### Phân tích tương quan
- **Previous Scores** có tương quan mạnh nhất với Performance Index
- **Hours Studied** có tương quan tích cực với hiệu suất học tập
- **Extracurricular Activities** có ảnh hưởng tích cực đến kết quả

## Các mô hình được xây dựng

### 1. Mô hình sử dụng tất cả 5 đặc trưng
**Công thức hồi quy:**
```
Student Performance = 2.852 × Hours Studied + 1.018 × Previous Scores 
                    + 0.604 × Extracurricular Activities + 0.474 × Sleep Hours 
                    + 0.192 × Sample Question Papers Practiced - 33.969
```

**Kết quả:**
- MAE trên tập test: **1.5956**

### 2. Mô hình sử dụng 1 đặc trưng tốt nhất
**Đặc trưng được chọn:** Previous Scores (MAE = 6.6182)

**Công thức hồi quy:**
```
Student Performance = 1.011 × Previous Scores - 14.989
```

**Kết quả:**
- MAE trên tập test: **6.5443**

### 3. Mô hình tùy chỉnh tốt nhất
**Mô hình được chọn:** Model3 (4 đặc trưng: Hours Studied, Previous Scores, Sleep Hours, Sample Question Papers Practiced)

**Công thức hồi quy:**
```
Student Performance = 2.853 × Hours Studied + 1.018 × Previous Scores 
                    + 0.47 × Sleep Hours + 0.193 × Sample Question Papers Practiced - 33.665
```

**Kết quả:**
- MAE trên tập test: **1.6137**

## Cài đặt và chạy

### Yêu cầu hệ thống
- Python 3.7+
- Jupyter Notebook

### Thư viện cần thiết
```bash
pip install pandas numpy matplotlib seaborn
```

### Chạy dự án
1. Mở file `23127516.ipynb` trong Jupyter Notebook
2. Đảm bảo các file dữ liệu `p03.train.csv` và `p03.test.csv` có trong cùng thư mục
3. Chạy tất cả các cell theo thứ tự
