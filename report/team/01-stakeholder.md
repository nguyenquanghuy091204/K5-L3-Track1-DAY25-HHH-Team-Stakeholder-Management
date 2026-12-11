# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.
> **Phụ trách chính: Đỗ Minh Hiếu** (CP1). Dự án: **AI Trợ lý đặt vé Zalo — Nhà xe Đồng Hành**, giai đoạn chuẩn bị pilot Mức 0 → Mức 1.

## Ma trận ảnh hưởng – quan tâm

Cơ sở xếp: **ảnh hưởng** = có quyền duyệt/dừng, nắm nguồn lực (xe, ghế, ngân sách) hoặc có tiếng nói với người quyết định. **Quan tâm** = công việc/trách nhiệm của họ bị thay đổi bởi trợ lý, hoặc họ chủ động hỏi về dự án.

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:**<br>• Bộ phận IT / quản trị Zalo OA (thận trung lập) — quyền đóng/mở kết nối, nhưng không dùng trợ lý hằng ngày<br>• Chủ nhà xe ngoài tuyến (trung lập) — nắm ghế thật, không tham gia pilot | **Quản lý chặt:**<br>• **Giám đốc vận hành / Chủ Nhà xe Đồng Hành** (thận trọng, Champion 1) — duyệt pilot, ngân sách, kết nối Zalo OA<br>• **Quản lý tổng đài** (ủng hộ, Champion 2) — xếp ca, chịu trách nhiệm chất lượng trả lời |
| **Ảnh hưởng thấp** | **Theo dõi:**<br>• Khách ngoài tuyến (trung lập)<br>• Bộ phận kế toán/hoá đơn (trung lập) | **Thông tin đầy đủ:**<br>• **Nhân viên tổng đài trực ca** (thận trọng) — người dùng trực tiếp, phải đọc/sửa mọi bản nháp<br>• **Bộ phận điều xe** (thận trọng) — truyền lịch chạy thật vào hệ thống, lo báo sai giờ<br>• Phụ trách pháp chế & bảo mật (thận trọng) — Luật AI Điều 9, 11 và dữ liệu cá nhân của khách |

**Vì sao Giám đốc vận hành ở ô Quản lý chặt, không phải Giữ hài lòng:** tuy là người duyệt cuối, họ đang mong muốn cụ thể — có điều kiện dừng (`critical = 0`) và trần ngân sách 15 triệu — nên phải đi cùng từ đầu, không chỉ báo kết quả ở mốc.

## Đánh giá và chiến lược

Top 2 Champion: **Giám đốc vận hành / Chủ nhà xe** và **Quản lý tổng đài**.
Top 2 thận trọng/Blocker: **Nhân viên tổng đài trực ca** và **Bộ phận điều xe**. Chưa có người nào phản đối công khai → **chưa xác định Blocker**, không tự đặt người.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Giám đốc vận hành / Chủ nhà xe | Quản lý chặt · **Champion 1** · thận trọng | Được: giảm tải tổng đài, phản hồi khách ≤ 2 phút / Mất: chịu uy tín nếu AI hứa giữ chỗ mà hết ghế, mất ngân sách 15 triệu nếu pilot thất bại | AI tự khẳng định "đã giữ chỗ"/sai giờ chạy → khách lỡ chuyến; chi phí vượt trần | Gửi 1 trang điều kiện dừng cứng: phát hiện ≥ 1 ca lỗi nghiêm trọng là tạm dừng + xử lý tay ngay (**Chủ nhật 20:00**), trước lúc xin duyệt sáng **thứ Hai** | Trước tuần 1 của pilot |
| Quản lý tổng đài | Quản lý chặt · **Champion 2** · ủng hộ | Được: giảm việc gõ tay các câu hỏi lịch lặp lại / Mất: phải thêm bước duyệt bản nháp, chịu KPI nếu khách phàn nàn | Bản nháp sai buộc nhân viên sửa nhiều hơn là tự trả lời | Cùng chốt mẫu 20 ca tin nhắn khó nhất tuần này để đưa vào bộ đề trước pilot (**thứ Ba**) | Tuần 1 |
| Nhân viên tổng đài trực ca | Thông tin đầy đủ · **Thận trọng 1** · thận trọng | Được: bớt gõ câu lặp / Mất: thêm bước duyệt, sợ bị thay bằng AI | AI trả lời sai lịch chạy mà khách tin; phải chịu trách nhiệm cho bản nháp không do mình viết | Ngồi cùng 1 ca quan sát (5 phút cuối ca), ghi ca nào trợ lý làm chậm/giúp thật (**thứ Tư**) | Tuần 1 |
| Bộ phận điều xe | Thông tin đầy đủ · **Thận trọng 2** · thận trọng | Được: khách hỏi đúng thông tin hơn / Mất: phải giữ lịch 4 tuyến 8 khung giờ luôn đúng | Lịch thay đổi (thêm/chuyển chuyến) mà trợ lý không biết → báo giờ đã huỷ. Day 21 cho thấy 3 ca (`A04`, `A16`, `A17`) đã điền giờ ngoài lịch và xác nhận "đã ghi nhận chuyến 08:00" — chỉ đúng lại được vì prompt v2 mang sẵn bảng lịch, nên lịch sai là app sai ngay | Xin bảng lịch hiện hành dạng bảng tính + thoả thuận ai ký bản lịch mới và báo qua kênh nào (**thứ Ba**) | Tuần 1 |
| Phụ trách pháp chế & bảo mật | Thông tin đầy đủ · thận trọng | Được: bản đánh giá rủi ro AI sớm, đúng hồ sơ / Mất: thêm việc rà Điều 9, 11 và dữ liệu cá nhân | Tin nhắn khách là dữ liệu cá nhân; thiếu thông báo "AI đang hỗ trợ" theo Luật AI Điều 11 | Nhận 1 trang: dữ liệu lấy gì, lưu ở đâu, bao lâu, bật nhãn "AI hỗ trợ" ở đâu (**thứ Năm**) | Tuần 1 |
| Bộ phận IT / quản trị Zalo OA | Giữ hài lòng · trung lập | Được: ít việc hơn nếu ổn / Mất: thêm việc cấu hình, chịu rủi ro kết nối | Kết nối Zalo OA ở chế độ gợi ý có làm lộ dữ liệu hay quá tải không | Xác nhận hạn sinh khoá API và chế độ gợi ý trước khi mở (**thứ Hai**) | Tuần 1 |
| Khách đi xe / khách ngoài tuyến | Theo dõi · trung lập | Được: trả lời nhanh hơn / Mất: có thể nhận câu trả lời do máy soạn | Bị trả lời sai giờ, mất chuyến | Theo dõi khiếu nại trong 500 hội thoại pilot, báo cáo hằng tuần cho quản lý tổng đài | Trong pilot |

**Bản nộp 1 trang:** ma trận 4 ô + bảng 7 dòng ở trên, đã gói trong một trang Markdown này.
