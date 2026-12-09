# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Bùi Phan Thanh Phúc · MSSV: 2A202603981 · Mã học viên (`--team`): 2A202603981

Máy đo: AMD Ryzen 7 PRO 4750U, 8 lõi / 16 luồng; RAM 31,2 GB; Windows 10 Pro 10.0.19045; Docker 28.0.4 trên WSL2; dùng `compose.yaml`. PostgreSQL được ghim 4 CPU logic (tương đương 2 lõi vật lý).

**Ghi chú môi trường và nguồn số liệu.**

- Docker/WSL2 dùng cgroup v1 làm trống `throttled_pct` và `server_cores`, khiến `lab.py plot` lỗi và thiếu `ramp.png` bắt buộc với `labkit`; mình bật cgroup v2 bằng `.wslconfig` (`kernelCommandLine = cgroup_no_v1=all`), xoá `results/ramp.csv` rồi chạy lại `lab.py ramp --engine pg-hnsw --set ef_search=40`. File mới do `lab.py` sinh hoàn toàn, không sửa tay; lượt cũ ở commit `22c3b30`.
- `localhost` thử IPv6 (`::1`) rồi treo, làm client lỡ cửa sổ khởi động 3 s và QPS bằng 0; mọi lệnh `lab.py` ở đây dùng `PGHOSTADDR=127.0.0.1`, cần đặt biến này khi replay `race-config.json` trên Windows.
- Số ngoài `results/`: import `qdrant_client` khoảng 3 s theo `python -X importtime`; đồng hồ ±1 ms theo `time.get_clock_info('time')` trên Python 3.12/Windows (`GetSystemTimeAsFileTime`); fraud rate theo tuần từ `data/paysim/paysim-stats.json`, do `bank-prepare` tạo.
- `srvCPU` báo khoảng 5,2 lõi dù Postgres ghim 4 CPU logic (`Cpus_allowed_list: 0-3`), nên chỉ dùng so tương đối, không tin số tuyệt đối (`results/ramp.csv`; `compose.yaml`).


## Phần A: ngân sách SLO

**A1.** Ngân sách đề xuất 100 ms: mạng vào 15; nhận/xác thực/định tuyến 8; lấy feature 15; tra vector 25; chấm điểm 15; ghi log 7; trả kết quả 15 ms. Mình dành 25 ms cho tra vector theo p99 vì đó là giới hạn SLO của bước này.

Mình dùng p99 vì trung bình che khuất giao dịch chậm. Nếu 7 bước độc lập, mỗi bước có 1% khả năng chậm, xác suất có ít nhất một bước chậm là `1 − 0,99^7 ≈ 6,8%`; ở 2 000 TPS, 1% là 20 giao dịch/s. Timeout có thể từ chối nhầm giao dịch hoặc buộc hệ thống duyệt thiếu kiểm tra.

**A2.** Ở 70 119 dòng, exact có p50 15,32 ms và p99 21,49 ms, dưới ngưỡng 25 ms trong phép đo đơn-client (`results/fraud.csv`, `setting=exact`). Exact có thể đáp ứng ngưỡng ở quy mô này, nhưng chưa đủ căn cứ cho tải 2 000 TPS hay quy mô ngân hàng.

Ngoại suy tuyến tính cho ngưỡng 25 ms cho khoảng `70 119 × 25 / 21,49 ≈ 81 600 dòng`; đây chỉ là ước lượng vì p99 gồm cả chi phí cố định. Nếu p50 15,32 ms gần CPU time mỗi truy vấn, exact cần khoảng 30,6 lõi ở 2 000 TPS; đây không phải số đo CPU (`results/fraud.csv`, `setting=exact`).

**A3.** Ramp trong `results/ramp.csv` đo `pg-hnsw` với `ef_search=40`. QPS tăng mạnh đến 8 client: 1 444 QPS, p99 11,06 ms. Tăng lên 16 client chỉ thêm khoảng 3,2% QPS (1 490), trong khi p99 tăng lên 22,99 ms, khoảng 2,1 lần; đây là đầu gối gần mức 8–16 client. Từ 16 client trở đi QPS gần như đi ngang, còn p99 vượt 25 ms ở 32 client (60,46 ms) (`results/ramp.csv`, các dòng `conc=8`, `16`, `32`, `64`).

Trong ramp, `conc=8/16/32` cho `littles_L=8,00/15,99/32,06`; chẳng hạn `1 444,3 × 0,00554 ≈ 8,00` (`results/ramp.csv`, các dòng `conc=8/16/32`). Closed loop chỉ gửi request kế sau phản hồi nên số request đồng thời không vượt số client; open loop vẫn phát tải khi hệ thống chậm và có thể phơi ra hàng đợi mà ramp che khuất (coordinated omission). Little’s law dùng mean, không phải p99: ở 2 000 TPS và mean 5,54 ms sẽ có khoảng 11 request đang xử lý (`results/ramp.csv`, `conc=8`).

Mốc 8 client cho 1 444 QPS ở p99 11,06 ms. Với N+1 cần 3 replica: nếu một hỏng, hai còn lại cho công suất ngoại suy 2 888 TPS (44% headroom), còn một replica chỉ 1 444 TPS, dưới nhu cầu 2 000 (`results/ramp.csv`, `conc=8`). Ramp đo HNSW `ef_search=40`, race dùng VectorChord `probes=15,epsilon=1.0`, nên cần benchmark đúng engine.

## Phần B: index và đánh đổi

**B1.** Bảng dưới đây dùng dòng đầu tiên theo thứ tự núm tăng dần có recall ≥ 0,90.

| engine        | `--opt`                                | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS (8 client, closed loop) |
| ------------- | -------------------------------------- | --------: | --------------: | -------: | --------------------------------- | -----: | --------------------------: |
| `pg-hnsw`     | mặc định (`m=16,ef_construction=64`)   |      98,4 |           371,1 |    887,6 | `ef_search=20`                    | 0,9018 |                     1 695,8 |
| `pg-vchordrq` | mặc định (`lists=300,build_threads=4`) |      17,1 |           394,4 |    877,8 | `probes=10`                       | 0,9049 |                     1 229,6 |
| `qd-int8`     | mặc định (`m=16,ef_construct=64`)      |      11,1 |           755,0 |    933,0 | `ef=32`                           | 0,9030 |                     1 159,9 |

![Đường Pareto của các cấu hình](../results/pareto.png)

Nguồn bảng: `results/sweep.csv`; vấn đề Qdrant `errors=8` và cách đọc QPS sweep được giải thích ở D, mục 2.

`size_mb` của Postgres chỉ là index, chưa gồm bảng; của Qdrant là toàn collection, gồm vector gốc, bản nén và đồ thị. Hai số không cùng phạm vi lưu trữ nên không thể so trực tiếp (`results/sweep.csv`).

VectorChord build trong 17,1 s, HNSW trong 98,4 s, tức nhanh hơn khoảng 5,8 lần. Ở recall xấp xỉ 0,95, HNSW đạt 1 307,1 QPS (`ef_search=40`), VectorChord 738,2 (`probes=20`); IVF phải dò thêm list để tìm hàng xóm ở cụm khác. VectorChord chọn list bằng IVF, tính gần đúng trên mã RaBitQ nén rồi rerank bằng vector gốc; epsilon điều chỉnh lượng tìm kiếm/rerank (`results/sweep.csv`).

`pg-halfvec` dùng 185,6 MB theo `stats_before` của file churn, so với 371,1 MB của HNSW trong sweep: giảm khoảng 50%. Float32 chiếm 4 byte mỗi chiều, float16 chiếm 2; index nhỏ hơn có thể nằm vừa cache nhiều hơn và giảm dữ liệu phải đọc (`results/churn-pg-halfvec-20261209-063907.json`; `results/sweep.csv`).

**B2.** Ba lượt lặp cùng cấu hình `pg-vchordrq`, build mặc định, `probes=15,epsilon=1.0`. Recall không đổi vì sweep dùng cùng index tĩnh, cùng truy vấn và phép tìm kiếm tất định (`results/sweep.csv`, ba dòng cấu hình này).

| Lần đo 8 client | recall |     QPS | p99 (ms) | Nguồn                                      |
| --------------: | -----: | ------: | -------: | ------------------------------------------ |
|               1 | 0,9296 | 1 529,4 |    12,83 | `results/sweep.csv`, `2026-12-09 06:55:30` |
|               2 | 0,9296 | 1 535,5 |    11,89 | `results/sweep.csv`, `2026-12-09 06:55:46` |
|               3 | 0,9296 | 1 636,0 |    11,01 | `results/sweep.csv`, `2026-12-09 06:56:03` |

Ở 8 client, QPS trải 106,6 (6,8% trung bình) và p99 1,82 ms. Ở 16 client, QPS là 1 567,4–1 941,6 (20,8%) và p99 17,02–27,00 ms (9,98 ms); khi `p-134` dừng p99 là 17,02–20,00, còn lúc chạy là 21,01 và 27,00 ms (`results/sweep.csv`; các file churn và race `pg-vchordrq`).

Ngưỡng tham khảo để phân biệt QPS là hơn 6,8% ở 8 client; ở 16 client cần hơn 20,8% và cùng trạng thái tiến trình nền. Với p99, sai số đồng hồ đòi hỏi chênh trên khoảng 2 ms ở 8 client; nhóm 16-client đã dừng trải 2,98 ms, còn toàn bộ lượt trải 9,98 ms. Recall sweep không đổi, còn churn chênh 0,0009 (0,9282–0,9291) (`results/sweep.csv`; các file churn/race `pg-vchordrq`).


**B3.** Các khoảng HNSW là min–max qua ba lần build; IVFFlat được đo một lần cho mỗi mức probes (`results/fraud.csv`).

| index               | tham số             |      recall@k |        fill |      catch@1% |           AUC |     p99 (ms) |
| ------------------- | ------------------- | ------------: | ----------: | ------------: | ------------: | -----------: |
| none                | exact               |        1,0000 |       1,000 |        0,8915 |        0,9796 |       21,494 |
| HNSW m=16 (3 build) | `ef_search=5`       | 0,4799–0,4823 |       0,500 | 0,8747–0,8878 | 0,9646–0,9673 |  2,531–4,003 |
| HNSW m=16 (3 build) | `ef_search=10–100`  | 0,9463–0,9728 |       1,000 | 0,8785–0,8926 | 0,9759–0,9798 |  2,547–4,532 |
| HNSW m=4 (3 build)  | `ef_search=5`       | 0,4187–0,4623 |       0,500 | 0,8422–0,8714 | 0,9521–0,9642 |  2,395–3,400 |
| HNSW m=4 (3 build)  | `ef_search=10–40`   | 0,7736–0,9086 |       1,000 | 0,8308–0,8904 | 0,9640–0,9786 |  1,909–3,723 |
| IVFFlat `lists=265` | `probes=1/2/4/8/32` | 0,8775–1,0000 | 0,999–1,000 | 0,8893–0,8922 | 0,9791–0,9799 | 3,540–17,983 |


- **B3a.** Với `ef_search=5` nhỏ hơn k=10, ANN chỉ trả tối đa 5 ứng viên; fill đo được khoảng 0,50. Truy vấn không báo exception chỉ vì trả thiếu hàng, nên trong production mình sẽ theo dõi `returned_rows / k` và cảnh báo khi fill thấp hơn 1 (`results/fraud.csv`, các dòng HNSW `ef_search=5`).
- **B3b.** So với exact (catch@1% 0,8915), HNSW m=16 `ef_search=5` mất 0,5177–0,5201 recall nhưng chỉ 0,0037–0,0168 catch; m=4 `ef_search=10` mất ít recall hơn (0,1136–0,2264) nhưng mất catch nhiều hơn (0,0170–0,0607) (`results/fraud.csv`). Fill 0,500 nghĩa là tối đa 5 ứng viên được trả; HNSW tìm qua đồ thị, ưu tiên ứng viên gần chứ không chọn ngẫu nhiên, nhưng không bảo đảm đó là 5 hàng xóm gần nhất toàn cục. Nếu các hàng bị bỏ qua xa hơn, trọng số `1/(khoảng cách + 0,001)` khiến ảnh hưởng của chúng nhỏ hơn. Đồ thị thưa m=4 có thể đứt đường tới hàng xóm gần, nên vẫn mất catch nhiều hơn dù recall giảm ít hơn (`docs/GUIDE.md`, mục 2.1). Mình sẽ theo dõi cả hai: catch đo hiệu quả nghiệp vụ, recall cảnh báo chất lượng truy hồi.
- **B3c.** Exact p99 là 21,494 ms ở 70 119 dòng, dưới 25 ms trong phép đo đơn-client; ngoại suy A2 cho ngưỡng khoảng 81 600 dòng. 100 triệu dòng lớn hơn khoảng 1 426 lần bộ đo, nên exact khó phục vụ ở quy mô đó. HNSW m=16 `ef_search=5` có catch 0,8747–0,8878, còn IVFFlat 0,8893–0,8922 so với exact 0,8915; ANN giảm tải và cho dư địa tăng trưởng, nhưng đây vẫn là kết quả 70K chứ không phải benchmark 100 triệu dòng (`results/fraud.csv`).
- **B3d.** `data/paysim/paysim-stats.json`, trường `fraud_rate_by_week` do `bank-prepare` sinh ra, cho tuần 1 tỷ lệ 0,00149 và tuần 4 là 0,02815; tuần 4 cao gấp khoảng 18,9 lần tuần 1. Nếu bộ nhớ chỉ giữ các ca cũ, giao dịch thuộc kiểu gian lận mới có thể không có hàng xóm phù hợp và catch có thể giảm; lab không đo trực tiếp mức giảm đó. Luật tươi ≤2 s trong Phần D giúp ca vừa xác nhận xuất hiện nhanh trong bộ nhớ, nhưng không tự xử lý drift của mẫu hoặc tâm cụm IVF. Vì engine race dùng IVF, cần theo dõi drift và đánh giá train lại tâm cụm theo dữ liệu mới (`data/paysim/paysim-stats.json`; `docs/GUIDE.md`, dòng 80).

## Phần C: lọc theo chi nhánh và RLS

Bảng dưới đây chép các chế độ đã đo cho ba chi nhánh (`results/branch.csv`). Tỉ lệ lần lượt là 9,78%, 1,04% và 0,20%.

| chi nhánh (tỉ lệ) | chế độ            |  fill | recall | p99 (ms) | `foreign_rows` | `plan`                                     |
| ----------------- | ----------------- | ----: | -----: | -------: | -------------: | ------------------------------------------ |
| 1 (9,78%)         | post-filter       | 0,392 | 0,3700 |    4,423 |              0 | HNSW index scan                            |
| 1 (9,78%)         | iterative-strict  | 1,000 | 0,9093 |    5,722 |              0 | HNSW index scan                            |
| 1 (9,78%)         | iterative-relaxed | 1,000 | 0,9160 |    3,602 |              0 | HNSW index scan                            |
| 1 (9,78%)         | exact-btree       | 1,000 | 1,0000 |   31,250 |              0 | btree bitmap + sort                        |
| 1 (9,78%)         | rls               | 0,392 | 0,3700 |    9,766 |              0 | HNSW index scan                            |
| 1 (9,78%)         | rls-iterative     | 1,000 | 0,9093 |   14,022 |              0 | HNSW index scan                            |
| 1 (9,78%)         | qdrant            | 1,000 | 1,0000 |   14,103 |              0 | filtered HNSW, 17 605 điểm khớp            |
| 18 (1,04%)        | post-filter       | 0,042 | 0,0410 |    4,078 |              0 | HNSW index scan                            |
| 18 (1,04%)        | iterative-strict  | 1,000 | 0,8933 |   33,547 |              0 | HNSW index scan                            |
| 18 (1,04%)        | iterative-relaxed | 1,000 | 0,9360 |   21,807 |              0 | HNSW index scan                            |
| 18 (1,04%)        | exact-btree       | 1,000 | 1,0000 |    6,535 |              0 | btree bitmap + sort                        |
| 18 (1,04%)        | rls               | 0,042 | 0,0410 |   12,042 |              0 | HNSW index scan                            |
| 18 (1,04%)        | rls-iterative     | 1,000 | 0,8933 |   37,506 |              0 | HNSW index scan                            |
| 18 (1,04%)        | qdrant            | 1,000 | 1,0000 |   14,629 |              0 | payload-index scan, exact; 1 864 điểm khớp |
| 95 (0,20%)        | post-filter       | 1,000 | 1,0000 |    6,776 |              0 | btree bitmap + sort                        |
| 95 (0,20%)        | iterative-strict  | 1,000 | 1,0000 |    7,066 |              0 | btree bitmap + sort                        |
| 95 (0,20%)        | iterative-relaxed | 1,000 | 1,0000 |    8,455 |              0 | btree bitmap + sort                        |
| 95 (0,20%)        | exact-btree       | 1,000 | 1,0000 |    4,665 |              0 | btree bitmap + sort                        |
| 95 (0,20%)        | rls               | 1,000 | 1,0000 |   16,885 |              0 | btree bitmap + sort                        |
| 95 (0,20%)        | rls-iterative     | 1,000 | 1,0000 |   16,529 |              0 | btree bitmap + sort                        |
| 95 (0,20%)        | qdrant            | 1,000 | 1,0000 |   10,223 |              0 | payload-index scan, exact; 358 điểm khớp   |

**C1.** Với `ef_search=40`, k=10, fill kỳ vọng là `min(1, 40 × branch_share / 10)`: branch 1 đạt 0,3912 kỳ vọng/0,392 đo được, branch 18 đạt 0,0416/0,042 (`results/branch.csv`, post-filter). `foreign_rows=0` chứng minh không thấy dòng chi nhánh khác, nhưng không chứng minh đủ fill hay recall; ở branch 18, kết quả gần như rỗng vẫn qua phép thử leak.

**C2.** Branch 95 (0,20%) dùng `btree bitmap + sort` ở cả bảy chế độ, recall 1,000; exact quét nhánh nhỏ chính xác hơn HNSW rồi lọc (`results/branch.csv`, branch=95). Branch 1 (9,78%) có exact-btree p99 31,250 ms, nhưng iterative-relaxed 3,602 ms, recall 0,9160. Branch 18 (1,04%) có exact p99 6,535 ms và iterative-relaxed 21,807 ms (`results/branch.csv`, branches 1/18). Mình chọn exact cho nhánh cỡ 1% trở xuống, ANN cho nhánh cỡ 10%; cần benchmark thêm vùng giữa.

**C3.** Ở branch 18, iterative-strict giữ thứ tự khoảng cách nhưng đạt recall 0,8933, p99 33,547 ms; iterative-relaxed cho recall 0,9360, p99 21,807 ms (`results/branch.csv`). Vì relaxed có thể trả candidate lệch thứ tự, truy vấn phải lấy tập ứng viên trong CTE `MATERIALIZED` rồi sắp xếp lại bên ngoài (`docs/GUIDE.md`, mục 2.3).

**C4.** Tám phép thử leak đều có `pass=true`; điều đó nghĩa là các đường an toàn trả đúng phạm vi và các đường rò dự kiến đã bị phát hiện (`results/leak-20261209-052045.json`).

| phép thử                                        | số dòng thấy | dòng chi nhánh khác | ý nghĩa                                                       |
| ----------------------------------------------- | -----------: | ------------------: | ------------------------------------------------------------- |
| analyst + `SET LOCAL` branch                    |        1 864 |                   0 | Đường an toàn                                                 |
| analyst quên đặt branch                         |            0 |                   0 | Fail-closed                                                   |
| pool: request sau quên branch sau session `SET` |       17 605 |              17 605 | Context của request trước còn trên connection                 |
| view thường của superuser                       |      180 000 |             178 136 | View chạy theo quyền owner, bỏ qua RLS                        |
| view `security_invoker=true`                    |        1 864 |                   0 | View dùng quyền người gọi                                     |
| hàm `SECURITY DEFINER` top-k                    |           10 |                   8 | Hàm trả top-k toàn ngân hàng                                  |
| hàm `SECURITY INVOKER` top-k                    |            2 |                   0 | Policy áp theo quyền người gọi; số hàng ít do tìm kiếm có lọc |
| role `BYPASSRLS` (`etl_job`)                    |      180 000 |             178 136 | Quyền vượt RLS có chủ đích, phải kiểm soát và audit           |

Để tránh rò qua pool, đặt `app.branch_id` bằng `SET LOCAL`/`set_config(..., true)` trong transaction. CI tái dùng connection qua hai nhánh, kiểm tra request thiếu context trả 0 dòng và request sau không giữ context cũ. Với view, dùng `security_invoker=true` và truy vấn dưới analyst cho hai nhánh; xác nhận không có foreign rows. Với hàm, giữ `SECURITY INVOKER`, kiểm tra `pg_proc.prosecdef=false` và chạy top-k dưới analyst. Với `BYPASSRLS`, CI so `pg_roles` với allowlist và fail nếu có role lạ; ứng dụng không chạy superuser vì role này luôn bỏ qua RLS (`docs/GUIDE.md`, mục 2.4).

**C5.** API gateway nên lấy `branch_id` từ danh tính đã xác thực và luôn gắn payload filter; client không gọi Qdrant trực tiếp hay tự chọn branch. Branch 18/95 có 1 864/358 điểm, dưới ngưỡng full scan khoảng 2 560 nên Qdrant quét chính xác qua payload index (`results/branch.csv`, mode=qdrant; `vlab/txstore.py`). Gateway thêm một hop và phải được phân quyền, giám sát, kiểm thử; nếu bị bỏ qua hoặc ánh xạ sai claim, filter không bảo vệ được dữ liệu.

## Phần D: cuộc đua giờ cao điểm

Kết quả tốt nhất là lượt 2: `pg-vchordrq`, build mặc định, `probes=15,epsilon=1.0`, QPS 1 941,6, p99 17,34 ms, recall 0,9291, không có ghost hit hay lỗi, `slo_met=true` (`results/leaderboard.csv`; `results/race-2A202603981-pg-vchordrq-20261209-071430.json`). Insert lag p99 là 0,088 s, erasure lag p99 là 0,065 s, write ratio là 0,996. Lượt 1 cùng cấu hình đạt recall và ghi/xoá nhưng p99 là 27,0 ms nên trượt; lúc đó các container p-134 còn chạy song song (`results/leaderboard.csv`; `results/race-2A202603981-pg-vchordrq-20261209-065726.json`).

1. Mình loại HNSW cho luồng ghi/xoá liên tục: bốn lượt churn có insert lag p99 20,54–47,77 s và write ratio 0,51–0,91, không đạt độ tươi 2 s (`results/churn-pg-hnsw-*.json`). Insert phải tìm vị trí rồi cập nhật liên kết đồ thị; `ef_construction` rộng làm thêm việc, nhất là khi đọc và ghi tranh CPU.
2. Qdrant có `errors=8` ở mọi mức `ef`; import client làm lỡ cửa sổ khởi động, nên QPS sweep thấp/không đơn điệu và không kết luận được tốc độ thực (`results/sweep.csv`, `engine=qd-int8`; xem ghi chú môi trường).
3. Ở `probes=10`, lượt churn với epsilon mặc định 1,9 đo recall 0,9013 và p99 34,00 ms; với epsilon 1,0 đo recall 0,8932 và p99 17,99 ms (`results/churn-pg-vchordrq-20261209-061202.json`, `-062444.json`). Mình chọn epsilon 1,0 cùng probes=15 để giảm p99, đồng thời lấy thêm recall nhờ tăng số list được dò; ở A3, từ 8 lên 16 client QPS chỉ tăng 3,2% trong khi p99 tăng khoảng 2,1 lần (`results/ramp.csv`, `conc=8` và `conc=16`); vì vậy ở 16 client hệ thống đã qua đầu gối và giảm chi phí mỗi truy vấn trở nên quan trọng.
4. Mình giữ `probes=15`: recall khoảng 0,929, so với 0,8932 ở `probes=10`, 0,911 ở 12 và 0,918 ở 13, đều với epsilon=1,0. Chênh recall lớn hơn dao động cập nhật 0,0009 ở B2; chênh p99 giữa 13 và 15 chưa đủ chắc, nên chọn 15 chủ yếu vì biên recall (`results/churn-pg-vchordrq-*.json`; `results/race-2A202603981-pg-vchordrq-20261209-071430.json`).
5. Lượt 2 đạt p99 17,34 ms, còn 7,66 ms dưới ngưỡng, recall 0,9291, write ratio 0,996; lượt 1 p99 27,0 ms nên trượt (`results/race-2A202603981-pg-vchordrq-20261209-071430.json`; `...065726.json`). Race không lọc nhánh; branch 18 có p99 21,807 ms với iterative-relaxed trên HNSW ở 1 client, nên chưa đại diện đầy đủ truy vấn production có lọc (`results/branch.csv`, branch=18).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn:** Mình nghiêng về pgvector/VectorChord trong Postgres: race lượt 2 đạt SLO đo được và không thêm dịch vụ dữ liệu; đây chưa phải phê duyệt production.

1. **Số đo.** Race lượt 2 đạt p99 17,34 ms, 1 941,6 QPS, recall 0,9291. Chưa đo catch VectorChord; IVFFlat là proxy (0,8893–0,8922). Branch 18 exact-btree đạt fill/recall 1,000, p99 6,535 ms; race không lọc nhánh (`results/race-2A202603981-pg-vchordrq-20261209-071430.json`; `results/fraud.csv`; `results/branch.csv`).
2. **Cô lập chi nhánh.** Dùng RLS `FORCE`, role `NOBYPASSRLS` và `SET LOCAL`. Tám probe chỉ ra rủi ro ở pool, view, hàm, superuser và ETL; RLS không sửa fill/recall thấp (`results/leak-20261209-052045.json`; `results/branch.csv`).
3. **Dữ liệu và xoá.** NĐ 356 Điều 4 khoản 1 điểm k và khoản 2 yêu cầu bảo vệ lịch sử giao dịch/thông tin thẻ. Luật 91 Điều 14 khoản 1 nêu việc xoá; khoản 2 dẫn ngoại lệ Điều 19 khoản 1 điểm b; khoản 3 yêu cầu xoá an toàn, khoản 5 yêu cầu thông báo nếu không thể xoá. NĐ 356 Điều 5 khoản 4 đặt hạn phản hồi 02 ngày, thực hiện 20 ngày. Race có erasure lag p99 0,065 s, ghost=0; dead tuples trước VACUUM chưa chứng minh xoá an toàn. Nếu được phép lưu, giữ hồ sơ gốc ở kho chứng cứ hạn chế quyền và xoá embedding khỏi index (`results/race-2A202603981-pg-vchordrq-20261209-071430.json`).
4. **Vận hành.** Dịch vụ chạy 24/7 có tiêu chí cấp 3 (TT 09 Điều 5 khoản 4 điểm c); từ 10 triệu khách có tiêu chí cấp 4 (khoản 5 điểm b); áp cấp cao nhất theo khoản 7. Chưa đủ dữ liệu chốt cấp. Mình chưa xếp embedding vào Điều 4 khoản 3, khoản 4 hay cả hai vì lab không chứng minh khả năng nhận diện và thiếu chính sách phân loại. Nếu là thông tin bí mật, Điều 8 khoản 3 yêu cầu mã hoá/biện pháp bảo vệ; cần tuân thủ Điều 22, 26, 28, 30. `LEGAL_NOTES.md` chưa rà sửa đổi sau 2020; Qdrant cần kiểm soát riêng.
5. **Rollback.** TT 09 Điều 41 yêu cầu phương án khôi phục. Nếu catch/SLO giảm, chuyển truy vấn về index cũ giữ song song gần như tức thì; nếu đã bỏ index cũ, build lại mất 17,1–21,9 s với VectorChord hoặc 98,4 s với HNSW trên 100K vector lab. Chỉ bỏ bản cũ sau khi index mới qua kiểm tra recall/catch và SLO (`results/sweep.csv`; `results/state.json`).
6. **Giới hạn.** PaySim là mô phỏng, Cohere 100K chỉ là proxy và nằm trong RAM; closed loop không phản ánh đầy đủ đuôi open loop. QPS bị ảnh hưởng bởi load generator cùng máy; catch race là proxy IVFFlat và race chưa có branch filter.

## Ghi chú dùng AI

Claude Code (Claude Opus 5.5) hỗ trợ cài môi trường, chạy `lab.py`, chẩn đoán lỗi localhost IPv6/cgroup v1/Qdrant import/đồng hồ, churn và race. Mình tự chọn cấu hình race, đối chiếu kết quả và quyết định nội dung cuối; mình dùng AI để được hướng dẫn đọc số, nhận góp ý, kiểm tra các bản nháp và biên tập câu chữ, rồi tự rà lại báo cáo.
