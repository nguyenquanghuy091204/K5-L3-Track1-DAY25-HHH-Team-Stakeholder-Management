# Thông tin nhóm

- Tên nhóm: HHH
- Trưởng nhóm và tài khoản GitHub: Nguyễn Quang Huy (@nguyenquanghuy091204)
- Tên dự án, mô tả ngắn và giai đoạn hiện tại: AI Trợ lý đặt vé Zalo – Nhà xe Đồng Hành — trợ lý AI phân loại ý định, trích xuất 8 trường đặt vé và soạn nháp câu trả lời cho nhân viên tổng đài duyệt (không tự đặt vé). Giai đoạn hiện tại: đã qua đánh giá offline `app-v2`, chuẩn bị chạy pilot có kiểm soát Mức 0 → Mức 1.
- Link repo chung của nhóm: https://github.com/nguyenquanghuy091204/K5-L3-Track1-DAY25-HHH-Team-Stakeholder-Management

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
| ---: | --- | --- | --- | --- |
| 1 | Nguyễn Quang Huy | 2A202603768 | Trưởng nhóm | Setup repo (`README.md`, `TEAM.md`), phụ trách chính CP2 (`02-pitch-raci.md`), phần cá nhân CP1/CP2/CP4, soát chéo và tổng kết nộp bài |
| 2 | Đỗ Minh Hiếu | 2A202603402 | Thành viên | Phụ trách chính CP1 (`01-stakeholder.md`), tổng hợp hiện trạng Team Health ở CP4 (`04-team-health-growth.md`), phần cá nhân CP2/CP4 và soát chéo RACI  |
| 3 | Lê Văn Hoàng | 2A202603357 | Thành viên | Phụ trách chính CP3 (`03-ai-team.md`), hoàn thiện kế hoạch 30 ngày & Growth Plan ở CP4 (`04-team-health-growth.md`), phần cá nhân CP1/CP2/CP4 và soát chéo CP1 |

## Sử dụng AI

Khai báo theo [quy tắc dùng AI](RULES.md#sử-dụng-ai). Nếu không dùng, ghi "Không dùng".

| Công cụ | Dùng vào việc gì | Nhóm đã kiểm tra thế nào |
| --- | --- | --- |
| Antigravity (Gemini) | *Nguyễn Quang Huy:* đọc đối chiếu yêu cầu `RUBRIC.md`/`RULES.md`, chia 3 GitHub Issues theo `CHECKPOINTS.md`, gợi ý cấu trúc nội dung Pitch và RACI từ dữ liệu Day 21 & Day 23 | Tự đối chiếu từng số liệu với `ngay-21/5-decision.md` và `ngay-23/2-muc-tu-dong.md`, `3-lo-trinh-ba-tang.md`; rà soát quy tắc RACI (đúng 1 A, ≥ 1 R, AI không là A) và kiểm tra giới hạn độ dài bài nộp |
| Claude (DeepSeek Harness) | *Đỗ Minh Hiếu:* hỗ trợ CP1 (`01-stakeholder.md`), pitch cá nhân CP2 (`02-pitch-ca-nhan.md`), và viết script mở rộng bộ đề 26 → 264 ca cho vai QA (lưu trên nhánh `minhiuss`: `scripts/mo_rong_bo_de.py`, `bo-de-extended.csv`, `report/team/03-qa-bo-de.md`) | Đỗ Minh Hiếu đối chiếu từng số trực tiếp với repo Day 21 & Day 23 gốc thay vì tin bản tóm tắt — phát hiện và sửa AI gán sai mã ca (`A21` là `ngoai_pham_vi`, ca hỏi lịch là `A09`) và nhãn sai `C2` thay vì `judge_score`; script bộ đề tự kiểm 6 luật ground truth từ `ngay-21/1-task.md`, từ chối ghi file khi vi phạm (lần chạy đầu tự bắt được 6 lỗi AI viết) |
| Google Antigravity (Gemini) | *Lê Văn Hoàng:* hỗ trợ tổng hợp số liệu từ repo Day 21 & Day 23 của nhóm, phác thảo sơ đồ Mermaid, dựng bản 1-slide/1-trang PNG (`01-stakeholder.png`, `03-ai-team.png`, `04-team-health-growth.png`) và rà soát tiêu chí CP3, CP4 cùng phiếu cá nhân (`01-stakeholder-ca-nhan.md`, `02-pitch-ca-nhan.md`, `04-diem-ca-nhan.md`) | Lê Văn Hoàng tự đối chiếu từng vai trò với bảng RACI (`02-pitch-raci.md`), kiểm chứng căn cứ Luật Trí tuệ nhân tạo (Điều 9, 11 — tài liệu Day 23) và NĐ 356/2025 (tài liệu Day 22), tự chấm điểm Team Health cá nhân (`4 · 4 · 3 · 2`), tách rõ số đo offline với giả định chi phí và kiểm tra trực quan 3 bản PNG không tràn trang |
| Claude Code | *Lê Văn Hoàng:* rà soát cuối toàn bộ 4 bài và TEAM.md theo `RUBRIC.md`, gợi ý sửa chỗ xếp ma trận, mốc ngày 60/90 và giả định trần ngân sách | Nhóm đối chiếu từng gợi ý với rubric và số liệu Day 21/23 trước khi giữ lại; kiểm lại điểm trung bình Team Health (3,7 · 4,0 · 3,7 · 2,0) |

## INDIVIDUAL · Đóng góp cá nhân

Mỗi thành viên thêm một mục theo mẫu sau.

### DoMinhHieu-2A202603402

- Công việc đã làm và phần bài phụ trách:
  - **CP1 · Bài 1 (`report/team/01-stakeholder.md`) — phụ trách chính:** xếp 7 stakeholder của dự án Nhà xe Đồng Hành vào ma trận ảnh hưởng × quan tâm (đủ 4 ô), khớp 7 dòng bảng chiến lược, ghi thái độ và được/mất cho từng người, chọn 2 Champion (`Giám đốc vận hành / Chủ Nhà xe Đồng Hành` · `Quản lý tổng đài`) và 2 người thận trọng (`Phụ trách pháp chế & bảo mật` · `Nhân viên tổng đài trực ca`; khi rà soát chéo, nhóm chuyển Pháp chế lên ô ảnh hưởng cao vì có quyền chặn pilot), ghi rõ **chưa xác định Blocker** vì chưa có ai phản đối công khai.
  - **CP4 · tổng hợp hiện trạng Team Health (`report/team/04-team-health-growth.md`):** thu điểm 4 khía cạnh của từng thành viên từ phiếu `report/working/04-diem-ca-nhan.md`, tính trung bình và khoảng thấp–cao, chỉ ra chỗ lệch lớn nhất.
  - **Phần cá nhân CP2:** pitch 3 câu cho **Bộ phận điều xe** (stakeholder khác stakeholder chính `Giám đốc vận hành / Chủ Nhà xe Đồng Hành`), xoay quanh việc cập nhật bảng lịch 4 tuyến 8 khung giờ để tránh báo sai giờ chạy.
  - **Phần cá nhân CP4:** tự chấm 3 · 4 · 4 · 2 kèm dẫn chứng, nêu ý kiến riêng về chỗ yếu nhất (tốc độ ra sản phẩm: chưa có gì chạy trên Zalo OA thật).
  - **Soát chéo RACI** ở `02-pitch-raci.md`: kiểm lại mỗi dòng đúng một A và ít nhất một R, AI không là A, A của "xin quyết định dùng chính thức" là `Giám đốc vận hành / Chủ Nhà xe Đồng Hành` và đã ghi "(cần xác nhận)".
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit: `report/team/01-stakeholder.md` · `report/team/04-team-health-growth.md` (phần hiện trạng) · `report/working/02-pitch-ca-nhan.md` (dòng Đỗ Minh Hiếu) · `report/working/04-diem-ca-nhan.md` (dòng Đỗ Minh Hiếu) · commit `ff032ae`, `384e9c9` (và nhánh `minhiuss`: `a1db25c`, `ec50c46`) · mục này trong `TEAM.md`.
- Điều đã học hoặc cách áp dụng vào dự án:
  - Xếp ma trận theo **quyền và mức quan tâm**, không theo chức danh: `Giám đốc vận hành / Chủ Nhà xe Đồng Hành` tuy là người duyệt cuối nhưng vì đang mong đợi cụ thể (điều kiện dừng, trần 15 triệu) nên thuộc ô Quản lý chặt chứ không phải "Giữ hài lòng".
  - Không đặt người vào Blocker khi chưa quan sát thái độ; ghi rõ "chưa xác định" còn hơn gán sai.
  - Mỗi mức điểm Team Health phải gắn với một **quan sát kiểm được** (`critical = 0` trên 24 ca, `judge_score = 2,00/2,00`, chưa tích hợp Zalo OA thật), không dựa cảm giác; và nhóm nên bàn chỗ **lệch** trước khi chọn việc cải thiện.

### NguyenQuangHuy-2A202603768

- Công việc đã làm và phần bài phụ trách:
  - **Setup:** fork và cấu hình repo chung, tạo 3 GitHub Issues chia việc theo checkpoint, điền phần chuẩn bị dự án trong `README.md` và khung `TEAM.md`.
  - **CP2 · Bài 2 (`report/team/02-pitch-raci.md`) — phụ trách chính:** chọn stakeholder chính `Giám đốc vận hành / Chủ Nhà xe Đồng Hành` và mối lo "AI hứa giữ chỗ khi hết ghế"; viết pitch kết luận trước xin duyệt pilot 90 ngày Mức 0 → Mức 1 trên 1 ca trực; soạn phản biện và câu trả lời 3 lớp chặn; lập RACI 5 dòng.
  - **Quyết định đã ghi trong RACI:** team (`Trưởng nhóm sản phẩm`) giữ A ở dòng "Tạm dừng hệ thống" để dừng được ngay khi `critical ≥ 1`; chỉ dòng "Xin quyết định dùng chính thức" giao A cho Giám đốc vận hành, kèm "(cần xác nhận)".
  - **Phần cá nhân:** pitch 3 câu cho `Nhân viên tổng đài trực ca`; tự chấm Team Health 4 · 4 · 4 · 2 kèm dẫn chứng.
  - **Tổng hợp và soát bài:** merge nhánh của 3 thành viên vào `master`; cập nhật bảng Team Health lên đủ 3/3 phiếu (trung bình, khoảng thấp–cao); chỉnh sơ đồ và bảng vai trò CP3; tick checklist `README.md` trước khi nộp.
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit: `README.md`, `TEAM.md`, `report/team/02-pitch-raci.md`, `report/working/02-pitch-ca-nhan.md`, `report/working/04-diem-ca-nhan.md` · commit `2071981` (setup + CP2), `406dca9` (chỉnh CP2 và pitch cá nhân), `1b6bb08` (Team Health 3/3), `5940de7` (soát CP3, TEAM.md, README).
- Điều đã học hoặc cách áp dụng vào dự án: Biết cách cấu trúc pitch "kết luận trước" gắn số liệu đo thật với giả định cần xác minh để xin duyệt pilot an toàn, đồng thời tách rõ trách nhiệm nội bộ (team giữ A ở việc dừng hệ thống) với thẩm quyền bên ngoài (stakeholder giữ A ở quyết định dùng chính thức) trong RACI.

### LeVanHoang-2A202603357

- Công việc đã làm và phần bài phụ trách:
  - **CP3 · Bài 3 (`report/team/03-ai-team.md`) — phụ trách chính:** Chọn kiến trúc AI team **Tập trung** gắn giai đoạn pilot Mức 0 → Mức 1 (0–3 tháng) và chuẩn bị Mức 2 (3–6 tháng) kèm đủ 3 lập luận (nhu cầu phối hợp, lợi ích, hạn chế cần quản lý); vẽ sơ đồ Mermaid quan hệ giữa 3 vai trò hiện có và các vai trò cần bổ sung; xác định đúng loại team **Stream-aligned** theo Team Topologies cùng đầu ra và phạm vi trách nhiệm; lập bảng thứ tự bổ sung 3 vị trí (1. Kỹ sư tích hợp Zalo OA – thuê ngoài; 2. Cố vấn nghiệp vụ tổng đài & gán nhãn – hợp tác; 3. Kỹ sư Backend API kho ghế – tự tuyển sau cổng ngày 90).
  - **CP4 · Bài 4 (`report/team/04-team-health-growth.md` & `report/working/04-diem-ca-nhan.md`) — phụ trách hoàn thiện kế hoạch 30 ngày & Growth Plan:** Tự chấm điểm 4 khía cạnh (`4 · 4 · 3 · 2`) kèm dẫn chứng quan sát; cập nhật bảng hiện trạng (khi đó có 2/3 phiếu, sau được Nguyễn Quang Huy bổ sung đủ 3/3) và phân tích 2 điểm lệch lớn nhất (*Chất lượng AI* `3–4`, *Tinh thần team* `3–4`) cùng điểm yếu nhất (*Tốc độ ra sản phẩm* `2,0`); lập bảng kế hoạch 30 ngày bám mốc ngày 30 (chốt bản nháp hồ sơ rủi ro trước hạn ngày 45 ở Day 23); xác định năng lực cần nâng (AI PM trên trục **Governance**, L1 → hướng tới L2) và vị trí ưu tiên hỗ trợ khớp Bài 3; xuất bản trực quan 1 trang (`04-team-health-growth.png`).
  - **Phần cá nhân CP1 & CP2 (`report/working/01-stakeholder-ca-nhan.md`, `02-pitch-ca-nhan.md`):** Liệt kê 7 stakeholder ban đầu đủ 5 nhóm vai trò; viết pitch 3 câu cho **Quản lý tổng đài** (Champion 2) về thử nghiệm Mức 0, ngưỡng sửa < 15% và phối hợp chốt 20 ca khó trước tuần 1 + gán nhãn ≥ 200 ca thật trước ngày 30.
  - **Soát chéo CP1 (`report/team/01-stakeholder.md`) & đối chiếu toàn bài:** Kiểm tra đồng nhất tên 7 stakeholder, 3 vai trò RACI và đối chiếu trực tiếp căn cứ Luật Trí tuệ nhân tạo (Điều 9, 11 — tài liệu Day 23) và NĐ 356/2025 (tài liệu Day 22).
  - **Rà soát cuối theo rubric:** chuyển `Phụ trách pháp chế & bảo mật` lên ô ảnh hưởng cao (Thận trọng 1); thống nhất mốc lên Mức 1 ngày 60, cổng ngày 90; ghi rõ giả định trần 15 triệu chỉ gồm chi phí AI & dựng bộ đề/tuân thủ (chưa gồm phí thuê ngoài kỹ sư); làm rõ 24/26 ca trong pitch; xuất bản 1 slide/1 trang (`03-ai-team.png`, `04-team-health-growth.png`).
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit: `report/team/01-stakeholder.png`, `report/team/03-ai-team.md`, `report/team/03-ai-team.png`, `report/team/04-team-health-growth.md`, `report/team/04-team-health-growth.png`, `report/working/01-stakeholder-ca-nhan.md`, `report/working/02-pitch-ca-nhan.md` (dòng Lê Văn Hoàng), `report/working/04-diem-ca-nhan.md` (dòng Lê Văn Hoàng), `TEAM.md` · commit `572836e`, `f890f8e`.
- Điều đã học hoặc cách áp dụng vào dự án: Hiểu cách thiết kế AI team bám sát **giai đoạn và bài toán kinh tế thực tế** thay vì tuyển dàn trải (thuê ngoài/hợp tác ngắn hạn có báo giá duyệt riêng cho nút cổ chai pilot Mức 0–1 bên cạnh trần 15 triệu chi phí AI & dữ liệu, chỉ tự tuyển Backend khi Mức 1 đạt cổng ngày 90 để lên Mức 2 đạt biên ước tính 76%), và biết chuyển độ lệch điểm Team Health giữa góc nhìn kỹ thuật và vận hành thành hành động kiểm chứng được trong 30 ngày.
