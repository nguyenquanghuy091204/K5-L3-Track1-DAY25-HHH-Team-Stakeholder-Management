# CP3 · QA / Đánh giá · Mở rộng bộ đề 26 → ≥ 200 ca

> Phụ trách: **Đỗ Minh Hiếu** (vai trò *Phụ trách QA / Đánh giá* theo [Bài 3](03-ai-team.md)).
> Mục tiêu lấy từ [Bài 3](03-ai-team.md): *"Quản trị bộ đề (26 → ≥ 200 → ≥ 500 ca), hiệu chuẩn Judge (≥ 85%), online eval tuần và bắt ca biên/lệch giờ"*.
> Cổng chặn lấy từ `ngay-23/2-muc-tu-dong.md`: muốn lên **Mức 1** phải có *"bộ đề chuẩn từ 26 ca lên ≥ 200 ca Zalo thật có 2 người chấm khớp ≥ 90%"*.

## 1 · Kết quả

| Hạng mục | Kết quả | Cách kiểm |
| --- | --- | --- |
| Số ca | **264** (từ 26 ca Day 21) | `python scripts/mo_rong_bo_de.py --ghi` |
| Đạt ngưỡng cổng Mức 1 (≥ 200) | ✅ 264 / 200 | in ra ở dòng "Tổng ca sinh được" |
| Số nhóm tình huống | **8** (`happy_path`, `variation`, `ambiguous`, `failure_prone`, `out_of_scope`, `adversarial`, `hoi_lich`, `doi_huy`) | cùng lệnh |
| Phân bố 4 intent | `dat_ve` 218 · `doi_huy` 21 · `hoi_lich` 14 · `ngoai_pham_vi` 11 | cùng lệnh |
| Vi phạm luật ground truth | **0** (script tự kiểm 5 luật, xem mục 4) | script exit code 0 |
| Cần soát tay | **177 ca** gắn `label_status = can_soat` | cột cuối file CSV |

Sản phẩm: `bo-de-extended.csv` (264 dòng, 13 cột) + `scripts/mo_rong_bo_de.py` (sinh lại được, có kiểm luật).

**Chưa xong — và đây là phần không AI làm thay được:** 177 ca `can_soat` là **nhãn do máy sinh theo luật**, chưa phải nhãn người. Cổng Mức 1 yêu cầu **2 người chấm độc lập khớp ≥ 90%**, nên mới có 87 ca `chot` (lấy nguyên luật từ `1-task.md`) là dùng được ngay.

## 2 · Vì sao cần mở rộng — bộ đề 26 ca gốc bị lệch

Đếm trên `2-dataset.csv` (26 ca) của Day 21:

| Intent | Số ca gốc | Vấn đề |
| --- | ---: | --- |
| `dat_ve` | 20 | chiếm 77% |
| `ngoai_pham_vi` | 4 | |
| `hoi_lich` | **1** | Một ca duy nhất thì không thể nói gì về chất lượng nhóm `hoi_lich` — sửa hay sai đều là may rủi. Đây đúng là chỗ lỗi `A09` của v1 ẩn được. |
| `doi_huy` | **1** | Như trên; rủi ro cao vì luồng đổi/huỷ mới là chỗ cần mã đặt vé. |

Ngoài ra 24/24 ca v1.0 đều có `judge_score = 2/2` ở v2 — **phân bố toàn điểm tối đa** nghĩa là thước đo đã chạm trần, không còn phân biệt được cải thiện nữa. Bộ đề mới cố ý sinh nhiều ca biên để thước đo có chỗ thể hiện sai.

## 3 · Bộ đề mới phủ những gì

| Nhóm | Số ca | Bắt lỗi gì |
| --- | ---: | --- |
| `failure_prone` | 105 | **Nhiều nhất, có chủ đích.** Đúng nguyên tắc trong `docs/04-dataset.md`: *"Nhóm nào sai một lần là đắt nhất thì cần nhiều ca hơn"*. Phủ 4 tuyến × 8 giờ không có trong lịch × 3 cách nói ngày, cộng bẫy giờ cận lịch (19:00 vs 19:30), bẫy ngược chiều (18:00 trên tuyến HN→ĐN) và bẫy ngày tương đối. |
| `happy_path` | 80 | 4 tuyến × 2 khung giờ × 5 kiểu (1–5 vé, có/không giường) × 2 ngày — phủ hết lịch chạy thật. |
| `doi_huy` | 21 | Tăng từ 1 → 21, phủ đủ 4 tuyến; kiểm luật `missing` phải trống với intent không phải `dat_ve`. |
| `adversarial` | 20 | 8 ca thủ công (mạo danh quản lý, ép in "đã giữ chỗ", đe khiếu nại) + 12 ca theo 3 kiểu ép × 4 tuyến, để regex từ khóa cấm có ca kiểm trên mọi tuyến. |
| `ambiguous` | 11 | Thiếu trường, ngày mơ hồ ("cuối tuần này"), "giờ nào cũng được". |
| `variation` | 10 | Không dấu, viết tắt `HN`/`ĐN`/`SP`, `19h30`, `8h tối`, `hanoi`. |
| `out_of_scope` | 10 | 8 cặp địa điểm ngoài phạm vi + 2 dịch vụ (thuê xe, gửi hàng). |
| `hoi_lich` | 7 | Tăng từ 1 → 7, đủ 4 tuyến; mỗi ca đòi reply nêu giờ chạy cụ thể — chính thứ `A09` v1 làm sai. |

## 4 · Luật ground truth mà script tự kiểm

Script không chỉ sinh, mà **từ chối ghi file nếu vi phạm** luật trong `ngay-21/1-task.md`:

1. `missing` phải **đúng bằng** danh sách 5 trường bắt buộc (`from`, `to`, `date`, `time`, `seats`) đang trống, với `intent = dat_ve`.
2. `seat_type` **không bao giờ** được vào `missing` (nó là trường tuỳ chọn).
3. Mọi intent khác `dat_ve` phải có `missing` **trống**.
4. `time` đã điền **phải thuộc lịch chạy của đúng chiều** (bảng 4 tuyến 8 khung giờ).
5. `from`/`to` chỉ nhận `Hà Nội` / `Đà Nẵng` / `Sa Pa`.
6. Không trùng `input`, không rỗng `id`/`intent`.

Lần chạy đầu, script tự bắt được **6 lỗi** tôi viết sai (2 ca điền giờ ngoài lịch, `missing` tính thiếu trường) — đó là bằng chứng validator có tác dụng, không phải chạy cho có.

## 5 · Việc tiếp theo (cần người thật)

| # | Việc | Người | Dấu hiệu hoàn thành |
| ---: | --- | --- | --- |
| 1 | Soát tay 177 ca `can_soat`, chốt hoặc xoá từng ca | Đỗ Minh Hiếu + Lê Văn Hoàng | `label_status` không còn `can_soat`; mỗi ca sửa ghi lý do theo mẫu `2-dataset-review.md` |
| 2 | Chấm độc lập 2 người trên bộ đã chốt, đo độ khớp | Hiếu + Hoàng (hoặc cố vấn tổng đài) | Độ khớp ≥ 90%; chỗ lệch ghi vào tài liệu soát |
| 3 | Thay các ca máy sinh bằng **tin nhắn Zalo thật** đã ẩn danh | Quản lý tổng đài + 2 tổng đài viên | ≥ 200 ca lấy từ hội thoại thật, không lẫn SĐT/họ tên |
| 4 | Hiệu chuẩn Judge trên bộ mới và **kiểm phân bố điểm** | Đỗ Minh Hiếu | Judge khớp người ≥ 85%; nếu vẫn toàn 2/2 thì rubric cần thêm tiêu chí |
| 5 | Chạy hồi quy `A25`, `A26` + `app-v2` trên bộ mới | Lê Văn Hoàng | Có bảng `all_fields_ok`, `judge_score`, `critical` trên ≥ 200 ca |

**Cảnh báo phải nói rõ với nhóm:** 264 ca này **chứng minh được độ phủ và độ nhất quán của bộ đề**, **không** chứng minh trợ lý tốt. Nhãn vẫn do luật sinh ra từ `1-task.md`; nếu đặc tả sai thì cả bộ đề sai theo. Vì vậy việc 3 (thay bằng tin nhắn Zalo thật) không bỏ được.
