# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Lê Quốc Khánh · MSSV: `03742` (theo tên repo) · Mã học viên (`--team`): `2A202603742`

Máy đo: Intel Core i5-1035G1, 4 lõi vật lý và 8 luồng, RAM 15,77 GiB, Windows 11 Pro, dùng `compose.yaml`.

## Phần A: ngân sách SLO

**A1.** Ngân sách thiết kế 100 ms theo [đề bài](../docs/LAB.md#5-phần-a-ngân-sách-slo-15-điểm-20-phút). Các mức phân bổ dưới đây là ước lượng.

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Nhận yêu cầu, xác thực và trả phản hồi | 15 | Tính cả thời gian mạng và qua cổng dịch vụ |
| Đọc trạng thái thẻ và tính feature | 20 | Truy xuất dữ liệu đầu vào và chuẩn hóa |
| Tra vector | 25 | Phần còn lại sau khi dành 75 ms cho các bước khác và dự phòng |
| Chấm điểm và áp luật phê duyệt | 20 | Tổng hợp điểm từ model, hàng xóm và rule engine |
| Ghi quyết định và bản ghi audit | 10 | Lưu kết quả phục vụ tra soát |
| Dự phòng | 10 | Hấp thụ dao động khi tải tăng |
| **Tổng** | **100** | **SLO end-to-end cần được kiểm bằng phép đo riêng** |

p99 theo dõi phần đuôi độ trễ, nơi hàng đợi hoặc tranh chấp tài nguyên có thể khiến giao dịch hết hạn. Trung bình có thể thấp dù nhiều giao dịch ở đuôi vượt ngân sách. Các con số trong bảng là mức phân bổ, nên cần đo p99 trên toàn luồng thay vì suy từ tổng các p99 thành phần.

**A2.** Exact PaySim có p50 **17,292 ms** và p99 **29,859 ms**, vượt ngân sách tra vector **4,859 ms**. Với khoảng **70.000 dòng** như thiết lập lab, cần ANN hoặc thu hẹp tập ứng viên nếu giữ ngân sách 25 ms trên máy đo. Giả sử chi phí exact tăng tuyến tính theo số dòng, ngưỡng là `70.000 × 25 / 29,859 ≈ 58.600 dòng`. Đây là ngoại suy thô từ một điểm đo. [Kết quả exact, dòng 2](../results/fraud.csv) · [Quy mô và ngân sách của đề bài](../docs/LAB.md#5-phần-a-ngân-sách-slo-15-điểm-20-phút)

**A3.** Điểm vận hành cuối trước đoạn gãy là **8 client**, đạt **1.432,9 QPS**, p99 **11,59 ms**. Tăng lên **16 client** làm QPS giảm còn **1.201,7** và p99 tăng đến **50,84 ms**. Dùng độ trễ *trung bình* trong định luật Little: `1.432,9 × 5,58/1.000 ≈ 8,00` và `1.201,7 × 13,33/1.000 ≈ 16,02`, sát mức đồng thời tương ứng. Với một lượt tra mỗi giao dịch và chia tải đều, cần tối thiểu **⌈2.000/1.432,9⌉ = 2 replica** tương đương, khoảng **1.000 TPS/replica**. Đây là ước lượng từ tải đọc closed loop, cần đo lại dưới tải hỗn hợp. [Ramp, dòng 5–6](../results/ramp.csv) · [Đồ thị ramp](../results/ramp.png)

## Phần B: index và đánh đổi

**B1.** Điểm có QPS cao nhất trong các điểm đã đo đạt recall ≥ 0,90, cùng `conc=8`. `size_mb` đo dung lượng index ở Postgres và dung lượng collection trên đĩa ở Qdrant. `mem_mb` đo bộ nhớ container theo lab. [Sweep](../results/sweep.csv) · [Pareto recall–QPS](../results/pareto.png)

| Engine | `--opt` | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall | QPS | Dòng sweep |
|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | mặc định | 81,5 | 371,1 | 893,2 | `ef_search=20` | 0,9071 | 1.509,8 | 3 |
| `pg-vchordrq` | mặc định | 13,0 | 394,4 | 1.015,0 | `epsilon=1.4,probes=10` | 0,9037 | 1.895,9 | 26 |
| `qd-int8` | mặc định | 13,1 | 402,0 | 531,5 | `ef=32` | 0,9054 | 1.050,0 | 19 |
| `pg-halfvec` | mặc định | 63,4 | 185,6 | 1.020,0 | `ef_search=20` | 0,9049 | 2.166,8 | 23 |

VectorChord build nhanh khoảng **6,27 lần** so với HNSW (`81,5/13,0`), còn index lớn hơn **23,3 MB**. IVF + RaBitQ phụ thuộc vào việc chọn đúng cụm và chấm lại ứng viên. Khi tăng `probes` từ **10 lên 16** với `epsilon=1.4`, recall tăng **0,9037 → 0,9410**, QPS giảm **1.895,9 → 1.339,6** và p99 tăng **10,09 → 13,59 ms**. [Sweep, dòng 3 và 26–28](../results/sweep.csv) · [State, mục `pg`](../results/state.json)

`halfvec` giảm **185,5 MB (~50,0%)** dung lượng index và tăng QPS **43,5%** tại cùng `ef_search=20` trong sweep. Vector float16 nhỏ hơn làm giảm dữ liệu cần đọc khi duyệt đồ thị và có thể tận dụng cache tốt hơn. RAM quan sát được còn gồm bảng và bộ nhớ container. [Sweep, dòng 3 và 23](../results/sweep.csv)

**B2.** Chạy lại `pg-hnsw`, mặc định, `ef_search=40`, `conc=8`: **1.502,8 / 1.636,5 / 1.443,8 QPS**, recall cả ba lần **0,9556**. Trung bình **1.527,7 QPS**, khoảng dao động **192,7 QPS** hay **12,6%** trung bình. Dùng mức chênh khoảng **13% QPS** làm ngưỡng sàng lọc ở điều kiện tương đương, rồi chạy lặp để xác nhận. Recall trùng nhau ở độ chính xác lưu trong CSV nên chưa đủ căn cứ đặt ngưỡng chung cho recall. [Sweep, dòng 8–10](../results/sweep.csv)

**B3.** PaySim, `k=10`. Bảng dùng lần build đầu của từng cấu hình. B3b đối chiếu thêm lần build HNSW thứ hai. [Fraud, dòng 2–25](../results/fraud.csv)

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) | Dòng |
|---|---|---:|---:|---:|---:|---:|---:|
| Exact | `index=none` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 29,859 | 2 |
| HNSW | `m=16, ef_construction=64, ef_search=5` | 0,4758 | 0,5006 | 0,8743 | 0,9614 | 1,584 | 3 |
| HNSW | như trên, `ef_search=10` | 0,9470 | 1,0000 | 0,8703 | 0,9738 | 2,059 | 4 |
| HNSW | như trên, `ef_search=20` | 0,9576 | 1,0000 | 0,8783 | 0,9771 | 1,968 | 5 |
| HNSW | như trên, `ef_search=40` | 0,9653 | 1,0000 | 0,8814 | 0,9775 | 2,036 | 6 |
| HNSW | như trên, `ef_search=100` | 0,9734 | 1,0000 | 0,8853 | 0,9781 | 2,250 | 7 |
| HNSW | `m=4, ef_construction=16, ef_search=5` | 0,4387 | 0,5007 | 0,8400 | 0,9563 | 1,574 | 8 |
| HNSW | như trên, `ef_search=10` | 0,8339 | 1,0000 | 0,8504 | 0,9726 | 1,980 | 9 |
| HNSW | như trên, `ef_search=20` | 0,8523 | 1,0000 | 0,8628 | 0,9748 | 2,006 | 10 |
| HNSW | như trên, `ef_search=40` | 0,8700 | 1,0000 | 0,8783 | 0,9760 | 1,945 | 11 |
| IVFFlat | `lists=265, probes=1` | 0,8726 | 0,9987 | 0,8891 | 0,9786 | 1,595 | 12 |
| IVFFlat | như trên, `probes=2` | 0,9754 | 0,9997 | 0,8928 | 0,9797 | 1,936 | 13 |
| IVFFlat | như trên, `probes=4` | 0,9982 | 1,0000 | 0,8917 | 0,9796 | 2,257 | 14 |
| IVFFlat | như trên, `probes=8` | 0,9998 | 1,0000 | 0,8915 | 0,9796 | 4,103 | 15 |
| IVFFlat | như trên, `probes=32` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 7,929 | 16 |

- **B3a.** `ef_search=5` với `k=10` cho fill khoảng **0,50** ở cả hai bộ tham số build vì danh sách ứng viên ban đầu quá ngắn. IVFFlat với `probes=1/2` cũng hụt nhẹ, phù hợp với việc một số truy vấn tìm được ít ứng viên trong các cụm đã dò. SQL trả kết quả ngắn bình thường. Theo dõi `returned/k` và tỷ lệ truy vấn `returned < k` theo cấu hình và chi nhánh. [Fraud, dòng 3, 8, 12–13, 17 và 22](../results/fraud.csv)
- **B3b.** So với exact, `m=16, ef_search=5` giảm recall **51,97–52,42 điểm %** nhưng catch chỉ giảm **1,66–1,72 điểm %** qua hai lần build. Với `m=4, ef_search=40`, fill đủ, recall giảm **13,00–14,04 điểm %** và catch giảm **1,32–2,19 điểm %**. Giữ `ef_search=40`, chênh recall giữa hai bộ build khoảng **9,53–10,05 điểm %**, còn chênh catch chỉ **0,31–1,99 điểm %**. Recall đếm hàng xóm đúng, còn catch phụ thuộc nhãn và trọng số nghịch khoảng cách, nên mất hàng xóm xa hoặc thay bằng hàng cùng nhãn có thể ít ảnh hưởng điểm gian lận. Chênh catch nhỏ ở lần đầu cũng nằm trong mức dao động qua hai lần build. [Fraud, dòng 2–3, 6, 11, 17, 20 và 25](../results/fraud.csv)

  Theo dõi cả hai chỉ số. Đặt ngưỡng recall để kiểm chất lượng tầng tra cứu khi thay index. Đặt ngưỡng catch tại FPR cố định để kiểm hiệu quả nghiệp vụ ở cùng mức cảnh báo nhầm.

- **B3c.** IVFFlat `probes=4` đạt p99 **2,257 ms**, recall **0,9982**, catch **0,8917**, so với exact **29,859 ms** và catch **0,8915**. ANN giảm độ trễ rõ rệt trong khi catch thay đổi ít trên tập này. Ngoại suy phép quét exact từ khoảng **70.000** lên **100 triệu** dòng cho `29,859 × 100.000.000 / 70.000 ≈ 42,7 giây` ở p99. ANN hoặc thu hẹp ứng viên theo phân vùng là hướng cho quy mô đó. [Fraud, dòng 2 và 14](../results/fraud.csv) · [Giả định quy mô](../docs/LAB.md)
- **B3d.** `fraud_rate_by_week` trong thống kê PaySim cho thấy tỷ lệ gian lận tăng mạnh ở các tuần sau. Khi hồ sơ cũ kém đại diện cho mẫu mới, catch có thể giảm ở cùng ngân sách cảnh báo dù recall so với exact trên kho cũ vẫn tốt. Dùng cam kết insert p99 **≤ 2 s** để ca vừa xác nhận sớm xuất hiện, rồi đo catch theo cửa sổ thời gian và tuổi của dữ liệu tham chiếu. `fraud.csv` chỉ có catch tổng hợp, nên chưa đo được mức giảm catch theo tuần. [Dữ liệu PaySim](../docs/GUIDE.md#3-dữ-liệu-ba-tầng-ba-câu-hỏi) · [Định nghĩa tải và SLO](../docs/LAB.md#8-phần-d-cuộc-đua-giờ-cao-điểm-30-điểm-30-phút)

## Phần C: lọc theo chi nhánh và RLS

Tỷ lệ trong bảng là tỷ lệ thực đo. Ký hiệu kế hoạch: **H** = HNSW index scan, **B** = B-tree bitmap + sort, **QH** = Qdrant filtered HNSW, **QE** = Qdrant exact theo payload index. [Nguồn bảng](../results/branch.csv)

| Chi nhánh | Chế độ | Fill | Recall | p99 (ms) | `foreign_rows` | Plan | Dòng |
|---|---|---:|---:|---:|---:|---|---:|
| 1 (9,78%) | post-filter | 0,388 | 0,3753 | 2,302 | 0 | H | 2 |
| 1 (9,78%) | iterative-strict | 1,000 | 0,9307 | 2,852 | 0 | H | 3 |
| 1 (9,78%) | iterative-relaxed | 1,000 | 0,9357 | 3,539 | 0 | H | 4 |
| 1 (9,78%) | exact-btree | 1,000 | 1,0000 | 49,897 | 0 | B | 5 |
| 1 (9,78%) | rls | 0,388 | 0,3753 | 8,205 | 0 | H | 6 |
| 1 (9,78%) | rls-iterative | 1,000 | 0,9307 | 10,116 | 0 | H | 7 |
| 1 (9,78%) | qdrant | 1,000 | 0,9933 | 7,659 | 0 | QH | 8 |
| 18 (1,04%) | post-filter | 0,045 | 0,0447 | 1,985 | 0 | H | 9 |
| 18 (1,04%) | iterative-strict | 1,000 | 0,9137 | 9,826 | 0 | H | 10 |
| 18 (1,04%) | iterative-relaxed | 1,000 | 0,9443 | 9,775 | 0 | H | 11 |
| 18 (1,04%) | exact-btree | 1,000 | 1,0000 | 5,308 | 0 | B | 12 |
| 18 (1,04%) | rls | 0,045 | 0,0447 | 8,683 | 0 | H | 13 |
| 18 (1,04%) | rls-iterative | 1,000 | 0,9137 | 18,594 | 0 | H | 14 |
| 18 (1,04%) | qdrant | 1,000 | 1,0000 | 6,917 | 0 | QE | 15 |
| 95 (0,20%) | post-filter | 1,000 | 1,0000 | 2,038 | 0 | B | 16 |
| 95 (0,20%) | iterative-strict | 1,000 | 1,0000 | 3,070 | 0 | B | 17 |
| 95 (0,20%) | iterative-relaxed | 1,000 | 1,0000 | 3,148 | 0 | B | 18 |
| 95 (0,20%) | exact-btree | 1,000 | 1,0000 | 3,339 | 0 | B | 19 |
| 95 (0,20%) | rls | 1,000 | 1,0000 | 10,160 | 0 | B | 20 |
| 95 (0,20%) | rls-iterative | 1,000 | 1,0000 | 10,792 | 0 | B | 21 |
| 95 (0,20%) | qdrant | 1,000 | 1,0000 | 4,760 | 0 | QE | 22 |

- **C1.** Với `ef_search=40`, `k=10` và giả định ứng viên phân bố đều theo tỷ lệ chi nhánh, kỳ vọng số hàng qua lọc là **3,912 / 0,416 / 0,080** ở ba chi nhánh, tức fill khoảng **0,3912 / 0,0416 / 0,0080**. `post-filter` và `rls` cùng đo **0,388 / 0,045 / 1,000**. Giao dịch viên ở chi nhánh gần **1%** nhận trung bình **0,45 hàng** trên một lượt tra và thường thấy danh sách rỗng. Chi nhánh nhỏ nhất đi B-tree exact, nên kỳ vọng theo HNSW ở đây chỉ là giả định. Kiểm thử phải kiểm cả số hàng lạ, số hàng trả về và recall trên ca có đủ dữ liệu hợp lệ. Truy vấn trả rỗng cũng đạt `foreign_rows=0`. [Branch, dòng 2, 6, 9, 13, 16 và 20](../results/branch.csv)
- **C2.** Ở chi nhánh **0,20%**, planner dùng B-tree bitmap rồi xếp hạng chính xác trong chi nhánh, cho recall **1,0000**. Ở chi nhánh gần **10%**, exact-B-tree p99 **49,897 ms**. Chọn exact cho chi nhánh nhỏ khi p99 đo bằng role ứng dụng còn trong ngân sách. Với chi nhánh lớn dùng RLS + HNSW iterative và kiểm fill/recall. Mốc chuyển đường cần hiệu chỉnh theo số hàng khớp và p99 dưới tải. [Branch, dòng 5, 7, 12, 14 và 16–21](../results/branch.csv)
- **C3.** Cả strict và relaxed đều đủ hàng ở hai chi nhánh dùng HNSW. Tại **1,04%**, relaxed nâng recall **0,9137 → 0,9443**, p99 gần ngang (**9,826 → 9,775 ms**). Tại **9,78%**, relaxed có recall nhỉnh hơn và p99 cao hơn (**2,852 → 3,539 ms**). Cần đo lặp để biết chênh lệch p99 có ổn định. Relaxed cho phép kết quả tới hơi lệch thứ tự để duyệt linh hoạt hơn. Dùng CTE `MATERIALIZED` và `ORDER BY d + 0` bên ngoài để buộc xếp lại tập đã lấy. Nếu bỏ bước này, giao diện hoặc bước lấy một phần đầu danh sách có thể dùng sai thứ tự khoảng cách. [Branch, dòng 3–4, 10–11](../results/branch.csv) · [SQL trong lab](../vlab/txstore.py)

**C4.** Tất cả probe khớp kỳ vọng của lab, gồm các trường hợp đối chứng cố tình dùng cấu hình dễ rò. [Kết quả leak](../results/leak-20261207-215115.json)

| Phép thử | Số dòng thấy | Dòng chi nhánh khác | Ý nghĩa |
|---|---:|---:|---|
| Analyst, `SET LOCAL` | 1.864 | 0 | Policy chỉ trả hàng thuộc chi nhánh |
| Analyst, thiếu ngữ cảnh | 0 | 0 | Fail-closed |
| Pool còn ngữ cảnh session | 17.605 | 17.605 | Kết nối tái sử dụng giữ ngữ cảnh cũ |
| View của superuser | 180.000 | 178.136 | Quyền owner vượt policy |
| View `security_invoker=true` | 1.864 | 0 | Policy áp dụng theo người gọi |
| Hàm `SECURITY DEFINER` | 10 | 8 | Quyền owner chi phối truy vấn top-k |
| Hàm `SECURITY INVOKER` | 2 | 0 | Hàng đúng chi nhánh, fill vẫn có thể thấp |
| ETL có `BYPASSRLS` | 180.000 | 178.136 | Quyền đọc toàn bảng của ETL cần được kiểm soát |

| Đường cần chặn | Cách sửa và kiểm thử CI |
|---|---|
| Connection pool | Gắn chi nhánh đã xác thực bằng `SET LOCAL` trong transaction. Với fixture hai chi nhánh, tái sử dụng cùng kết nối sau commit và rollback. Request thiếu ngữ cảnh phải trả rỗng, request có ngữ cảnh mới chỉ thấy hàng của mình. |
| View | Dùng `security_invoker=true` cho các view phục vụ ứng dụng. CI đọc từng view bằng role ứng dụng trên fixture có hàng ở cả hai chi nhánh và đối chiếu tập ID được phép. |
| Hàm | Dùng `SECURITY INVOKER` cho top-k và thu hồi `EXECUTE` trên hàm đặc quyền. CI gọi qua role ứng dụng, đối chiếu tập ID, đồng thời xác nhận các hàm hạn chế bị từ chối. |
| Role đặc quyền | Role ứng dụng dùng `NOBYPASSRLS`, bật và `FORCE` RLS trên bảng. Tách ETL và lưu audit. CI kiểm quyền trực tiếp lẫn membership gián tiếp và xác nhận role dịch vụ không chuyển được sang role đặc quyền. |

**C5.** Chỉ gateway nội bộ được kết nối Qdrant. Gateway lấy chi nhánh từ danh tính đã xác thực, luôn gắn điều kiện `branch_id` cho các đường đọc, từ chối khi thiếu ngữ cảnh và kiểm payload trước khi trả kết quả. Tạo payload index trước khi nạp. Lab dùng exact ở chi nhánh **18 và 95** với **1.864 và 358** điểm khớp, dưới ngưỡng khoảng **2.560** vector. Chi nhánh **1** có **17.605** điểm nên dùng filtered HNSW. Cơ chế chọn đường dựa trên số điểm khớp tương tự C2. Chi phí là thêm dịch vụ, phân quyền, giám sát và cơ chế đồng bộ ghi/xóa, cùng rủi ro nếu một đường đọc đi vòng gateway. [Branch, dòng 8, 15, 22](../results/branch.csv) · [Guide §2.3](../docs/GUIDE.md#23-tìm-kiếm-có-lọc-chỗ-hay-sai-nhất)

## Phần D: cuộc đua giờ cao điểm

Hai lượt đều **0 điểm**. Lượt **22:49:04** có QPS cao hơn và chỉ trượt p99, nên dùng để phân tích kết quả tốt nhất đã quan sát: `2A202603742`, `pg-vchordrq`, `--opt=""`, `--set epsilon=1.4,probes=10`, **1.439,9 QPS**, p99 **31,22 ms**, recall **0,9035**, **0 ghost**, **0 lỗi**, `slo_met=false`. [Leaderboard, dòng 3](../results/leaderboard.csv) · [Race 22:49](../results/race-2A202603742-pg-vchordrq-20261207-224904.json)

**Insert lag p99 0,115 s · Erasure lag p99 0,098 s · Write ratio 0,996 (99,6%)**. Insert lag đạt ngưỡng **2 s** và tỷ lệ ghi đạt ngưỡng **95%**. Tỷ lệ ghi là giá trị nhỏ hơn giữa **2.995/3.000** insert và **239/240** khách đã xóa. [Leaderboard, dòng 3](../results/leaderboard.csv) · [Race 22:49, mục `writes`](../results/race-2A202603742-pg-vchordrq-20261207-224904.json) · [Luật race](../docs/LAB.md#8-phần-d-cuộc-đua-giờ-cao-điểm-30-điểm-30-phút)

`race-config.json` hiện trỏ đến lượt **22:42:17**, `epsilon=1.4,probes=12`: **1.349,4 QPS**, recall **0,9196**, p99 **34,90 ms**, **6 lỗi** client khởi động trễ cửa sổ đo, insert/erasure lag p99 **0,131/0,148 s**, write ratio **0,996**, **0 ghost**. [Cấu hình nộp hiện tại](race-config.json) · [Leaderboard, dòng 2](../results/leaderboard.csv) · [Race 22:42](../results/race-2A202603742-pg-vchordrq-20261207-224217.json)

1. Ở **16 client**, ramp đã qua đầu gối **8 client** và p99 HNSW đạt **50,84 ms**, nên ưu tiên giảm chi phí mỗi truy vấn khi thử VectorChord. [Ramp, dòng 5–6](../results/ramp.csv)
2. Điểm `epsilon=1.4,probes=10` đạt **1.895,9 QPS**, p99 **10,09 ms**, recall **0,9037** ở sweep đọc, còn `probes=12` đổi thêm dư địa recall (**0,9195**) lấy **1.569,1 QPS**. [Sweep, dòng 26–27](../results/sweep.csv)
3. QPS HNSW dao động **12,6%** trong các lần chạy lặp, nên mức tăng QPS khoảng **6,7%** giữa hai lượt race cần thêm bằng chứng để xem là ổn định. [Sweep, dòng 8–10](../results/sweep.csv) · [Leaderboard, dòng 2–3](../results/leaderboard.csv)
4. Chênh lệch giữa recall **0,4758** và catch **0,8743** ở HNSW PaySim cho thấy cần đo catch riêng trước khi dùng điểm `probes=10` để ra quyết định nghiệp vụ. [Fraud, dòng 2–3](../results/fraud.csv)
5. Ở chi nhánh khoảng **1%**, post-filter chỉ fill **0,045**, nên QPS race phải đi kèm kiểm thử đủ hàng và cô lập chi nhánh khi triển khai. [Branch, dòng 9, 13–14](../results/branch.csv)

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất thí điểm pgvector trong PostgreSQL sẵn có**, dùng HNSW iterative và chọn exact cho chi nhánh nhỏ theo số đo. Điều kiện mở rộng là kiểm thử tích hợp với tải ghi và xóa đại diện.

1. **Số đo.** `pg-hnsw, ef_search=40` trong sweep đạt **1.333,1 QPS**, recall **0,9556**, p99 **15,16 ms**. HNSW PaySim cùng `ef_search` đạt catch@1% **0,8814–0,8895** qua hai build. Với RLS iterative, chi nhánh **1,04%** đạt fill **1,0** và p99 **18,594 ms**. [Sweep, dòng 4](../results/sweep.csv) · [Fraud, dòng 6 và 20](../results/fraud.csv) · [Branch, dòng 14](../results/branch.csv)
2. **Cô lập.** Bật `FORCE RLS`, gắn chi nhánh đã xác thực trong transaction, dùng view/hàm theo quyền người gọi và tách ETL. Đã kiểm pool, view, hàm và role đặc quyền. Rủi ro còn lại là gắn nhầm chi nhánh, quyền thay đổi sau triển khai và thiếu hàng khi tải cao. [Probe C4](../results/leak-20261207-215115.json)
3. **Dữ liệu và xóa.** Vector còn truy ngược qua lineage được bảo vệ như dữ liệu giao dịch nhạy cảm (NĐ 356, Điều 4 khoản 1 điểm k và khoản 2). Theo Luật 91, Điều 4 khoản 1 điểm d và Điều 14 khoản 1, 3, 5, dùng `customer_id` tra lineage, xóa khỏi bản phục vụ/cache, xác nhận hết ghost và áp lại danh sách xóa trước khi mở bản khôi phục. Race VectorChord đo erasure p99 **0,098 s**, nên trong lab nút thắt so với mốc phản hồi **2 ngày làm việc**, xử lý **20 ngày** (Điều 5 khoản 4 NĐ 356) nằm ở xác minh, phê duyệt và đồng bộ các bản sao. VACUUM/optimizer thu hồi không gian theo thời gian. Quy trình xóa an toàn còn phải xử lý snapshot, WAL và bản sao theo chính sách lưu giữ. Khi có căn cứ theo Điều 14 khoản 2 và Điều 19 khoản 1 điểm b/đ, lưu hồ sơ tối thiểu trong kho tuân thủ cách ly, gỡ vector khỏi hệ phục vụ và thông báo khi có lý do chính đáng để giữ lại. [Race 22:49, mục `writes`](../results/race-2A202603742-pg-vchordrq-20261207-224904.json) · [Luật 91](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [NĐ 356](https://vanban.chinhphu.vn/?docid=216387&pageid=27160)
4. **Vận hành.** Đề xuất tối thiểu cấp độ **3** vì phê duyệt thẻ hoạt động **24/7**, nâng nếu hệ thống mẹ hoặc quy mô khách đạt tiêu chí cao hơn (TT 09, Điều 5 khoản 4, 5, 7). Xếp vector là thông tin cá nhân và hạn chế tiếp cận theo quy định nội bộ, mã hóa khi lưu (Điều 4, 8). Sao lưu tự động trong **24 giờ**, lưu tách rời chậm nhất ngày làm việc tiếp theo, thử khôi phục hằng năm. Log tập trung **3 tháng** trực tuyến và sao lưu **1 năm**. Gán người chịu trách nhiệm cho tài khoản dịch vụ, phân quyền tối thiểu và giám sát quyền quản trị. Nếu thêm Qdrant, phân cấp, triển khai các kiểm soát này riêng và kiểm thử/phê duyệt an toàn trước khi đưa vào vận hành (Điều 22, 26, 28, 30, 37, 41–42). [TT 09/2020](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm) · [Phạm vi bãi bỏ Điều 25](https://congbao.chinhphu.vn/tai-ve-van-ban-so-157-qd-nhnn-44118-54775?format=pdf#page=73)
5. **Rollback.** Nếu catch giảm, tắt tra vector qua cờ cấu hình để trở lại luồng rule/model hiện hành, tiếp tục xử lý yêu cầu xóa. Đặt mục tiêu **≤ 5 phút** cho đổi cờ và xác nhận lưu lượng, cần diễn tập để đo thời gian thực tế.
6. **Giới hạn.** PaySim mô phỏng gian lận, Cohere là proxy độ khó, tập lab cỡ **100K** vector và làm việc chủ yếu trong RAM. Closed loop tự giảm nhịp khi hệ thống chậm, có thể đánh giá thấp đuôi độ trễ. Các số ở trên đến từ phép đo riêng theo từng tập và tải. [Guide §2.6–3](../docs/GUIDE.md#26-phục-vụ-dưới-tải)

## Ghi chú dùng AI

Dùng OpenAI Codex để đọc tài liệu lab, đối chiếu log với các tệp kết quả đã chạy, tính lại các phép so sánh và soạn báo cáo. Codex kiểm tra lại số liệu với các dòng CSV/JSON được dẫn tại từng mục. Nhật ký này không ghi nhận lượt benchmark mới do AI chạy.
