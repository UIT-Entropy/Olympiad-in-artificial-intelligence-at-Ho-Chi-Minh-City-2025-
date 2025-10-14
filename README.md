# 🍄 Mushroom Classification using Deep Learning

## 🧠 Giới thiệu

Dự án này tập trung vào bài toán **phân loại hình ảnh các loại nấm**, bao gồm:

- 🍢 **Đông cô (Shiitake)**
- 🍄 **Tai mèo (Wood ear)**
- ❄️ **Tuyết khô (White fungus)**

Điểm thách thức lớn nhất là **tập dữ liệu huấn luyện rất nhỏ**, chỉ khoảng **200 ảnh**.  
Nhóm đã áp dụng nhiều kỹ thuật **học sâu và tối ưu hóa mô hình** để đạt hiệu quả cao, bao gồm:

- 🔹 **Data Augmentation** (tăng cường dữ liệu)
- 🔹 **Chuyển đổi giữa grayscale và RGB**
- 🔹 **Mô hình ResNet kết hợp CBAM (Convolutional Block Attention Module)**
- 🔹 **Huấn luyện hai giai đoạn** nhằm giảm overfitting và tối ưu độ chính xác

---

## 👥 Thành viên nhóm

- Nguyễn Anh Khoa  
- Nguyễn Bảo Quân  
- Trần Thành Nhân  
- Phạm Lê Huy Hoàng  

---

## 🏆 Kết quả đạt được

Với các tối ưu hóa trong mô hình và quy trình huấn luyện, nhóm đã đạt được:

- 🎯 **Độ chính xác:** 0.9975 (99.75%)  
- ✅ **Kết quả đạt được trong vòng chung kết cuộc thi AI**, được đánh giá trên dữ liệu kiểm tra nội bộ và chấm điểm bởi ban tổ chức  

Kết quả này cho thấy hiệu quả của hướng tiếp cận trong việc:

- Xử lý bài toán với **dữ liệu hạn chế**  
- Giảm **overfitting**  
- Khai thác tối đa **đặc trưng hình ảnh** thông qua **attention mechanism**

---

## 🧩 Cấu trúc code chính

### 🔹 1. Import thư viện
Sử dụng các thư viện: `PyTorch`, `Torchvision`, `NumPy`, `Pandas`, ...

---

### 🔹 2. Tiền xử lí dữ liệu
- Hỗ trợ **augmentation riêng biệt** cho ảnh grayscale và RGB  
- Bao gồm: `Horizontal/Vertical Flip`, `Resize`, `Normalize`

---

### 🔹 3. Mô hình ResNet + CBAM
- Dựa trên **ResNet101 (pre-trained)**  
- Tích hợp **CBAM Attention Module** để làm nổi bật các đặc trưng quan trọng của ảnh

---

### 🔹 4. Quy trình huấn luyện 2 giai đoạn

**Giai đoạn 1:**  
- Huấn luyện mô hình **grayscale** cho 2 lớp đầu (0 và 1)  
- Loss function: `LabelSmoothingLoss`

**Giai đoạn 2:**  
- Huấn luyện mô hình **RGB** cho 3 lớp đầy đủ  
- Loss function: `FocalLoss` (có trọng số lớp để cân bằng dữ liệu)

---

### 🔹 5. Enssemble và xuất kết quả
- Kết hợp dự đoán từ hai mô hình 
- Xuất file kết quả định dạng `.csv`

---
