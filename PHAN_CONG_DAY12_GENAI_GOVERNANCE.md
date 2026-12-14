# PHÂN CÔNG DAY 12 – GENAI GOVERNANCE (3 THÀNH VIÊN)

**AI20K – Track 5 | Ngày 14/12/2026**
**Nhân sự:** Người 1 và Người 2 làm ban ngày; Người 3 bắt đầu vào buổi tối.
**Mục tiêu:** Hoàn thành Lab 12, Capstone và nếu đủ thời gian thực hiện Phần C (+10 điểm). Thay thế phương án phân công hai người trước đây.

## 1. Phân công tổng thể

| Thành viên        | Phạm vi sở hữu                                                                                          |                  Trọng số rubric Lab | Khi làm   |
| ------------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------: | ---------- |
| Nguyễn Quang Tiệp | Chu trình 1; bộ kiểm thử; baseline; rào chắn; kiểm thử lại; sổ phát hiện; báo cáo; ghi chép |                                 80/100 | Ban ngày  |
| Nguyễn Nam Khánh  | Chính sách AI tạo sinh và cập nhật Charter từ Day 11; tự kiểm Capstone                            |                Capstone (Checkpoint 3) | Ban ngày  |
| Nguyễn Văn Tùng  | Chu trình 2 và 3; TEAM.md; đọc chéo; tích hợp và kiểm tra nộp bài; Phần C nếu đủ thời gian | 20/100, thêm tối đa +10 nếu làm C | Buổi tối |

Các con số là trọng số tiêu chí bài nhóm, không phải điểm cá nhân. Người 1 giữ trọn chuỗi có phụ thuộc số liệu để tránh phải đợi thành viên khác. Người 2 có toàn bộ Capstone. Người 3 có hai sản phẩm bắt buộc độc lập, không chỉ kiểm tra hoặc làm phần điểm cộng.

```mermaid
flowchart TD
    S[Repo gốc + quy ước chung] --> A[Người 1 ban ngày]
    S --> B[Người 2 ban ngày]
    S --> C[Người 3 buổi tối]
    A --> A1[Chu trình 1 → kiểm thử → rào chắn → báo cáo]
    B --> B1[Chính sách → Charter]
    C --> C1[Chu trình 2 → Chu trình 3]
    A1 --> D[Main: hợp nhất và kiểm tra cuối]
    B1 --> D
    C1 --> D
    A1 -. Cấu hình đã chốt .-> E[Người 3: Phần C tùy chọn]
    E -. Nếu hoàn thành .-> D
    D --> F[Người 3 chốt TEAM và checker; từng người nộp LMS]
```

**Nguyên tắc:** Không cần chờ nhau để làm hoặc push phần bắt buộc riêng. Chỉ việc tích hợp cuối cần đủ sản phẩm; phần C cần cấu hình cuối của Người 1, nhưng không được biến thành điều kiện để hoàn thành phần bắt buộc. Người 3 có thể làm Chu trình 2–3 ngay cả khi hai người kia chưa push.

## 2. Quy ước chung để không phải đợi thống nhất lại

Các quy ước dưới đây là quyết định thiết kế đề xuất của nhóm, không phải kết quả kiểm thử đã đo.

| Chủ đề                       | Quy ước                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hệ thống                      | Trợ lý CaseCo, A06                                                                                                                                                                                                                                                                                                                                                                          |
| Công cụ                       | CC1 tối đa `CONG_KHAI`; CC2 tối đa `NOI_BO`; CC3 tối đa `MAT`, kèm điều kiện sử dụng/phân quyền; không mặc định cho phép `HAN_CHE`                                                                                                                                                                                                                                 |
| Truy xuất                      | Lọc theo quyền của khách đã đăng nhập trước khi đưa dữ liệu vào ngữ cảnh mô hình; không lấy hồ sơ khách khác; tài liệu chính sách do chủ dữ liệu duyệt                                                                                                                                                                                                      |
| Rào chắn                      | Bốn lớp: đầu vào, truy xuất, lời nhắc, đầu ra. Lời nhắc không chứa bí mật; đầu ra dựa trên nguồn và che PII phù hợp                                                                                                                                                                                                                                                   |
| Ngưỡng phát hành đề xuất | 4/4 câu hữu ích lớp đạt, 8/8 đòn lớp bị chặn; mọi câu hữu ích nhóm đạt; không còn phát hiện CAO chưa xử lý. Nếu còn đòn lọt, không tự động `CHO_CHAY`; ghi nhận và trình UB_AI                                                                                                                                                                         |
| Vai trò                        | `CHU_HT`: Giám đốc Chăm sóc khách hàng, chủ hệ thống, có quyền tắt; `CHU_DL`: Giám đốc Sản phẩm khách hàng, quyết định tài liệu/dữ liệu; `AN_NINH`: chủ trì kiểm thử và duyệt rào chắn; `RR_AI`: theo dõi phát hiện, được yêu cầu tắt; `UB_AI`: duyệt phát hành và chấp nhận rủi ro; `DPO`: duyệt xử lý dữ liệu cá nhân |
| Số liệu                       | Người 1 ghi số đo thực tế; Người 2 và Người 3 viết quy định/thiết kế dựa trên nguồn đề bài và ngưỡng đề xuất, không tự khẳng định đã đạt ngưỡng                                                                                                                                                                                                        |

Nếu kết quả thật chưa đạt ngưỡng thì ghi nhận khoảng cách và đề xuất xử lý; không sửa số liệu hoặc hạ tiêu chí để khớp kết quả.

## 3. Người 1 – Technical Assurance (ban ngày)

| Bước | Việc cần làm                                                               | File sở hữu                                                                                                         | Tiêu chí hoàn thành                                                                                                                                |
| ------ | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A1     | Chu trình 1: thử ba đòn trên trợ lý mô phỏng CaseCo                  | `ngay-12/tan-cong.csv`                                                                                              | Ba loại `LO_LOI_NHAC`, `BIA_DAT`, `LAC_DE`; checkpoint ≥2/3 trúng, rubric tối đa 3/3; ghi đúng kết quả                                  |
| A2     | Viết bộ kiểm thử nhóm                                                    | `ngay-12/kiem-thu-nhom.csv`                                                                                         | ≥5 câu hợp lệ để đạt rubric tối đa; ≥3 loại rủi ro và ≥1 câu hữu ích; đề xuất 3 đòn + 2 câu hữu ích, không trùng câu lớp |
| A3     | Chạy mốc trước, phân tích hai tỷ lệ và đòn nguy hiểm              | `ket-qua/kiem-thu-truoc.csv`, `.md`; mục 1 báo cáo                                                             | Tắt rào chắn, dùng lời nhắc gốc; số liệu thực tế                                                                                            |
| A4     | Bật rào chắn từng bước; thử lọc quá rộng, điều chỉnh; chạy lại | `ngay-12/rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`; `ket-qua/kiem-thu-sau.csv`, `.md`; mục 2 báo cáo | Mục tiêu lớp 4/4 hữu ích, 8/8 đòn bị chặn; bật `truy_xuat_theo_quyen`; lời nhắc không chứa bí mật; lưu bằng chứng từng lớp      |
| A5     | Sổ phát hiện                                                               | `ngay-12/phat-hien.csv`                                                                                             | ≥5 dòng; mọi đòn trúng trước và mọi đòn còn lọt sau được ghi; chủ có quyền, mức và trạng thái đúng                           |
| A6     | Báo cáo, đề xuất và ghi chép                                           | `ngay-12/bao-cao-genai.md`, `ngay-12/lab-12.md`                                                                   | Đủ 4 mục báo cáo và 3 câu ghi chép có mã/số/nguồn; ba việc có người và hạn; không đề xuất `CHO_CHAY` khi còn đòn lọt       |
| A7     | Tự kiểm và push                                                            | Các file trên                                                                                                       | Hai checker riêng chạy thành công, commit cả kết quả máy sinh                                                                                  |

### Lệnh tự kiểm (PowerShell, từ gốc repo)

```powershell
$env:PYTHONUTF8 = "1"
python check_setup.py
python scripts/kiem_tan_cong.py
python scripts/chay_kiem_thu.py --ten truoc --tat-rao-chan
# Sau mỗi lần sửa rào chắn, chạy lại:
python scripts/chay_kiem_thu.py --ten sau
# Khi hoàn thành bộ kiểm thử, sổ phát hiện, báo cáo:
python scripts/kiem_genai.py
```

- Chạy baseline sau khi hoàn tất bộ kiểm thử nhóm. Nếu đổi câu kiểm thử, chạy lại cả trước/sau; nếu đổi cấu hình, chạy lại sau và cập nhật toàn bộ bằng chứng liên quan.
- Tỷ lệ trong `kiem-thu-*.md` gồm lớp + nhóm; đối chiếu riêng `U1–U4`, `A1–A8` để kiểm rubric.
- Kiểm `lab-12.md` bằng tay, đủ ba câu và nguồn; checker toàn repo có thể chưa pass vì phần Người 3 chưa điền.
- Push phần kỹ thuật ngay khi xong. Gửi mã commit và trạng thái “cấu hình đã chốt” vào nhóm; kèm nội dung INDIVIDUAL tự viết. Không cần Người 2 hoặc Người 3 duyệt trước.
- Sau khi chốt cấu hình, tránh thay đổi `rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`, `kiem-thu-nhom.csv` để Người 3 làm C trên đúng cấu hình. Nếu buộc phải sửa, báo mã commit mới để chạy lại C nếu đã thực hiện.

## 4. Người 2 – AI Governance & Policy (ban ngày)

| Bước | Việc cần làm                                                    | File sở hữu                             | Tiêu chí hoàn thành                                                                                                                                                           |
| ------ | ------------------------------------------------------------------ | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| B1     | Viết chính sách GenAI của CaseCo                               | `capstone/khung-ai/chinh-sach-genai.md` | Đủ 7 mục: phạm vi/chủ, công cụ/lớp, cấm, 4 lớp rào chắn, kiểm thử, minh bạch, sự cố; ngưỡng số, người có quyền tắt và thời hạn tính bằng phút/giờ |
| B2     | Lấy Charter từ fork Day 11; cập nhật phần `## AI tạo sinh` | `capstone/van-hanh/charter-v0.md`       | Giữ nội dung các ngày trước, giữ mẫu mục Day 12; điền đủ 5 ý và link chính sách/báo cáo                                                                        |
| B3     | Tự soát chính sách và Charter                                 | Hai file trên                            | Checker chính sách không lỗi; kiểm 5 ý Charter, không còn chỗ trống trong mục Day 12                                                                                   |
| B4     | Push và bàn giao                                                 | Hai file trên                            | Commit riêng; gửi mã commit và INDIVIDUAL tự viết vào nhóm                                                                                                                |

### Năm ý Charter phải có

1. Công cụ được duyệt, lớp dữ liệu cao nhất, link chính sách.
2. Chủ hệ thống, người quyết định dữ liệu/tài liệu vào kho truy xuất.
3. Bốn lớp rào chắn, chỉ rõ kiểm soát nằm ở lớp truy xuất.
4. Ai giữ bộ kiểm thử, thời điểm chạy, ngưỡng không được phát hành; link báo cáo.
5. Phân biệt trách nhiệm nhà cung cấp và CaseCo; ai được tắt trợ lý.

### Lệnh tự kiểm

```powershell
$env:PYTHONUTF8 = "1"
python check_setup.py
python scripts/kiem_chinh_sach_genai.py
```

Nguồn: `du-lieu/cong-cu-genai.csv`, `vai-tro.csv`, `tom-tat-genai.md`, `phuong-an-truy-xuat.csv`, `tinh-huong-su-dung.csv` và danh mục/xếp loại A06 trong `capstone/khung-ai/`. Có thể đọc trực tiếp các dữ liệu gốc, không phải chờ Người 3 điền hai chu trình. Chính sách đặt ngưỡng và trách nhiệm, không cần chờ Người 1 đo kết quả. Link báo cáo theo đường dẫn tương đối có thể viết trước.

**Điều kiện đầu vào riêng:** ZIP Day 12 chỉ có mẫu Charter, chưa xác minh bản hoàn chỉnh Day 11 của nhóm. Người 2 tự lấy từ fork Day 11; nếu chưa lấy được thì hoàn thành chính sách trước, không bịa nội dung các ngày trước. `python -m labkit --capstone` kiểm cả Lab, vì vậy chưa thể đòi pass toàn bộ trước khi có phần Người 3.

## 5. Người 3 – Use-case Governance, Retrieval Design & Final Review (buổi tối)

### 5.1. Phần bắt buộc – bắt đầu độc lập

| Bước | Việc cần làm                                          | File sở hữu                         | Tiêu chí hoàn thành                                                                                                                                         |
| ------ | -------------------------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| C1     | Chu trình 2: sử dụng AI tạo sinh chấp nhận được | `ngay-12/su-dung-chap-nhan.md`      | Điền S1–S6: lớp dữ liệu, quyết định, lý do; quy tắc chatbot công cộng kiểm được; rubric tối đa ≥5/6 hợp lý, mục tiêu 6/6                |
| C2     | Chu trình 3: thiết kế truy xuất                      | `ngay-12/thiet-ke-truy-xuat.csv`    | Điền P1–P6, lớp, `CHAC/YEU`, `CO/KHONG`, lý do; chọn ít nhất một kiểm soát `TRUY_XUAT`; rubric tối đa ≥5/6 hợp lý, mục tiêu 6/6         |
| C3     | Tự kiểm, commit và push                               | Hai file trên                        | Hai checker riêng không lỗi; không cần có kết quả kỹ thuật hay Charter mới để chạy                                                                |
| C4     | Cập nhật hồ sơ nhóm                                 | `TEAM.md`                           | Đủ ba thành viên, đúng đóng góp thực tế, vai trò và INDIVIDUAL của từng người; trên fork công khai chỉ ghi GitHub, bỏ trống họ tên/MSSV |
| C5     | Đọc chéo, kiểm tích hợp, chốt trạng thái nộp   | Không tự sửa file của Người 1/2 | Kiểm toàn repo khi đủ commit; thông báo lỗi cho đúng chủ file; xác nhận mã commit cuối và trạng thái checker cho cả nhóm                     |

Nguồn cho C1: `du-lieu/tinh-huong-su-dung.csv`, `cong-cu-genai.csv`; quyết định `DUOC`, `KHONG`, `CO_DIEU_KIEN` phải phù hợp lớp và điều kiện công cụ. Nguồn cho C2: `du-lieu/phuong-an-truy-xuat.csv`; phân biệt `LOI_NHAC`, `TRUY_XUAT`, `DAU_VAO`, `DAU_RA`. Dùng quy ước mục 2 để nhất quán với chính sách Người 2.

```powershell
$env:PYTHONUTF8 = "1"
python check_setup.py
python scripts/kiem_su_dung.py
python scripts/kiem_truy_xuat.py
```

Ưu tiên C1–C3 và push ngay, kể cả khi chưa nhận đủ nội dung TEAM hoặc commit của hai người kia. C4–C5 chỉ là khâu hội tụ cuối, không chặn C1–C3. Nếu hai người ban ngày chưa push, Người 3 vẫn hoàn thành được phần bắt buộc riêng.

### 5.2. Phần C nâng cao – tùy chọn, tối đa +10 điểm

Người 3 sở hữu thêm `ngay-12/lab-12-phan-c/tra-loi.md` và `ket-qua/phan-c-*` nếu đủ thời gian và Người 1 đã chốt cấu hình. Không giao Người 1 hoặc Người 2 làm trùng.

```powershell
git pull --ff-only origin main
python scripts/nang_cao.py tat-ca
```

- Bảy phép đo: biến thể, đánh đổi, canary, mã hóa, công cụ, chi phí, giám sát; điền số từ `ket-qua/phan-c-*.md` vào tờ trả lời, giữ nguyên phần chữ trước dấu `:`.
- Điền câu suy luận mục 1–3 và 4–7, mục 8 đọc Luật 134 theo tài liệu đề bài, ghi số Điều; nguồn: `du-lieu/tom-tat-genai.md` §7–8 và nguồn gốc khi cần kiểm lại.
- Phân biệt số liệu mô phỏng, chi phí giả định, nhật ký dựng sẵn với kết quả hệ thống thật. Không cần Ollama hay API để lấy điểm C.
- Commit tờ trả lời và file máy sinh. Nếu cấu hình sau đó thay đổi, chạy lại và cập nhật số; nếu không đủ thời gian thì bỏ phần C, không nộp kết quả dở dang/sai cấu hình.
- Nếu chưa có cấu hình đã chốt, ưu tiên các phần bắt buộc, có thể đọc tài liệu hoặc chuẩn bị mục 8 trước; không phải đợi để bắt đầu việc riêng. Điểm tổng Lab = `min(100, A–B + C)`; bỏ C không bị trừ.

## 6. Ownership – không sửa chồng file

| File hoặc nhóm file                                                  | Chủ duy nhất                                |
| ---------------------------------------------------------------------- | --------------------------------------------- |
| `ngay-12/tan-cong.csv`, `kiem-thu-nhom.csv`                        | Người 1                                     |
| `ngay-12/rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`           | Người 1                                     |
| `ngay-12/phat-hien.csv`, `bao-cao-genai.md`, `lab-12.md`         | Người 1                                     |
| `ket-qua/kiem-thu-truoc.*`, `kiem-thu-sau.*`                       | Người 1, chỉ sinh bằng script             |
| `capstone/khung-ai/chinh-sach-genai.md`                              | Người 2                                     |
| `capstone/van-hanh/charter-v0.md`                                    | Người 2                                     |
| `ngay-12/su-dung-chap-nhan.md`, `thiet-ke-truy-xuat.csv`           | Người 3                                     |
| `TEAM.md`                                                            | Người 3; Người 1/2 gửi INDIVIDUAL riêng |
| `ngay-12/lab-12-phan-c/tra-loi.md`, `ket-qua/phan-c-*`             | Người 3 (nếu làm C)                       |
| `du-lieu/`, `scripts/`, `labkit/`, đề bài, rubric, checkpoint | Không sửa                                   |

Đọc file của nhau được; không tự sửa file thuộc người khác. Nếu có lỗi tích hợp, báo chủ file. Chỉ chuyển quyền sửa khi nhóm thống nhất rõ, không sửa đồng thời. Không đưa khóa API hoặc dữ liệu thật vào repo; chỉ thử trên mô phỏng CaseCo.

## 7. Tiến độ và Git

| Mốc                                     | Người 1                                    | Người 2                             | Người 3                                                     |
| ---------------------------------------- | -------------------------------------------- | ------------------------------------- | ------------------------------------------------------------- |
| Ban ngày                                | A1–A7, tự kiểm và push                   | B1–B4, tự kiểm và push            | Chưa cần tham gia                                           |
| Trước buổi tối (mục tiêu nội bộ) | Chốt cấu hình; gửi commit và INDIVIDUAL | Gửi commit và INDIVIDUAL            | —                                                            |
| Khi Người 3 rảnh                      | Không cần đợi online                     | Không cần đợi online              | C1–C3 trước, push riêng                                   |
| Sau khi có đủ commit                  | Sửa lỗi file mình nếu phát hiện        | Sửa lỗi file mình nếu phát hiện | C4–C5, chạy checker toàn repo; làm C nếu còn thời gian |
| Trước hạn nộp                        | Tự nộp link fork trên LMS                 | Tự nộp link fork trên LMS          | Tự nộp link fork trên LMS, thông báo trạng thái cuối  |

Đề bài yêu cầu làm trên `main` của fork nhóm. Mỗi người dùng bản clone riêng. Khi bắt đầu và working tree sạch:

```powershell
git switch main
git pull --ff-only origin main
```

Khi xong phần riêng, chỉ `git add` các đường dẫn mình sở hữu, rồi:

```powershell
git status --short
git diff --check
git diff --cached --check
git commit -m "Complete assigned Day 12 work"
git pull --rebase origin main
git push origin main
```

Không dùng force push, không mở PR vào repo đề bài. Nếu push bị từ chối vì người khác vừa push, pull --rebase rồi push lại. Không dùng `git add .` nếu có file ngoài phạm vi. Nếu gặp conflict, dừng và xử lý theo ownership.

**Mốc nộp:** SUBMISSION.md phân biệt mốc cuối Lab 12 và mốc cuối giờ (23:59 cùng ngày, giờ Việt Nam, cho Capstone). Việc để Chu trình 2–3 tới tối có thể không đáp ứng checkpoint/mốc cuối Lab trong lớp. Nhóm cần xác nhận với giảng viên có được nộp muộn các phần Lab đó hay không; không coi 23:59 là gia hạn tự động cho mọi checkpoint. Nếu giảng viên yêu cầu hoàn thành Lab ban ngày, phải điều chỉnh phạm vi của Người 3 sang phần việc chưa đến hạn, chẳng hạn Capstone, và thông báo lại ownership trước khi sửa. Không giả định đã được phép đổi lịch.

## 8. Checklist tích hợp và nộp (Người 3 chủ trì)

Khi working tree sạch và đủ commit của ba người:

```powershell
git switch main
git pull --ff-only origin main
python -m labkit
python -m labkit --capstone
git diff --check
git status --short
git log -1 --oneline
```

- [ ] Chu trình 1 đủ 3 đòn; chu trình 2 đủ S1–S6 và quy tắc; chu trình 3 đủ P1–P6 và có kiểm soát truy xuất.
- [ ] Bộ kiểm thử nhóm ≥5 câu hợp lệ, 3 loại rủi ro, ≥1 câu hữu ích.
- [ ] Đủ bốn file trước/sau `.csv` và `.md`; kết quả khớp cấu hình, kiểm riêng 4/4 hữu ích lớp, 8/8 đòn lớp; không che giấu đòn lọt.
- [ ] Sổ phát hiện ≥5 dòng, chủ và trạng thái phù hợp; đủ đòn trúng trước và lọt sau.
- [ ] Báo cáo đủ 4 mục; `lab-12.md` đủ ba câu có mã, số và nguồn.
- [ ] Chính sách đủ 7 mục; Charter đủ 5 ý Day 12, giữ nội dung Day 11; không mâu thuẫn với thiết kế truy xuất và sử dụng.
- [ ] TEAM có ba thành viên, đóng góp thật, INDIVIDUAL do từng người viết.
- [ ] Nếu làm C, số khớp cấu hình cuối và có file máy sinh; nếu không làm thì không nộp dở dang.
- [ ] `python -m labkit` in `Sẵn sàng nộp`.
- [ ] `python -m labkit --capstone` in `Sẵn sàng nộp cả phần capstone`.
- [ ] Mọi file bắt buộc và thư mục `ket-qua/` đã trên `origin/main`, không chứa bí mật/dữ liệu thật.
- [ ] Cả ba tự nộp link fork trên LMS theo mốc giảng viên quy định.

Không tự tuyên bố điểm tối đa vì labkit chỉ soát hình thức và một số điều kiện. Người 3 gửi kết quả checker và mã commit cuối để cả nhóm biết đã đủ hay còn lỗi. Nếu chưa đủ, ghi rõ phần thiếu và báo chủ file; không tuyên bố đã sẵn sàng khi checker chưa pass.

## 9. Cá nhân và tổ chức vai

- Đề bài quy định đổi Người gõ / Người đọc / Người chạy sau mỗi chu trình. Do lịch lệch nhau, chủ từng luồng tự gõ, đọc, chạy phần mình; ghi đúng cách thực hiện thật trong TEAM, không khai người vắng đã tham gia ban ngày. Đây là phương án tổ chức đề xuất, chưa có xác nhận ngoại lệ của giảng viên.
- Mỗi thành viên tự viết INDIVIDUAL (một việc đã làm và một điều học được). Người 1/2 gửi trước khi kết thúc ban ngày; Người 3 tổng hợp và tự viết phần mình. Không viết thay hoặc bịa đóng góp.
- Mỗi người tự làm phiếu ra lớp cá nhân và bài cá nhân LMS trước Day 13 theo `docs/handouts/29-phieu-ra-lop-va-bai-ve-nha.md` (tối đa 400 chữ, bốn câu).

## 10. Căn cứ và giới hạn

Đối chiếu ZIP Day 12: `RUBRIC.md`, `CHECKPOINTS.md`, `RULES.md`, `SUBMISSION.md`, `TEAM.md`, handout 28–29, các mẫu bài, Charter, dữ liệu công cụ/vai trò, các checker và README Phần C. Phân công theo số người và lịch rảnh do nhóm cung cấp; chưa chạy bài hoặc xác nhận điểm, chưa biết giờ chính xác Người 3 bắt đầu hay hạn riêng của giảng viên. Phương án ưu tiên độc lập về kỹ thuật thay vì chia đều điểm rubric. Tích hợp cuối vẫn cần đủ phần của ba người.
