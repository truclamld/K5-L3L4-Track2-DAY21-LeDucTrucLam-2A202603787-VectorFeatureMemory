# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _Lê Đức Trúc Lâm_ · MSSV: _2A202603787_ · Mã học viên (`--team`): _(điền)_

Máy đo: CPU _Apple M4 Pro_, số lõi _14 lõi CPU_, RAM _24 GB_, hệ điều hành _macOS 27 Golden Gate_, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): _compose.yaml_

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt                 | Ước lượng (ms) | Lý do                                                                                                                                                                        |
|--------------------------------------------|---------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Mạng và API_                              |        _10-20_ | _Quá trình vận chuyển yêu cầu từ hệ thống đến dịch vụ phê duyệt, phụ thuộc vào đường truyền mạng nên sẽ nằm trong khoảng 10-20ms_                                            |
| _Tiền xử lý feature và chạy rule_          |         _≤ 20_ | _Quá trình xử lý và chuẩn hoá dữ liệu như số tiền, số dư đòi hỏi quá trình tra soát cẩn thận từ lịch sử giao dịch từ database. Tác vụ có thể nhanh hơn nếu chạy concurrent._ |
| Tra vector                                 |     ≤ 25 (p99) | _Quá trình kiểm tra các giao dịch gần nhất xung quanh giao dịch đang xét để chuẩn bị tính điểm. Khi p99 đạt 25ms hoặc ít hơn, 99% quá trình tra sẽ cần xong trong 25ms._     |
| _Tính điểm từ hàng xóm (NN) và quyết định_ |           ≤ 20 | _Tính điểm từ các kết quả gần nhất có nhãn gian lận và tính điểm rồi ra quyết định dựa trên các ngưỡng đặt ra. Tốc độ phụ thuộc vào thuật toán train và cấu hình máy_        |
| _Ghi lại log_                              |             10 | _Log về quá trình phê duyệt cần được thực hiện trước khi thông báo quyết định, nên được tính vào ngân sách_                                                                  |

Vì sao SLO đặt trên p99 chứ không phải trung bình: _Chỉ số p50 phản ánh hầu hết các giao dịch đều nhanh hơn mức trung bình, nhưng sẽ không phản ánh được những trường hợp giao dịch bị chậm trễ. Điều này sẽ làm ảnh hưởng đến SLO và kế đến là SLA với khách hàng. p99 phát hiện 1% giao dịch chậm trong 99% các giao dịch nhanh, giúp kịp thời phát hiện các giao dịch chậm bất thường và khắc phục để đảm bảo SLO và SLA._

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): _p50: 6.542ms; p99: 7.375ms_. 

Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: _Với p99 đo được bằng 7.375ms, thấp hơn mức ước lượng 25ms, ở mức 70119 hàng trong dữ liệu (theo kết quả trả về trong terminal), chưa cần dùng đến ANN cho quy mô này._

_Theo cách tính tỉ lệ, với mức 7.375ms trên 70119 hàng, thì mô hình đạt 25ms ở mức xấp xỉ **237691 hàng**. Đây chính là ngưỡng quy mô sử dụng ANN._

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: _Tại mức concurrent 8 sang 16, mức QPS (truy vấn/giây) giảm nhẹ, nhưng độ trễ ở p99 tăng vọt. Do vậy mức 8 được chọn làm mức đầu gối_. 

Kiểm `L=X*R` so với `conc`: _Số truy vấn đồng thời được tính `1927.6 * 2.07 / 1000 = ~3.990`, bằng với chỉ số `little_L = 3.99`. Chứng tỏ chỉ số L rất gần với số concurrent_. 

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: _Giả sử 1 giao dịch gọi truy vấn 1 lần, thì 2000 TPS sẽ yêu cầu 2000 QPS. Ở mức cận đầu gối là 4 concurrent, số QPS trong 1 replica là 1927.6. Do đó nếu vận hành ở 4 concurrent thì cần:_

_`Ceiling(2000/1927.6) = Celing(1.037) = 2 (replica)`_

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine        | `--opt`    |  build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 |   recall |       QPS |
|---------------|------------|-----------:|----------------:|---------:|-----------------------------------|---------:|----------:|
| _pg-hnsw_     | _Mặc định_ | _Mặc định_ |         _371.1_ |    _829_ | _ef_search=20_                    | _0.9083_ |  _5559.1_ |
| _pg-vchordrq_ | _Mặc định_ | _Mặc định_ |         _394.3_ |  _852.6_ | _probes=20_                       | _0.9507_ |  _2641.6_ |
| _qd-int8_     | _Mặc định_ | _Mặc định_ |         _755.0_ |  _395.3_ | _ef=32_                           | _0.9081_ | _11862.9_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): 

_Thời gian build VectorChord: 8.2s; Thời gian build HNSW: 72,9 s_.

_Cái giá phải trả: Chỉ số recall của VectorChord cao hơn HNSW, nhưng tốc độ truy vấn chậm hơn so với HNSW._

`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _ef_search=40_): QPS _3746.8 - 3770.4 - 3719.5_, recall _4.18 - 4.04 - 4.12_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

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
