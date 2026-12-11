# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất. **Bản 1 ảnh trực quan:** [01-stakeholder.png](01-stakeholder.png).
> **Phụ trách chính: Đỗ Minh Hiếu** (CP1). Dự án: **AI Trợ lý đặt vé Zalo — Nhà xe Đồng Hành**, giai đoạn chuẩn bị pilot Mức 0 → Mức 1.

![Bài 1 · Ma trận Stakeholder và chiến lược hành động (1 trang)](01-stakeholder.png)

## Ma trận ảnh hưởng – quan tâm

Cơ sở xếp: **ảnh hưởng** = có quyền duyệt/dừng, nắm nguồn lực (xe, ghế, ngân sách) hoặc có tiếng nói với người quyết định. **Quan tâm** = công việc/trách nhiệm của họ bị thay đổi bởi trợ lý, hoặc họ chủ động hỏi về dự án.

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:**<br>• Bộ phận IT / quản trị Zalo OA (trung lập) — quyền đóng/mở kết nối, nhưng không dùng trợ lý hằng ngày | **Quản lý chặt:**<br>• **Giám đốc vận hành / Chủ Nhà xe Đồng Hành** (ủng hộ có điều kiện kiểm soát, Champion 1) — duyệt pilot, ngân sách, kết nối Zalo OA<br>• **Quản lý tổng đài** (ủng hộ, Champion 2) — xếp ca, chịu trách nhiệm chất lượng trả lời<br>• **Phụ trách pháp chế & bảo mật** (thận trọng, Thận trọng 1) — có quyền yêu cầu dừng pilot nếu thiếu hồ sơ Luật AI Điều 9, 11 hoặc xử lý sai dữ liệu cá nhân của khách |
| **Ảnh hưởng thấp** | **Theo dõi:**<br>• Hành khách đặt vé Zalo và khách ngoài tuyến (trung lập) — bị ảnh hưởng bởi nội dung phản hồi nhưng không tham gia xây hệ thống | **Thông tin đầy đủ:**<br>• **Nhân viên tổng đài trực ca** (thận trọng, Thận trọng 2) — người dùng trực tiếp, phải đọc/sửa mọi bản nháp<br>• **Bộ phận điều xe** (thận trọng) — nguồn dữ liệu lịch 4 tuyến 8 khung giờ, lo báo sai giờ |

**Vì sao Giám đốc vận hành / Chủ Nhà xe Đồng Hành ở ô Quản lý chặt, không phải Giữ hài lòng:** tuy là người duyệt cuối, họ ủng hộ mục tiêu giảm tải tổng đài nhưng đặt yêu cầu cụ thể về điều kiện dừng (`critical = 0`) và trần ngân sách ước tính 15 triệu đồng nên cần đi cùng từ đầu, không chỉ báo kết quả ở mốc.

**Vì sao Pháp chế & bảo mật ở ô ảnh hưởng cao:** không dùng trợ lý hằng ngày nhưng có quyền chặn pilot nếu thiếu nhãn thông báo tương tác AI (Luật Trí tuệ nhân tạo Điều 11 — tài liệu Day 23) hoặc xử lý sai dữ liệu cá nhân (NĐ 356/2025, Đ.4 — tài liệu Day 22); rà soát hồ sơ là trách nhiệm trực tiếp của họ nên quan tâm cao.

## Đánh giá và chiến lược

Top 2 Champion (ủng hộ và có ảnh hưởng): **Giám đốc vận hành / Chủ Nhà xe Đồng Hành** (ủng hộ hướng pilot có kiểm soát) và **Quản lý tổng đài** (ủng hộ).
Top 2 thận trọng/Blocker: **Phụ trách pháp chế & bảo mật** (ảnh hưởng cao, có quyền chặn) và **Nhân viên tổng đài trực ca** (người dùng trực tiếp, quyết định pilot có được dùng thật hay không). Bộ phận điều xe cũng thận trọng nhưng ảnh hưởng thấp hơn. Chưa có người nào phản đối công khai → **chưa xác định Blocker**, không tự đặt người.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Giám đốc vận hành / Chủ Nhà xe Đồng Hành | Quản lý chặt · **Champion 1** · ủng hộ (có điều kiện) | Được: giảm tải tổng đài, mục tiêu phản hồi ≤ 2 phút / Mất: chịu uy tín nếu AI hứa giữ chỗ mà hết ghế, rủi ro mất trần ngân sách chi phí AI & bộ đề ước tính 15 triệu nếu pilot thất bại | AI tự khẳng định "đã giữ chỗ"/sai giờ chạy → khách lỡ chuyến; chi phí vượt trần | Gửi bản pitch + điều kiện dừng cứng (`critical ≥ 1` là tạm dừng + xử lý tay ngay) để xin phê duyệt phạm vi pilot | Trước tuần 1 của pilot |
| Quản lý tổng đài | Quản lý chặt · **Champion 2** · ủng hộ | Được: giảm việc gõ tay các câu hỏi lịch lặp lại / Mất: phải thêm bước duyệt bản nháp, chịu KPI nếu khách phàn nàn | Bản nháp sai buộc nhân viên sửa nhiều hơn là tự trả lời | Cùng chốt mẫu 20 ca tin nhắn khó nhất để đưa vào bộ đề kiểm thử trước khi chạy ca đầu | Trước tuần 1 của pilot |
| Nhân viên tổng đài trực ca | Thông tin đầy đủ · **Thận trọng 2** · thận trọng | Được: bớt gõ câu lặp / Mất: thêm bước duyệt, lo bị thay thế hoặc chịu trách nhiệm thay AI | AI trả lời sai lịch chạy mà khách tin; phải chịu trách nhiệm cho bản nháp không do mình viết | Ngồi quan sát cùng 1 ca trực (5 phút cuối ca), ghi nhận ca nào trợ lý giúp thật và ca nào làm chậm | Tuần 1 của pilot |
| Bộ phận điều xe | Thông tin đầy đủ · thận trọng | Được: khách hỏi đúng lịch chạy hơn / Mất: phải duy trì cập nhật lịch 4 tuyến 8 khung giờ | Lịch thay đổi (thêm/chuyển chuyến) mà trợ lý chưa cập nhật → báo sai giờ | Xin bảng lịch hiện hành dạng bảng tính và thống nhất đầu mối, kênh báo khi có đổi lịch | Trước tuần 1 của pilot |
| Phụ trách pháp chế & bảo mật | Quản lý chặt · **Thận trọng 1** · thận trọng | Được: kiểm soát rủi ro tuân thủ AI sớm / Mất: thêm việc rà Điều 9, 11 và dữ liệu cá nhân | Tin nhắn khách chứa dữ liệu cá nhân (SĐT, họ tên); thiếu thông báo tương tác AI theo Luật AI Điều 11 | Mời cùng chốt checklist tuân thủ và gửi hồ sơ 1 trang (luồng dữ liệu, ẩn danh SĐT/họ tên, lưu log, vị trí nhãn thông báo AI); xin xác nhận bằng văn bản trước khi chạy Mức 0 | Trước tuần 1 của pilot |
| Bộ phận IT / quản trị Zalo OA | Giữ hài lòng · trung lập | Được: giảm việc xử lý sự cố nếu quy trình rõ / Mất: thêm việc cấu hình, chịu rủi ro kết nối | Kết nối Zalo OA ở chế độ gợi ý có làm lộ dữ liệu hay quá tải không | Xác nhận quy trình cấp khóa API và kiểm thử chế độ gợi ý (không tự gửi) trước khi mở | Trước tuần 1 của pilot |
| Hành khách đặt vé Zalo và khách ngoài tuyến | Theo dõi · trung lập | Được: nhận phản hồi lịch chạy nhanh hơn / Mất: có thể gặp câu trả lời máy chưa sát ý | Bị trả lời sai giờ hoặc hiểu nhầm đã giữ chỗ dẫn đến lỡ chuyến | Gắn nhãn thông báo tương tác AI, theo dõi tỷ lệ khiếu nại trong ≥ 500 hội thoại pilot và báo cáo hằng tuần | Hằng tuần trong pilot |

Ma trận 4 ô và bảng chiến lược dùng cùng 7 stakeholder.
