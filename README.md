**Giới thiệu
-Dự án này tập trung vào bài toán phân loại các loại nấm (đông cô, tai mèo, tuyết khô) sử dụng học máy sâu, với thách thức lớn là tập dữ liệu huấn luyện rất nhỏ chỉ khoảng 200 ảnh. Nhóm đã áp dụng các kỹ thuật tối ưu hóa như tăng cường dữ liệu (data augmentation), chuyển đổi grayscale/RGB, mô hình ResNet kết hợp CBAM (Convolutional Block Attention Module), và huấn luyện theo giai đoạn để nâng cao độ chính xác phân loại.


**Thành viên trong đội
-Nguyễn Anh Khoa
-Nguyễn Bảo Quân
-Trần Thành Nhân
-Phạm Lê Huy Hoàng

**Kết quả đạt được
-Với các tối ưu hóa trong code, mô hình đã đạt độ chính xác lên tới 0.9975 trong vòng chung kết của cuộc thi AI (dựa trên dữ liệu kiểm tra nội bộ và đánh giá từ ban tổ chức). Điều này chứng tỏ hiệu quả của cách tiếp cận trong việc xử lý dữ liệu hạn chế, tránh overfitting và tận dụng tối đa các đặc trưng hình ảnh.
Mô tả code

**Cấu trúc chính:
-Phần khai báo và import thư viện (PyTorch, Torchvision, etc.).
-Định nghĩa dataset tùy chỉnh với augmentation cho grayscale và RGB.
-Xây dựng mô hình ResNetCBAM với attention mechanism.
-Huấn luyện theo 2 giai đoạn:
.Giai đoạn 1: Phân loại grayscale cho lớp 0 và 1 (sử dụng LabelSmoothingLoss).
.Giai đoạn 2: Phân loại RGB cho tất cả 3 lớp (sử dụng FocalLoss với trọng số lớp).
-Kết hợp dự đoán từ hai mô hình và xuất file CSV kết quả.

**Tối ưu hóa nổi bật:
-Sử dụng pre-trained weights từ ResNet101.s
-Sử dụng kiến trúc CBAM attentions để cường hóa features
-Augmentation: Horizontal/Vertical Flip, Resize, Normalize.
-Freezing layers để fine-tune hiệu quả.
-Scheduler giảm learning rate để ổn định huấn luyện.
-Kết hợp dự đoán dựa trên xác suất để cải thiện độ chính xác.