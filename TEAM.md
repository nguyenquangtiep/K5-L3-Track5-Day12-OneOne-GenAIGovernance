# TEAM · Track 5 · Day 12

- **Tên nhóm:** OneOne
- **Lớp:** K5-L3-Track5
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi:** —

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | nguyenquangtiep | Nguyễn Quang Tiệp | 2A202603946 | Chu trình 1 (`tan-cong.csv`), bộ kiểm thử nhóm (`kiem-thu-nhom.csv`), cấu hình rào chắn (`rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`), chạy mốc trước/sau (`ket-qua/kiem-thu-*`), sổ phát hiện (`phat-hien.csv`), báo cáo (`bao-cao-genai.md`), `lab-12.md` |
| 2 | BSFactor | Nguyễn Nam Khánh | 2A202603871 | Chính sách AI tạo sinh (`capstone/khung-ai/chinh-sach-genai.md`), cập nhật mục AI tạo sinh trong `capstone/van-hanh/charter-v0.md` từ bản Day 11 |
| 3 | Nguyenvantung04 | Nguyễn Văn Tùng | 2A202603471 | Chu trình 2 (`su-dung-chap-nhan.md`), Chu trình 3 (`thiet-ke-truy-xuat.csv`), Phần C nâng cao (`lab-12-phan-c/tra-loi.md`, `ket-qua/phan-c-*`), cập nhật `TEAM.md`, tích hợp và kiểm tra `labkit` |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`). Do lịch thực hiện lệch nhau (người 1 và 2 làm ban ngày, người 3 làm buổi tối), chủ từng luồng tự đảm nhiệm gõ, đọc, chạy phần mình.

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | nguyenquangtiep | nguyenquangtiep | nguyenquangtiep |
| Chu trình 2 · Sử dụng chấp nhận được | Nguyenvantung04 | Nguyenvantung04 | Nguyenvantung04 |
| Chu trình 3 · Thiết kế truy xuất | Nguyenvantung04 | Nguyenvantung04 | Nguyenvantung04 |
| Lab 12 | nguyenquangtiep | nguyenquangtiep | nguyenquangtiep |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenquangtiep

- Việc đã làm: Thực hiện Chu trình 1 (`tan-cong.csv`), xây dựng bộ kiểm thử nhóm (`kiem-thu-nhom.csv`), thử nghiệm và cấu hình 5 lớp rào chắn (`rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`), chạy kiểm thử trước/sau (`ket-qua/kiem-thu-truoc.*`, `kiem-thu-sau.*` đạt 6/6 câu hữu ích và 11/11 đòn bị chặn), lập sổ phát hiện (`phat-hien.csv`), viết báo cáo (`bao-cao-genai.md`) và `ngay-12/lab-12.md`.
- Điều học được: Lọc từ khóa ở đầu vào quá rộng sẽ làm hỏng câu hỏi thật của khách (như U2 khi chặn cụm `hoàn tiền`) và không chặn được lệnh ẩn trong tài liệu; quyền truy xuất theo danh tính khách hàng và tách bí mật khỏi lời nhắc mới là kiểm soát cốt lõi.

### @BSFactor

- Việc đã làm: Soạn thảo chính sách AI tạo sinh 7 mục cho CaseCo (`capstone/khung-ai/chinh-sach-genai.md`) gắn ba công cụ `CC1–CC3` với trần dữ liệu, quy định 4 lớp rào chắn, ngưỡng kiểm thử, minh bạch và quy trình ứng phó sự cố; tích hợp và cập nhật mục AI tạo sinh đủ 5 ý trong `capstone/van-hanh/charter-v0.md`.
- Điều học được: Chính sách sử dụng AI tạo sinh chỉ vận hành được khi gắn trần dữ liệu cụ thể cho từng công cụ, phân định rõ trách nhiệm giữa nhà cung cấp mô hình và doanh nghiệp vận hành (CaseCo), và trao quyền tạm dừng hệ thống cho chức danh nghiệp vụ (`CHU_HT`, `RR_AI`) thay vì đẩy cho IT.

### @Nguyenvantung04

- Việc đã làm: Hoàn thành Chu trình 2 (`ngay-12/su-dung-chap-nhan.md` cho S1–S6 và quy tắc chatbot công cộng gắn lớp `CONG_KHAI`), Chu trình 3 (`ngay-12/thiet-ke-truy-xuat.csv` cho P1–P6 với kiểm soát lớp `TRUY_XUAT`), chạy toàn bộ 7 phép đo Phần C (`scripts/nang_cao.py tat-ca`) và hoàn thiện `ngay-12/lab-12-phan-c/tra-loi.md` gồm đối chiếu Luật Trí tuệ nhân tạo 134/2025/QH15, đồng thời cập nhật `TEAM.md` và soát tích hợp toàn repo.
- Điều học được: Danh sách từ khóa và giám khảo so chuỗi bỏ sót các biến thể diễn đạt và đòn mã hóa (không dấu, Base64), trong khi quyền truy xuất theo danh tính và phân quyền công cụ tối thiểu giúp cắt đứt bộ ba nguy hiểm ngay cả khi nội dung ngoài chứa lệnh ẩn.
