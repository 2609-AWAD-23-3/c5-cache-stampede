# SELF_ASSESSMENT_REPORT

Nhóm 23120328-23120409-23120410 · Seminar C5 · Repo: https://github.com/2609-AWAD-23-3/c5-cache-stampede · Video: https://youtu.be/G95NjvDDeFQ

| Tiêu chí | Tối đa | Tự chấm | Bằng chứng (file, section, raw log hoặc timestamp video) |
| --- | ---: | ---: | --- |
| Câu hỏi và baseline | 15 | 15 | `REPORT.md` mục 1 (câu hỏi nêu thay đổi, hai metric và đơn vị: queries/expiry, p95 ms); mục 3.1–3.2 (baseline `plain` và thay đổi `coalesced` chỉ khác nhánh cache miss); mục 3.3 (danh sách yếu tố giữ cố định); `CONTRACT.md` mục 3–6 |
| Khả năng chạy lại phép đo | 30 | 30 | `README.md` (từ clone đến `docker compose run --rm benchmark`, một command in bảng số và ghi `results/`); `results/official/` (20 thư mục lượt, mỗi lượt có `requests.jsonl`, `snapshots/`, `summary.json`, `config.json`); 10 cặp, median (min–max) ở `results/official/report_table.md`; số liệu tính lại độc lập ở `results/official/crosscheck_report.md`; chạy lại theo README từ bản clone mới với `PAIRS=1` cho 2/2 lượt hợp lệ (issue #10, `docs/SOURCES.md` mục 5); số ms phụ thuộc máy được giải thích ở `REPORT.md` mục 6.1 |
| Phát hiện và khuyến nghị | 20 | 20 | `REPORT.md` mục 4 (thay đổi bao nhiêu: 199 (114–199) queries/expiry, `delta_p95_ms` −3696.122 (−4353.170 đến −1863.389) ms, kèm nguyên nhân từ log); mục 5 (khuyến nghị, chi phí và khi nên tránh, mỗi ý ghi đo được / suy luận / chưa đo); mục 6.1–6.2 (giới hạn của phép đo và của lock) |
| Thuyết trình | 15 | 15 | Video https://youtu.be/G95NjvDDeFQ dài 7:52; 0:00 mở đầu bằng câu hỏi (`slides.pdf` trang 1); log của lần đo chính thức ở trang 9; số liệu chính kèm đơn vị và spread ở trang 10; kết thúc bằng khuyến nghị ở trang 15; mỗi thành viên trình bày một phần (`TALK.md`) |
| Source và độ chính xác của thông tin | 10 | 10 | `REPORT.md` mục 7 và `docs/SOURCES.md` (mọi version, ngày phát hành, trạng thái hỗ trợ và hành vi Redis/Postgres/`pg` trích release notes hoặc docs chính thức, ngày đọc 23/11/2026; digest image kiểm bằng API Docker Hub) |
| `AI-LOG.md` | 10 | 10 | `AI-LOG.md` (bảng tool theo phần; entry có Changed / Rejected thực tế; bảng lỗi assistant và cách phát hiện, ví dụ lỗi 5 của Vỹ, lỗi 3–4 của Phúc); fragment gốc ở `ai/<tên>/AI-LOG.md` |
| **Tổng** | 100 | **100** | |

## Chưa làm được

- `REPORT.md` vượt giới hạn tối đa 3 trang của đề (khoảng 3500 từ, in A4 khoảng 10 trang). Nhóm chọn giữ phần giải thích thay vì cắt (quyết định ngày 23/11, `docs/ISSUES.md` Task 8).
- Chỉ đo một hot key ở một mức tải (200 request) trên một máy; chưa đo tải thấp, nhiều key nóng, cluster hay failover (`REPORT.md` mục 6).
- Hai điểm trong kết quả chưa giải thích được: vì sao chỉ 4/10 lượt `plain` có request đọc được cache, và khoảng 65 ms ở request vị trí p95 của `coalesced` (`REPORT.md` mục 4 và 6.1).
- Tiến độ trễ so với kế hoạch: slides, video và bộ nộp xong ngày 29/11 thay vì 24–25/11.
