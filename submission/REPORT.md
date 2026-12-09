# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Bùi Phan Thanh Phúc · MSSV: 2A202603981 · Mã học viên (`--team`): 2A202603981

Máy đo: AMD Ryzen 7 PRO 4750U, 8 lõi / 16 luồng; RAM 31,2 GB; Windows 10 Pro 10.0.19045; Docker 28.0.4 trên WSL2; dùng `compose.yaml`. PostgreSQL được ghim 4 CPU logic (tương đương 2 lõi vật lý).

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Mình chia ngân sách 100 ms như này (đây là ngân sách đề xuất, chưa phải số đo từng thành phần): mạng đến hệ thống 15 ms để dành chỗ cho một lượt truyền; nhận request, xác thực và định tuyến 8 ms vì chủ yếu là kiểm tra nhẹ; lấy feature 15 ms vì có thể cần đọc dữ liệu; tra vector tối đa 25 ms ở p99 theo SLO; chấm điểm và ra quyết định 15 ms cho xử lý trong bộ nhớ; ghi log 7 ms vì chỉ nên ghi sự kiện cần thiết, không chặn luồng lâu; trả kết quả qua mạng 15 ms. Tổng cộng 100 ms. Khi đo thật, mình sẽ xem bước lấy feature có truy cập DB hay cache và log ghi đồng bộ hay bất đồng bộ để chỉnh ngân sách cho sát hơn.

Mình dùng p99 thay vì chỉ nhìn trung bình vì giao dịch chậm vẫn có thể làm trễ quyết định hoặc chạm timeout, dù phần lớn giao dịch nhanh. Nếu giả sử mỗi bước có xác suất chậm 1% và các bước độc lập, xác suất một giao dịch có ít nhất một bước chậm là `1 - 0,99^7 ≈ 6,8%`; thực tế các bước có thể phụ thuộc nhau. Khi quá hạn, giao dịch có thể bị từ chối hoặc chuyển sang chính sách dự phòng tùy hệ thống; từ chối nhầm làm khách không thanh toán được, còn duyệt thiếu bước kiểm tra có thể tăng rủi ro gian lận. Ở 2 000 TPS, 1% là 20 giao dịch mỗi giây.

**A2.** Ở 70 119 dòng, exact có p50 15,32 ms và p99 21,49 ms, nên trong phép đo này p99 còn dưới ngưỡng 25 ms (`results/fraud.csv`, `setting=exact`). Exact đáp ứng ngưỡng độ trễ ở quy mô và tải của phép đo, nhưng chưa đủ căn cứ để kết luận phù hợp ở 2 000 TPS hay quy mô dữ liệu ngân hàng. ANN trên cùng bộ PaySim có p99 trong khoảng 3,07–17,98 ms: HNSW m=16 đạt 3,82–4,53 ms, HNSW m=4 đạt 3,07–3,72 ms, còn IVFFlat với lists=265 dao động từ 3,54 ms (probes=2) đến 17,98 ms (probes=32) (`results/fraud.csv`, các dòng `index=hnsw` và `index=ivfflat`). Với IVFFlat, 32/265 probes là khoảng 12,1% số list, tương đương xấp xỉ 8 500/70 119 vector nếu các list cân bằng. Probes=32 quét nhiều dữ liệu hơn probes=2 nên p99 tiến gần exact; số vector thực tế có thể khác nếu kích thước các list không đều.

Nếu lấy p99 21,49 ms làm tỷ lệ tuyến tính theo số dòng, ngưỡng 25 ms tương đương khoảng `70 119 × 25 / 21,49 ≈ 81 600 dòng` (`results/fraud.csv`, `setting=exact`). Đây là ngoại suy thô, không phải điểm bão hòa đã đo. P99 bao gồm cả chi phí cố định nên không nên nhân toàn bộ độ trễ từ gốc 0 như thể mọi ms đều do quét dữ liệu; cần đo nhiều quy mô để tách phần cố định và phần tăng theo số dòng. Cũng không thể suy ra số lõi chính xác từ p50/p99 vì đó là thời gian đáp ứng, không phải CPU time. Chỉ nếu giả định 15,32 ms gần bằng thời gian CPU cho mỗi truy vấn thì `2 000 × 0,01532 ≈ 30,6` lõi bận tương đương; đây là phép ước lượng có điều kiện, không phải số đo CPU (`results/fraud.csv`, `setting=exact`).

**A3.** Ramp trong `results/ramp.csv` đo `pg-hnsw` với `ef_search=40`. QPS tăng mạnh đến 8 client: 1 444 QPS, p99 11,06 ms. Tăng lên 16 client chỉ thêm khoảng 3,2% QPS (1 490), trong khi p99 tăng lên 22,99 ms, khoảng 2,1 lần; đây là đầu gối gần mức 8–16 client. Từ 16 client trở đi QPS gần như đi ngang, còn p99 vượt 25 ms ở 32 client (60,46 ms) (`results/ramp.csv`, các dòng `conc=8`, `16`, `32`, `64`).

`littles_L` gần bằng `conc` trong các dòng ramp (`results/ramp.csv`). Với closed loop, mỗi client chỉ gửi yêu cầu kế tiếp sau khi phản hồi trước hoàn tất, nên số request đang chờ không thể tăng vượt xa số client; Little’s law mô tả `L = X × R`. Ramp vì vậy có thể che giấu hàng đợi trong production open loop: tải tiếp tục đến dù hệ thống chậm, còn closed loop sẽ tự giảm tốc độ gửi. Đây là coordinated omission nếu độ trễ của những request lẽ ra đến trong lúc bị nghẽn không được ghi nhận. Little’s law dùng thời gian trung bình, không phải p99: ở `conc=8`, mean là 5,54 ms, nên nếu hệ thống xử lý 2 000 TPS với mean tương tự thì trung bình có khoảng 11 request đang xử lý (`L ≈ 2 000 × 0,00554`; `results/ramp.csv`, `conc=8`). p99 11,06 ms là đuôi phân phối, không thay mean trong phép tính này.

Để có p99 cách ngưỡng xa hơn, mình lấy mốc 8 client: 1 444 QPS với p99 11,06 ms (`results/ramp.csv`, `conc=8`). Hai replica theo phép nhân tuyến tính chỉ cho khoảng 2 888 TPS, nhưng khi một replica hỏng thì replica còn lại chỉ gánh được khoảng 1 444 TPS, chưa đủ 2 000. Nếu đặt yêu cầu N+1, ước tính cần 3 replica: khi một replica hỏng, hai replica còn lại có công suất ngoại suy khoảng 2 888 TPS, tức dư khoảng 44% so với tải 2 000 TPS. Đây vẫn là phép tính sơ bộ; phép đo chạy trên host 8 lõi vật lý, còn container PostgreSQL được ghim 4 CPU logic (2 lõi vật lý) theo `compose.yaml`. Không thể mặc định ba replica sẽ mở rộng tuyến tính trên cùng host; cần xác nhận bằng phép đo có tải ghi và tải đến open loop. Hơn nữa, ramp là `pg-hnsw ef_search=40`, còn cấu hình race mình chọn là `pg-vchordrq probes=15, epsilon=1.0`; throughput của HNSW không phải số đo năng lực của VectorChord, nên số replica trên chỉ là ước tính sơ bộ cần benchmark lại với đúng engine.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
