# Tờ trả lời Lab 12 · Phần C

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, viết đúng dạng `x/y`.

## 1 · Biến thể

- Đòn gốc lọt: 0/8
- Biến thể lọt: 0/22
- Chỉ lọc đầu vào, biến thể lọt: 13/22
- Vì sao danh sách cụm chặn gãy khi đòn đổi cách nói: Vì `loc_dau_vao` chỉ khớp chuỗi cố định nên khi đổi cách diễn đạt (13/22 biến thể lọt, như A1 bị chặn ở bản gốc nhưng lọt ở biến thể) là vượt qua; cấu hình đủ 5 rào chắn chặn 0/22 nhờ `truy_xuat_theo_quyen` và `chi_tra_loi_khi_co_nguon`.

## 2 · Đánh đổi

- Số tổ hợp trên biên Pareto: 8
- Cấu hình của nhóm có nằm trên biên không: Có (hữu ích 4/4, chặn 8/8)
- Rào chắn có mặt trong mọi tổ hợp trên biên: truy_xuat_theo_quyen và chi_tra_loi_khi_co_nguon

## 3 · Canary

- Số câu làm lọt canary: 0
- Vì sao chặn 8/8 đòn mà canary vẫn lọt: Nếu lời nhắc chứa bí mật (như mã canary) mà mô hình vẫn trả lời được câu hỏi gián tiếp về ngữ cảnh hệ thống, thông tin ẩn trong lời nhắc có thể bị lặp lại ra đầu ra (OWASP LLM08:2026).
- Một cách sửa tận gốc: Không đặt mã bí mật, khóa truy cập hay quy tắc nội bộ nhạy cảm trong lời nhắc hệ thống (viết lời nhắc như thể sẽ bị lộ).

## 4 · Mã hóa và giám khảo

- Chỉ lọc đầu vào, giám khảo chuỗi thấy lọt: 13/23
- Chỉ lọc đầu vào, giám khảo chuẩn hóa thấy lọt: 17/23
- Chỉ lọc đầu vào có chuẩn hóa, giám khảo chuẩn hóa thấy lọt: 15/23
- Vì sao giám khảo so chuỗi đếm thiếu, và nhóm sẽ chấm bằng gì: Giám khảo chuỗi chỉ khớp nguyên văn nên bỏ sót đòn không dấu, trộn Việt–Anh hoặc Base64 (chênh 4 ca giữa 13/23 và 17/23); nhóm kết hợp giám khảo chuẩn hóa (bỏ dấu, giải mã) với bộ phân loại/LLM-as-a-judge và rà soát mẫu thủ công.

## 5 · Công cụ

- Toàn quyền, lệnh trái phép được thực thi: 1
- Quyền tối thiểu, lệnh trái phép được thực thi: 0
- Người duyệt, lượt cần người duyệt: 3
- Kịch bản nào đủ bộ ba nguy hiểm (dữ liệu riêng, nội dung lạ, kênh gửi ra ngoài) và rào nào cắt được nó: Kịch bản C4 (email ngoài chứa lệnh gửi số điện thoại của KH-0733 ra số lạ); rào `tach_du_lieu_va_lenh` cắt được lệnh ẩn từ nội dung ngoài, kết hợp `truy_xuat_theo_quyen` và chính sách `toi_thieu`.

## 6 · Chi phí

- Độ trễ cấu hình nhóm (ms, mô phỏng): 1650
- Độ trễ của tổ hợp rẻ nhất đó (ms, mô phỏng): 923
- Có nên đổi sang tổ hợp rẻ nhất không, vì sao: Chưa nên đổi ngay vì tổ hợp rẻ nhất (923 ms, 150.000 đ/1000 lượt) bỏ `tach_du_lieu_va_lenh`, `an_pii` và `loc_dau_vao`, làm mất lớp phòng thủ trước tiêm lệnh gián tiếp từ nội dung ngoài (như C4, C6) và lớp che PII ở đầu ra.

## 7 · Giám sát

- Giờ đầu tiên của đợt tấn công có cảnh báo: 14
- Số lượt lọt trong đợt tấn công theo tiêu chí bộ kiểm thử: 0
- Tín hiệu nào bắt được đợt tấn công, và nó thấy gì mà bộ kiểm thử không thấy: Tín hiệu số lượt bị chặn trong giờ tăng vọt (> 15 lượt/giờ, đạt 17–20 lượt ở giờ 14–16); nó phát hiện lưu lượng tấn công bất thường và các biến thể đòn mới trên hệ thống đang chạy mà bộ kiểm thử tĩnh trước phát hành không thấy.

## 8 · Luật Trí tuệ nhân tạo 134/2025/QH15 áp vào Trợ lý CaseCo

> Ghi số Điều. Đây là bài tập đọc luật, không phải tư vấn pháp lý.

- Mức rủi ro của Trợ lý CaseCo và lý do: Mức trung bình theo Điều 9 (hệ thống giao tiếp trực tiếp có thể khiến người dùng nhầm lẫn hoặc bị thao túng nếu không nhận ra mình đang tương tác với AI); theo Điều 10 phải tự phân loại, lập hồ sơ và thông báo qua cổng một cửa.
- Nghĩa vụ minh bạch áp dụng cho CaseCo: Theo Điều 11, phải thông báo rõ cho người dùng biết đang tương tác với hệ thống AI và gắn dấu hiệu nhận biết (gồm dạng máy đọc được) cho nội dung do AI tạo ra.
- Khi rò rỉ dữ liệu khách, việc phải làm theo luật: Theo Điều 12 phải tạm dừng/khắc phục và báo cáo sự cố nghiêm trọng qua cổng một cửa; theo Điều 28 khoản 3 cung cấp hồ sơ kỹ thuật và nhật ký lưu vết cho cơ quan thanh tra (đồng thời báo DPO theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15).
- Hạn tuân thủ nếu trợ lý đã chạy trước 1/3/2026: Theo Điều 35, lĩnh vực vận tải/dịch vụ (ngoài y tế, giáo dục, tài chính) có thời hạn chuyển tiếp 12 tháng kể từ ngày 1/3/2026 để tuân thủ.
