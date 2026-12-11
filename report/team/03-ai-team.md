# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển. **Bản 1 slide trực quan:** [03-ai-team.png](03-ai-team.png).
> **Phụ trách chính: Lê Văn Hoàng** (CP3). Dự án: **AI Trợ lý đặt vé Zalo – Nhà xe Đồng Hành**.

![Bài 3 · Thiết kế AI Team và thứ tự bổ sung 3 vị trí (1 slide)](03-ai-team.png)

- **Giai đoạn dự án:** Đã đánh giá offline `app-v2` (`24/24` ca, `critical = 0`, `ngay-21/5-decision.md`); chuẩn bị **pilot Mức 0 → Mức 1 (0–3 tháng)** trên 1 ca trực (~1.500 lượt/tháng) và hướng tới **Mức 2 nối API kho ghế (3–6 tháng)** để đạt biên ≥ 60% (ước tính 76% theo Day 23, cần xác minh qua pilot).
- **Kiến trúc:** **Tập trung** — **lý do:**
  - *Nhu cầu phối hợp:* Team cần vòng phản hồi ngắn giữa PM, Kỹ sư AI và QA với tổng đài/điều xe để mở rộng bộ đề từ 26 lên ≥ 200 ca Zalo thật, đồng bộ bảng 4 tuyến 8 khung giờ và siết regex chặn từ khóa cấm trước khi lên Mức 1.
  - *Lợi ích của mô hình:* Phù hợp quy mô gọn (3 thành viên nòng cốt) trong trần ngân sách ước tính 15 triệu đồng; thống nhất một bộ chuẩn đánh giá (`all_fields_ok`, `judge_score`, `critical = 0`), tránh trùng lặp công cụ và chi phí quản lý nhiều nhóm nhỏ.
  - *Hạn chế nhóm cần quản lý:* Team tập trung dễ tách rời thực tế ca trực tổng đài và chậm đồng bộ khi lịch chạy đổi theo mùa hoặc kết nối kho ghế ở Mức 2; nhóm kiểm soát bằng họp đối chiếu hằng tuần với Quản lý tổng đài/Điều xe và bổ sung vai trò triển khai tại ca trực ngay tháng 1.
- **Loại team theo Team Topologies:** **Stream-aligned team** — **vì sao phù hợp:** Nhà xe mới triển khai một sản phẩm AI duy nhất phục vụ thẳng luồng đặt vé Zalo, nên cần một đội xuyên suốt đầu–cuối từ xây prompt/eval đến vận hành cùng tổng đài thay vì tách nhóm Platform hay Enabling. **Mục tiêu team sở hữu:**
  - *Đầu ra:* Lên Mức 1 ở cổng ngày 60 và giữ Mức 1 ổn định đến cổng ngày 90 (mục tiêu cần đo trong pilot: giảm ≥ 40% thời gian xử lý, phản hồi ≤ 2 phút, AI tự trả lời ≥ 30% tin, tổng đài sửa < 15%, `critical = 0` trên ≥ 500 hội thoại) và sẵn sàng lên Mức 2 (biên ước tính 76%, 586 đ/lượt theo Day 23, xác minh lại bằng số liệu thật).
  - *Phạm vi trách nhiệm:* Trọn vòng đời sản phẩm gồm bộ đề chuẩn & đánh giá (offline/online), tích hợp Zalo OA & API kho ghế, tuân thủ Luật Trí tuệ nhân tạo (Điều 9, 11 — tài liệu Day 23) & ẩn danh log (NĐ 356/2025 — tài liệu Day 22), giám sát dashboard tuần và quyền kích hoạt tạm dừng hệ thống khi `critical ≥ 1`.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph Core["AI Team · Tập trung · Stream-aligned"]
        PM["Trưởng nhóm sản phẩm (AI PM)<br/>Hiện có"] --> QA["Phụ trách QA / Đánh giá<br/>Hiện có"]
        PM --> AI["Kỹ sư AI<br/>Hiện có"]
        QA <-->|"Chấm chéo ≥ 200 ca thật"| Ops["Cố vấn nghiệp vụ tổng đài<br/>Thiếu hiện tại · Hợp tác"]
        AI -->|"Tích hợp gợi ý, regex, log"| Int["Kỹ sư tích hợp Zalo OA<br/>Thiếu hiện tại · Thuê ngoài"]
        PM -.->|"Sau cổng ngày 90"| BE["Kỹ sư Backend API kho ghế<br/>Cần trong 6 tháng · Tự tuyển"]
        Int -.->|"Bàn giao vận hành"| BE
    end
    subgraph Ext["Stakeholder & Hệ thống phối hợp"]
        Zalo["IT / quản trị Zalo OA & Ca trực tổng đài<br/>(Mức 0 → Mức 1)"]
        Dispatch["Bộ phận điều xe<br/>Cập nhật lịch 4 tuyến 8 khung giờ"]
        Legal["Phụ trách pháp chế & bảo mật<br/>Phối hợp rà Điều 9, 11"]
    end
    Int --> Zalo
    Dispatch -->|"Bảng lịch chuẩn"| Ops
    PM -.->|"Gửi hồ sơ rà soát"| Legal
    BE -.->|"Mức 2 (tháng 3–6)"| Zalo
```

| Vai trò | Hiện tại | Sau 6 tháng | Trách nhiệm chính |
| --- | --- | --- | --- |
| Trưởng nhóm sản phẩm (AI PM) | **Có** (Nguyễn Quang Huy) | **Cần có** (đã có) | Sở hữu phạm vi pilot, cổng ngày 30/60/90, ngân sách ước tính 15 triệu, hồ sơ tuân thủ và giữ `A` nội bộ trong RACI |
| Kỹ sư AI (AI Engineer) | **Có** (Lê Văn Hoàng) | **Cần có** (đã có) | Tinh chỉnh prompt `app-v2`, regex chặn từ khóa cấm, tối ưu token và kích hoạt dừng kỹ thuật khi `critical ≥ 1` |
| Phụ trách QA / Đánh giá | **Có** (Đỗ Minh Hiếu) | **Cần có** (đã có) | Quản trị bộ đề (26 → ≥ 200 → ≥ 500 ca), hiệu chuẩn Judge (≥ 85%), online eval tuần và bắt ca biên/lệch giờ |
| Kỹ sư tích hợp Zalo OA & Triển khai | **Thiếu** | **Cần có** (bàn giao sang Backend) | Kết nối Zalo OA chế độ gợi ý, dựng hàng chờ duyệt, ẩn danh SĐT/họ tên trong log và hỗ trợ ca trực |
| Cố vấn nghiệp vụ tổng đài & Gán nhãn | **Thiếu** | **Cần có** (duy trì bán thời gian) | Chốt 20 ca khó, chấm chéo ≥ 200 ca Zalo thật (khớp ≥ 90%) và phối hợp Điều xe cập nhật lịch 4 tuyến 8 khung giờ |
| Kỹ sư Backend / Tích hợp API kho ghế | **Chưa bắt buộc** *(cần từ tháng 3–6)* | **Cần có (còn thiếu · tuyển sau ngày 90)** | Xây API kho ghế thời gian thực cho Mức 2, dựng đường lùi về Mức 1 < 15 phút và giám sát ổn định |
| Phụ trách pháp chế & bảo mật *(phối hợp)* | **Có (ngoài team)** | **Phối hợp định kỳ** | Rà hồ sơ rủi ro (Điều 9), kiểm nhãn tương tác AI (Điều 11) và kiểm toán ẩn danh dữ liệu khách |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí (thời điểm) | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | **Kỹ sư tích hợp Zalo OA & Triển khai** *(hiện tại · tháng 1–2)* | **Thuê ngoài** *(theo gói ngắn hạn)* | Nút cổ chai số 1 hiện tại (*Tốc độ ra sản phẩm* 2/5) là `app-v2` mới chạy offline, chưa kết nối vào Zalo OA của tổng đài. Thuê ngoài theo gói giúp đưa Mức 0 lên ca trực trong 30 ngày. *Giả định cần xác minh:* trần 15 triệu ở Day 23 chỉ phủ chi phí vận hành AI & dựng bộ đề/tuân thủ (~9,8 triệu vận hành Mức 0 + ~5,2 triệu bộ đề & tuân thủ), chưa gồm nhân sự thuê ngoài nên cần báo giá và xin duyệt riêng trước tuần 1. |
| 2 | **Cố vấn nghiệp vụ tổng đài & Gán nhãn** *(hiện tại · tháng 1–2)* | **Hợp tác** *(nội bộ nhà xe · 2 tổng đài viên, ~4 giờ/tuần)* | Để lên Mức 1 ở ngày 60, bộ đề phải tăng từ 26 lên ≥ 200 ca Zalo thật (2 người chấm khớp ≥ 90%) và lịch chuẩn phải được cập nhật. Hợp tác với tổng đài/điều xe giúp dữ liệu sát tin nhắn thật, giảm phản kháng khi dùng thử và không tốn chi phí tuyển mới. |
| 3 | **Kỹ sư Backend / Tích hợp API kho ghế** *(trong 6 tháng · sau cổng ngày 90)* | **Tự tuyển** *(khi được duyệt Mức 2)* | Theo ước tính Day 23 (cần xác minh), Mức 0–1 chỉ đạt biên 10%–58%; phải lên Mức 2 nối API kho ghế thời gian thực (đường lùi < 15 phút) mới đạt biên 76% (586 đ/lượt). Xếp thứ 3 để không gánh lương cố định trước cổng ngày 90; tự tuyển để làm chủ hạ tầng kho ghế lâu dài. |
