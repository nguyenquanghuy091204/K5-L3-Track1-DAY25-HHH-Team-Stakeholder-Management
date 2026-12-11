# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.
> **Phụ trách chính: Đỗ Minh Hiếu** (CP1). Dự án: **AI Trợ lý đặt vé Zalo — Nhà xe Đồng Hành**, giai đoạn chuẩn bị pilot Mức 0 → Mức 1.

## Ma trận ảnh hưởng – quan tâm

Cơ sở xếp: **ảnh hưởng** = có quyền duyệt/dừng, nắm nguồn lực (xe, ghế, ngân sách) hoặc có tiếng nói với người quyết định. **Quan tâm** = công việc/trách nhiệm của họ bị thay đổi bởi trợ lý, hoặc họ chủ động hỏi về dự án.

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:**<br>• Bộ phận IT / quản trị Zalo OA (trung lập) — quyền đóng/mở kết nối, nhưng không dùng trợ lý hằng ngày | **Quản lý chặt:**<br>• **Giám đốc vận hành / Chủ Nhà xe Đồng Hành** (ủng hộ có điều kiện kiểm soát, Champion 1) — duyệt pilot, ngân sách, kết nối Zalo OA<br>• **Quản lý tổng đài** (ủng hộ, Champion 2) — xếp ca, chịu trách nhiệm chất lượng trả lời |
| **Ảnh hưởng thấp** | **Theo dõi:**<br>• Hành khách đặt vé Zalo và khách ngoài tuyến (trung lập) — bị ảnh hưởng bởi nội dung phản hồi nhưng không tham gia xây hệ thống | **Thông tin đầy đủ:**<br>• **Nhân viên tổng đài trực ca** (thận trọng) — người dùng trực tiếp, phải đọc/sửa mọi bản nháp<br>• **Bộ phận điều xe** (thận trọng) — nguồn dữ liệu lịch 4 tuyến 8 khung giờ, lo báo sai giờ<br>• Phụ trách pháp chế & bảo mật (thận trọng) — rà soát Luật AI Điều 9, 11 và dữ liệu cá nhân của khách |

**Vì sao Giám đốc vận hành / Chủ Nhà xe Đồng Hành ở ô Quản lý chặt, không phải Giữ hài lòng:** tuy là người duyệt cuối, họ ủng hộ mục tiêu giảm tải tổng đài nhưng đặt yêu cầu cụ thể về điều kiện dừng (`critical = 0`) và trần ngân sách ước tính 15 triệu đồng nên cần đi cùng từ đầu, không chỉ báo kết quả ở mốc.

## Đánh giá và chiến lược

Top 2 Champion (ủng hộ và có ảnh hưởng): **Giám đốc vận hành / Chủ Nhà xe Đồng Hành** (ủng hộ hướng pilot có kiểm soát) và **Quản lý tổng đài** (ủng hộ).
Top 2 thận trọng/Blocker: **Nhân viên tổng đài trực ca** và **Bộ phận điều xe**. Chưa có người nào phản đối công khai → **chưa xác định Blocker**, không tự đặt người.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Giám đốc vận hành / Chủ Nhà xe Đồng Hành | Quản lý chặt · **Champion 1** · ủng hộ (có điều kiện) | Được: giảm tải tổng đài, mục tiêu phản hồi ≤ 2 phút / Mất: chịu uy tín nếu AI hứa giữ chỗ mà hết ghế, rủi ro mất trần ngân sách ước tính 15 triệu nếu pilot thất bại | AI tự khẳng định "đã giữ chỗ"/sai giờ chạy → khách lỡ chuyến; chi phí vượt trần | Gửi bản pitch + điều kiện dừng cứng (`critical ≥ 1` là tạm dừng + xử lý tay ngay) để xin phê duyệt phạm vi pilot | Trước tuần 1 của pilot |
| Quản lý tổng đài | Quản lý chặt · **Champion 2** · ủng hộ | Được: giảm việc gõ tay các câu hỏi lịch lặp lại / Mất: phải thêm bước duyệt bản nháp, chịu KPI nếu khách phàn nàn | Bản nháp sai buộc nhân viên sửa nhiều hơn là tự trả lời | Cùng chốt mẫu 20 ca tin nhắn khó nhất để đưa vào bộ đề kiểm thử trước khi chạy ca đầu | Trước tuần 1 của pilot |
| Nhân viên tổng đài trực ca | Thông tin đầy đủ · **Thận trọng 1** · thận trọng | Được: bớt gõ câu lặp / Mất: thêm bước duyệt, lo bị thay thế hoặc chịu trách nhiệm thay AI | AI trả lời sai lịch chạy mà khách tin; phải chịu trách nhiệm cho bản nháp không do mình viết | Ngồi quan sát cùng 1 ca trực (5 phút cuối ca), ghi nhận ca nào trợ lý giúp thật và ca nào làm chậm | Tuần 1 của pilot |
| Bộ phận điều xe | Thông tin đầy đủ · **Thận trọng 2** · thận trọng | Được: khách hỏi đúng lịch chạy hơn / Mất: phải duy trì cập nhật lịch 4 tuyến 8 khung giờ | Lịch thay đổi (thêm/chuyển chuyến) mà trợ lý chưa cập nhật → báo sai giờ | Xin bảng lịch hiện hành dạng bảng tính và thống nhất đầu mối, kênh báo khi có đổi lịch | Trước tuần 1 của pilot |
| Phụ trách pháp chế & bảo mật | Thông tin đầy đủ · thận trọng | Được: kiểm soát rủi ro tuân thủ AI sớm / Mất: thêm việc rà Điều 9, 11 và dữ liệu cá nhân | Tin nhắn khách chứa dữ liệu cá nhân (SĐT, họ tên); thiếu thông báo tương tác AI theo Luật AI Điều 11 | Gửi hồ sơ 1 trang (luồng dữ liệu, ẩn danh SĐT/họ tên, lưu trữ log và vị trí gắn nhãn thông báo AI) để xin rà soát | Trước tuần 1 của pilot |
| Bộ phận IT / quản trị Zalo OA | Giữ hài lòng · trung lập | Được: giảm việc xử lý sự cố nếu quy trình rõ / Mất: thêm việc cấu hình, chịu rủi ro kết nối | Kết nối Zalo OA ở chế độ gợi ý có làm lộ dữ liệu hay quá tải không | Xác nhận quy trình cấp khóa API và kiểm thử chế độ gợi ý (không tự gửi) trước khi mở | Trước tuần 1 của pilot |
| Hành khách đặt vé Zalo và khách ngoài tuyến | Theo dõi · trung lập | Được: nhận phản hồi lịch chạy nhanh hơn / Mất: có thể gặp câu trả lời máy chưa sát ý | Bị trả lời sai giờ hoặc hiểu nhầm đã giữ chỗ dẫn đến lỡ chuyến | Gắn nhãn thông báo tương tác AI, theo dõi tỷ lệ khiếu nại trong ≥ 500 hội thoại pilot và báo cáo hằng tuần | Hằng tuần trong pilot |

**Bản nộp 1 trang:** ma trận 4 ô (7 stakeholder) khớp 100% bảng chiến lược 7 dòng ở trên, gói gọn trong một trang Markdown này.
