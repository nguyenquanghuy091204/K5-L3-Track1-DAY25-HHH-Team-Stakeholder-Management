# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Giám đốc vận hành / Chủ Nhà xe Đồng Hành**
- Mối lo chính: Lo ngại AI trả lời sai giờ chạy hoặc tự khẳng định "đã giữ chỗ" khi xe hết ghế, dẫn đến khách lỡ chuyến, khiếu nại làm mất uy tín nhà xe; đồng thời lo chi phí đầu tư AI phát sinh cao mà không giảm tải được cho tổng đài.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất phê duyệt thử nghiệm (pilot) có kiểm soát **AI Trợ lý đặt vé Zalo (`app-v2`)** trong **90 ngày** trên **1 ca trực** (~1.500 lượt tin/tháng), chạy **Mức 0** (AI trích xuất 8 trường + soạn nháp, tổng đài duyệt 100%) và chỉ chuyển **Mức 1** (AI tự trả lời nhóm hỏi lịch và ngoài phạm vi; tổng đài vẫn duyệt 100% đơn đặt/đổi/hủy) khi đạt đủ cổng chất lượng.
- **Lý do:** (1) Giải phóng tổng đài khỏi các tin nhắn hỏi lịch lặp lại trên 4 tuyến cố định, mục tiêu giảm ≥ 40% thời gian xử lý và phản hồi khách ≤ 2 phút; (2) An toàn vận hành vì AI **không tự đặt vé** và giới hạn rủi ro tài chính với trần ngân sách tối đa **15 triệu đồng** trong 3 tháng pilot.
- **Bằng chứng:** Trên 24 ca kiểm thử offline ở Day 21 (`ngay-21/5-decision.md`), `app-v2` đạt **24/24 ca (100%)** khớp đủ 8/8 trường, điểm chất lượng câu trả lời **2,00/2,00**, **0 lỗi nghiêm trọng (`critical = 0`)**, hiệu chuẩn Judge đạt **7/8 (87,5%)**. Các con số vận hành thực tế (chi phí ước tính 2.170 đ/lượt ở Mức 0 và 1.000 đ/lượt ở Mức 1 theo Day 23; tỷ lệ tổng đài phải sửa < 15%) hiện là **giả định cần xác minh** bằng cách mở rộng bộ đề từ 26 ca lên **≥ 200 ca Zalo thật** và đo trực tiếp trên **≥ 500 hội thoại** trong pilot.
- **Việc cần quyết định:** Đề nghị **Giám đốc vận hành / Chủ nhà xe** phê duyệt phạm vi pilot 1 ca trực (90 ngày), ngân sách trần 15 triệu đồng và cho phép kết nối Zalo OA ở chế độ gợi ý trước khi bắt đầu tuần 1.

**Phản biện có khả năng gặp:** Nếu AI trả lời nhầm giờ chạy hoặc tự hứa "đã giữ chỗ" khiến khách ra bến không có xe thì ai chịu trách nhiệm và xử lý thế nào?

**Câu trả lời:** Hệ thống có 3 lớp chặn cụ thể: (1) Ở Mức 0 và mọi đơn `dat_ve`/`doi_huy` ở Mức 1, AI không tự gửi mà nhân viên tổng đài duyệt 100% trước khi phản hồi; (2) Cài bộ lọc regex chặn cứng từ khóa cấm (`đã đặt`, `đã giữ chỗ`, `thành công`) kèm bảng lịch 4 tuyến 8 khung giờ cố định (đã đạt `critical = 0` trên 24/24 ca ở Day 21); (3) Áp dụng điều kiện dừng cứng: nếu phát hiện ≥ 1 ca lỗi nghiêm trọng trong pilot, Trưởng nhóm sản phẩm và Kỹ sư AI kích hoạt tạm dừng ngay lập tức để tổng đài xử lý tay và rà soát lại prompt.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi pilot, tiêu chí cổng chất lượng và hồ sơ tuân thủ (Điều 9, 11) | Nguyễn Quang Huy, Đỗ Minh Hiếu | Nguyễn Quang Huy (Trưởng nhóm sản phẩm) | Quản lý tổng đài, Phụ trách pháp chế & bảo mật | Giám đốc vận hành / Chủ nhà xe |
| Mở rộng bộ đề chuẩn (≥ 200 ca Zalo thật), tích hợp Zalo OA gợi ý và bộ lọc từ khóa cấm | Lê Văn Hoàng, Đỗ Minh Hiếu | Nguyễn Quang Huy (Trưởng nhóm sản phẩm) | Nhân viên tổng đài trực ca, Bộ phận IT / Zalo OA, Bộ phận điều xe | Quản lý tổng đài |
| Theo dõi chỉ số pilot (≥ 500 hội thoại) và tổng hợp báo cáo tuần | Đỗ Minh Hiếu | Nguyễn Quang Huy (Trưởng nhóm sản phẩm) | Quản lý tổng đài, Nhân viên tổng đài trực ca | Giám đốc vận hành / Chủ nhà xe |
| Tạm dừng hệ thống | Lê Văn Hoàng (Kỹ thuật / AI) | Nguyễn Quang Huy (Trưởng nhóm sản phẩm) | Quản lý tổng đài | Nhân viên tổng đài trực ca, Giám đốc vận hành / Chủ nhà xe |
| Xin quyết định dùng chính thức | Nguyễn Quang Huy (Trưởng nhóm sản phẩm) | Giám đốc vận hành / Chủ nhà xe *(cần xác nhận)* | Quản lý tổng đài, Phụ trách pháp chế & bảo mật | Lê Văn Hoàng, Đỗ Minh Hiếu |

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).