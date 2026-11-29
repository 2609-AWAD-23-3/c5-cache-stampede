# AI-LOG — Seminar C5 (nhóm 23120328-23120409-23120410)

File này tổng hợp log AI của cả ba thành viên. Mỗi người ghi log của phần mình trong `ai/<tên>/AI-LOG.md` trong suốt quá trình làm; dưới đây chép nguyên văn ba fragment đó (chỉ hạ một cấp heading), kèm hai bảng tóm tắt ở đầu. Mỗi entry theo mẫu Tool, Asked for, Kept, Changed, Rejected, By hand, Kiểm chứng. Mục **By hand** chỉ ghi việc người đó tự làm hoặc tự quyết định; thao tác của assistant không được ghi thành việc làm tay. Ba file kế hoạch nội bộ được nhắc trong log (`docs/ISSUES.md`, `docs/planning/context.md`, `docs/planning/decisions-and-contract.md`) đã gỡ khỏi bản nộp cuối; nội dung vẫn xem được trong lịch sử git (ví dụ `git show 0b3ef17:docs/ISSUES.md`).

## Tool nào dùng cho phần nào

| Người | Tool | Dùng cho |
| --- | --- | --- |
| Trần Quốc Vỹ | Codex | Bàn giao kế hoạch ban đầu (Task 0); review khung repo |
| Trần Quốc Vỹ | Claude (Claude Code, claude.ai) | Review thiết kế, viết contract và khung repo, chia task (Task 0–1); review PR (Task 7); script kiểm độc lập và phân tích kết quả (Task 6); kiểm nguồn và version, fresh clone (Task 7); REPORT mục 1, 5, 6.1, 7 và mục "Kiểm lại số official" của README (Task 8); bản đầu slides, lời thoại (Task 9); `TALK.md`, tổng hợp AI-LOG, tự chấm (Task 10) |
| Nguyễn Khắc Vượng | Claude (Claude Code) | Review PR #14; service hai mode cache (Task 2); hạ tầng, calibrate và test lock (Task 3); REPORT mục 2.1, 2.2, 3, 6.2 và mục "Test phụ" của README (Task 8) |
| Bửu Huỳnh Vĩnh Phúc | Antigravity | Xác nhận contract (Task 1); benchmark runner và `aggregate.js` (Task 4); pilot (Task 5); REPORT mục 2.3, 4 và README (Task 8) |

Bộ số official (`results/official/`) do runner đo và được kiểm lại bằng script độc lập (`benchmark/crosscheck/crosscheck.mjs`); không con số nào trong `REPORT.md` do AI tự điền mà không có log.

## Một số lỗi assistant mà nhóm phát hiện

Danh sách đầy đủ nằm ở cuối mỗi fragment bên dưới.

| Lỗi | Assistant | Cách phát hiện | Xem |
| --- | --- | --- | --- |
| Đề xuất loại lượt `coalesced` có fallback khỏi median chính, làm kết quả đẹp hơn thực tế | Claude | Codex review khung repo | Vỹ, lỗi 5 |
| Query mục tiêu chỉ mất 11.8–13.8 ms, quá nhẹ để stampede hiện ra | Claude | chạy `psql 	iming` trên Docker | Vỹ, lỗi 2 |
| Approve PR #19 trong khi comment ghi điểm phải sửa trước merge | Claude | Vỹ đọc review | Vỹ, lỗi 8 |
| Burst trong smoke test bắn bằng `fetch` từ Windows không đồng thời thật, nên plain chỉ ra 2 query | Claude | Claude tự nhận ra khi so với runner của Phúc | Vượng, Task 2 |
| Câu "các response vẫn trả `200`" ở REPORT mục 3.4 quá rộng; điều kiện lease so với median thay vì giá trị lớn nhất | Claude | Vỹ review PR #26 | Vượng, Task 8 |
| `seed_reviews_count` ghi 600000 dù bảng chỉ có 300000 dòng | Antigravity | đối chiếu `config.json` với truy vấn `psql` | Phúc, lỗi 4 |
| `docker compose build` không build lại service `benchmark` (profile `bench`), pilot đầu chạy image cũ | Antigravity | `config.json` thiếu field mới | Phúc, lỗi 3 |

## Trần Quốc Vỹ (`ai/vy/AI-LOG.md`)

Log của Vỹ cho phần mình dùng AI: brainstorm, kế hoạch, review thiết kế, contract, khung repo và chia task (Task 0 trong `docs/ISSUES.md`). Đây là một fragment trong thư mục `ai/`; ở Task 10 Vỹ tổng hợp các fragment của cả nhóm thành `AI-LOG.md` ở root. Bản này tổng hợp theo bước từ các phiên Codex và Claude ngày 2026-11-17 và các phiên Claude ngày 2026-11-19, 20, 22 (review PR, fresh clone, Task 6), không phải transcript. Thao tác assistant thực hiện không được ghi thành việc Vỹ làm tay; phần By hand chỉ ghi điều Vỹ tự làm hoặc tự quyết định. Ba file kế hoạch nội bộ được nhắc trong log (`docs/ISSUES.md`, `docs/planning/context.md`, `docs/planning/decisions-and-contract.md`) đã gỡ khỏi bản nộp cuối; nội dung vẫn xem được trong lịch sử git (ví dụ `git show 0b3ef17:docs/ISSUES.md`).

### 2026-11-17 — Bàn giao kế hoạch ban đầu

- **Tool**: Codex.
- **Asked for**: Đọc đề và rubric seminar, tạo bản bàn giao để Claude review: yêu cầu chính thức, kế hoạch kỹ thuật cho C5, phân công ba người và checklist review.
- **Kept**: `docs/planning/context.md` làm context chung, gồm câu hỏi C5, thông tin nhóm, deadline, rubric, kế hoạch benchmark và mẫu bàn giao task.
- **Changed**: Không có thay đổi từ Vỹ ở bước này; kế hoạch sau đó được chỉnh qua các vòng review bên dưới.
- **Rejected**: Chưa có.
- **By hand**: Vỹ cung cấp dòng chủ đề kèm bộ MSSV `23120328-23120409-23120410`; câu hỏi tiếng Anh và mức 200 concurrent request do nhóm cung cấp, nhóm đã chọn C5. Vỹ đưa bản bàn giao cho Claude.
- **Kiểm chứng**: Codex ghi rõ repo, code và benchmark chưa được xác minh; file ghi phân biệt yêu cầu chính thức với quyết định còn mở.

### 2026-11-17 — Claude review thiết kế lần 1

- **Tool**: Claude (Claude Code).
- **Asked for**: Review kế hoạch theo checklist trong `context.md`: câu hỏi và rubric, độ tin cậy phép đo, correctness của Redis lock, khả năng chạy lại, phân công.
- **Kept**: Claude đối chiếu dòng C5 trong bản dịch đề (metric hit rate và DB load), rồi đề xuất 2 instance app, query đủ nặng, poll interval cố định, fallback khi waiter timeout, 10 cặp xen kẽ, kiểm chéo `pg_stat_statements` với header `X-DB-Queries`. Vỹ chấp nhận cả bộ đề xuất.
- **Changed**: Câu hỏi nghiên cứu giữ nguyên. Kế hoạch đổi từ một instance sang hai instance, và từ 6 cặp sang 10 cặp.
- **Rejected**: Chưa loại đề xuất nào của Claude ở bước này.
- **By hand**: Vỹ trả lời các câu hỏi mở bằng "hãy follow theo những gì bạn đề xuất, mục tiêu là hoàn thiện seminar và tài liệu tối cao là yêu cầu đề bài và câu hỏi đã chọn".
- **Kiểm chứng**: Review chỉ ở mức thiết kế, chưa có code hay log. Claude nêu rõ điều suy ra từ thiết kế và điều còn cần chạy.

### 2026-11-17 — Claude viết quyết định, contract và khung repo

- **Tool**: Claude (Claude Code).
- **Asked for**: Ghi các quyết định D1–D12, viết `CONTRACT.md` và khung repo (Compose, seed DB, stub app và runner, template nộp bài, checklist pilot).
- **Kept**: Toàn bộ khung `c5-repo/`: `CONTRACT.md`, `compose.yaml`, `db/init/`, stub `app/` và `benchmark/`, `docs/PILOT-CHECKLIST.md`, template `REPORT.md`, `TALK.md`, `SELF_ASSESSMENT_REPORT.md`.
- **Changed**: Vỹ hỏi lại vai trò của Claude ("bạn đang đóng vai trò gì? không bàn giao cho codex hã") vì Claude đã viết khung thay vì chỉ review. Sau đó Vỹ quyết định giữ khung làm điểm xuất phát và đưa Claude về vai reviewer.
- **Rejected**: Chưa loại phần nào của khung ở bước này.
- **By hand**: Vỹ yêu cầu viết khung, hỏi khung do ai viết và đã review chưa, rồi yêu cầu chạy thử.
- **Kiểm chứng**: Claude kiểm cú pháp Compose bằng `docker compose config`.

### 2026-11-17 — Chạy thử khung trên Docker

- **Tool**: Claude (Claude Code), Docker Desktop.
- **Asked for**: Chạy Postgres và Redis, kiểm seed, role `bench_ro`, `pg_stat_statements` và thời gian query.
- **Kept**: Seed đúng (product 1 có 30000 review ở mức 300000 dòng, `avg_rating` 3.0), `bench_ro` đọc được stats, `SEED_REVIEWS=800000`.
- **Changed**: Tăng `SEED_REVIEWS` từ 300000 lên 800000 sau khi query chỉ mất 11.8–13.8 ms, thấp hơn mục tiêu 20–50 ms. Đo lại 34.3–40.3 ms. Sửa ví dụ response trong contract từ `3.0` thành `3`.
- **Rejected**: Chưa có.
- **By hand**: Vỹ bật Docker Desktop khi Claude báo daemon chưa chạy, rồi bảo chạy lại.
- **Kiểm chứng**: `psql \timing` dưới role `app_user`, 5–10 lần chạy mỗi mức; `EXPLAIN` cho thấy `Seq Scan` không có parallel worker. Dọn container và volume sau khi đo.

### 2026-11-17 — Codex review khung repo, Claude sửa contract

- **Tool**: Codex (review), Claude (sửa).
- **Asked for**: Codex kiểm tra khung (cú pháp Compose và JavaScript, chạy hai stub) và nêu điểm cần sửa trước khi chia việc. Claude xử lý từng điểm.
- **Kept**: Cả ba điểm của Codex: `/config` chỉ so sánh `params`, `node_version`, `git_commit`; lượt coalesced có fallback hoặc query lặp vẫn nằm trong median chính; bỏ ngưỡng "plain gần 200 query". Contract lên v1.1.
- **Changed**: `CONTRACT.md`, `docs/PILOT-CHECKLIST.md`, stub `app/src/index.js` và ghi chú trong `decisions-and-contract.md` cho khớp v1.1.
- **Rejected**: Không loại điểm nào của Codex. Claude thừa nhận cả ba điểm là lỗi do mình viết sai.
- **By hand**: Vỹ chuyển review của Codex cho Claude.
- **Kiểm chứng**: `node --check` stub, xem `/config` trả cấu trúc mới.

### 2026-11-17 — Chia task và đưa lên GitHub issue

- **Tool**: Claude (Claude Code).
- **Asked for**: Chia việc ba người, về sau chia theo issue, cho Vỹ nhận thêm việc.
- **Kept**: Bản 12 task trong `docs/ISSUES.md`, trong đó Task 0 là phần Vỹ đã làm (brainstorm, kế hoạch, review, contract, khung repo).
- **Changed**: Vỹ yêu cầu bỏ ghi giờ, gộp từ 34 issue xuống 12 task, tăng phần việc của Vỹ cho cân với hai bạn, và thêm Task 0.
- **Rejected**: Bản 34 issue có ghi giờ công, và bản chia đầu trong đó Vỹ có ít việc hơn hai bạn; cả hai đã bị bỏ.
- **By hand**: Vỹ quyết định để Vượng và Phúc làm phần kỹ thuật và chọn Vượng review các task trước khi đăng lên GitHub.
- **Kiểm chứng**: Claude tính lại tổng giờ từ bảng issue bằng script, phát hiện bảng chat trước ghi sai (22.5 cho cả ba, thực tế 21.5 / 21.5 / 23), rồi bỏ hẳn giờ công khỏi bản cuối.

### 2026-11-19 — Task 7: Claude review PR #17 và PR #18

- **Tool**: Claude (Claude Code), `gh`.
- **Asked for**: Kiểm hai PR của Vượng đang chờ review: contract v1.4 (PR #17) và Task 3 hạ tầng, calibrate, lock tests (PR #18), soạn comment để Vỹ chốt trước khi đăng.
- **Kept**: Claude đối chiếu nội dung PR với code và contract (câu chữ mục 2/3/4.5, `SEED_REVIEWS` 300000, `review_count` 30000, pin image theo digest, healthcheck, `lock-tests.mjs`, `fault.test.mjs`). Cả hai PR được Vỹ approve và đã merge. Lưu ý số 1 trong review PR #18 là cấp `SELECT` trên `reviews` cho `bench_ro`; Vượng làm ở PR #21.
- **Changed**: Không có thay đổi code từ Vỹ; thay đổi nằm ở PR của Vượng.
- **Rejected**: Chưa có.
- **By hand**: Vỹ yêu cầu "comment vào đây để chốt trước", rồi "Đăng cả hai và approve".
- **Kiểm chứng**: Review đọc code và diff; kết quả chạy thật của Task 3 do Vượng ghi trong PR, chưa chạy lại trong bước này (fresh clone ở bước sau).

### 2026-11-20 — Task 7: Fresh clone và sửa `checklist #N` bị GitHub autolink

- **Tool**: Claude (Claude Code), Docker Desktop, `gh`.
- **Asked for**: Chạy fresh clone sau khi PR #18 merge, trả lời comment của Vượng ở issue #5, rồi sửa các chỗ `checklist #N` bị GitHub tự gắn link sang issue hoặc PR.
- **Kept**: Fresh clone chạy được trên máy Vỹ. Plain ra 186 query thay vì 200 (14 request gặp cache vì máy nhanh hơn); Claude ghi nhận là phụ thuộc máy, không phải lỗi. Cách sửa autolink: viết "checklist mục N". Đã sửa ở issue #5, issue #7, mô tả PR #18, các review của Claude trên PR #16 và #18, và comment của Vượng ở issue #5.
- **Changed**: Vỹ chốt để Vượng tự điền mục 15 của checklist ("checklist 15 này chắc để vượng sửa luôn vì sửa trùng file có nguy cơ conflict") và chốt phạm vi sửa autolink: "tạm không cần sửa trong source", rồi "sửa hết luôn đi, vì vấn đề này cần sửa mặc dù đã được close".
- **Rejected**: Chưa sửa các chỗ `#N` trong file nguồn ở bước này (hoãn đến lúc có PR docs).
- **By hand**: Vỹ phát hiện link sai ("mấy cái #checklist đều đang bị lỗi dẫn đến là nó toàn link tới issue hay pr") và quyết định phạm vi sửa. Docker Desktop chưa chạy; Claude khởi động bằng PowerShell.
- **Kiểm chứng**: Chạy `docker compose` từ bản clone mới tại `D:\Workspace\Web\seminar\fresh`, ghi log; số query đọc từ kết quả chạy.

### 2026-11-22 — Task 7 và 5: Review PR #19, chốt `CACHE_TTL_MS`, contract v1.5 (PR #20)

- **Tool**: Claude (Claude Code), `gh`.
- **Asked for**: Review PR #19 của Phúc (pilot vòng 1), giải thích các điểm Phúc cần Vỹ quyết định (burst, calibrate, `CACHE_TTL_MS`), đăng comment, và sửa câu chữ `CACHE_TTL_MS` trong contract.
- **Kept**: `CACHE_TTL_MS` giữ 3000. Claude giải thích TTL chỉ dùng để chờ key hết hạn trước mỗi burst, và "thời gian burst" nghĩa là thời gian gửi hết 200 request (`burst_span_ms`, ≤ 100 ms), không phải thời gian chờ xong của plain. Contract lên v1.5 (PR #20, Vỹ mở). Thư mục pilot đổi thành `results/pilot-r1/` (theo vòng, không theo ngày).
- **Changed**: Claude đề xuất `results/pilot-<ngày>/`; Vỹ hỏi "nếu đổi thành results/pilot-20261122/, thì chạy pilot khác chung ngày cũng dính trùng tên folder mà bạn?" nên đổi sang đặt theo vòng. Review PR #19 đổi từ Approve sang Request changes (xem bảng lỗi), rồi Approve lại sau commit của Phúc và Approve lần nữa sau commit sửa dòng 5 của `docs/PILOT-CHECKLIST.md`.
- **Rejected**: Claude dự định để câu "Vỹ sẽ chốt" trong comment đăng dưới tài khoản Vỹ; Vỹ sửa thành "mình chốt".
- **By hand**: Vỹ hỏi lại các khái niệm chưa rõ ("brust là gì nhỉ?", "calibrate là gì, brust plain là thời gian bắn brust hay sao?"), quyết định giữ 3000, yêu cầu "thay đổi luôn đi" cho contract và yêu cầu đổi review sang Request changes.
- **Kiểm chứng**: Claude đọc diff PR #19 và `results/pilot-r1/` (10/10 lượt `VALID`); chưa tính lại số pilot độc lập ở bước này.

### 2026-11-22 — Task 5 và 6: Chốt đóng băng, review PR #21, kiểm độc lập và phân tích official

- **Tool**: Claude (Claude Code), `gh`, Node.js.
- **Asked for**: Soạn comment ở issue #7 để chốt đóng băng `[calibrate]`, số cặp và người chạy official; review PR #21 của Vượng (official 10 cặp); viết script kiểm độc lập và phân tích cho Task 6.
- **Kept**: Comment ở issue #7 đề xuất giữ giá trị pilot, chạy 10 cặp, Vượng chạy official trên máy chuẩn; Phúc xác nhận. Review PR #21: Claude tính lại từ `requests.jsonl`, `snapshots` và `config.json` của 20 lượt (cùng commit `3682b13`, 20/20 hợp lệ, khớp `summary.json` và `report_table.md`), Vỹ approve, Vượng merge. Task 6: `benchmark/crosscheck/crosscheck.mjs` (không import `aggregate.js`), `results/official/crosscheck_report.md`, `docs/RESULT-ANALYSIS.md`; sửa phạm vi Task 6 và các `#N` trong `docs/ISSUES.md`. Kết quả đối chiếu PASS: median `delta_p95_ms` −3696.122 ms (p95 giảm), queries plain 200 (115–200) và coalesced 1.
- **Changed**: Vỹ hỏi "đã có các lần chạy trước, nhưng cần lần chạy sau khi đóng băng hã?"; Claude giải thích contract coi pilot dùng để chốt cấu hình, official chạy sau đóng băng, nên không lấy số pilot làm kết quả. Claude đã viết bản đầu của script chạy trên pilot; Vỹ quyết định bỏ ("bỏ luôn cũng được, đợi máy chuẩn chạy rồi viết script sau"), bản đó bị xóa, và script được viết lại sau khi PR #21 merge. Câu về việc Vỹ bắt đầu Task 6 trong comment ở issue #7 được sửa lại cho rõ người mở PR gắn `Closes #7`.
- **Rejected**: Dùng số pilot-r1 làm kết quả chính, và đăng bản nháp comment có lời chào ("không cần chào").
- **By hand**: Vỹ quyết định phân công Task 5 và yêu cầu "hoàn thiện task6 đi, đừng commit vội để tôi check". Các câu hỏi về PR ("ủa nếu đợi máy chuẩn chạy thì commit ở issue nào?") do Vỹ đặt ra.
- **Kiểm chứng**: Script chạy PASS trên `results/official` (20 lượt). Thử âm tính trên bản sao `results/official` bị sửa tay (một request đổi status 200 thành 500 và một giá trị p95 trong `summary.csv`): script báo lệch và thoát mã 1, bản sao đã xóa. Hai điểm là suy luận từ số liệu, không đo trực tiếp: query plain chậm do tranh CPU, và các lượt plain có hit đều có `burst_span_ms` lớn; `docs/RESULT-ANALYSIS.md` nêu rõ chưa kết luận nhân quả. Phần thời gian của coalesced không được log (khoảng 65 ms ở request p95) cũng ghi rõ là chưa giải thích được.
- **Sau review của Phúc (PR #22)**: Phúc chỉ ra hai chỗ trong `docs/RESULT-ANALYSIS.md`: "khoảng 35 ms" nên là p50 32.9 ms từ file calibrate, và "request đến muộn" chưa chính xác vì `server_recv_ts` của request hit đầu tiên sớm hơn lúc cache được ghi. Đã sửa cả hai, đồng thời bỏ câu gán 65 ms không log cho "client hoặc event loop" vì nguồn chưa xác định. Ba góp ý nhỏ về `crosscheck.mjs` cũng đã làm: kiểm số request bằng `burst_size`, kiểm request status 200 thiếu `X-DB-Queries`, và kiểm payload chỉ trên request status 200. Thử âm tính: xóa một dòng request và xóa `db_queries` ở một request đều cho FAIL đúng lý do; official vẫn PASS.

### 2026-11-23 — Task 7: Kiểm nguồn, version và fresh clone lần cuối

- **Tool**: Claude (Claude Code), subagent đọc trang web, trình duyệt tích hợp, Docker Hub và npm registry, Docker Desktop.
- **Asked for**: Kiểm version và các khẳng định kỹ thuật trong repo với tài liệu chính thức (Task 7), rồi "vậy hoàn thiện toàn bộ task 7 ở local trước đi": bảng nguồn, fresh clone, sửa các điểm còn mở.
- **Kept**: `docs/SOURCES.md` (version, link, ngày đọc 23/11/2026, kết quả kiểm). Digest ba image khớp Docker Hub; PostgreSQL 16.16, Redis 7.4.12, Node 22.23.5, Alpine 3.24.4 xác nhận có thật. Sửa nhãn "Docker Desktop 29.9.3" thành "Docker Engine 29.9.3" (Vỹ chọn giữ Engine), sửa các `#N` chỉ checklist trong `docs/PILOT-CHECKLIST.md`, `app/test/calibrate-query.mjs`, `app/test/lock-tests.mjs`.
- **Changed**: Claude đưa ra ba việc trước, Vỹ chốt: giữ Docker Engine ("không cần thay đổi mà giữ docker engine được không") và làm trước ở local.
- **Rejected**: Không hỏi Vượng số Docker Desktop thật; ghi theo Engine.
- **By hand**: Vỹ nghi ngờ kết quả của subagent ("tìm lại bằng browser, có thể agent nó tìm chưa kỹ đấy"), nên Claude đọc lại bằng trình duyệt các điểm agent bỏ sót hoặc báo sai.
- **Kiểm chứng**: Digest kiểm bằng API Docker Hub; `cat /etc/alpine-release` trong image đã pin trả 3.24.4; Redis 7.4 hỗ trợ theo SECURITY.md của redis/redis; Node 22 Maintenance LTS, hết hỗ trợ 2027-04-30 theo nodejs/release; `pg`, `redis`, `undici` đối chiếu dist-tags trên npm. Fresh clone `main` tại `8e97ebd` chạy `PAIRS=1` hợp lệ 2/2; lượt đầu dùng nhầm image cũ từ 20/11 nên thiếu `seed_reviews_count`, sau khi xóa image và chạy lại thì có (300000). Một số trang docs (Postgres, Redis, Docker, node-postgres) chỉ được đọc qua công cụ tải trang; các trang bị cắt dài chỉ dựa vào phần đọc nguyên văn.

### 2026-11-23 — Task 8: Skeleton REPORT/README, viết mục 1, 5, 6.1, 7 của REPORT

- **Tool**: Claude (Claude Code), GitHub CLI (`gh`), Node.js.
- **Asked for**: "brainstorm thật kỹ để làm skeleton report và readme ở task 8 ... phần nào của ai thì ghi rõ vào, sau đó bàn giao qua comment của task 8"; sau đó "viết phần của mình trong report đi, viết phải đầy đủ và dễ hiểu".
- **Kept**: Comment bàn giao trên issue #10 (skeleton từng mục, người viết, nguồn số liệu, bảng đối chiếu với đề, mốc). Trong `REPORT.md`: mục 1 (trả lời ngắn và bảng cách đọc số), mục 5 (khuyến nghị và khi nên tránh, mỗi ý ghi đo được / suy luận / chưa đo), mục 6.1 (giới hạn của phép đo), mục 7 (nguồn kèm ngày đọc, lấy từ `docs/SOURCES.md`).
- **Changed**: Chia lại việc so với issue: mục 2.3 sang Phúc vì runner là Task 4 của Phúc; mục 6.1 (issue chưa giao) cho Vỹ. Sau khi ghép với PR #23, bỏ hai chỗ lặp số của mục 4 trong mục 5 và 6.1, thay bằng trỏ về mục 4.
- **Rejected**: Giới hạn số từ cho từng mục mà Claude tự đặt trong bản đầu của skeleton (xem lỗi 13).
- **By hand**: Vỹ yêu cầu ưu tiên đủ và dễ hiểu thay vì ngắn, và hỏi lại giới hạn 3 trang có trong đề không.
- **Kiểm chứng**: Giới hạn "tối đa 3 trang" kiểm lại trong PDF đề ("At most three pages") và bản dịch, chỉ áp cho `REPORT.md`. Mọi số trong mục 1, 5, 6.1 đối chiếu với `results/official/report_table.md`, `results/official/crosscheck_report.md`, `results/pilot-r1/report_table.md`, `results/lock-tests/20261119T054509Z/` và `docs/PILOT-CHECKLIST.md`; hai số tối đa (query của holder 79.237 ms, thời gian chờ lock 198.302 ms) tính trực tiếp từ `results/official/*/requests.jsonl`. Lệnh build trong README kiểm bằng `docker compose config --services` (không có `benchmark` khi không bật profile `bench`).

### 2026-11-23 — Task 8: Review PR #26, #27, mục "Kiểm lại số official" và ghép

- **Tool**: Claude (Claude Code), GitHub CLI (`gh`), Node.js, Docker, Chrome headless (in PDF).
- **Asked for**: Review PR #26 (Vượng) và PR #27 (Phúc); "viết phần Kiểm lại số official trong README"; sau khi hai PR merge: "kiểm tra và hoàn thiện task 8 ... các mục chưa tick thì check src rồi tick hộ các thành viên".
- **Kept**: Review PR #26 (Approve, rồi Approve lại sau khi Vượng sửa) và PR #27 (Request changes vì 2 chỗ README sai với file, rồi Approve sau khi Phúc sửa). Tick trên comment bàn giao issue #10 các mục README của Phúc (PR #27), mục 2.1, 2.2, 3, 6.2 và "Test phụ" của Vượng (PR #26). Mục "Kiểm lại số official" trong `README.md` (hai cách chạy: Node 22, hoặc image Node đã pin qua Docker; kết quả đúng trông thế nào). Thêm Compose `v2.40.3-desktop.1` của máy pilot vào `docs/SOURCES.md` mục 2.
- **Changed**: Bản đầu review PR #26 là Request changes vì câu cuối mục 3.4; Vỹ thấy quá chặt nên đổi sang Approve kèm góp ý, Vượng tự sửa sau đó. Mục "Kiểm lại số official" viết trước trên nhánh riêng, sau khi PR #27 merge thì chuyển vào chỗ placeholder Phúc đặt sẵn.
- **Rejected**: Cắt `REPORT.md` xuống 3 trang. Bản ghép dài 3511 từ, in PDF A4 từ bản render gần giống GitHub ra 10 trang; cắt còn 3 trang phải bỏ hơn một nửa phần giải thích. Vỹ quyết định giữ nguyên và chấp nhận rủi ro.
- **By hand**: Vỹ quyết định mức review cho PR #26, quyết định không cắt REPORT, và nhắc rằng merge PR là việc của người mở PR.
- **Kiểm chứng**: Review PR #27 đối chiếu `compose.yaml` (`profiles: ["bench"]`), `.env.example`, `benchmark/src/run.js` (dòng 201, 440, 538), `aggregate.js` (dòng 333), key thật của `snapshots/*.json` và `config.json`, tên thư mục `results/official/` (lượt đầu `152108Z`, lượt cuối `152335Z`). Review PR #26 đối chiếu `results/lock-tests/20261119T054509Z/case-10..14.json` (tổng kết quả 200, 200, 50; `holder_response: "Error: socket hang up"`). Trên `main` sau khi merge #27: `crosscheck.mjs` in `**PASS**` (exit 0), `aggregate.js` in `Valid runs: **20** / 20`, `git diff results/official` rỗng; lệnh Docker trong README chạy thử trong PowerShell. `REPORT.md` không còn comment chia việc; bảng mục 4 khớp `results/official/report_table.md`.
- **Soát lần cuối** (Vỹ hỏi "readme và report đã sẵn sàng để là bản final?"): đối chiếu lại với yêu cầu của đề (`docs/planning/context.md` mục 2), kiểm mọi đường dẫn được nhắc trong hai file đều tồn tại, và tính lại từ `requests.jsonl` các số nguyên nhân ở REPORT mục 4. Bốn lượt `plain` dưới 200 query là cặp 1, 3, 7, 10 (138, 115, 116, 165 query; 62, 85, 84, 35 hit). Ở request vị trí p95, pool + query có median 3887.968 ms; phần đã log của `coalesced` là 54.1 ms, phần còn lại có median 64.9 ms, max 148.7 ms. `pool_wait_ms` 1609.19 và `query_ms` 383.232 là median của median từng lượt (`summary.json`), khớp `crosscheck_report.md`. Sửa thêm ba chỗ:
  - Số ở mục 5 và 6.1 của REPORT viết lẫn dấu phẩy thập phân ("3,7 s", "2,5 phút") và dấu chấm hàng nghìn ("1.700"), trong khi phần còn lại dùng dấu chấm thập phân. Đổi thành 3.7 s, 2.5 phút, 1700.
  - Bảng "Cấu trúc" trong README cập nhật theo repo hiện tại: thêm `benchmark/crosscheck/` và các thư mục con của `results/`; ghi `TALK.md`, `slides.pdf`, `SELF_ASSESSMENT_REPORT.md` là việc của Task 9–10; bỏ cụm "bộ aggregate" vì không rõ chỉ file nào.
  - `docs/SOURCES.md` ghi rằng mọi `#N` trong hai file `.mjs` đã đổi thành "mục N", nhưng PR #24 chỉ sửa một chuỗi và một comment (xem lỗi 14).
- **Cập nhật trạng thái bị sót** (Vỹ: "đảm bảo report không có phần nào trong trạng thái chờ sửa hay chờ quyết định ... nhờ bạn làm hộ luôn"):
  - Quét `REPORT.md` và `README.md`: không còn chỗ chờ sửa hay chờ quyết định. Các cụm "chưa đo" và "chưa xác định" còn lại là giới hạn có chủ đích.
  - Quét checkbox chưa tick ở mọi issue. Tick hộ Phúc 2 mục tự nhắc trên issue #7 (Task 5): `results/official/` có đúng 20 thư mục lượt, không gộp trùng; README có lưu ý chạy vào thư mục sạch.
  - `docs/ISSUES.md`: đánh dấu Task 1–7 đã xong (issue #1, #4–#9 đã đóng). Thêm quyết định không cắt REPORT vào Task 8.
  - `SELF_ASSESSMENT_REPORT.md`: ghi việc vượt 3 trang vào "Chưa làm được" để Task 10 tự trừ điểm.
- **Chạy thử `PAIRS=1` theo README** (mục cuối của Task 8):
  - Claude viết prompt để một session Claude Code khác đóng vai người ngoài nhóm: chỉ dùng README, clone vào thư mục mới, không xóa image cũ, và chỉ đăng kết quả lên issue #10 khi Vỹ đồng ý.
  - Session đó chạy được trên commit `9e4934d`: 2/2 `VALID`; `plain` 118 query, p95 1437.259 ms; `coalesced` 1 query, p95 89.552 ms; delta −1347.707 ms.
  - Claude đối chiếu bản nháp comment với `results/pilot/summary.csv` của bản clone đó: khớp.
  - Giới hạn: máy chạy là máy Vỹ, đã có sẵn image nền, nên chưa kiểm bước pull và `npm ci` lần đầu. Người chạy là AI, không phải người thật ngoài nhóm.
  - Chỗ README thiếu mà session đó tìm ra: không nói phải mở Docker Desktop trước khi chạy. Đã thêm một ý vào mục "Yêu cầu" của README (phần của Phúc).

### 2026-11-23 đến 29/11 — Task 9: Slides, lời thoại và video

- **Tool**: Claude (claude.ai artifact và Claude Code), trình duyệt Chrome (qua Claude in Chrome), GitHub CLI (`gh`).
- **Asked for**: Bản đầu các slide phần Vỹ kèm speaker notes; đưa file pptx lên Google Slides để cả nhóm sửa chung và đăng link vào issue #11; giải thích lại toàn bộ C5 ("giải thích từng phần giúp tôi đi"); xem bộ slides cuối trên Canva để biết phần của Vỹ gồm slide nào; viết lời thoại ("nói rành mạch vừa đủ chứ không phải như giảng viên thuyết trình"); tiêu đề và mô tả YouTube.
- **Kept**: 5 slide đầu (tiêu đề, cache stampede, giới hạn, khi nên tránh, khuyến nghị) kèm notes, dựng theo bảng khung slides ở issue #11. Bản Google Slides: Vượng và Phúc được mời quyền sửa, link chung chỉ cho xem vì repo public. Lời thoại cho slide 1–3 và 13–16 của bản Canva. Tiêu đề video.
- **Changed**: Nhóm chuyển sang làm slides trên Canva; bản Canva có 16 slide, thêm slide 3 "Giải pháp" và slide 16 "Thank you" so với khung 14 slide. Vỹ nhận nói slide 3. Lời thoại viết lại theo nội dung bản Canva (slide 2 chỉ còn phần vấn đề, slide 13 chia 4 nhóm giới hạn). Vỹ bỏ phần mục lục có mốc thời gian trong mô tả video ("không cần mốc").
- **Rejected**: Gửi pptx qua Zalo rồi ghép tay (Vỹ cân nhắc rồi chọn làm chung trên một nền tảng); để link "ai có link đều sửa được" trong issue public.
- **By hand**: Vỹ quay phần trình bày của mình và đăng video lên YouTube (dùng tiêu đề Claude đề xuất). Bộ slides cuối do nhóm làm trên Canva. Vỹ cung cấp email Google của Phúc để mời, quyết định sửa slides sau khi quay ("bạn sửa rồi xuất lại đi") và tải PDF mới từ Canva.
- **Kiểm chứng**: Claude đọc 16 trang `slides.pdf` và đối chiếu số trên slides với `results/official/report_table.md`, `summary.csv` và `results/lock-tests/20261119T054509Z/`: số query từng cặp (138, 115, 116, 165 ở cặp 1, 3, 7, 10), case 10–14, 79.2 ms và 198.3 ms đều khớp log. Phát hiện hai chỗ sai so với log: trang 10 ghi `~3696.12` "THAY ĐỔI p95" thiếu dấu âm (log −3696.122 ms, p95 giảm), trang 4 ghi "30000 reviews" trong khi bảng có 300000 dòng; ngoài ra chân slide còn ghi `x / 14` và bốn trang chưa điền đường dẫn log. Claude sửa trực tiếp trên Canva qua trình duyệt rồi đọc lại PDF mới để xác nhận; video giữ bản cũ và `TALK.md` ghi rõ khác biệt. Video kiểm bằng trình duyệt chưa đăng nhập: mở được, dài 472.7 s (7:52).

### 2026-11-29 — Task 10: TALK.md, tổng hợp AI-LOG, tự chấm và ZIP

- **Tool**: Claude (Claude Code), GitHub CLI (`gh`), Python.
- **Asked for**: "Còn những gì nữa? hoàn thiện giúp tôi đi, cần gì thì báo tôi."
- **Kept**: `TALK.md` (link video, người trình bày từng phần, bảng đối chiếu với yêu cầu video của đề); `slides.pdf`; `AI-LOG.md` ở root gộp ba fragment (giữ nguyên văn từng fragment, thêm bảng tool theo phần và bảng lỗi assistant tiêu biểu); bản nháp `SELF_ASSESSMENT_REPORT.md` chấm theo mô tả từng band của rubric; cập nhật trạng thái Task 8–10 trong `docs/ISSUES.md` và bảng "Cấu trúc" trong README.
- **Changed**: Xem phần quyết định của Vỹ trong bảng tự chấm và PR của Task 9–10.
- **Rejected**: Chưa có.
- **By hand**: Vỹ quyết định điểm tự chấm và mức trừ cho việc REPORT vượt 3 trang, và tự nộp ZIP bằng tài khoản trường.
- **Kiểm chứng**: Mọi đường dẫn nêu trong `TALK.md` và bảng tự chấm đều tồn tại trong repo. ZIP được tạo từ bản clone mới của `main` và kiểm có thư mục `.git`.

### Lỗi assistant được phát hiện trong quá trình làm

| # | Lỗi | Assistant | Cách phát hiện | Cách sửa |
| --- | --- | --- | --- | --- |
| 1 | Seed `rating` tương quan với `product_id`, khiến `avg_rating` của product 1 luôn bằng 1.0 | Claude | Claude tự tính tay khi soạn seed, rồi kiểm bằng truy vấn thật: 30000 review, `avg_rating` 3.0 | đổi công thức rating trong `db/init/02-schema-seed.sh` |
| 2 | Query mục tiêu quá nhanh (11.8–13.8 ms) so với mục tiêu 20–50 ms, nên stampede không hiện ra | Claude | chạy `psql \timing` trên Docker | `SEED_REVIEWS` lên 800000, đo lại 34.3–40.3 ms |
| 3 | Ví dụ response ghi `avg_rating` 3.0 nhưng JSON serialize ra `3`, sai kỳ vọng khi so hash body | Claude | xem output thật của query | sửa ví dụ trong `CONTRACT.md` |
| 4 | `/config` so sánh cả `port` trong khi hai instance dùng port khác nhau, runner sẽ dừng trước khi đo | Claude | review của Codex, chạy stub trên máy | v1.1: tách metadata khỏi `params` |
| 5 | Loại lượt coalesced có fallback khỏi median chính, làm kết quả đẹp hơn thực tế | Claude | review của Codex | v1.1: giữ trong median, báo cáo riêng |
| 6 | Đặt ngưỡng "plain gần 200 query" như điều kiện pilot | Claude | review của Codex | v1.1: bỏ ngưỡng |
| 7 | Bảng tổng giờ công ghi nhầm cho cả ba người | Claude | Claude tính lại từ bảng issue bằng script | sửa, sau đó bỏ giờ công |
| 8 | Approve PR #19 trong khi comment ghi "nên sửa trước khi Task 7 chạy fresh clone" (chuyển `results/pilot/` sang `results/pilot-r1/`), nên Phúc có thể merge mà chưa sửa | Claude | Vỹ chỉ ra: "vậy mà bạn là approve :)) troll tôi hã, rút kinh nghiệm nhé" | đổi sang Request changes, Approve lại sau commit của Phúc; ghi thành quy tắc: điểm phải sửa trước merge thì Request changes |
| 9 | Bản nháp comment dưới tài khoản Vỹ viết "Vỹ sẽ chốt" | Claude | Vỹ đọc bản nháp: "không phải là tôi sẽ chốt à" | đổi thành "mình chốt" |
| 10 | Viết `checklist #N` trong review và comment, GitHub tự gắn link sang issue hoặc PR cùng số | Claude | Vỹ thấy link sai trong issue #5 | đổi thành "checklist mục N" ở các chỗ đã đăng; trong file nguồn đã sửa `docs/ISSUES.md`, còn `docs/PILOT-CHECKLIST.md` (dòng 26 và 31) và `app/test/calibrate-query.mjs` (dòng 34) |
| 11 | Bản đầu script Task 6 tính `median_query_ms` trên mọi request, lệch `summary.json` của coalesced (0 so với 10.039 ms) | Claude | chạy đối chiếu trên pilot-r1 | tính trên request có `db_queries > 0`; định nghĩa này `aggregate.js` đang dùng, contract chưa ghi |
| 12 | Báo cáo của subagent thiếu hoặc sai: nói `redis` mới nhất là 6.2.1 (thực tế 6.3.1), không tìm được ngày EOL của Node 22 và không xác nhận được hỗ trợ của Redis 7.4 | Claude (subagent) | Vỹ nghi ngờ kết quả, Claude đọc lại bằng trình duyệt và npm registry | dùng dữ liệu đọc lại: 6.3.1; Node 22 EOL 2027-04-30; Redis 7.4.x được hỗ trợ theo SECURITY.md |
| 13 | Bản đầu skeleton Task 8 tự chia giới hạn 3 trang thành số từ tối đa cho từng mục và yêu cầu Phúc rút mục 4, làm như đề ưu tiên viết ngắn | Claude | Vỹ đọc comment bàn giao và yêu cầu ưu tiên đủ, dễ hiểu | bỏ giới hạn số từ trong comment (issue #10); giới hạn 3 trang chỉ kiểm khi ghép, cắt chỗ trùng trước, không cắt phần giải thích |
| 14 | `docs/SOURCES.md` (PR #24) ghi mọi `#N` chỉ checklist trong `app/test/calibrate-query.mjs` và `app/test/lock-tests.mjs` đã đổi thành "mục N", nhưng diff chỉ sửa một chuỗi và một comment; các comment khác vẫn là `#10`–`#14` | Claude | Lần soát cuối Task 8: `git grep` các `#N` trên `main` rồi so với diff của PR #24 | sửa câu trong `docs/SOURCES.md` cho đúng phạm vi đã sửa; comment trong file code giữ nguyên vì GitHub không tự gắn link ở đó |
| 15 | Bản nháp comment đăng link Google Slides vào issue #11 (repo public) có ghi email Google của Vượng và Phúc | Claude | Lệnh đăng bị cơ chế kiểm tra quyền của Claude Code chặn vì lộ thông tin cá nhân | bỏ email khỏi comment rồi mới đăng |
| 16 | Speaker notes bản đầu của slide giới hạn, khi nên tránh, khuyến nghị dài khoảng 150–170 chữ mỗi slide, đọc mất khoảng 1 phút, trong khi khung chỉ cho 35–45 giây | Claude | Claude ước lượng lại thời lượng khi Vỹ hỏi kế hoạch quay | viết lại lời thoại ngắn hơn theo bản Canva |

## Nguyễn Khắc Vượng (`ai/vuong/AI-LOG.md`)

### 2026-11-18 — Review PR #14 (lịch v1.3, final 25/11)

- **Tool**: Claude (Claude Code), GitHub CLI.
- **Asked for**: Kiểm PR đang chờ Vượng review và trong đó có gì cần Vượng làm; review thử, báo các điểm cần chú ý; soạn review có tag rồi đăng.
- **Kept**: Năm điểm review: (1) phương án cắt 10 → 6 cặp chưa có trong `CONTRACT.md` mục 6; (2) Task 7 review chéo hạn 22/11 trùng ngày official, quá muộn; (3) pilot 19–21/11 không khớp với hạn code 20/11 và chỗ calibrate; (4) "máy thứ hai" vừa bị cắt được vừa là điều kiện xong của Task 3; (5) `docs/planning/*` còn lịch cũ. Đăng dạng *Comment*, tag Vỹ và Phúc.
- **Changed**: Không sửa nội dung bản nháp trước khi đăng.
- **Rejected**: Không có.
- **By hand**: Vượng yêu cầu review, xem bản nháp và quyết định đăng. Sau khi Vỹ sửa, Vượng yêu cầu kiểm lại.
- **Kiểm chứng**: Claude đối chiếu diff với `CONTRACT.md`, các issue #4–#13 và milestone trên GitHub. Lần kiểm lại: commit `2622f13` sửa đủ 5 điểm; PR đã merge chỉ với approve của Phúc; `CONTRACT.md` còn ghi pilot "19–21/11" ở dòng 9 và 242.

### 2026-11-18 — Xác nhận Task 1 (issue #1)

- **Tool**: Claude (Claude Code), GitHub CLI.
- **Asked for**: Kiểm issue Task 1 xem có cần comment gì không.
- **Kept**: Comment "pass" cho `CONTRACT.md` v1.2 và `docs/ISSUES.md`, nhận Task 2 (#4) và Task 3 (#5), nhờ Vỹ tick checklist và đóng issue.
- **Changed**: Không.
- **Rejected**: Chưa có.
- **By hand**: Vượng đồng ý đăng và dặn không được đóng issue; Claude không đóng, Vỹ tự đóng sau đó.
- **Kiểm chứng**: Claude kiểm Vượng đã approve PR #2 và #3, và issue vẫn `OPEN` sau khi đăng.

### 2026-11-18 — Task 2: service hai mode cache

- **Tool**: Claude (Claude Code), Docker Desktop.
- **Asked for**: Làm Task 2 theo `CONTRACT.md` mục 2–4, chạy kiểm thử, **không commit** để Vượng review trước.
- **Kept**: Bản Claude viết trên nhánh `feat/task2-service`, giữ sau khi Vượng review:
  - `app/src/products.js`: `plain` (cache-aside) và `coalesced` (`SET NX PX` lock, recheck, query, ghi cache rồi mới nhả lock bằng Lua compare-and-delete; waiter poll `WAIT_POLL_MS`, quá `WAIT_TIMEOUT_MS` hoặc lỗi Redis thì `miss-fallback`); body JSON thứ tự key cố định.
  - `app/src/index.js`: `/healthz` kiểm Redis `PING` và Postgres `SELECT 1`; `/products/:id` trả đủ 7 header, `400`/`404`/`500`; log JSON sự kiện lock (`lock_acquired`, `cache_set`, `lock_released`, `lock_not_owned`, `fallback`); `keepAliveTimeout` 120 s; tắt gọn khi `SIGTERM`.
  - `app/package-lock.json` để Dockerfile dùng `npm ci`.
- **Changed**: Sau review của Vượng:
  - Lỗi Redis trong `products.js`: request đã chạy query không còn trả `500` mà luôn trả `200` kèm `X-DB-Queries`, để tổng header khớp `pg_stat_statements`. Coalesced: lỗi `GET` cache đầu tiên và lỗi recheck của holder chuyển sang fallback (ghi cache xong mới nhả lock); holder `SET` cache lỗi sau khi query thì trả body với `miss-fallback`. Plain: `SET` cache lỗi vẫn trả body với `miss-query`. Plain `GET` lỗi vẫn `500` vì chưa query. Mọi lỗi đều log kèm `request_id`, `mode`, tên bước. Claude viết phần sửa.
  - Lệch chữ với contract (`pool.query` so với `pool.connect()` + `client.query()`; `X-Request-Id` không log từng request): giữ code, soạn bản nháp contract v1.4 chỉ đổi câu chữ (mục 2, mục 3, mục 4.5, pilot 20–21/11) và ghi chú giải thích cho PR Task 2. PR contract chưa mở.
- **Rejected**: Đổi code về `pool.query` (mất số đo `X-Pool-Wait-Ms`, cần để giải thích p95); log mọi request (làm thay đổi chính p95 đang đo); thêm công tắc `LOG_REQUESTS` (luôn phải tắt khi đo nên không cần).
- **By hand**: Vượng chọn làm Task 2 ngay và yêu cầu không commit để tự review. Vượng tự review code và nêu 3 điểm: (1) `products.js` dùng `pool.connect()` + `client.query()` lệch chữ với `CONTRACT.md` mục 3; (2) lỗi Redis ở recheck hoặc `SET` cache của holder trả `500` thay vì fallback theo mục 4.5; (3) `X-Request-Id` chỉ có trong log của `coalesced`. Vượng hỏi vì sao không sửa điểm 1 và 3, hỏi nên sửa thế nào cho đúng chủ đề seminar, rồi chọn hướng Claude đề xuất: sửa code điểm 2, sửa câu chữ contract cho điểm 1 và 3. Vượng không tự sửa dòng code nào.
- **Kiểm chứng**:
  - Smoke test (script tạm, không nằm trong repo) trên Docker Compose thật, `SEED_REVIEWS=800000`: 12/12 pass — body đúng chuỗi chuẩn của contract ở cả hai mode; hit cho `X-DB-Queries=0` và delta `calls` = 0; một request sau khi TTL tự hết cho 1 query; `400` khi mode sai, `404` khi không có product.
  - Runner của Phúc (PR #15, `PAIRS=1`): coalesced **hợp lệ** — 1 query, 199 `miss-wait`, 0 fallback, p95 186.7 ms, `burst_span` 18.2 ms. Plain **không hợp lệ** — 11–35/200 request timeout sau khoảng 10 s, nên tổng header lệch với `pg_stat_statements`.
  - `EXPLAIN ANALYZE` trên DB rảnh: 65–80 ms mỗi query, cao hơn mục tiêu 20–50 ms (Vỹ đo 34–40 ms trên máy khác ngày 17/11). Đây là việc calibrate `SEED_REVIEWS` của Task 3, chưa chỉnh.
  - Sau khi sửa lỗi Redis: test giả lập lỗi bằng Redis và pool giả (script tạm, không nằm trong repo) 10/10 pass, gồm thứ tự "ghi cache trước, nhả lock sau" ở nhánh recheck lỗi và lock được nhả khi `SET` lỗi. Smoke test trên Docker chạy lại 12/12 pass; coalesced burst 200 vẫn 1 query, 199 `miss-wait`; log không có `redis_error`.
  - Claude tự nhận ra burst trong smoke test bắn bằng `fetch` từ máy Windows không đồng thời thật (plain chỉ ra 2 `miss-query`), nên kết quả burst plain của smoke test không dùng làm bằng chứng; burst thật lấy từ runner của Phúc.

### 2026-11-19 — Merge PR #16 và mở PR contract v1.4 (#17)

- **Tool**: Claude (Claude Code), GitHub CLI.
- **Asked for**: Kiểm comment trong PR #16; merge PR #16; mở PR contract v1.4 theo bản nháp đã thống nhất.
- **Kept**: PR #16 có approve của Vỹ và Phúc, không có comment inline; squash merge. PR #17 chỉ sửa câu chữ `CONTRACT.md` (mục 2, 3, 4.5, pilot 20–21/11 ở đầu file và dòng 1.3, thêm dòng 1.4), reviewer Phúc và Vỹ.
- **Changed**: Thêm vào v1.4 việc sửa dòng lịch sử 1.3 theo nhắc nhở của Vỹ trong review #16.
- **Rejected**: Gợi ý của Vỹ commit script test vào `app/test/` không làm trong PR #16 mà dời sang Task 3.
- **By hand**: Vượng quyết định merge và mở PR v1.4.
- **Kiểm chứng**: `gh pr view` xác nhận trạng thái `MERGED`; `CONTRACT.md` không còn chuỗi "19–21/11".

### 2026-11-19 — Task 3: hạ tầng, calibrate và test lock

- **Tool**: Claude (Claude Code), Docker Desktop.
- **Asked for**: Làm Task 3 trên máy chuẩn (máy Vượng; máy Vỹ là máy thứ hai). Không commit trước khi Vượng review.
- **Kept**: Bản Claude làm trên nhánh `feat/task3-infra`, giữ sau khi Vượng review (có sửa, xem Changed):
  - Pin image theo tag cụ thể + digest: `postgres:16.16`, `redis:7.4.12` (`compose.yaml`), `node:22.23.5-alpine` (`app/Dockerfile`). Kiểm tag cụ thể trùng image với tag trôi đang dùng.
  - `SEED_REVIEWS` 800000 → 300000 trong `.env.example`, `compose.yaml`, `db/init/02-schema-seed.sh`. Giữ `cpus` mặc định.
  - `app/test/`: `lib.mjs` (helper), `calibrate-query.mjs` (#9), `lock-tests.mjs` (#10–14), `smoke.mjs`, `fault.test.mjs` (Redis/pool giả, thêm case recheck hit); script `npm` trong `app/package.json`.
  - Điền checklist #9–14 và mục "Calibrate hạ tầng" trong `docs/PILOT-CHECKLIST.md`; evidence trong `results/calibration/`, `results/calibration-cpus/`, `results/lock-tests/20261119T054509Z/`.
- **Changed**: Sau review của Vượng, Claude sửa:
  - Contract: thêm commit `cfdd84e` vào PR #17 (v1.4): `SEED_REVIEWS` 300000 ở mục 5, ví dụ body `review_count` 30000 ở mục 2, ghi chú dòng 1.1 đo trên máy Vỹ; cập nhật title và mô tả PR #17.
  - `lock-tests.mjs`: mỗi case chạy trong `try/finally`; `restore()` luôn unpause Postgres, xóa key test, tạo lại app1/app2 với env mặc định (kể cả khi app1 bị kill); xử lý Ctrl+C; chạy `restore()` cả trước case đầu; vòng chờ lock hết hạn ở #13 có giới hạn 10 s.
  - `compose.yaml`: healthcheck Postgres đổi sang TCP (`pg_isready -h 127.0.0.1`).
  - Chạy lại lock test và runner `PAIRS=2` vào thư mục sạch, xóa evidence cũ bị trùng; cập nhật số trong checklist; ghi chú "đổi seed phải `docker compose down -v`" vào checklist.
- **Rejected**: Thêm số dòng seed vào `/config` của app (đổi cấu trúc `/config`, phải qua contract); thay vào đó đề nghị Phúc ghi `count(*)` vào `config.json` của runner và ghi chú `down -v` trong README (file của Phúc).
- **By hand**: Vượng chốt máy chuẩn là máy mình, máy Vỹ là máy dự phòng. Vượng tự review bản Task 3 và nêu 4 điểm: (1) contract (cả PR #17) vẫn ghi `SEED_REVIEWS=800000`, dòng 1.1 cần ghi đo trên máy Vỹ; (2) `lock-tests.mjs` không dọn dẹp khi lỗi giữa chừng (app kẹt `LOCK_LEASE_MS=10` hoặc Postgres còn `pause`, mà `/config` hai instance vẫn khớp nên runner không phát hiện); (3) đổi seed không áp dụng lên DB đã có vì anonymous volume được giữ khi tạo lại container, `/config` không báo số dòng seed; (4) evidence `results/calibration-cpus/` bị trùng pair 1. Vượng đồng ý hướng sửa Claude đề xuất.
- **Kiểm chứng**:
  - Query đơn lẻ qua app (n=30, plain): seed 800000 p50 84.9 / p90 119.2 ms (không đạt); 400000 p50 38.8 / p90 48.1; 350000 p50 33.1 / p90 41.8; 300000 p50 32.9 / p90 39.2 / max 49.2 ms. Chọn 300000.
  - Runner `PAIRS=2` (thư mục sạch), seed 300000, `cpus` mặc định: 4/4 lượt hợp lệ, không còn cảnh báo trùng; plain 200 query, p95 4066–4191 ms; coalesced 1 query, p95 135–177 ms; `burst_span_ms` 27–66. (Lần đầu chạy `PAIRS=1` rồi `PAIRS=2` chung thư mục, 6/6 hợp lệ nhưng pair 1 bị trùng; đã xóa.)
  - `npm run test:lock` (bản có `try/finally`): #10–14 pass. #10: 1 query, có 1 `recheck_hit` thật. #12 (`LOCK_LEASE_MS=10`): 3 query, 3 `lock_not_owned`. #13 (SIGKILL holder): 10 waiter `miss-fallback` sau 2000.5–2008.3 ms, request sau lease `miss-query`. #14 (lock giả): 50/50 `miss-fallback`, log và header khớp delta `calls`. Sau khi chạy xong, `/config` của app1 trả `lock_lease_ms` 5000 (đã về mặc định). Chưa thử trường hợp case ném lỗi giữa chừng hoặc Ctrl+C.
  - Kiểm điểm 3 của Vượng bằng thực nghiệm: đổi `SEED_REVIEWS=50000` rồi `up` thì bảng vẫn 300000 dòng (cùng volume); `down` rồi `up` thì 50000 dòng (volume mới). Lúc kiểm, phát hiện thêm Postgres báo healthy khi seed chưa xong (`count(*) = 0`); sau khi đổi healthcheck sang TCP, ngay khi healthy đã đủ 300000 dòng.
  - `npm test` 11/11, `npm run test:smoke` 13/13.
  - Lần chạy lock test đầu: script tái dùng socket keep-alive tới container đã bị tạo lại (`ECONNRESET`), sửa bằng `resetAgent()`. Lần hai: #11 báo FAIL sai vì một holder gặp `recheck_hit` hợp lệ không có `cache_set`; sửa điều kiện kiểm trong script, không sửa service.

### 2026-11-23 — Task 8: soạn nháp phần REPORT.md và README.md của Vượng

- **Tool**: Claude (Claude Code).
- **Asked for**: Xem Task 8 yêu cầu Vượng viết gì; xác nhận đây đúng phần của Vượng (theo issue #10 và skeleton của Vỹ); soạn nháp vào máy để Vượng kiểm cùng entry AI-LOG này. Không commit trước khi Vượng review. Sau đó: kiểm lại ba điểm Vượng phát hiện (REPORT vượt 3 trang, dòng Template, số Windows lệch), gộp `main` mới nhất vào nhánh và cập nhật AI-LOG. Sau khi mở PR #26: kiểm review Approve của Vỹ và sửa theo, để Vượng review trước khi commit.
- **Kept**: Bản nháp của Claude trên nhánh `docs/report-vuong-sections` (chưa commit), nay đã rút gọn (xem Changed):
  - `REPORT.md`: mục 2.1 (môi trường, version), 2.2 (data và query), 3 (`plain`, `coalesced`, giữ cố định, kiểm lock mục 10–14), 6.2 (giới hạn của lock).
  - `README.md`: mục "Test phụ (tùy chọn)" (`npm test`, `test:smoke`, `test:lock`, `calibrate`).
- **Changed**: Ba điểm Vượng nêu và tình trạng sửa: (1) REPORT vượt 3 trang: Vượng yêu cầu rút gọn ngay, Claude rút bảy mục con của Vượng (2.1, 2.2, 3.1 đến 3.4, 6.2) từ 1.386 xuống 772 từ (giảm khoảng 44%, chưa đạt mức khoảng 600 từ đã đề xuất): bỏ các định nghĩa đã có ở mục 1, bỏ chi tiết lặp ở README và mục 7, đổi bảng 3.4 thành 4 gạch đầu dòng, bỏ ý "cái giá của cơ chế" ở 6.2 (đã có ở mục 1 và 4). Lượt rút gọn đầu (682 từ) cắt quá tay sáu ý cần giữ, đã bổ sung lại sau khi Vượng hỏi: lý do ghi cache trước khi nhả lock, điều kiện lease lớn hơn thời gian query của holder, bằng chứng recheck (1 holder đọc lại cache) và cơ cấu 119 `miss-wait` / 80 `hit` ở tình huống 10, câu giải nghĩa sau mục 3.4, và ý TTL của Redis không dựa trên đồng hồ monotonic ở 6.2. Cả `REPORT.md` còn 3.494 từ (trước 4.129), **vẫn vượt giới hạn 3 trang** theo ước tính; phần còn lại thuộc Vỹ và Phúc; (2) dòng "Template" ở đầu REPORT: không cần sửa trong nhánh, Vỹ đã xóa ở PR #25 và nhánh nhận thay đổi này khi gộp `main`; (3) số Windows: mục 2.1 trong REPORT đã ghi `10.0.26300` từ bản nháp; `README.md` dòng 81 (file của Phúc) vẫn ghi `26200`, **chưa sửa**, cần nhắn Phúc; `docs/PILOT-CHECKLIST.md` dòng 30 giữ nguyên vì mô tả lần calibrate ngày 19/11. Thay đổi khác sau review: gộp `main` mới nhất vào nhánh và xóa một heading `6.2` bị lặp. Sau review của Vỹ ở PR #26 (chưa commit): đổi câu cuối mục 3.4 (không còn nói mọi response trả `200`; ghi request của holder bị kill ở tình huống 13 mất kết nối), đổi điều kiện lease ở mục 3.2 và 6.2 từ median 43.1 ms sang query lâu nhất của holder 79.2 ms. Đổi đơn vị RAM ở mục 2.1 từ GiB sang GB (Vượng quyết định, để khớp `README.md`). Chờ Phúc sửa dòng Windows trong `README.md`. 
- **Rejected**: Chưa có.
- **By hand**: Vượng hỏi phần việc của mình trong Task 8, xác nhận đây đúng phần của mình và yêu cầu soạn nháp để tự kiểm. Chưa sửa dòng nào tại thời điểm ghi. Sau đó Vượng tự phát hiện ba điểm (REPORT vượt 3 trang, dòng Template ở đầu REPORT, số Windows lệch giữa README, checklist và REPORT) và nhờ Claude kiểm lại; riêng số Windows lệch thì Claude cũng đã nêu trước trong bản nháp (xem Kiểm chứng). Vượng yêu cầu gộp `main` vào nhánh và cập nhật AI-LOG. Vượng chưa sửa trực tiếp dòng nào trong `REPORT.md` và `README.md` (đã đối chiếu với bản Claude viết trước khi rút gọn: giống hệt), yêu cầu Claude rút gọn ngay, hỏi phần cắt có làm thiếu nội dung không, nhắc rằng file `.md` không có trang (nên số trang chỉ là ước lượng),, chuyển review của Vỹ ở PR #26 và yêu cầu Claude sửa ngay nhưng để Vượng review trước khi commit, và nhờ Claude điền các mục Kept, Changed, Rejected còn trống của entry này theo trạng thái thực tế tại thời điểm ghi.
- **Kiểm chứng**:
  - Số liệu trong bản nháp đối chiếu với file trong repo: `results/calibration/*seed300000.json` và `*seed800000.json` (p50 32.9 và 84.9 ms), `results/lock-tests/20261119T054509Z/case-10` đến `case-14`, `config.json` của lượt official, `app/package-lock.json` (pg 8.23.1, redis 4.7.1), `docs/SOURCES.md`. `npm test` chạy lại: 11/11.
  - Claude phát hiện `README.md` (Phúc) và checklist ghi Windows `10.0.26200`, trong khi máy hiện là `10.0.26300` (26H2) và khởi động lại lúc 05:06 ngày 22/11, trước lần chạy official; bản nháp ghi `10.0.26300`. Con số `26200` là của ngày 19/11. Windows không nằm trong `results/` (`config.json` chỉ ghi nhân WSL2), nên cần Vượng đối chiếu bằng `winver`. RAM là 31.31 GiB; README ghi "31.3 GB".
  - Claude tự bỏ một câu trong bản nháp ("không phải response sai") vì test lock không kiểm hash payload, và gắn nhãn "suy luận" cho chỗ nói số query có thể tăng theo số waiter. Câu "34–40 ms trên máy Vỹ ngày 17/11" lấy từ `CONTRACT.md` và `docs/ISSUES.md`, không có file đo trong `results/`.
  - Đo độ dài (sau khi gộp `main`): `REPORT.md` 4.129 từ, ước tính 7 trang (kiểu Word 11pt, lề 2 cm) đến 10 trang (kiểu xem trước GitHub in A4), bằng Chrome headless. `main` chưa có phần của Vượng đã 2.721 từ, ước tính 5 đến 7 trang. Bảy mục con của Vượng (2.1, 2.2, 3.1 đến 3.4, 6.2) tổng khoảng 1.386 từ. Đây là ước lượng, chưa phải bản xem trước GitHub mà Vỹ dùng; chưa rút gọn.
  - Kiểm lại ba điểm Vượng phát hiện: (1) REPORT vượt 3 trang: đúng (số đo ở trên), và `main` đã vượt dù chưa có phần của Vượng; (2) dòng "Template" ở đầu REPORT: đã bị Vỹ xóa ở PR #25 trên `main`; (3) số Windows: đúng là `10.0.26300` (`UBR` 9974), máy khởi động lúc 22:06 UTC ngày 21/11, 17 giờ trước lần chạy official, nên `README.md` dòng 81 (Phúc) ghi `26200` là sai; dòng 30 của `docs/PILOT-CHECKLIST.md` mô tả lần calibrate ngày 19/11 (lúc đó máy còn `26200`) nên không sai. Claude chưa sửa `README.md` dòng 81 vì là file của Phúc.
  - Sau khi rút gọn, Claude đối chiếu lại bằng script các số trong văn bản mới với file bằng chứng (p50 32.9 và 84.9 ms, các số của tình huống 10 đến 14, median 43.1 ms của holder ở mục 4): đều khớp. Ước tính trang vẫn là ước lượng bằng Chrome headless, chưa phải bản xem trước GitHub.
  - Sau khi Vượng hỏi phần cắt có làm thiếu không, Claude đối chiếu bản trước và sau khi cắt với đề (setup gồm version, máy, data, load; baseline; một thay đổi; yếu tố giữ cố định; giới hạn) và skeleton của Vỹ, phát hiện sáu ý bị cắt mất (liệt kê ở Changed), bổ sung lại rồi đối chiếu số mới (119 `miss-wait`, 80 `hit`, 1 `recheck_hit` ở case 10) với file: khớp. Các thành phần bắt buộc của đề trong phần Vượng đều còn.
  - Gộp `main`: nhánh `docs/report-vuong-sections` đã fast-forward lên `main` (`9e6e537`, có PR #25 của Vỹ) và áp lại thay đổi chưa commit bằng `git stash`, không conflict; xóa một heading `6.2` bị lặp (placeholder của Vỹ và mục của Vượng). Kiểm lại sau đó: `main` không có commit mới.
  - Lỗi của Claude (lượt rút gọn): cắt quá tay sáu ý cần giữ (xem Changed) vì chạy theo mục tiêu số từ; và dùng số trang ước lượng bằng Chrome làm cơ sở cắt, trong khi file `.md` không có trang và cách đo do Vỹ quy ước (in PDF A4 từ bản xem trước GitHub). Cả hai được phát hiện khi Vượng hỏi lại.
  - Lỗi của Claude: nói REPORT "còn thiếu mục 1, 5, 6.1 và 7" và ước 2.350 từ dựa trên nhánh tách trước khi PR #25 merge; sau khi `git fetch`, bản gộp thật dài 4.129 từ. Claude chỉ phát hiện khi đo lại theo điểm 1 do Vượng phát hiện.
  - Kiểm review của Vỹ ở PR #26 (cả ba điểm đúng): (1) các file `case-N.json` không ghi status code, và ở tình huống 13 request của holder bị kill nhận `socket hang up`; kiểm bằng file: tổng kết quả cache bằng đúng số request ở tình huống 10 (200), 12 (200), 14 (50), và 10 waiter của tình huống 13 đều có kết quả; (2) tính lại từ `results/official/*coalesced*/requests.jsonl`: query của holder có median 43.069 ms, lớn nhất 79.237 ms (10 giá trị, lượt `20261122T152236Z-coalesced-6`); (3) máy có 33.618.251.776 byte, tức 31.31 GiB (33.6 GB theo đơn vị thập phân); "31.3 GB" ở `README.md` (Phúc) và `docs/PILOT-CHECKLIST.md` dòng 30 là cách Windows hiển thị (GiB), nên không khớp đơn vị chặt chẽ. Claude đã nêu điều này; Vượng quyết định đổi mục 2.1 từ GiB sang GB cho khớp README thay vì nhờ Phúc sửa.
  - Lỗi của Claude (sau khi mở PR): câu "các response vẫn trả `200`" ở mục 3.4 quá rộng; lần kiểm trước báo OK chỉ vì script kiểm câu chữ có trong văn bản, không kiểm bằng chứng; điều kiện lease được so với median thay vì giá trị lớn nhất, ở cả 3.2 và 6.2. Vỹ phát hiện khi review; lần sửa này kiểm lại bằng file bằng chứng.

## Bửu Huỳnh Vĩnh Phúc (`ai/phuc/AI-LOG.md`)

Log của Phúc cho phần việc của mình: xác nhận contract (Task 1) và triển khai benchmark runner (Task 4). Ghi theo mẫu trong `ai/README.md`; chỉ ghi phần Phúc tự quyết định/kiểm tra vào mục **By hand**.

### 2026-11-18 — Task 1: Đọc repo và xác nhận `CONTRACT.md` v1.1

- **Tool**: Antigravity.
- **Asked for**: Đọc toàn bộ repo, xác định các việc Phúc cần làm theo độ khả thi, kiểm tra tính khả thi của `CONTRACT.md` v1.1 đối với `benchmark/`, soạn bản nháp comment xác nhận cho Issue #1 để Phúc duyệt trước khi đăng.
- **Kept**: Kế hoạch ưu tiên làm Task 4 (`benchmark/`) song song trước vì không bị block bởi `app/`, và nội dung comment xác nhận `CONTRACT.md` v1.1 trên Issue #1 (`#issuecomment-6973975171`).
- **Changed**: Bổ sung hai lưu ý tích hợp vào comment trên Issue #1: (1) `benchmark` đọc `cache_ttl_ms` từ `GET /config` vì `compose.yaml` không truyền env `CACHE_TTL_MS` cho service `benchmark`; (2) xuất `summary.csv` và `report_table.md` vào `results/<RESULTS_KIND>/` để dùng được cho cả `pilot` và `official`.
- **Rejected**: Không có.
- **By hand**: Phúc đọc bản nháp comment trước khi đồng ý đăng lên GitHub Issue #1 và yêu cầu triển khai Task 4 trên branch mới.
- **Kiểm chứng**: Đã kiểm tra trạng thái GitHub Issues/PRs bằng `gh issue view 1 --comments` và `compose.yaml` trước khi đăng comment.

### 2026-11-18 — Task 4: Triển khai benchmark runner (`benchmark/`)

- **Tool**: Antigravity.
- **Asked for**: Tạo branch `feat/task4-benchmark-runner`, triển khai `benchmark/src/stats.js`, `benchmark/src/aggregate.js`, `benchmark/src/run.js`, `benchmark/test/selftest.js` theo `CONTRACT.md` v1.1 (mục 2, 3, 5, 6, 7, 8) và chạy kiểm chứng.
- **Kept**:
  - `benchmark/src/stats.js`: snapshot `pg_stat_statements` dưới role `bench_ro` (không gọi `pg_stat_statements_reset()`), chờ key hết hạn tự nhiên bằng `PTTL`/`EXISTS` (không gọi `DEL`).
  - `benchmark/src/aggregate.js`: tính nearest-rank p50/p95, kiểm tra 5 điều kiện validity (giữ `miss-fallback` và `queries_per_expiry > 1` của `coalesced` trong tập hợp lệ theo v1.1), xuất `summary.csv` & `report_table.md` (tách biệt `median_of_run_p95_ms` và `median_of_pair_delta_p95_ms`), kèm CLI tính lại độc lập từ `requests.jsonl`.
  - `benchmark/src/run.js`: kiểm `/healthz` + `/config`, warm-up, pre-warm 200 keep-alive connections bằng `undici.Pool` (100/instance), monotonic clock, retry lượt invalid nhưng giữ nguyên log kèm `invalid_reasons`.
  - `benchmark/test/selftest.js`: test end-to-end với mock RESP2 + Postgres wire v3 + 2 mock HTTP app servers.
- **Changed**: Sửa logic gán `invalid_reasons` trong `benchmark/src/aggregate.js` sau khi chạy test phát hiện thông báo sai lệch giữa số query và trạng thái thiếu header ở request lỗi `500`.
- **Rejected**: Không sửa `compose.yaml`, `app/`, `CONTRACT.md` hay `AI-LOG.md` ở root để giữ đúng ranh giới quyền sở hữu file.
- **By hand**: Phúc yêu cầu ưu tiên các task khả thi thực hiện độc lập và tách branch mới (`feat/task4-benchmark-runner`).
- **Kiểm chứng**:
  - `node --check` trên tất cả file JS trong `benchmark/src/` và `benchmark/test/`.
  - `npm test` (`benchmark/test/selftest.js`) pass 4 nhóm kiểm tra: phát hiện lệch `/config`, chạy end-to-end `PAIRS=1` / `BURST_SIZE=200` + tính lại độc lập bằng `src/aggregate.js`, giữ log lượt invalid + chạy bù, và rule fallback v1.1 + nearest-rank p95.
  - `docker compose build benchmark` và `docker compose run --rm -e PAIRS=1 -e BURST_SIZE=20 benchmark` chạy qua stack thật (`postgres:16` với `pg_stat_statements` và seed 800k dòng, `redis:7`, `app1`/`app2` stub): kiểm `/healthz` + `/config` khớp, snapshot `pg_stat_statements` dưới role `bench_ro` thành công, phát hiện `501` stub từ `app`, lưu đủ log lượt invalid (`n_ok=0/20`, `app1: 10, app2: 10`), xuất `summary.csv` & `report_table.md` rồi dọn sạch bằng `docker compose down -v`.
  - Đồng bộ branch theo `origin/main` (`4a4ec54`, PR #2 và #3) và duyệt PR #14 (`CONTRACT.md` v1.3).

### 2026-11-19 — Task 4: Xử lý góp ý review PR #15

- **Tool**: Antigravity.
- **Asked for**: Cập nhật `benchmark/` theo góp ý của `@tranquocvy` ở PR #15 (dùng `recomputeAndAggregateDir(kindDir)` ở cuối `run.js` kèm cảnh báo trùng `(pair, mode)`, ghi timeout client vào `config.json`, bổ sung thông tin CPU/RAM máy chạy).
- **Kept**:
  - `benchmark/src/run.js`: chuyển sang gọi `recomputeAndAggregateDir(kindDir)` ở cuối lệnh; ghi `client_headers_timeout_ms`, `client_body_timeout_ms` (giữ nguyên 10000 ms), `cpu_count`, `cpu_model`, `total_memory_mb` vào `config.json`.
  - `benchmark/src/aggregate.js`: cảnh báo qua `console.warn` và ghi chú trong `report_table.md` khi tồn tại hơn 1 lượt valid cùng `(pair, mode)`.
  - `benchmark/test/selftest.js`: bổ sung test kiểm tra các trường mới trong `config.json` và chạy 2 lần liên tiếp vào cùng `results/<kind>/` để xác minh tổng hợp đủ cả 4 lượt kèm cảnh báo trùng.
- **Changed**: Không giữ `writeAggregateOutputs(kindDir, allSummaries)` cho riêng lượt hiện tại nữa mà quét toàn bộ thư mục `results/<kind>/`.
- **Rejected**: Không nâng client timeout lên trên 10 s (giữ nguyên 10000 ms theo yêu cầu của Vỹ để việc hiệu chỉnh nằm ở Task 3).
- **By hand**: Phúc đọc review của Vỹ trên PR #15 và quyết định sửa ngay vào nhánh trước khi merge, đồng thời thêm thông tin CPU/RAM như gợi ý.
- **Kiểm chứng**: `node --check` trên tất cả file JS và `npm test` (`benchmark/test/selftest.js`) pass toàn bộ sau khi sửa.

### 2026-11-22 — Task 5: Cập nhật hậu PR #18 và chạy Pilot (`PAIRS=5`)

- **Tool**: Antigravity, Docker Desktop (`28.5.1`).
- **Asked for**: Cập nhật 3 đầu việc Vượng nhờ ở PR #18 (`benchmark/Dockerfile`, `seed_reviews_count` trong `config.json`, `README.md`), đồng bộ `CONTRACT.md` v1.4, chạy Pilot 5 cặp (`PAIRS=5`) và điền `docs/PILOT-CHECKLIST.md`.
- **Kept**:
  - `benchmark/Dockerfile`: pin `node:22.23.5-alpine@sha256:1314fb30ec37592d5845e5a160d522c0e680972aa534549940b8d73bde88481a` khớp với `app/Dockerfile`.
  - `benchmark/src/stats.js` & `benchmark/src/run.js`: bổ sung `getReviewsRowCount` lưu `seed_reviews_count` vào `config.json` (thử `SELECT count(*)` rồi fallback sang `pg_class.reltuples` khi `bench_ro` chưa có quyền `SELECT` trên `reviews`), cập nhật `CANONICAL_PRODUCT_1_JSON` lên `review_count: 30000`.
  - `README.md`: bỏ dòng cảnh báo stub, bổ sung hướng dẫn `docker compose down -v` khi đổi `SEED_REVIEWS` và lưu ý chạy trong thư mục kết quả sạch.
  - `docs/PILOT-CHECKLIST.md`: điền đầy đủ kết quả và đường dẫn evidence cho mục `#1–8`, `#15`, `#16`.
- **Changed**: Đổi query fallback trong `getReviewsRowCount` từ `GREATEST(n_live_tup, reltuples)` sang ưu tiên `NULLIF(c.reltuples::bigint, -1)` sau khi kiểm chứng trực tiếp trên Postgres 16 thấy `pg_stat_user_tables.n_live_tup` bị cộng đúp thành `600000` ngay sau init+`ANALYZE`.
- **Rejected**: Không cấp lại quyền cho `bench_ro` trong file `db/init/` (thuộc sở hữu Vượng); dùng `pg_class.reltuples` khi `bench_ro` thiếu quyền `SELECT` để giữ nguyên ranh giới file.
- **By hand**: Phúc kiểm tra và phê duyệt các PR trung gian (#17), yêu cầu chạy đồng bộ `main` và thực thi Pilot trên máy của mình.
- **Kiểm chứng**:
  - `npm test` trong `benchmark/` pass toàn bộ sau khi sửa `stats.js`.
  - `node app/test/smoke.mjs` trên stack thật: `ALL PASS` (#1, #2, #3, 400/404).
  - `docker compose run --rm -e PAIRS=5 -e RESULTS_KIND=pilot-r1 benchmark`: **10/10 lượt `VALID`**, `seed_reviews_count: 300000`, `queries_saved: 199 (199–199)`, `delta_p95_ms: -1762.677 (-1956.738–-1598.673) ms`, `node benchmark/src/aggregate.js results/pilot-r1` exit 0.

### 2026-11-22 — Task 5: Xử lý review PR #19 và duyệt PR #20 (`CONTRACT.md` v1.5)

- **Tool**: Antigravity, Docker Desktop (`28.5.1`), GitHub CLI (`gh`).
- **Asked for**: Xử lý yêu cầu sửa ở PR #19 (`CHANGES_REQUESTED` từ `@tranquocvy`) và review/approve PR #20 (`CONTRACT.md` v1.5).
- **Kept**:
  - Chạy lại 5 cặp pilot vào `results/pilot-r1/` bằng `RESULTS_KIND=pilot-r1` (để `config.json` ghi đúng `results_kind: "pilot-r1"`), dọn trống `results/pilot/` chỉ giữ `.gitkeep`.
  - Cập nhật đường dẫn và số liệu `pilot-r1` trong `docs/PILOT-CHECKLIST.md`, ghi rõ mục #15 trên máy Phúc là chạy từ volume sạch trên nhánh phát triển (không phải fresh clone).
  - Duyệt PR #20 sau khi đối chiếu cách diễn đạt `CACHE_TTL_MS` với số liệu `burst_span_ms` thực đo.
- **Changed**: Thay đổi thư mục lưu evidence pilot từ `results/pilot/` sang `results/pilot-r1/` để tránh gộp trùng với lần chạy `PAIRS=1` mặc định ở Task 7.
- **Rejected**: Không chỉ `git mv` thư mục `results/pilot/` cũ sang `results/pilot-r1/` vì `config.json` cũ vẫn mang `"results_kind": "pilot"`; chạy lại sạch từ `docker compose down -v`.
- **By hand**: Phúc kiểm tra PR #20, yêu cầu thực hiện cả việc approve PR #20 và sửa PR #19 theo góp ý của Vỹ.
- **Kiểm chứng**:
  - `docker compose run --rm -e PAIRS=5 -e RESULTS_KIND=pilot-r1 benchmark`: 10/10 lượt `VALID`, `0` `miss-fallback`, `queries_saved = 199 (199–199)`, `delta_p95_ms = -1762.677 (-1956.738–-1598.673) ms`.
  - `node benchmark/src/aggregate.js results/pilot-r1`: exit 0; `node app/test/smoke.mjs`: `ALL PASS`.
  - `results/pilot/` chỉ còn duy nhất `.gitkeep`.

### 2026-11-23 — Task 8 (và review PR #21, #22): Điền môi trường đo trong README và mục 4 Kết quả trong REPORT

- **Tool**: Antigravity, GitHub CLI (`gh`), Node.js.
- **Asked for**: Kiểm tra PR #21 (official 10 cặp) & PR #22 (crosscheck Task 6), sau đó thực hiện phần việc của Phúc trong Task 8 (điền mục `Môi trường đo chính thức` ở `README.md` và viết mục `4. Kết quả` ở `REPORT.md`) trên nhánh riêng.
- **Kept**:
  - `README.md`: bổ sung đầy đủ thông số máy chuẩn, OS/Docker/Compose, image tags+digest, cấu hình `[calibrate]` đóng băng, commit `3682b13`, ghi chú nguồn `seed_reviews_count` (`pg_class.reltuples` ở `3682b13` vs `count(*)` từ `8e97ebd`), và các quy ước tổng hợp của `benchmark/src/aggregate.js`.
  - `REPORT.md`: điền mục `4. Kết quả` với bảng `median (min–max)` qua 10 cặp official (`queries_saved = 199 (114–199)`, `median_of_pair_delta_p95_ms = −3696.122 (−4353.170 đến −1863.389) ms`, `0` fallback), phân tích spread `115–200` của `plain`, nguyên nhân `pool_wait_ms`/`query_ms`/`lock_wait_ms` và lưu ý `burst_span_ms` max `98.135 ms`.
- **Changed**: Giữ nguyên toàn bộ các mục còn lại trong `REPORT.md` (mục 1, 2, 3, 5, 6, 7 thuộc phần của Vượng và Vỹ) để không xung đột quyền sở hữu file.
- **Rejected**: Không tự đóng `Issue #10` (`Refs #10` thay vì `Closes #10`) vì Task 8 còn phần của Vượng và Vỹ.
- **By hand**: Phúc kiểm tra phân tích log của PR #22, duyệt phản hồi review Approve cho PR #22, và xác nhận kế hoạch thực hiện Task 8 trước khi tạo nhánh `docs/task8-results-readme`.
- **Kiểm chứng**:
  - Chạy `node benchmark/src/aggregate.js results/official`: exit 0, đối chiếu khớp toàn bộ con số trong `REPORT.md` với `results/official/report_table.md` và `results/official/*/config.json`.
  - Kiểm `git diff --stat`: chỉ sửa 3 file `README.md`, `REPORT.md`, `ai/phuc/AI-LOG.md`.
- **Sau review của Vỹ (PR #23 & review PR #24, 23/11):**
  - Duyệt PR #24 (Task 7: `docs/SOURCES.md`) sau khi đối chiếu version và digest với `compose.yaml`, `Dockerfile` và `package-lock.json`.
  - Sửa PR #23 theo 3 yêu cầu và 2 góp ý của `@tranquocvy`: đổi `Docker Desktop 29.9.3` thành `Docker Engine 29.9.3 (Docker Desktop, WSL2)`, đổi `Compose v2` ở dòng 15 `README.md` sang `Compose 5.x` kèm lưu ý `docker compose build` khi máy đã chạy bản cũ, ghi rõ nguồn thông số host (`docs/PILOT-CHECKLIST.md`) tách với `config.json` WSL2 VM, và chỉnh câu phần `65 ms` chưa xác định nguồn ở `REPORT.md` mục 4 cho nhất quán với PR #22.
  - Cập nhật `REPORT.md` theo skeleton bàn giao trên Issue #10: bổ sung `### 2.3 Load và cách đo` (chuyển đoạn quy ước từ mục 4 lên `2.3`) và gỡ đoạn "Lưu ý dữ liệu" khỏi mục 4 (chuyển về mục `6.1` do Vỹ viết).
- **PR #27 — `README.md` theo skeleton & warm-up ở `REPORT.md` 2.3 (`23/11`, `docs/task8-readme-skeleton`):**
  - Duyệt PR #25 (`REPORT.md` mục `1`, `5`, `6.1`, `7`) và PR #26 (`REPORT.md` mục `2.1`, `2.2`, `3`, `6.2` và `Test phụ`).
  - Bổ sung câu về bước warm-up (`CONTRACT.md` mục 6) vào `REPORT.md` mục `2.3` theo góp ý review PR #23.
  - Viết lại `README.md` theo skeleton Issue #10: thêm `Kết quả chính`, liệt kê Docker Engine/Compose đã kiểm trên 3 máy, hướng dẫn chạy từ fresh clone tương thích cả Bash lẫn Windows PowerShell (`-e PAIRS=1`, giữ lệnh `RESULTS_KIND=official`), đo thời gian thật và output mẫu, mục `Kết quả nằm ở đâu`, mục `Chạy lại và lỗi thường gặp` (`docker compose --profile bench build`), cập nhật OS build máy chuẩn `10.0.26200` → `10.0.26300`.
  - **Sau review PR #27 (`CHANGES_REQUESTED` từ `@tranquocvy`, đồng thời rebase lên `main` sau khi PR #26 merge):** giữ nguyên mục `## Test phụ (tùy chọn)` của Vượng từ PR #26; bỏ `"và trạng thái Redis"` khỏi mô tả `snapshots/before.json` & `after.json`; ghi rõ `Docker Compose v2.40.3-desktop.1` lấy từ `docker compose version` trên máy Phúc (không gán vào `docs/SOURCES.md`); tách rõ số đo máy Phúc vs ước lượng vs log máy chuẩn trong `Thời gian dự kiến`, thống nhất khung giờ official `15:21–15:23 UTC` và giữ lại lệnh chạy official.
  - **Kiểm chứng:** Chạy thử trên PowerShell từ volume sạch (`docker compose --profile bench down -v`, `docker compose --profile bench build` mất `4.48 s` khi có image nền, `docker compose run --rm -e PAIRS=1 benchmark` mất `32.91 s` với `300000` dòng seed → `2/2 VALID`: `plain` `130` queries `p95=1347.343 ms`, `coalesced` `1` query `p95=56.084 ms`, `delta=-1291.259 ms`), `npm --prefix app test` (`ALL PASS`), dọn `results/pilot/` chỉ còn `.gitkeep` và `docker compose --profile bench down -v`.

### Lỗi assistant / vấn đề phát hiện trong quá trình làm

| # | Lỗi / Vấn đề | Assistant | Cách phát hiện | Cách sửa |
| --- | --- | --- | --- | --- |
| 1 | Unescaped backticks bên trong template literal trong `benchmark/src/aggregate.js` (dòng 325–340) gây `SyntaxError` | Antigravity | Chạy `node --check src/aggregate.js` | Đổi thành `` \` `` |
| 2 | Khi một request trong burst trả `500` (`db_queries: null`), `computeRunSummary` vẫn ghi thêm `db_queries_mismatch: headers=39 vs pg_stat_statements=39` và `burst_span_exceeded: nullms > 100ms` dù hai số bằng nhau | Antigravity | Quan sát output của `npm test` (case invalid run 39/40) | Tách check `missing_x_db_queries_header` chỉ áp dụng cho `status === 200`, tách `burst_span_missing_timestamps` khỏi `burst_span_exceeded` |
| 3 | `docker compose build` không build lại service `benchmark` vì service này nằm trong `profiles: ["bench"]`, khiến lần chạy pilot đầu vẫn dùng image cũ | Antigravity | Kiểm tra `config.json` thấy thiếu `seed_reviews_count` và `cpu_count` | Chạy tường minh `docker compose build benchmark` và chạy lại toàn bộ Pilot `PAIRS=5` |
| 4 | Fallback `GREATEST(n_live_tup, reltuples)` ghi `seed_reviews_count: 600000` dù bảng thật chỉ có `300000` dòng (Postgres 16 cộng đúp `n_live_tup` sau `INSERT` + `ANALYZE` khi init) | Antigravity | Kiểm tra `config.json` vs `baseline_payload_sha256` và truy vấn trực tiếp `psql` kiểm chứng `reltuples=300000`, `n_live_tup=600000` | Đổi sang `COALESCE(NULLIF(c.reltuples::bigint, -1), s.n_live_tup)` trong `benchmark/src/stats.js` và chạy lại Pilot `PAIRS=5` xác nhận `300000` |
| 5 | Bản đầu PR #27 ghi nhầm `snapshots/before.json` và `after.json` có "trạng thái Redis", và trỏ `Docker Compose v2.40.3-desktop.1` (máy pilot) về `docs/SOURCES.md` dù `SOURCES.md` chưa có số này | Antigravity | Review PR #27 (`CHANGES_REQUESTED` từ `@tranquocvy`) | Bỏ `"và trạng thái Redis"` khỏi mô tả snapshot; ghi rõ `v2.40.3-desktop.1` lấy trực tiếp từ `docker compose version` trên máy Phúc |
