# Bài toán tối thiểu hóa băng thông đồ thị (BMP)

**Môn học:** Các vấn đề hiện đại trong Khoa học máy tính  
**Bài tập lớn số 2 — Nhóm 3**

---

## 1. Thành viên nhóm

| Họ và tên | Vai trò | Công việc chính |
|---|---|---|
| Nguyễn Anh Sơn | Nhóm trưởng | Pairwise, Order, Pairwise AMO, Sequential, CaDiCaL, tối ưu SAT và tích hợp hệ thống |
| Trần Minh Trúc | Thành viên | Binary, Commander, Glucose4, Gurobi, CPLEX, thực nghiệm và trực quan hóa kết quả |
| Bùi Xuân Thi | Thành viên | Product, Ladder, MiniSat22, CP-SAT, CP Optimizer, RCM, SA, DRSA và xử lý dữ liệu |

---

## 2. Giới thiệu bài toán

**Bandwidth Minimization Problem (BMP)** là bài toán tìm cách đánh số các đỉnh của đồ thị sao cho khoảng cách lớn nhất giữa hai đỉnh kề nhau đạt giá trị nhỏ nhất.

Cho đồ thị vô hướng đơn $G = (V, E)$ với $|V| = n$, một phép đánh số (labeling) là một song ánh $\pi : V \to \{1, 2, \dots, n\}$. Mục tiêu của bài toán là:

$$B^*(G) = \min_{\pi} \max_{\{u, v\} \in E} |\pi(u) - \pi(v)|$$

Bài toán quyết định $\text{SAT}(G, k)$ kiểm tra xem có tồn tại phép đánh số $\pi$ thỏa mãn $|\pi(u) - \pi(v)| \le k$ với mọi $\{u, v\} \in E$ hay không. BMP thuộc lớp bài toán NP-hard (phiên bản quyết định là NP-complete), có ứng dụng thực tiễn trong tối ưu ma trận thưa, bố trí đồ thị và tổ chức dữ liệu cục bộ (data locality).

---

## 3. Các phương pháp thực nghiệm

Nhóm triển khai và đánh giá 10 phương pháp giải thuộc 4 hướng tiếp cận:

| Hướng tiếp cận | Phương pháp |
|---|---|
| SAT | CaDiCaL, Glucose4, MiniSat22 |
| CP | OR-Tools CP-SAT, IBM CP Optimizer |
| MIP | Gurobi, IBM CPLEX |
| Heuristic và Metaheuristic | RCM, SA, DRSA |

### Các cấu hình SAT

| Thành phần | Phương pháp |
|---|---|
| Mã hóa chính | Pairwise Position, Order |
| Mã hóa AMO | Pairwise, Sequential, Binary, Commander, Product, Ladder |
| Chiến lược giải | Repeated SAT, Incremental SAT |
| Chiến lược tìm kiếm | Linear, Binary, Adaptive |
| Kỹ thuật tối ưu | Symmetry Breaking, Warm-start, Component Decomposition, Support Encoding, Compact Channeling |

---

## 4. Dữ liệu thực nghiệm

Thực nghiệm sử dụng 113 instance Harwell–Boeing thuộc Tables 6, 7 và 8 của nghiên cứu *A dual representation simulated annealing algorithm for the bandwidth minimization problem on graphs* (Torres-Jimenez et al., *Information Sciences* 303, 2015, pp. 33–49).

| Nguồn dữ liệu | Số instance |
|---|---:|
| Table 6 | 31 |
| Table 7 | 41 |
| Table 8 | 41 |
| **Tổng cộng** | **113** |

Sau quá trình kiểm tra nguồn gốc dữ liệu ([`data/benchmark_provenance.json`](data/benchmark_provenance.json)), bộ dữ liệu gồm 111 cấu trúc đồ thị duy nhất (`saylr3 == sherman1`, `mbeacxc == mbeaflw`) và được phân loại thành **54 instance `READY`**, **58 instance `NEEDS_VERIFICATION`** và **1 instance `INVALID_DATA`** (`mbeause`, chênh lệch 496 đỉnh trong ma trận gốc so với 492 đỉnh ở Table 8 do 4 đỉnh cô lập).

Việc đối chiếu trực tiếp với kết quả đã công bố chỉ được thực hiện trên **54 instance `READY`**. Với các ma trận thuộc nhóm `NEEDS_VERIFICATION` như `steam3`, băng thông thu được phụ thuộc vào quy tắc chuyển đổi ma trận thành đồ thị (`nonzero_union` cho $B^* = 5$, trong khi `stored_union` giữ các phần tử `0.0` tường minh cho $B^* = 7$ khớp bài báo gốc), do đó nghiên cứu không tuyên bố kết quả `steam3 = 5` vượt bài báo gốc.

---

## 5. Kết quả thực nghiệm

### Kết quả tổng hợp

| Phương pháp | Số instance thực nghiệm | Kết quả đạt được | OPTIMAL |
|---|---:|---|---:|
| CaDiCaL | 71 | 37 nghiệm SAT trực tiếp | 4 |
| Glucose4 | 53 | 43 cải thiện Identity | 4 |
| MiniSat22 | 85 | 13 nghiệm SAT trực tiếp | 3 |
| CP-SAT | 113 | 113 nghiệm hợp lệ | 16 |
| CP Optimizer | 112 | 109 nghiệm hợp lệ | 0 |
| Gurobi | 108 | 50 cải thiện Identity | 5 |
| CPLEX | 68 | 26 cải thiện Identity | 1 |
| RCM | 113 | 113 nghiệm hợp lệ | — |
| SA | 113 | 113 nghiệm hợp lệ | — |
| DRSA | 113 | 113 nghiệm hợp lệ | — |

Các phương pháp được đánh giá dưới điều kiện thực nghiệm, giới hạn tài nguyên và loại bằng chứng khác nhau. Số nghiệm SAT trực tiếp, số nghiệm cải thiện so với đánh số Identity và số trường hợp chứng minh tối ưu là các tiêu chí độc lập, không quy đổi tương đương cho nhau.

### Kết quả nổi bật

- **Order Encoding** giảm **93,6%** số mệnh đề so với Pairwise Position trên instance `ash85` (`82.746` so với `1.291.097` mệnh đề trong [`results/member3_m3_6/runs.csv`](results/member3_m3_6/runs.csv)).
- **Sequential AMO** giảm **79,9%** tổng số mệnh đề so với Pairwise AMO trong thực nghiệm đối chứng Order Encoding ([`results/leader_l9_full113/amo_comparison.csv`](results/leader_l9_full113/amo_comparison.csv)).
- **CaDiCaL** đạt 37 nghiệm SAT trực tiếp tích lũy (L9–L10), với 4 trường hợp tối ưu chứng minh bằng SAT và 1 trường hợp chứng minh bằng cận ([`results/leader_l10_cadical_optimization/per_instance_best.csv`](results/leader_l10_cadical_optimization/per_instance_best.csv)).
- **OR-Tools CP-SAT** tìm được nghiệm hợp lệ trên toàn bộ 113 instance (`97 FEASIBLE`, `16 OPTIMAL`) trong [`results/member3_complete/cpsat_results.csv`](results/member3_complete/cpsat_results.csv).
- **IBM CP Optimizer** đạt 109 nghiệm hợp lệ trên 112 instance khởi chạy (3 timeout không có nghiệm, 1 `NOT_RUN` trên `mbeause`) với giới hạn 2 giây/instance trong chiến dịch phiên bản có giấy phép ([`results/member2_ibm_cp_table6_7_8/runs.csv`](results/member2_ibm_cp_table6_7_8/runs.csv)).
- **RCM, SA và DRSA** đều tìm được nghiệm hợp lệ trên toàn bộ 113 instance ([`results/member3_m3_8_full113/`](results/member3_m3_8_full113/)).

### So sánh với nghiên cứu gốc (trên 54 instance READY)

| Phương pháp | Số instance đạt bằng kết quả công bố |
|---|---:|
| CP-SAT | 18/54 |
| RCM | 5/54 |
| SA | 5/54 |
| DRSA-M | 5/54 |
| DRSA-P | 0/54 |

### Biểu đồ thực nghiệm tiêu biểu

![So sánh Pairwise Position và Order Encoding](results/member3_m3_6/figures/fig06_sat_pairwise_vs_order.svg)

![So sánh 6 biến thể mã hóa AMO](results/member3_m3_6/figures/fig07_sat_six_amo_variants.svg)

![Sai lệch băng thông nhóm Heuristic so với kết quả công bố trên 54 instance READY](results/member3_m3_6/figures/fig10_heuristics_54_ready.svg)

---

## 6. Cấu trúc dự án

| Thư mục | Nội dung |
|---|---|
| [`src/`](src/) | Mã nguồn thuật toán, mã hóa SAT/AMO và tích hợp solver |
| [`data/`](data/) | Dữ liệu thực nghiệm Harwell–Boeing và thông tin nguồn gốc |
| [`configs/`](configs/) | Cấu hình thực nghiệm (TOML) cho các chiến dịch benchmark |
| [`scripts/`](scripts/) | Các script thu thập dữ liệu, kiểm toán và chạy thực nghiệm |
| [`results/`](results/) | Kết quả thực nghiệm (CSV, JSON), thống kê và biểu đồ SVG |
| [`tests/`](tests/) | Bộ kiểm thử đơn vị, kiểm chứng oracle và xác minh dữ liệu |
| [`docs/`](docs/) | Tài liệu kỹ thuật và báo cáo thực nghiệm theo từng giai đoạn |

---

## 7. Kết luận

Dự án đã triển khai và đánh giá có hệ thống 10 phương pháp giải BMP trên bộ dữ liệu Harwell–Boeing. Kết quả thực nghiệm cho thấy các kỹ thuật tối ưu mã hóa SAT giúp giảm đáng kể kích thước mô hình và lượng bộ nhớ tiêu thụ; CP-SAT nổi bật về độ phủ nghiệm và số trường hợp chứng minh tối ưu; trong khi các phương pháp Heuristic và Metaheuristic đảm bảo nghiệm khả thi trên toàn bộ bộ dữ liệu trong thời gian ngắn.

Không có phương pháp đơn lẻ nào tối ưu trên mọi tiêu chí; việc lựa chọn solver cần căn cứ vào kích thước đồ thị, yêu cầu chất lượng nghiệm, chứng chỉ tối ưu và giới hạn tài nguyên tính toán.
