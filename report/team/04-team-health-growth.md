# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md). **Bản 1 trang trực quan:** [04-team-health-growth.png](04-team-health-growth.png).
> **Tổng hợp hiện trạng: Đỗ Minh Hiếu (Nguyễn Quang Huy cập nhật đủ 3/3 phiếu); Kế hoạch 30 ngày & Growth Plan: Lê Văn Hoàng.**

![Bài 4 · Team Health & Growth Plan 30 ngày (1 trang)](04-team-health-growth.png)

## Hiện trạng

Điểm tổng hợp tính trên đủ **3/3 phiếu cá nhân** (Đỗ Minh Hiếu, Lê Văn Hoàng, Nguyễn Quang Huy) từ [phiếu điểm cá nhân](../working/04-diem-ca-nhan.md).

| Khía cạnh | Điểm từng người *(Hiếu · Hoàng · Huy)* | Trung bình | Thấp – cao | Ghi chú / bằng chứng quan sát |
| --- | --- | ---: | --- | --- |
| Chất lượng AI | 3 · 4 · 4 | **3,7** | 3–4 | `app-v2` đạt `24/24` (100%), `judge_score = 2,00/2,00`, `critical = 0` trên Dataset v1.0 (`ngay-21/5-decision.md`), nhưng 2 ca mới `A25`, `A26` (v1.1) chưa eval lại và bộ đề 26 ca còn cách xa ngưỡng ≥ 200 ca Zalo thật; cần kiểm tay mẫu trên hội thoại thật. |
| Tiến độ | 4 · 4 · 4 | **4,0** | 4–4 | Giữ đúng các mốc: Day 21 chốt Ship `app-v2`, Day 23 hoàn thành lộ trình 3 tầng, Day 25 chia 3 issue rõ ràng và hoàn thiện đủ CP1–CP4; còn trễ bước kết nối kỹ thuật cho pilot thật. |
| Tinh thần team | 4 · 3 · 4 | **3,7** | 3–4 | Nhóm đối chiếu số liệu thẳng thắn theo `ngay-21/5-decision.md` và `ngay-23/2-muc-tu-dong.md`, chủ động soát chéo dữ liệu thật; tuy nhiên nhịp cập nhật giữa các thành viên còn lệch giờ nên cần phiên đồng bộ cố định hằng tuần. |
| Tốc độ ra sản phẩm | 2 · 2 · 2 | **2,0** | 2–2 | **Điểm thấp nhất toàn bảng (3/3 đồng thuận):** chưa kết nối **Zalo OA thật** ở chế độ gợi ý, chưa có hàng chờ duyệt và chưa chạy pilot nên nhân viên tổng đài chưa chạm vào trợ lý dù prompt `app-v2` đã chốt từ Day 21. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Hai khía cạnh lệch lớn nhất (cùng chênh **1 điểm**, khoảng `3–4`) là **Chất lượng AI** và **Tinh thần team**. Ở *Chất lượng AI*, góc nhìn sản phẩm & kỹ thuật (4đ) đánh giá cao bước nhảy offline `45,8% → 100%`, trong khi góc nhìn QA/vận hành (3đ) thận trọng vì bộ đề 26 ca quá nhỏ và chưa có dữ liệu Zalo thật. Ở *Tinh thần team*, nhóm thẳng thắn khi soát số (4đ) nhưng còn thiếu phiên đồng bộ cố định hằng tuần để mọi người cập nhật cùng nhịp (3đ). Gắn cùng điểm yếu nhất *Tốc độ ra sản phẩm* (`2,0`), nhóm chốt **3 điều cần cải thiện trong 30 ngày**: (1) đưa `app-v2` chạy thử trên Zalo OA gợi ý; (2) mở rộng bộ đề 26 → ≥ 200 ca thật và chạy lại `A25–A26`; (3) chuẩn hóa nhịp đồng bộ tuần kèm hồ sơ tuân thủ Điều 9, 11.

## Kế hoạch 30 ngày

| 3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành (trước ngày 30) |
| --- | --- | --- | --- |
| **1. Đẩy tốc độ ra sản phẩm** *(2,0/5)* | Tích hợp `app-v2` vào Zalo OA chế độ gợi ý (không tự gửi), dựng hàng chờ duyệt, cài regex chặn từ khóa cấm (`đã đặt`, `đã giữ chỗ`, `thành công`), gắn nhãn AI (Điều 11) và ẩn danh SĐT/họ tên trong log | Kỹ sư AI *(Lê Văn Hoàng · phối hợp Kỹ sư tích hợp thuê ngoài & IT Zalo OA)* | Bản Mức 0 chạy ổn định trên 1 ca trực thử nội bộ; 100% hội thoại có thông báo tương tác AI; 0 ca lộ SĐT/họ tên trong log; regex chặn 100% từ khóa cấm |
| **2. Thu hẹp khoảng trống chất lượng AI** *(lệch 3–4)* | Chạy hồi quy lại `A25`, `A26` (v1.1), chốt 20 ca khó cùng Quản lý tổng đài và gán nhãn bổ sung ≥ 174 ca Zalo thật ẩn danh (2 người chấm độc lập) để đạt bộ đề chuẩn phủ đủ 6 nhóm tình huống | Phụ trách QA / Đánh giá *(Đỗ Minh Hiếu · phối hợp Quản lý tổng đài & 2 tổng đài viên)* | Đạt bộ đề chuẩn ≥ 200 ca Zalo thật, độ khớp 2 người chấm ≥ 90%, chạy `app-v2` đạt `all_fields_ok` ≥ 85%, `critical = 0` và hiệu chuẩn Judge ≥ 85% |
| **3. Đồng bộ nhịp team & hồ sơ tuân thủ** *(lệch 3–4)* | Duy trì họp chốt trở ngại 15 phút cuối mỗi tuần (đủ 3/3 thành viên), chấm lại Team Health định kỳ cuối tháng và hoàn thiện bản nháp hồ sơ phân loại rủi ro AI (Điều 9) gửi Pháp chế rà soát trước cổng ngày 30 | Trưởng nhóm sản phẩm *(Nguyễn Quang Huy)* | Có đủ 4 biên bản rà soát tuần (rõ người xử lý & hạn), bảng chấm lại Team Health cuối tháng (đủ 3/3 phiếu) và bản nháp hồ sơ rủi ro Điều 9 đã gửi Pháp chế |

- **Một năng lực cần nâng cho một vai trò:** **Trưởng nhóm sản phẩm (AI PM)** nâng năng lực trên trục **Governance** (Quản trị & Tuân thủ AI), từ **L1 (AI Literate)** hướng tới **L2 (AI Practitioner)** *(lộ trình thực hành, không mặc định đạt cấp ngay trong 30 ngày)*. *Hoạt động phát triển cụ thể:* tự lập checklist kiểm tuân thủ Luật Trí tuệ nhân tạo (Điều 9 phân loại rủi ro, Điều 11 minh bạch tương tác AI — tài liệu Day 23), quy trình ẩn danh dữ liệu cá nhân (NĐ 356/2025, Đ.4 — tài liệu Day 22) và phản biện hồ sơ 1 trang cùng Phụ trách pháp chế & bảo mật trước ngày 30 (làm nền cho hạn hoàn tất phân loại rủi ro ngày 45 ở Day 23; hiện sẵn sàng đánh giá tuân thủ mới đạt `0,3`).
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư tích hợp Zalo OA & Triển khai** *(thuê ngoài theo gói ngắn hạn 30–60 ngày — khớp vị trí ưu tiên #1 tại [Bài 3](03-ai-team.md))*. *Lý do:* giải quyết trực tiếp điểm yếu nhất *Tốc độ ra sản phẩm (2,0/5)*, đưa `app-v2` từ đánh giá offline lên chế độ gợi ý chạy thật trên Zalo OA kịp cổng ngày 30 (phí thuê ngoài báo giá và duyệt riêng, ngoài trần 15 triệu chi phí AI).
