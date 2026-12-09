# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Bùi Phan Thanh Phúc · MSSV: 2A202603981 · Mã học viên (`--team`): 2A202603981

Máy đo: AMD Ryzen 7 PRO 4750U, 8 lõi / 16 luồng; RAM 31,2 GB; Windows 10 Pro 10.0.19045; Docker 28.0.4 trên WSL2; dùng `compose.yaml`. PostgreSQL được ghim 4 CPU logic (tương đương 2 lõi vật lý).

**Ghi chú môi trường và nguồn số liệu.**

- Docker trên WSL2 ban đầu dùng cgroup v1 nên `throttled_pct` và `server_cores` trong `results/ramp.csv` bị trống; `lab.py plot` crash và không tạo `ramp.png`, file mà `labkit` yêu cầu. Sau khi bật cgroup v2 qua `.wslconfig` (`kernelCommandLine = cgroup_no_v1=all`), mình xoá `results/ramp.csv` cũ và chạy lại `lab.py ramp --engine pg-hnsw --set ef_search=40`. File hiện tại do `lab.py` sinh hoàn toàn, không sửa tay; lượt ramp cũ còn trong commit `22c3b30`.
- Trên máy này `localhost` thử IPv6 (`::1`) trước rồi bị treo, khiến client lỡ cửa sổ khởi động 3 s và đo QPS bằng 0. Mọi lệnh `lab.py` trong báo cáo chạy với `PGHOSTADDR=127.0.0.1`; khi giảng viên replay `race-config.json` trên Windows cũng cần đặt biến này.
- Số không có trong `results/`: import `qdrant_client` mất khoảng 3 s, đo bằng `python -X importtime`; đồng hồ sai số khoảng ±1 ms theo `time.get_clock_info('time')` trên Python 3.12/Windows (`GetSystemTimeAsFileTime`); fraud rate theo tuần lấy từ `data/paysim/paysim-stats.json`, do `bank-prepare` sinh từ dữ liệu giảng viên phát.
- `srvCPU` báo khoảng 5,2 lõi dù Postgres chỉ ghim 4 CPU logic (`Cpus_allowed_list: 0-3`), nên số tuyệt đối không đáng tin; mình chỉ dùng để so tương đối giữa các mức tải (`results/ramp.csv`; `compose.yaml`).

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Mình chia ngân sách 100 ms như này (đây là ngân sách đề xuất, chưa phải số đo từng thành phần): mạng đến hệ thống 15 ms để dành chỗ cho một lượt truyền; nhận request, xác thực và định tuyến 8 ms vì chủ yếu là kiểm tra nhẹ; lấy feature 15 ms vì có thể cần đọc dữ liệu; tra vector tối đa 25 ms ở p99 theo SLO; chấm điểm và ra quyết định 15 ms cho xử lý trong bộ nhớ; ghi log 7 ms vì chỉ nên ghi sự kiện cần thiết, không chặn luồng lâu; trả kết quả qua mạng 15 ms. Tổng cộng 100 ms.

Mình dùng p99 thay vì chỉ nhìn trung bình vì giao dịch chậm vẫn có thể làm trễ quyết định hoặc chạm timeout, dù phần lớn giao dịch nhanh. Nếu giả sử mỗi bước có xác suất chậm 1% và các bước độc lập, xác suất một giao dịch có ít nhất một bước chậm là `1 - 0,99^7 ≈ 6,8%`; thực tế các bước có thể phụ thuộc nhau. Khi quá hạn, giao dịch có thể bị từ chối hoặc chuyển sang chính sách dự phòng tùy hệ thống; từ chối nhầm làm khách không thanh toán được, còn duyệt thiếu bước kiểm tra có thể tăng rủi ro gian lận. Ở 2 000 TPS, 1% là 20 giao dịch mỗi giây.

**A2.** Ở 70 119 dòng, exact có p50 15,32 ms và p99 21,49 ms, nên trong phép đo này p99 còn dưới ngưỡng 25 ms (`results/fraud.csv`, `setting=exact`). Exact đáp ứng ngưỡng độ trễ ở quy mô và tải của phép đo, nhưng chưa đủ căn cứ để kết luận phù hợp ở 2 000 TPS hay quy mô dữ liệu ngân hàng. ANN trên cùng bộ PaySim có p99 trong khoảng 3,07–17,98 ms: HNSW m=16 đạt 3,82–4,53 ms, HNSW m=4 đạt 3,07–3,72 ms, còn IVFFlat với lists=265 dao động từ 3,54 ms (probes=2) đến 17,98 ms (probes=32) (`results/fraud.csv`, các dòng `index=hnsw` và `index=ivfflat`).

Nếu lấy p99 21,49 ms làm tỷ lệ tuyến tính theo số dòng, ngưỡng 25 ms tương đương khoảng `70 119 × 25 / 21,49 ≈ 81 600 dòng` (`results/fraud.csv`, `setting=exact`). Đây là ngoại suy thô vì p99 còn gồm chi phí cố định, không chỉ thời gian quét. Nếu giả định p50 15,32 ms gần với CPU time mỗi truy vấn, 2 000 TPS cần khoảng 30,6 lõi bận (`results/fraud.csv`, `setting=exact`); đây là ước tính có điều kiện, không phải số đo CPU.

**A3.** Ramp trong `results/ramp.csv` đo `pg-hnsw` với `ef_search=40`. QPS tăng mạnh đến 8 client: 1 444 QPS, p99 11,06 ms. Tăng lên 16 client chỉ thêm khoảng 3,2% QPS (1 490), trong khi p99 tăng lên 22,99 ms, khoảng 2,1 lần; đây là đầu gối gần mức 8–16 client. Từ 16 client trở đi QPS gần như đi ngang, còn p99 vượt 25 ms ở 32 client (60,46 ms) (`results/ramp.csv`, các dòng `conc=8`, `16`, `32`, `64`).

`littles_L` gần bằng `conc` trong các dòng ramp (`results/ramp.csv`). Với closed loop, mỗi client chỉ gửi yêu cầu kế tiếp sau khi phản hồi trước hoàn tất, nên số request đang chờ không thể tăng vượt xa số client; Little’s law mô tả `L = X × R`. Ramp vì vậy có thể che giấu hàng đợi trong production open loop: tải tiếp tục đến dù hệ thống chậm, còn closed loop sẽ tự giảm tốc độ gửi. Đây là coordinated omission nếu độ trễ của những request lẽ ra đến trong lúc bị nghẽn không được ghi nhận. Little’s law dùng thời gian trung bình, không phải p99: ở `conc=8`, mean là 5,54 ms, nên nếu hệ thống xử lý 2 000 TPS với mean tương tự thì trung bình có khoảng 11 request đang xử lý (`L ≈ 2 000 × 0,00554`; `results/ramp.csv`, `conc=8`).

Để giữ p99 xa ngưỡng, mình lấy mốc 8 client: 1 444 QPS, p99 11,06 ms (`results/ramp.csv`, `conc=8`). Hai replica chưa đủ cho N+1: khi một replica hỏng, replica còn lại chỉ gánh được 1 444 TPS, thấp hơn nhu cầu 2 000 TPS. Vì vậy cần 3 replica; nếu một trong ba hỏng, hai replica còn lại có công suất ngoại suy 2 888 TPS, dư khoảng 44% (`results/ramp.csv`, `conc=8`). Cần kiểm tra tính mở rộng thực tế trên host này. Ramp đo `pg-hnsw ef_search=40`, còn race dùng `pg-vchordrq probes=15,epsilon=1.0`, nên đây chỉ là ước tính ban đầu, cần đo năng lực đúng engine.

## Phần B: index và đánh đổi

**B1.** Bảng dưới đây dùng dòng đầu tiên theo thứ tự núm tăng dần có recall ≥ 0,90.

| engine        | `--opt`                                | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS (8 client, closed loop) |
| ------------- | -------------------------------------- | --------: | --------------: | -------: | --------------------------------- | -----: | --------------------------: |
| `pg-hnsw`     | mặc định (`m=16,ef_construction=64`)   |      98,4 |           371,1 |    887,6 | `ef_search=20`                    | 0,9018 |                     1 695,8 |
| `pg-vchordrq` | mặc định (`lists=300,build_threads=4`) |      17,1 |           394,4 |    877,8 | `probes=10`                       | 0,9049 |                     1 229,6 |
| `qd-int8`     | mặc định (`m=16,ef_construct=64`)      |      11,1 |           755,0 |    933,0 | `ef=32`                           | 0,9030 |                     1 159,9 |

![Đường Pareto của các cấu hình](../results/pareto.png)

Nguồn bảng: `results/sweep.csv`; vấn đề Qdrant `errors=8` và cách đọc QPS sweep được giải thích ở D, mục 2.

`size_mb` của Postgres chỉ là index, chưa gồm bảng khoảng 380,8 MB; của Qdrant là toàn collection, gồm vector gốc, bản nén và đồ thị. Vì vậy không thể so trực tiếp 371,1/394,4 MB với 755,0 MB như cùng một phạm vi lưu trữ (`results/sweep.csv`).

VectorChord build trong 17,1 s, còn HNSW trong 98,4 s, tức khoảng 5,8 lần nhanh hơn. Đổi lại, ở recall xấp xỉ 0,95, HNSW đạt 1 307,1 QPS (`ef_search=40`, recall 0,9525), còn VectorChord đạt 738,2 QPS (`probes=20`, recall 0,9535). Ở recall cao, VectorChord phải tăng probes để đi qua nhiều list; IVF chia vector theo cụm nên truy vấn ít list có thể bỏ sót hàng xóm ở các list khác. HNSW giữ QPS tốt hơn ở các điểm recall cao trong sweep này: khoảng 922,5 QPS ở recall 0,9761, so với 590,0 QPS của VectorChord ở recall 0,9821 (`results/sweep.csv`). VectorChord dùng IVF để chọn list, ước lượng khoảng cách trên mã RaBitQ nén rồi rerank bằng vector gốc; epsilon điều chỉnh mức tìm kiếm và lượng rerank. Trong hai lượt churn với `probes=10`, epsilon 1,9 cho recall 0,9013 và p99 34,00 ms; epsilon 1,0 cho recall 0,8932 và p99 17,99 ms (`results/churn-pg-vchordrq-20261209-061202.json`, `results/churn-pg-vchordrq-20261209-062444.json`). Đây là hai lượt đo riêng, nên xem như minh hoạ đánh đổi giữa lượng tìm kiếm/rerank và độ trễ, không phải phép đo cô lập duy nhất tác động của epsilon.

Index `pg-halfvec` có dung lượng 185,6 MB trong `stats_before` của `results/churn-pg-halfvec-20261209-063907.json`; so với 371,1 MB của index HNSW trong `results/sweep.csv`, giảm khoảng 50%. Mỗi chiều float32 dùng 4 byte, còn float16 dùng 2 byte, nên phần vector thô giảm một nửa. Index nhỏ hơn có thể để được nhiều dữ liệu hơn trong cache và giảm byte phải đọc khi tính khoảng cách, giúp QPS tăng; mức tăng thực tế phụ thuộc workload và cache.

**B2.** Ba lượt lặp cùng cấu hình `pg-vchordrq`, build mặc định, `probes=15,epsilon=1.0`. Recall không đổi vì sweep dùng cùng index tĩnh, cùng truy vấn và phép tìm kiếm tất định (`results/sweep.csv`, ba dòng cấu hình này).

| Lần đo 8 client | recall |     QPS | p99 (ms) | Nguồn                                      |
| --------------: | -----: | ------: | -------: | ------------------------------------------ |
|               1 | 0,9296 | 1 529,4 |    12,83 | `results/sweep.csv`, `2026-12-09 06:55:30` |
|               2 | 0,9296 | 1 535,5 |    11,89 | `results/sweep.csv`, `2026-12-09 06:55:46` |
|               3 | 0,9296 | 1 636,0 |    11,01 | `results/sweep.csv`, `2026-12-09 06:56:03` |

Ở 8 client, khoảng QPS là 106,6, tương đương 6,8% trung bình; p99 trải 1,82 ms, gần với sai số đồng hồ ±1 ms nên khó phân biệt chênh lệch nhỏ hơn khoảng 2 ms. Ở 16 client, sáu lượt có QPS 1 567,4–1 941,6 (khoảng 20,8% trung bình) và p99 17,02–27,00 ms (khoảng 9,98 ms), tức độ trải thô lớn hơn khoảng 3,1 lần về QPS và 5,5 lần về p99 so với sweep 8 client. Phần p99 của các lượt đã dừng `p-134` trải 17,02–20,00 ms; các lượt khi `p-134` chạy là 21,01 và 27,00 ms. Trung bình hai nhóm lần lượt khoảng 18,34 và 24,01 ms, lệch 5,67 ms. Đây là tương quan trong các lượt đo, không phải phép thử cô lập duy nhất tác động của tiến trình nền. Các số liệu 16 client lấy từ `results/churn-pg-vchordrq-20261209-062608.json`, `-070249.json`, `-070407.json`, `-070525.json` và hai file `results/race-2A202603981-pg-vchordrq-*.json`.

Vì vậy, khi so cấu hình ở 8 client, mình sẽ chỉ tin mức chênh QPS lớn hơn khoảng 6,8% (tốt hơn là trên 13,6%); ở 16 client, dải gồm cả ảnh hưởng nền đã rộng khoảng 20,8% (nên cần chênh hơn mức đó, tốt hơn là khoảng 41,6%, và phải so cùng trạng thái tiến trình nền). Với p99, ở 8 client cần chênh vượt khoảng 2 ms để lớn hơn độ chính xác đồng hồ; ở 16 client, các lượt đã dừng có dải 2,98 ms, còn toàn bộ các lượt có dải 9,98 ms. So sánh cấu hình nên giữ trạng thái tiến trình nền như nhau. Recall trong sweep dao động 0, nhưng churn ghi nhận khoảng 0,928–0,929, nên mình sẽ coi chênh dưới khoảng 0,001 là chưa rõ ràng khi có cập nhật dữ liệu.

Trong cùng điều kiện `p-134` đã dừng, p99 trung bình của `probes=13` là 22,78 ms, so với 18,34 ms của `probes=15`, chênh 4,44 ms. Chênh này lớn hơn độ trải 2,98 ms của nhóm `probes=15` đã dừng một lần, nhưng vẫn thấp hơn mốc gấp đôi là 5,96 ms. Thêm nữa, `probes=13` quét ít list hơn `probes=15`, nên theo cơ chế mình kỳ vọng nó nhanh hơn hoặc tương đương. Kết quả chậm hơn đi ngược kỳ vọng, còn chỉ có hai lượt đo; mình nghi đây là nhiễu hơn là bằng chứng chắc rằng `probes=13` chậm hơn (các file churn với `probes=13/15`: `results/churn-pg-vchordrq-20261209-070919.json`, `-071037.json`, `-070249.json`, `-070407.json`, `-070525.json`; race lượt 2: `results/race-2A202603981-pg-vchordrq-20261209-071430.json`).

**B3.** Các khoảng HNSW là min–max qua ba lần build; IVFFlat được đo một lần cho mỗi mức probes (`results/fraud.csv`).

| index               | tham số             |      recall@k |        fill |      catch@1% |           AUC |     p99 (ms) |
| ------------------- | ------------------- | ------------: | ----------: | ------------: | ------------: | -----------: |
| none                | exact               |        1,0000 |       1,000 |        0,8915 |        0,9796 |       21,494 |
| HNSW m=16 (3 build) | `ef_search=5`       | 0,4799–0,4823 |       0,500 | 0,8747–0,8878 | 0,9646–0,9673 |  2,531–4,003 |
| HNSW m=16 (3 build) | `ef_search=10–100`  | 0,9463–0,9728 |       1,000 | 0,8785–0,8926 | 0,9759–0,9798 |  2,547–4,532 |
| HNSW m=4 (3 build)  | `ef_search=5`       | 0,4187–0,4623 |       0,500 | 0,8422–0,8714 | 0,9521–0,9642 |  2,395–3,400 |
| HNSW m=4 (3 build)  | `ef_search=10–40`   | 0,7736–0,9086 |       1,000 | 0,8308–0,8904 | 0,9640–0,9786 |  1,909–3,723 |
| IVFFlat `lists=265` | `probes=1/2/4/8/32` | 0,8775–1,0000 | 0,999–1,000 | 0,8893–0,8922 | 0,9791–0,9799 | 3,540–17,983 |

Dòng HNSW m=16 đầu tiên không có `build` vì đó là cấu hình mặc định `m=16,ef_construction=64`; hai lượt sau build lại cùng cấu hình (`results/fraud.csv`, `build` trống và hai dòng `build=m=16,ef_construction=64`).

- **B3a.** Với `ef_search=5` nhỏ hơn k=10, ANN chỉ trả tối đa 5 ứng viên; fill đo được khoảng 0,50. Truy vấn không báo exception chỉ vì trả thiếu hàng, nên trong production mình sẽ theo dõi `returned_rows / k` và cảnh báo khi fill thấp hơn 1 (`results/fraud.csv`, các dòng HNSW `ef_search=5`).
- **B3b.** So với exact (recall 1,0000, catch@1% 0,8915), HNSW m=16, `ef_search=5` giảm recall khoảng 0,5177–0,5201 điểm tuyệt đối, nhưng catch chỉ giảm 0,0037–0,0168. Ở m=4, `ef_search=10` giảm recall 0,1136–0,2264 và catch 0,0170–0,0607; tại `ef_search=40`, recall giảm 0,0914–0,1950 nhưng catch giảm từ chỉ 0,0011 đến 0,0349 (`results/fraud.csv`, các dòng exact và HNSW). Kết quả m=4 cũng dao động mạnh giữa các lần build: riêng `ef_search=10`, recall là 0,7736–0,8864 (trải 0,1128), còn `ef_search=40` là 0,8050–0,9086 (trải 0,1036). Có một build m=4, `ef_search=40`, đạt recall 0,8050 nhưng catch 0,8904, gần exact. Điều này hợp với dữ liệu gian lận PaySim dạng cụm chặt: vài hàng xóm gần và có liên quan gian lận đôi khi giữ được catch dù top-10 không khớp đầy đủ. Mình sẽ đặt SLO trên cả hai: catch@FPR đo hiệu quả nghiệp vụ ở tỷ lệ báo động giả cố định, recall giúp phát hiện suy giảm chất lượng truy hồi và giữ cảnh báo khi phân bố gian lận đổi; một metric không thay cho metric còn lại.
- **B3c.** Exact đạt p99 21,494 ms ở 70 119 dòng, dưới 25 ms trong phép đo đơn-client; ngoại suy A2 cho ngưỡng khoảng 81 600 dòng. 100 triệu dòng lớn hơn khoảng 1 426 lần so với 70 119 và khoảng 1 225 lần so với ngưỡng ngoại suy, nên exact khó là lựa chọn phục vụ truy vấn ở quy mô đó. Bảng B3 cho thấy p99 ANN thường thấp hơn exact. HNSW m=16 ở `ef_search=5` có catch 0,8747–0,8878, thấp hơn exact tối đa 0,0168; IVFFlat đạt 0,8893–0,8922, tức chênh -0,0022 đến +0,0007 so với exact 0,8915 (`results/fraud.csv`). ANN vì vậy giảm tải CPU/replica và cho dư địa tăng trưởng; ước tính 30,6 lõi ở A2 là có điều kiện. Kết quả này vẫn là ngoại suy từ 70K, không phải benchmark 100 triệu dòng.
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

**C1.** Với `ef_search=40` và k=10, fill kỳ vọng sau post-filter là `min(1, 40 × branch_share / 10)`. Chi nhánh 1 có kỳ vọng 0,3912, đo được 0,392; chi nhánh 18 có kỳ vọng 0,0416, đo được 0,042 (`results/branch.csv`, các dòng branch=1 và branch=18, mode=post-filter/rls). Vì thế giao dịch viên ở chi nhánh 1 thường chỉ nhận khoảng 4 hàng xóm trong 10 hàng được yêu cầu, còn chi nhánh 18 thường gần như không nhận hàng nào. Cột `foreign_rows=0` chỉ cho biết kết quả không lộ dòng của chi nhánh khác; nó không chứng minh đủ fill hay đủ recall. Post-filter ở chi nhánh 18 cho 0,042 fill mà vẫn có 0 dòng lạ, nên phép thử leak đơn lẻ sẽ tuyên bố an toàn dù kết quả tìm kiếm gần như vô dụng.

**C2.** Ở chi nhánh nhỏ nhất, branch 95 chỉ chiếm 0,20%; planner chọn `btree bitmap + sort` ở cả bảy chế độ và recall là 1,000 (`results/branch.csv`, branch=95). Exact theo btree quét được toàn bộ nhánh nhỏ nên rẻ và chính xác hơn việc duyệt HNSW rồi lọc. Ở branch 1 (9,78%), exact-btree có p99 31,250 ms, cao hơn ngưỡng 25 ms 6,250 ms; iterative-relaxed có p99 3,602 ms và recall 0,9160 (`results/branch.csv`, branch=1). Ở branch 18 (1,04%), exact-btree vẫn nhanh, p99 6,535 ms, trong khi iterative-relaxed là 21,807 ms (`results/branch.csv`, branch=18). Với ba kích thước đã đo, mình sẽ dùng exact-btree cho nhánh cỡ 1% trở xuống và iterative ANN cho nhánh lớn cỡ 10%; điểm chuyển ở khoảng giữa chưa được đo đủ để chốt ngưỡng chính xác, nên cần thêm benchmark quanh vùng đó.

**C3.** Ở branch 18, iterative-strict đạt recall 0,8933 với p99 33,547 ms; iterative-relaxed đạt recall 0,9360 với p99 21,807 ms (`results/branch.csv`, branch=18). Strict giữ thứ tự khoảng cách trong khi quét, nhưng ở lượt này tốn thời gian hơn và recall thấp hơn. Relaxed cho phép thứ tự ứng viên lệch nhẹ để tiếp tục quét hiệu quả hơn. Vì vậy truy vấn phải lấy candidate set trong CTE `MATERIALIZED` rồi sắp xếp lại bên ngoài theo khoảng cách; nếu bỏ bước sắp xếp, kết quả có thể chưa theo thứ tự gần nhất như ứng dụng yêu cầu (`docs/GUIDE.md`, mục 2.3).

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

Để tránh rò qua pool, đặt `app.branch_id` bằng `SET LOCAL` hoặc `set_config(..., true)` trong transaction thay cho session `SET`; kiểm thử CI dùng lại cùng connection, chạy lần lượt hai chi nhánh rồi xác nhận request không có context trả 0 dòng và request sau không thấy dữ liệu chi nhánh trước. Với view, bật `security_invoker=true`; CI gọi view dưới role analyst cho hai chi nhánh và xác nhận không có foreign rows. Với hàm, dùng `SECURITY INVOKER` theo mặc định; CI kiểm tra `pg_proc.prosecdef` là false cho hàm tra cứu và chạy top-k dưới role analyst. Với `BYPASSRLS`, giới hạn quyền đó cho role cần thiết, audit allowlist, rồi để CI truy vấn `pg_roles` và fail nếu có role `rolbypassrls` ngoài allowlist. Ứng dụng không chạy bằng superuser vì superuser luôn bỏ qua RLS kể cả khi bật `FORCE ROW LEVEL SECURITY` (`docs/GUIDE.md`, mục 2.4).

**C5.** Với Qdrant, mình sẽ để API gateway lấy `branch_id` từ danh tính đã xác thực rồi luôn gắn payload filter vào truy vấn; client không được gọi Qdrant trực tiếp hay tự chọn branch. Ở branch 1, filterable HNSW xử lý 17 605 điểm khớp; ở branch 18 có 1 864 và branch 95 có 358 điểm, đều dưới ngưỡng full scan khoảng 2 560 nên Qdrant dùng payload-index scan chính xác (`results/branch.csv`, các dòng mode=qdrant; `vlab/txstore.py`). Điều này tương tự luật ở C2: nhánh nhỏ thì quét chính xác theo payload index/btree, còn nhánh lớn mới dùng ANN có filter. Cái giá là thêm một hop và gateway trở thành điểm bắt buộc phải sẵn sàng, được phân quyền đúng và kiểm thử kỹ; nếu gateway bị bỏ qua hoặc claim ánh xạ sai thì filter không còn bảo vệ được dữ liệu.

## Phần D: cuộc đua giờ cao điểm

Kết quả tốt nhất là lượt 2: `pg-vchordrq`, build mặc định, `probes=15,epsilon=1.0`, QPS 1 941,6, p99 17,34 ms, recall 0,9291, không có ghost hit hay lỗi, `slo_met=true` (`results/leaderboard.csv`; `results/race-2A202603981-pg-vchordrq-20261209-071430.json`). Insert lag p99 là 0,088 s, erasure lag p99 là 0,065 s, write ratio là 0,996. Lượt 1 cùng cấu hình đạt recall và ghi/xoá nhưng p99 là 27,0 ms nên trượt; lúc đó các container p-134 còn chạy song song (`results/leaderboard.csv`; `results/race-2A202603981-pg-vchordrq-20261209-065726.json`).

1. Mình loại HNSW cho luồng ghi/xoá liên tục vì bốn lượt churn có insert lag p99 20,54–47,77 s và write ratio khoảng 0,51–0,91, xa yêu cầu tươi 2 s và không phải tất cả lượt ghi đều kịp (`results/churn-pg-hnsw-*.json`). Đây là hạn chế trong cách index HNSW cập nhật dưới churn của phép đo này, không xử lý được chỉ bằng cách đổi máy.
2. Sweep Qdrant có `errors=8` ở mọi mức `ef`, do client vào sau cửa sổ khởi động khi import `qdrant_client` mất khoảng 3 s; vì vậy QPS sweep bị thấp/không đơn điệu và không đủ cơ sở để kết luận Qdrant vốn chậm (`results/sweep.csv`, `engine=qd-int8`).
3. Ở `probes=10`, lượt churn với epsilon mặc định 1,9 đo recall 0,9013 và p99 34,00 ms; với epsilon 1,0 đo recall 0,8932 và p99 17,99 ms (`results/churn-pg-vchordrq-20261209-061202.json`, `-062444.json`). Mình chọn epsilon 1,0 cùng probes=15 để giảm p99, đồng thời lấy thêm recall nhờ tăng số list được dò; ở A3, từ 8 lên 16 client QPS chỉ tăng 3,2% trong khi p99 tăng khoảng 2,1 lần (`results/ramp.csv`, `conc=8` và `conc=16`); vì vậy ở 16 client hệ thống đã qua đầu gối và giảm chi phí mỗi truy vấn trở nên quan trọng.
4. Mình giữ probes=15 vì các lượt đã dừng đạt recall khoảng 0,929; probes=10 với epsilon=1,0 đạt 0,8932, probes=12 với epsilon=1,0 đạt 0,911, probes=13 với epsilon=1,0 đạt 0,918 (`results/churn-pg-vchordrq-*.json`). Probes=10 ở epsilon mặc định 1,9 lại đạt recall 0,9013, nên phải ghi rõ cả hai núm khi so sánh (`results/churn-pg-vchordrq-20261209-061202.json`). Chênh lệch recall lớn hơn dao động cập nhật khoảng 0,0009 đo ở B2; riêng chênh p99 probes=13 và probes=15 chưa đủ chắc theo độ trải cùng điều kiện, nên lựa chọn 15 dựa chủ yếu vào biên recall.
5. Lượt 2 có p99 17,34 ms, còn khoảng 7,66 ms dưới ngưỡng 25 ms, recall 0,9291 và write ratio 0,996; lag ghi/xoá đều dưới 0,1 s (`results/race-2A202603981-pg-vchordrq-20261209-071430.json`). Dù lượt 1 trượt p99 ở 27,0 ms khi tiến trình nền còn chạy, lượt 2 qua cả sáu điều kiện; độ dao động p99 và sai số đồng hồ đã nêu ở B2 vẫn là rủi ro khi đánh giá triển khai. Thêm nữa, race không áp bộ lọc chi nhánh. Ở C2, branch 18 với iterative-relaxed có p99 21,807 ms trong phép đo HNSW ở 1 client; đây không phải số đo VectorChord ở 16 client, nhưng cho thấy cả truy vấn có lọc đã có thể tiêu tốn phần lớn ngân sách 25 ms. Vì vậy p99 race 17,34 ms chưa đại diện cho luồng production có lọc và cần đo lại với filter/RLS đúng thiết kế (`results/branch.csv`, branch=18, mode=iterative-relaxed).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn:** Mình nghiêng về pgvector/VectorChord trong Postgres sẵn có: race lượt 2 qua các SLO đo được và không thêm một dịch vụ dữ liệu. Đây là kết luận từ lab, chưa phải phê duyệt production.

1. **Số đo.** Race lượt 2 đạt p99 17,34 ms, 1 941,6 QPS, recall 0,9291. Catch@1% chưa đo cho VectorChord; IVFFlat chỉ là proxy (0,8893–0,8922). Ở branch 18, mình chọn exact-btree (fill/recall 1,000; p99 6,535 ms); race chưa có lọc chi nhánh (`results/race-2A202603981-pg-vchordrq-20261209-071430.json`; `results/fraud.csv`; `results/branch.csv`).
2. **Cô lập chi nhánh.** Dùng RLS `FORCE`, role `NOBYPASSRLS` và `SET LOCAL`. Tám probe đã thử pool, view, hàm và `BYPASSRLS`; rủi ro còn lại là superuser, ETL vượt RLS và fill/recall thấp vì RLS không sửa chất lượng truy hồi (`results/leak-20261209-052045.json`; `results/branch.csv`).
3. **Dữ liệu và xoá.** NĐ 356 Điều 4 khoản 1 điểm k và khoản 2 yêu cầu bảo vệ lịch sử giao dịch/thông tin thẻ. Luật 91 Điều 14 khoản 1 quy định các trường hợp xoá, khoản 2 dẫn ngoại lệ tại Điều 19 khoản 1 điểm b, khoản 3 yêu cầu xoá an toàn và khoản 5 yêu cầu thông báo nếu không thể xoá; NĐ 356 Điều 5 khoản 4 đặt thời hạn phản hồi 02 ngày và thực hiện 20 ngày. Race đo erasure lag p99 0,065 s, ghost=0; đây là độ trễ kỹ thuật, không thay thế quy trình tiếp nhận. DELETE để lại dead tuples trước VACUUM nên lab chưa chứng minh Điều 14 khoản 3 đã được đáp ứng. Nếu căn cứ lưu giữ được xác nhận, mình đề xuất chuyển hồ sơ gốc vào kho chứng cứ hạn chế quyền và xoá embedding khỏi index phục vụ truy vấn; ngân hàng phải quyết định ngoại lệ, thời hạn và khả năng embedding nhận diện người.
4. **Vận hành.** Nếu dịch vụ buộc chạy 24/7 thì thuộc tiêu chí cấp 3 theo TT 09 Điều 5 khoản 4 điểm c; nếu phục vụ từ 10 triệu khách trở lên thì có tiêu chí cấp 4 tại khoản 5 điểm b; lấy cấp cao nhất theo khoản 7. Chưa có số khách và cấp các thành phần để chốt mức cuối. Điều 4 khoản 3 mô tả dữ liệu cá nhân gồm giao dịch; với embedding, mình chưa tự xếp khoản 3, khoản 4 hay cả hai vì lab không chứng minh khả năng nhận diện và không có chính sách phân loại nội bộ. Nếu xếp là thông tin bí mật thì Điều 8 khoản 3 yêu cầu mã hoá hoặc biện pháp bảo vệ; vận hành phải đáp ứng Điều 22, 26, 28, 30 theo cấp đã xác định. `LEGAL_NOTES.md` chưa kiểm tra thông tư sửa đổi sau 2020; thêm Qdrant cần phân quyền, log và backup riêng.
5. **Rollback.** TT 09 Điều 41 yêu cầu phương án khôi phục. Sau triển khai, nếu catch hoặc SLO giảm, mình sẽ chuyển truy vấn về index cũ đang giữ song song — thao tác cấu hình gần như tức thì; nếu index cũ không còn thì phải build lại, mất khoảng 17,1–21,9 s với VectorChord hoặc 98,4 s với HNSW trên 100K vector của lab (`results/sweep.csv`; `results/state.json`). Trước khi chuyển index mới vào phục vụ, mình sẽ giữ bản cũ cho tới khi bản mới qua kiểm tra recall/catch và SLO.
6. **Giới hạn.** PaySim mô phỏng, Cohere 100K chỉ là proxy và nằm trong RAM; closed loop đánh giá thấp đuôi so với open loop. Load generator chạy cùng máy, đồng hồ ±1 ms, `srvCPU` vượt 4 CPU ghim không đáng tin; Qdrant sweep bị ảnh hưởng bởi import chậm, catch race là proxy IVFFlat và race chưa có branch filter.

## Ghi chú dùng AI

Claude Code (Claude Opus 5.5) hỗ trợ cài môi trường, chạy `lab.py`, chẩn đoán lỗi localhost IPv6/cgroup v1/Qdrant import/đồng hồ, churn và race. Mình tự chọn cấu hình race, đối chiếu kết quả và quyết định nội dung cuối; mình dùng AI để được hướng dẫn đọc số, nhận góp ý, kiểm tra các bản nháp và biên tập câu chữ, rồi tự rà lại báo cáo.