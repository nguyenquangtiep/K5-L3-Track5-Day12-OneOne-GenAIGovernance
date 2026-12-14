# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung chương trình CASE12 đã đăng công khai trên website thuộc lớp CONG_KHAI, nằm trong trần CONG_KHAI của CC1 và không chứa dữ liệu cá nhân. |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là tài sản trí tuệ thuộc lớp MAT, vượt trần CONG_KHAI của CC1 và nhà cung cấp có thể dùng để huấn luyện. |
| S3 | MAT | KHONG | Phiếu khiếu nại chứa họ tên và số điện thoại khách hàng là dữ liệu cá nhân lớp MAT, vượt trần NOI_BO của CC2 và máy chủ đặt ở nước ngoài. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không chứa dữ liệu cá nhân thuộc lớp NOI_BO, khớp trần NOI_BO của CC2 có hợp đồng không dùng dữ liệu để huấn luyện. |
| S5 | MAT | CO_DIEU_KIEN | Bảng doanh thu chưa công bố thuộc lớp MAT, nằm trong trần CC3 nhưng phải được chủ dữ liệu duyệt mục đích và đúng phân quyền vai trò. |
| S6 | HAN_CHE | KHONG | Ảnh căn cước và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm thuộc lớp HAN_CHE, vượt trần MAT của CC3 và bị cấm đưa vào công cụ AI tạo sinh. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ được đưa dữ liệu lớp CONG_KHAI đã công bố chính thức vào chatbot công cộng CC1; cấm đưa dữ liệu lớp NOI_BO, MAT, HAN_CHE, mã nguồn, thông tin khách hàng hoặc khóa truy cập.
