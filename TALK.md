# TALK

**Video:** https://youtu.be/G95NjvDDeFQ (7:52, ai có link đều xem được)

**Slides:** [`slides.pdf`](slides.pdf) (16 trang, cùng bộ slides dùng trong video). Sau khi quay, `slides.pdf` được sửa vài chỗ mà video vẫn giữ bản cũ:

- Trang 10: số lớn ghi `-3696.12` và nhãn "ĐỘ LỆCH p95 (ms, ÂM = GIẢM)"; trong video ghi `~3696.12` "THAY ĐỔI p95", thiếu dấu âm. Giá trị đúng theo log là `delta_p95_ms` = −3696.122 ms, tức p95 giảm.
- Trang 4: bảng `reviews` có 300000 dòng (30000 dòng cho product 1); trong video ghi "30000 reviews".
- Số trang ở chân slide đổi thành `x / 16`, và đường dẫn log ở chân trang 9, 11, 12, 13 được điền đủ.

## Cấu trúc và người trình bày

Mỗi thành viên trình bày một phần, theo thứ tự trong video:

| Phần | Trang slides | Nội dung | Người |
| --- | --- | --- | --- |
| 1. Mở đầu | 1–3 | Câu hỏi; cache stampede là gì; giải pháp coalescing (holder, waiter) | Trần Quốc Vỹ |
| 2. Thiết kế | 4–7 | Setup, baseline và thay đổi, thiết kế lock, những gì giữ cố định và test lock (case 10–14) | Nguyễn Khắc Vượng |
| 3. Phép đo và kết quả | 8–12 | Cách đo; log của lần đo chính thức (`summary.json`, `requests.jsonl`); kết quả chính kèm đơn vị và spread; theo từng cặp; vì sao p95 giảm | Bửu Huỳnh Vĩnh Phúc |
| 4. Kết luận | 13–16 | Giới hạn của phép đo, khi nên tránh, khuyến nghị | Trần Quốc Vỹ |

## Đối chiếu với yêu cầu của đề

| Yêu cầu | Trong video |
| --- | --- |
| Tối đa 8 phút | 7:52 |
| Mở đầu bằng câu hỏi | Trang 1, ngay từ 0:00 |
| Cho thấy phép đo hoặc log | Trang 9: log của cặp 2 trong `results/official/` |
| Số liệu chính kèm đơn vị và spread | Trang 10: queries/expiry 200 (115–200) → 1 (1–1); `delta_p95_ms` −3696.122 (−4353.170 đến −1863.389) ms |
| Kết thúc bằng khuyến nghị | Trang 15: khuyến nghị và ba điểm cần chỉnh |

Số liệu trên slides lấy từ `results/official/report_table.md`, `results/official/summary.csv` và `results/lock-tests/20261119T054509Z/`; giải thích chi tiết ở `REPORT.md`.
