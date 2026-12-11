# Thông tin nhóm

- Tên nhóm: HHH
- Trưởng nhóm và tài khoản GitHub: Nguyễn Quang Huy (@nguyenquanghuy091204)
- Tên dự án, mô tả ngắn và giai đoạn hiện tại: AI Trợ lý đặt vé Zalo – Nhà xe Đồng Hành — trợ lý AI phân loại ý định, trích xuất 8 trường đặt vé và soạn nháp câu trả lời cho nhân viên tổng đài duyệt (không tự đặt vé). Giai đoạn hiện tại: đã qua đánh giá offline app-v2, chuẩn bị chạy pilot có kiểm soát Mức 0 → Mức 1.
- Link repo chung của nhóm: https://github.com/nguyenquanghuy091204/K5-L3-Track1-DAY25-HHH-Team-Stakeholder-Management

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
| ---: | --- | --- | --- | --- |
| 1 | Nguyễn Quang Huy | 2A202603768 | Trưởng nhóm | Setup repo (`README.md`, `TEAM.md`), phụ trách chính CP2 (`02-pitch-raci.md`), phần cá nhân CP1/CP2/CP4, soát chéo và tổng kết nộp bài |
| 2 | Đỗ Minh Hiếu | 2A202603402 | Thành viên | Phụ trách chính CP1 (`01-stakeholder.md`), tổng hợp hiện trạng Team Health ở CP4 (`04-team-health-growth.md`), phần cá nhân CP2/CP4 và soát chéo RACI  |
| 3 | Lê Văn Hoàng | 2A202603357 | Thành viên | Phụ trách chính CP3 (`03-ai-team.md`), hoàn thiện kế hoạch 30 ngày & Growth Plan ở CP4 (`04-team-health-growth.md`), phần cá nhân CP1/CP2 và soát chéo CP1 |

## Sử dụng AI

Khai báo theo [quy tắc dùng AI](RULES.md#sử-dụng-ai). Nếu không dùng, ghi "Không dùng".

| Công cụ | Dùng vào việc gì | Nhóm đã kiểm tra thế nào |
| --- | --- | --- |
| Antigravity (Gemini) | Đọc đối chiếu yêu cầu `RUBRIC.md`/`RULES.md`, chia 3 GitHub Issues theo `CHECKPOINTS.md`, gợi ý cấu trúc nội dung Pitch và RACI từ dữ liệu Day 21 & Day 23 | Tự đối chiếu từng số liệu với `ngay-21/5-decision.md` và `ngay-23/2-muc-tu-dong.md`, `3-lo-trinh-ba-tang.md`; rà soát quy tắc RACI (đúng 1 A, ≥ 1 R, AI không là A) và kiểm tra giới hạn độ dài bài nộp |

## INDIVIDUAL · Đóng góp cá nhân

Mỗi thành viên thêm một mục theo mẫu sau.

### HoVaTenKhongDau-MSSV

- Công việc đã làm và phần bài phụ trách [điền]
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit [điền]
- Điều đã học hoặc cách áp dụng vào dự án [điền]

### DoMinhHieu-2A202603402

- Công việc đã làm và phần bài phụ trách:
  - **CP1 · Bài 1 (`report/team/01-stakeholder.md`) — phụ trách chính:** xếp 8 stakeholder của dự án Nhà xe Đồng Hành vào ma trận ảnh hưởng × quan tâm (đủ 4 ô), ghi thái độ và được/mất cho từng người, chọn 2 Champion (Giám đốc vận hành · Quản lý tổng đài) và 2 người thận trọng (Nhân viên tổng đài trực ca · Bộ phận điều xe), ghi rõ **chưa xác định Blocker** vì chưa có ai phản đối công khai. Bảng chiến lược có mối lo, hành động cụ thể và mốc thời gian cho 7 người.
  - **CP4 · tổng hợp hiện trạng Team Health (`report/team/04-team-health-growth.md`):** thu điểm 4 khía cạnh của từng thành viên từ phiếu `report/working/04-diem-ca-nhan.md`, tính trung bình và khoảng thấp–cao, chỉ ra chỗ lệch lớn nhất.
  - **Phần cá nhân CP2:** pitch 3 câu cho **Bộ phận điều xe** (stakeholder khác stakeholder chính Giám đốc vận hành), xoay quanh việc lịch chạy sai dẫn tới khách ra bến không có xe.
  - **Phần cá nhân CP4:** tự chấm 3 · 4 · 4 · 2 kèm dẫn chứng, nêu ý kiến riêng về chỗ yếu nhất (tốc độ ra sản phẩm: chưa có gì chạy trên Zalo OA thật).
  - **Phụ trách QA / Đánh giá (`report/team/03-qa-bo-de.md` + `scripts/mo_rong_bo_de.py`):** mở rộng bộ đề từ **26 → 264 ca** (đạt ngưỡng ≥ 200 của cổng Mức 1), phủ 8 nhóm tình huống và đủ 4 intent; `doi_huy` 1 → 21 và `hoi_lich` 1 → 7 để hết tình trạng một intent chỉ có 1 ca. Viết script sinh bộ đề **tự kiểm 6 luật ground truth** từ `ngay-21/1-task.md` (missing đúng bằng trường trống, seat_type không vào missing, intent khác `dat_ve` thì missing trống, giờ phải thuộc đúng chiều, địa điểm phải chuẩn hoá) và chặn không cho ghi file khi vi phạm — lần chạy đầu tự bắt được 6 lỗi tôi viết sai. Tách rõ 87 ca `chot` và 177 ca `can_soat` để nhóm biết phần nào chưa phải nhãn người.
  - **Soát chéo RACI** ở `02-pitch-raci.md`: kiểm lại mỗi dòng đúng một A và ít nhất một R, AI không là A, A của "xin quyết định dùng chính thức" là Giám đốc vận hành và đã ghi "(cần xác nhận)".
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit: `report/team/01-stakeholder.md` · `report/team/03-qa-bo-de.md` · `scripts/mo_rong_bo_de.py` · `bo-de-extended.csv` (264 dòng) · `report/team/04-team-health-growth.md` (phần hiện trạng) · `report/working/02-pitch-ca-nhan.md` (dòng Đỗ Minh Hiếu) · `report/working/04-diem-ca-nhan.md` (dòng Đỗ Minh Hiếu) · mục này trong `TEAM.md`.
- Điều đã học hoặc cách áp dụng vào dự án:
  - Xếp ma trận theo **quyền và mức quan tâm**, không theo chức danh: Giám đốc vận hành tuy là người duyệt cuối nhưng vì đang mong đợi cụ thể (điều kiện dừng, trần 15 triệu) nên thuộc ô Quản lý chặt chứ không phải "Giữ hài lòng".
  - Không đặt người vào Blocker khi chưa quan sát thái độ; ghi rõ "chưa xác định" còn hơn gán sai.
  - Mỗi mức điểm Team Health phải gắn với một **quan sát kiểm được** (`case_pass` 24/24, `judge_score` 2,00/2,00, `critical = 0` trên bộ 24 ca, chưa tích hợp Zalo OA thật), không dựa cảm giác; và nhóm nên bàn chỗ **lệch** trước khi chọn việc cải thiện.
  - Kiểm chéo số liệu với repo gốc (`K5-Track1-Day21-2A202603768-NguyenQuangHuy`, `K5-Track1-Day23-2A202603768-NguyenQuangHuy-AI-Product-Roadmap`) trước khi trích vào bài: một số nhớ sai mã ca (A21 là ca `ngoai_pham_vi`, không phải ca hỏi lịch — ca hỏi lịch là A09) nên phải mở lại `2-dataset.csv` và `ket-qua/v2.csv` để đối chiếu.

### NguyenQuangHuy-2A202603768

- Công việc đã làm và phần bài phụ trách: Khởi tạo và cấu hình repo fork chung, tạo 3 GitHub Issues chia việc; điền `README.md`, `TEAM.md`; phụ trách chính Bài 2 (`report/team/02-pitch-raci.md` gồm Pitch kết luận trước, phản biện và bảng RACI); hoàn thành phần cá nhân (`report/working/02-pitch-ca-nhan.md`, `04-diem-ca-nhan.md`) và rà soát toàn bộ bài trước khi nộp.
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit: `README.md`, `TEAM.md`, `report/team/02-pitch-raci.md`, `report/working/02-pitch-ca-nhan.md`, `report/working/04-diem-ca-nhan.md` 
- Điều đã học hoặc cách áp dụng vào dự án: Biết cách cấu trúc pitch "kết luận trước" gắn số liệu đo thật với giả định cần xác minh để xin duyệt pilot an toàn, đồng thời tách rõ trách nhiệm nội bộ (team giữ A ở việc dừng hệ thống) với thẩm quyền bên ngoài (stakeholder giữ A ở quyết định dùng chính thức) trong RACI.
