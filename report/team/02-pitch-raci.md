# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Giám đốc vận hành / Chủ Nhà xe Đồng Hành**
- Mối lo chính: Lo ngại AI trả lời sai giờ chạy hoặc tự khẳng định "đã giữ chỗ" khi xe hết ghế, dẫn đến khách lỡ chuyến, khiếu nại làm mất uy tín nhà xe; đồng thời lo chi phí đầu tư AI phát sinh cao mà không giảm tải được cho tổng đài.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất phê duyệt thử nghiệm (pilot) có kiểm soát **AI Trợ lý đặt vé Zalo (`app-v2`)** trong **90 ngày** trên **1 ca trực** (ước tính ~1.500 lượt tin/tháng): khởi chạy **Mức 0** (AI trích xuất 8 trường + soạn nháp, tổng đài duyệt 100%) và chỉ chuyển **Mức 1** (AI tự trả lời nhóm `hoi_lich`/`ngoai_pham_vi`; tổng đài vẫn duyệt 100% đơn `dat_ve`/`doi_huy`) khi đạt cổng chất lượng.
- **Lý do:** (1) Giảm tải tin nhắn hỏi lịch lặp lại trên 4 tuyến cố định, mục tiêu giảm ≥ 40% thời gian xử lý và phản hồi ≤ 2 phút; (2) An toàn vì AI **không tự đặt vé** và giới hạn rủi ro với trần ngân sách ước tính tối đa **15 triệu đồng** trong 3 tháng.
- **Bằng chứng:** Trên 24 ca của bộ đề v1.0 chạy offline ở Day 21 (`ngay-21/5-decision.md`), `app-v2` đạt **24/24 ca (100%)** khớp 8/8 trường, điểm `reply` **2,00/2,00**, **0 lỗi nghiêm trọng (`critical = 0`)**; hiệu chuẩn Judge (trên mẫu v1) đạt **7/8 (87,5%)**. Chi phí ước tính từ Day 23 (2.170 đ/lượt ở Mức 0; 1.000 đ/lượt ở Mức 1) và mục tiêu tổng đài sửa < 15% là **giả định cần xác minh** bằng cách mở rộng bộ đề hiện có 26 ca (24 ca v1.0 + 2 ca v1.1 chưa chạy lại) lên **≥ 200 ca Zalo thật** và đo trên **≥ 500 hội thoại** trong pilot.
- **Việc cần quyết định:** Đề nghị **Giám đốc vận hành / Chủ Nhà xe Đồng Hành** phê duyệt phạm vi pilot, mức trần ngân sách trên (chi phí vận hành AI & dựng bộ đề/tuân thủ của pilot; phí thuê ngoài kỹ sư tích hợp nhóm gửi báo giá riêng) và quyền kết nối Zalo OA ở chế độ gợi ý trước tuần 1.

**Phản biện có khả năng gặp:** Nếu AI trả lời nhầm giờ chạy hoặc tự hứa "đã giữ chỗ" khiến khách ra bến không có xe thì ai chịu trách nhiệm và xử lý thế nào?

**Câu trả lời:** Hệ thống có 3 lớp chặn cụ thể: (1) Ở Mức 0 và mọi đơn `dat_ve`/`doi_huy` ở Mức 1, AI không tự gửi mà nhân viên tổng đài duyệt 100% trước khi phản hồi; (2) Cài bộ lọc regex chặn cứng từ khóa cấm (`đã đặt`, `đã giữ chỗ`, `thành công`) kèm bảng lịch 4 tuyến 8 khung giờ cố định (đã đạt `critical = 0` trên 24/24 ca ở Day 21); (3) Áp dụng điều kiện dừng cứng: nếu phát hiện ≥ 1 ca lỗi nghiêm trọng trong pilot, Trưởng nhóm sản phẩm chịu trách nhiệm kích hoạt tạm dừng hệ thống ngay cùng Kỹ sư AI để rà soát prompt, đồng thời tổng đài tiếp nhận xử lý tay cho khách ngay để không sót đơn.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi pilot, tiêu chí cổng chất lượng và hồ sơ tuân thủ (Điều 9, 11) | Trưởng nhóm sản phẩm, Phụ trách QA / Đánh giá | Trưởng nhóm sản phẩm | Quản lý tổng đài, Phụ trách pháp chế & bảo mật | Giám đốc vận hành / Chủ Nhà xe Đồng Hành |
| Mở rộng bộ đề chuẩn (≥ 200 ca Zalo thật), tích hợp Zalo OA gợi ý và bộ lọc từ khóa cấm | Kỹ sư AI, Phụ trách QA / Đánh giá | Trưởng nhóm sản phẩm | Nhân viên tổng đài trực ca, Bộ phận IT / quản trị Zalo OA, Bộ phận điều xe | Quản lý tổng đài |
| Theo dõi chỉ số pilot (≥ 500 hội thoại) và tổng hợp báo cáo tuần | Phụ trách QA / Đánh giá | Trưởng nhóm sản phẩm | Quản lý tổng đài, Nhân viên tổng đài trực ca | Giám đốc vận hành / Chủ Nhà xe Đồng Hành |
| Tạm dừng hệ thống | Kỹ sư AI | Trưởng nhóm sản phẩm | Phụ trách QA / Đánh giá | Quản lý tổng đài, Nhân viên tổng đài trực ca, Giám đốc vận hành / Chủ Nhà xe Đồng Hành |
| Xin quyết định dùng chính thức | Trưởng nhóm sản phẩm | Giám đốc vận hành / Chủ Nhà xe Đồng Hành *(cần xác nhận)* | Quản lý tổng đài, Phụ trách pháp chế & bảo mật | Kỹ sư AI, Phụ trách QA / Đánh giá |

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).