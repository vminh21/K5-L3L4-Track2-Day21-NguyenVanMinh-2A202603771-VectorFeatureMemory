# Báo cáo Lab 21: tra giao dịch tương tự trong phê duyệt thẻ

**Họ tên:** Nguyễn Văn Minh · **MSSV:** 2A202603771 · **Mã học viên:** `hv2A202603771`.

**Máy đo:** Apple M3 Pro, 11 lõi, RAM 18 GB, macOS 26.7.3; Docker VM 11 CPU; dùng `compose.yaml`, PostgreSQL ghim lõi 0-3, Qdrant 4-7. Thông tin máy lấy từ `sysctl`, `sw_vers` và `docker info`. Stack: PostgreSQL 18, pgvector 0.8.2, VectorChord 1.1.1, Qdrant 1.20.3.

**Bằng chứng:** số đo lấy từ `results/`; phép tính và ngân sách giả định ghi riêng. Lượt đo đầu có một container ngoài lab chạy song song đến khoảng 16:56, nên các dòng có `ts` trước 16:57 trong `results/` được coi là nhiễu: A2 dùng dòng 17:32:12, A3 dùng lượt 17:27, HNSW B1-B2 dùng dòng từ 17:29. Giữ nguyên kết quả gốc. Cohere là proxy ANN; PaySim và bộ sinh đều mô phỏng.

## Phần A: ngân sách SLO

**A1.** Ngân sách sau là **ước lượng thiết kế**, không phải số đo lab:

| Bước | ms | Lý do |
|---|---:|---|
| Mạng vào/ra | 15 | Truyền yêu cầu và phản hồi |
| Xác thực, định tuyến | 10 | Kiểm ngữ cảnh và quyền |
| Đọc feature | 15 | Lấy thông tin trước giao dịch |
| Tra vector | 25 | Giới hạn cho bước bổ sung |
| Rule engine và model | 20 | Tổng hợp tín hiệu, quyết định |
| Ghi log/audit | 10 | Ghi nhận kết quả |
| Dự phòng | 5 | Dao động, chi phí chưa tính |
| **Tổng** | **100** | |

Đặt SLO trên p99 vì trung bình có thể tốt dù đuôi rất chậm: tại 2.000 TPS, 1% tương ứng khoảng 20 yêu cầu/s. Tra vector quá hạn có thể làm cả luồng lỡ ngân sách. Cộng p99 thành phần không chứng minh p99 toàn luồng; vẫn phải đo end-to-end.

**A2.** `results/fraud.csv`, `index=none`, 17:32:12: **p50=4,816 ms, p99=7,741 ms**, recall=1. Với 70.119 hàng, 10 feature và một client (quy mô theo stdout của `python lab.py fraud`), exact đáp ứng 25 ms; chưa cần ANN chỉ để đạt độ trễ này. Ngoại suy tuyến tính: `N* ≈ 70.119 × 25 / 7,741 ≈ 226.453 hàng`. Đây là mốc cần đo lại, không phải ngưỡng bắt buộc ANN: cache, băng thông và tải có thể đổi. ANN mua thêm thông lượng và khả năng tăng quy mô.

**A3.** Nguồn: `results/ramp.csv`, `pg-hnsw`, `ef_search=40`, lượt 17:27; hình [ramp](../results/ramp.png).

| conc | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---:|---:|---:|---:|---:|---:|---:|
| QPS | 827,8 | 1.461,9 | 2.409,5 | 3.098,8 | 3.032,6 | 3.026,1 | 2.966,9 |
| p99 ms | 2,05 | 2,58 | 3,12 | 5,76 | 13,73 | 31,71 | 125,46 |
| L=X×R | 1,00 | 2,00 | 4,00 | 7,99 | 16,01 | 32,02 | 63,97 |

Đầu gối khoảng **8 client**: lên 16 không tăng QPS nhưng p99 tăng 5,76→13,73 ms; CPU server tăng 3,73→3,89 lõi, gần hết 4 lõi. Little dùng **latency trung bình**: tại conc=8, `3.098,8 × 2,58/1.000 ≈ 8,00`, khớp L=7,99 do làm tròn; các mức 1-4 cũng gần conc. QPS cao nhất đạt p99 là 3.098,8, nên tối thiểu `ceil(2.000/3.098,8)=1` replica theo phép đo đọc này; đề xuất **2 replica N+1** để chịu hỏng một replica. Chưa suy ra công suất production vì chưa tính ghi, failover và open loop.

## Phần B: index và đánh đổi

**B1.** Chọn núm nhỏ nhất **trong các điểm đã đo** đạt recall≥0,90. Nguồn: `results/sweep.csv`, conc=8; HNSW dùng sweep 17:29. `--opt` đều rỗng, tức mặc định.

| engine | build s | dung lượng MB | RAM MB | `--set` | recall | QPS |
|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | 57,1 | 371,1 | 971,0 | ef_search=20 | 0,9040 | 4.179,2 |
| pg-vchordrq | 10,0 | 394,4 | 891,6 | probes=10 | 0,9111 | 3.013,9 |
| pg-halfvec | 41,2 | 185,6 | 897,6 | ef_search=20 | 0,9055 | 5.593,8 |
| qd-int8 | 7,1 | 755,0 | 624,8 | ef=32 | 0,9058 | 7.462,1 |

VectorChord build nhanh **5,71 lần** (57,1/10,0), đổi lại QPS thấp hơn HNSW ở điểm recall gần 0,90 trên máy này. IVF thu hẹp phạm vi quét theo cụm, RaBitQ ước lượng khoảng cách; tăng probes tăng recall nhưng tốn CPU, phân phối đổi có thể cần train lại. Halfvec giảm index **49,99%**; tại ef=20 QPS tăng **33,85%**, phù hợp cơ chế giảm byte/page đọc và cải thiện cache. RAM là snapshot cả container; dung lượng PG là **index**, Qdrant là **disk collection**, không cùng định nghĩa. Qdrant `build_s` tách khỏi upload. Hình [Pareto](../results/pareto.png) gộp HNSW nhiễu và sạch theo engine/build; bảng trên chỉ dùng HNSW sạch.

**B2.** Ba lần HNSW ef=40 tại 17:30:37/50 và 17:31:03 (`results/sweep.csv`): QPS **2.693,6 / 2.936,4 / 3.103,1**, recall đều **0,9540**, p99 **7,44 / 6,81 / 5,34 ms**. Biên độ QPS=409,5, bằng **14,07%** trung bình 2.911,03. Dùng ngưỡng thực hành **chênh >819 QPS** (2×biên độ) để sàng lọc, rồi chạy lặp hai cấu hình cùng điều kiện; đây không phải kiểm định thống kê. Recall không đổi trên cùng graph/query; chưa đủ dữ liệu đặt ngưỡng khác biệt recall khi build lại, không coi ngưỡng ấy bằng 0.

<div style="break-before: page;"></div>

### B3: recall và chất lượng phát hiện gian lận

Nguồn toàn bảng: `results/fraud.csv`; HNSW ghi min-max qua ba build, k=10; ef_construction=64 khi m=16, =16 khi m=4. Exact lấy 17:32:12. Catch là tỉ lệ bắt gian lận tại ngân sách FPR 1%, khác precision.

| index / tham số | recall | fill | catch@1% | AUC | p99 ms |
|---|---:|---:|---:|---:|---:|
| exact | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 7,741 |
| HNSW m=16, ef=5 | 0,4786-0,4881 | 0,5005-0,5006 | 0,8816-0,8957 | 0,9610-0,9678 | 0,537-0,655 |
| HNSW m=16, ef=10 | 0,9605-0,9736 | 1,0000 | 0,8844-0,8897 | 0,9763-0,9788 | 0,576-1,137 |
| HNSW m=16, ef=20 | 0,9721-0,9780 | 1,0000 | 0,8858-0,8917 | 0,9777-0,9794 | 0,563-0,588 |
| HNSW m=16, ef=40 | 0,9758-0,9832 | 1,0000 | 0,8891-0,8911 | 0,9790-0,9795 | 0,691-0,953 |
| HNSW m=16, ef=100 | 0,9794-0,9886 | 1,0000 | 0,8911-0,8915 | 0,9794-0,9795 | 0,768-0,793 |
| HNSW m=4, ef=5 | 0,4125-0,4572 | 0,5002-0,5007 | 0,8146-0,8752 | 0,9405-0,9622 | 0,474-0,558 |
| HNSW m=4, ef=10 | 0,7379-0,8218 | 1,0000 | 0,8248-0,8787 | 0,9554-0,9753 | 0,573-0,728 |
| HNSW m=4, ef=20 | 0,7628-0,8347 | 1,0000 | 0,8584-0,8847 | 0,9681-0,9763 | 0,497-0,513 |
| HNSW m=4, ef=40 | 0,7758-0,8442 | 1,0000 | 0,8679-0,8862 | 0,9716-0,9767 | 0,538-0,660 |
| IVF lists=265, probes=1 | 0,8781 | 0,9999 | 0,8895 | 0,9777 | 0,554 |
| IVF lists=265, probes=2 | 0,9777 | 1,0000 | 0,8926 | 0,9790 | 0,655 |
| IVF lists=265, probes=4 | 0,9979 | 1,0000 | 0,8913 | 0,9796 | 0,842 |
| IVF lists=265, probes=8 | 0,9999 | 1,0000 | 0,8915 | 0,9796 | 1,282 |
| IVF lists=265, probes=32 | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 3,113 |

**B3a.** HNSW ef=5<k=10 giữ ngân sách ứng viên nhỏ nên fill khoảng 0,50 dù không lọc chi nhánh (`fraud.csv`). SQL vẫn trả thành công: thiếu hàng không tự sinh exception. Cần đo returned_count/k, tỉ lệ thiếu k, tỉ lệ rỗng và phân nhóm tenant; không chỉ đếm lỗi. IVF probes=1 cũng có fill=0,9999 nên làm tròn 1,00 che thiếu hụt.

**B3b.** So exact, m=16/ef=5 mất **0,5119-0,5214 recall**, nhưng catch chỉ đổi **-0,0099 đến +0,0042**; m=4/ef=5 mất **0,5428-0,5875 recall**, catch giảm **0,0163-0,0769** (`fraud.csv`, ba build mỗi loại). Hai cách giảm recall không gây mất catch tương ứng. Điểm gian lận có trọng số `1/(d+0,001)`: bỏ hàng xóm rất gần khác bỏ hàng xóm xa; nhiều hàng xóm cùng nhãn có thể thay thế nhau. Graph m nhỏ cũng có thể bỏ cả vùng lân cận, thay vì chỉ cắt số hàng trả về. Đây là giải thích phù hợp số đo, chưa được chứng minh bằng phân tích từng query.

Catch m=4/ef=5 dao động **0,0606** giữa các build, m=16 dao động **0,0141**; các khoảng có chồng lấn. Không kết luận m=4 luôn kém một mức cố định hoặc ANN tốt hơn exact chỉ từ một lượt. Nên đặt **cả recall và catch@FPR**, kèm fill: lần lượt kiểm index, mục tiêu nghiệp vụ và thiếu kết quả âm thầm. Bộ nhớ/query chia theo thời gian; scaler chỉ fit quá khứ (`lab.py`, `_fraud_data`).

**B3c.** Exact p99=7,741 ms đang đạt ngân sách; ANN có thể tiết kiệm CPU và tăng QPS, nhưng B3 chỉ đo một client nên chưa chứng minh lợi ích tải đồng thời trên PaySim. Ngoại suy 100 triệu hàng cho khoảng **11.040 ms** (7,741×100.000.000/70.119), vượt 25 ms; cần benchmark lại vì đổi cache/băng thông. PaySim 10 chiều không tương đương Cohere 768 chiều.

**B3d.** Khi mẫu gian lận đổi, hàng xóm cũ không còn đại diện ca mới, catch có thể giảm dù recall so exact vẫn cao. Cần giám sát catch theo thời gian, drift và độ trễ nhãn; cập nhật feature/nhãn, cân nhắc train lại IVF. Ngưỡng insert lag≤2 s ở D chỉ kiểm phần đưa bản ghi vào hệ thống, không bảo đảm nhãn đúng hay không trôi. Luồng ghi D cùng phân phối nguồn nên chưa đo khả năng chống drift.

**B1b, IVF-PQ (tuỳ chọn).** `results/sweep.csv`, nlist=300/m=96/nbits=8: nprobe=32→64 chỉ tăng recall **0,6061→0,6084** khi refine=1; refine=4/nprobe=64 đạt **0,9077**, phù hợp mất mát xếp hạng do PQ và lợi ích rescoring. Chưa quét toàn bộ cụm nên không quy mọi mất recall cho PQ. Mã m=48 có index **6,0 MB** nhưng `results/state.json` ghi refine **278,3 MB**: giữ vector đầy đủ làm RAM tổng không giảm theo tỉ lệ mã nén. PQ dùng codebook từng đoạn; RaBitQ dùng mã nhị phân ước lượng khoảng cách; int8 lượng tử từng tọa độ. FAISS chạy trong client, chỉ đọc: QPS không so ngang server và không dùng race.

<div style="break-before: page;"></div>

## Phần C: lọc theo chi nhánh và RLS

Nguồn: `results/branch.csv`, hai lượt 17:26, k=10, ef=40, 300 query/lượt. p99 ghi lượt 1 / lượt 2; share theo số làm tròn trong CSV. H=HNSW index scan, B=btree bitmap+sort, QH=Qdrant filtered HNSW, QE=Qdrant payload-index exact. **Mọi dòng có foreign_rows=0.**

| Nhánh / share | Chế độ | fill | recall | p99 ms (1 / 2) | plan |
|---|---|---:|---:|---:|---|
| 1 / 9,78% | post-filter | 0,389 | 0,3333 | 1,576 / 0,721 | H |
| 1 / 9,78% | iterative-strict | 1,000 | 0,8073 | 17,203 / 18,365 | H |
| 1 / 9,78% | iterative-relaxed | 1,000 | 0,8213 | 0,863 / 1,041 | H |
| 1 / 9,78% | exact-btree | 1,000 | 1,0000 | 4,368 / 3,796 | B |
| 1 / 9,78% | rls | 0,389 | 0,3333 | 2,255 / 4,936 | H |
| 1 / 9,78% | rls-iterative | 1,000 | 0,8073 | 18,583 / 18,488 | H |
| 1 / 9,78% | qdrant | 1,000 | 0,9933 | 2,461 / 1,122 | QH |
| 18 / 1,04% | post-filter | 0,045 | 0,0420 | 0,672 / 0,920 | H |
| 18 / 1,04% | iterative-strict | 0,999 | 0,8057 | 28,718 / 36,592 | H |
| 18 / 1,04% | iterative-relaxed | 1,000 | 0,8853 | 5,074 / 7,018 | H |
| 18 / 1,04% | exact-btree | 1,000 | 1,0000 | 1,068 / 1,387 | B |
| 18 / 1,04% | rls | 0,045 | 0,0420 | 2,590 / 1,822 | H |
| 18 / 1,04% | rls-iterative | 0,999 | 0,8057 | 29,956 / 35,548 | H |
| 18 / 1,04% | qdrant | 1,000 | 1,0000 | 1,545 / 1,491 | QE |
| 95 / 0,20% | post-filter | 1,000 | 1,0000 | 0,601 / 0,598 | B |
| 95 / 0,20% | iterative-strict | 1,000 | 1,0000 | 0,565 / 0,725 | B |
| 95 / 0,20% | iterative-relaxed | 1,000 | 1,0000 | 0,607 / 1,102 | B |
| 95 / 0,20% | exact-btree | 1,000 | 1,0000 | 0,633 / 0,791 | B |
| 95 / 0,20% | rls | 1,000 | 1,0000 | 2,157 / 2,165 | B |
| 95 / 0,20% | rls-iterative | 1,000 | 1,0000 | 2,106 / 1,969 | B |
| 95 / 0,20% | qdrant | 1,000 | 1,0000 | 3,221 / 1,254 | QE |

**C1.** Mô hình thô khi thực sự đi HNSW: `fill≈min(40×share,10)/10`. Với share 0,0978/0,0104/0,002 (`branch.csv`), kỳ vọng **0,3912 / 0,0416 / 0,0080**. Hai nhánh đầu gần fill đo **0,389 / 0,045**; nhánh 18 chỉ trả trung bình 0,45 hàng/query nên người dùng thiếu danh sách top-10. Nhánh 95 đo fill=1 vì planner chọn btree exact, không áp mô hình post-filter HNSW. “0 dòng lạ” chỉ chứng minh không rò trong các query ấy; trả 0 hàng cũng vượt kiểm đó nhưng mất công dụng. Phải kiểm đồng thời fill, recall và quyền.

**C2.** Nhánh 95 dùng btree bitmap+sort, quét chính xác tập nhỏ nên recall=1; nhánh 1 exact-btree p99=**4,368 / 3,796 ms**, cao hơn nhánh 18 **1,068 / 1,387 ms** (`branch.csv`). Đề xuất chọn theo cardinality/chi phí: tập nhánh nhỏ thì lọc btree rồi exact, tập lớn thì thử filtered ANN/iterative, chỉ chuyển khi số đo đạt cả recall và latency. Chưa đủ ba kích thước để ấn định ngưỡng phổ quát; RLS giữ trên cả hai đường.

**C3.** Nhánh 18 strict p99=**28,718 / 36,592 ms**, recall=0,8057; relaxed **5,074 / 7,018 ms**, recall=0,8853 (`branch.csv`). Relaxed rẻ hơn trong hai lượt này nhưng không bảo đảm luôn có recall cao hơn strict. Iterative quét tiếp để tăng fill, vẫn chịu giới hạn ANN; đủ k không có nghĩa đúng top-k. Relaxed cho thứ tự lệch nên SQL dùng CTE `MATERIALIZED`, rồi `ORDER BY d+0` bên ngoài (`vlab/txstore.py`); quên sort có thể sai thứ tự, sort cũng không lấy lại ứng viên bỏ sót. p99 một client/300 query không thay benchmark tải.

### C4: tám phép thử rò rỉ

Nguồn: `results/leak-20261207-172624.json`. `pass=true` nghĩa **đúng kỳ vọng**, gồm cố ý tái hiện đường rò; không nghĩa mọi đối tượng đều an toàn.

| Phép thử | visible | foreign | Ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1.864 | 0 | Ngữ cảnh đúng, chỉ thấy nhánh mình |
| analyst quên branch | 0 | 0 | Fail-closed khi thiếu ngữ cảnh |
| Pool giữ SET session cũ | 17.605 | 17.605 | Request mới đọc nhầm nhánh trước |
| View owner superuser | 180.000 | 178.136 | Quyền owner bỏ qua RLS |
| View security_invoker=true | 1.864 | 0 | Áp quyền người gọi |
| Hàm SECURITY DEFINER | 10 | 8 | Top-k quyền owner, rò nhánh |
| Hàm SECURITY INVOKER | 2 | 0 | Không rò nhưng thiếu k |
| etl_job BYPASSRLS | 180.000 | 178.136 | Vượt policy, cần audit |

<div style="break-before: page;"></div>

### C4 (tiếp): biện pháp và kiểm thử CI

**Sửa và kiểm thử CI đề xuất** (chưa triển khai trong repo frozen):

| Đường lách | Biện pháp | Kiểm thử tự động |
|---|---|---|
| Connection pool | Transaction bao request; SET LOCAL ROLE và set_config(...,true) từ danh tính tin cậy | Tái dùng cùng connection: A→B→thiếu branch; assert chỉ A, chỉ B, rồi 0 hàng; lặp sau rollback/lỗi |
| View owner | security_invoker=true; app không dùng owner/superuser | Query view bằng analyst A/B/thiếu ngữ cảnh, assert đúng branch; kiểm metadata không mất cờ invoker |
| SECURITY DEFINER | Đổi INVOKER, thu hồi EXECUTE thừa | Kiểm pg_proc.prosecdef của hàm app; gọi top-k bằng role app, assert không foreign cả khi thiếu branch |
| BYPASSRLS | App NOSUPERUSER NOBYPASSRLS; ETL riêng, quyền tối thiểu | Kiểm pg_roles và membership app không SET ROLE sang ETL; role BYPASSRLS ngoài allowlist làm CI fail |

FORCE RLS áp cho owner thường, **không chặn superuser/BYPASSRLS**. Test bằng role ứng dụng thật, thêm fill để không nhầm kết quả rỗng là đầy đủ chức năng.

**C5.** `branch.csv`: Qdrant filtered HNSW ở nhánh 1 (**17.605 điểm**); nhánh 18/95 (**1.864 / 358**) dùng payload-index exact. `vlab/txstore.py` đặt 100 KiB, vector 10 chiều float32: khoảng **2.560 điểm**, cùng nguyên tắc “lọc nhỏ thì exact” của C2. Plan lab suy từ count/ngưỡng trong `_qd_plan`, không phải trace nội bộ Qdrant. Đề xuất backend xác thực JWT, lấy branch từ claim tin cậy rồi bắt buộc chèn filter; chặn client truy cập DB trực tiếp. CI thử thiếu/sai branch và mọi endpoint, cả batch/export. Cái giá: thêm ranh giới quyền, audit, độ trễ/vận hành. Payload index tăng tốc tìm, không tự phân quyền.

## Phần D: cuộc đua giờ cao điểm

Nguồn: `results/leaderboard.csv`, 17:49:45 và `results/race-hv2A202603771-qd-int8-20261207-174945.json` (**race JSON**). Cấu hình đã chọn: `qd-int8`, build mặc định, `ef=64`; khớp `submission/race-config.json`. Đã dùng **1/3** lượt (`results/race-attempts.csv`).

| QPS / score | p99 ms | recall | lỗi / ghost | insert lag p99 s | erasure lag p99 s | write_ratio | slo_met |
|---:|---:|---:|---|---:|---:|---:|---|
| 5.853,2 | 11,34 | 0,9533 | 0 / 0 | 0,131 | 0,125 | 0,996 | True |

Ngưỡng sáu check: recall≥0,90; p99≤25 ms; insert lag p99≤2 s; 0 lỗi; 0 ghost; ghi/xoá kịp≥95% (`lab.py`, RACE). Write ratio=min(2.995/3.000 insert, 239/240 khách xoá)=0,995833..., hiển thị 0,996; xoá 656 hàng. Cả sáu đạt trên số chưa làm tròn. Ghost chỉ đếm hàng DELETE hoàn tất trước khi query bắt đầu; recall đo **sau tải trên tập sống**, không liên tục. Insert lag tính từ lịch đến hạn tới lúc lệnh ghi trả về, không đo riêng commit→mọi query nhìn thấy.

Năm lý do gắn với A-C:

1. **Engine:** B1 (`sweep.csv`), recall gần 0,95: Qdrant ef=64 đạt 6.533,0 QPS, HNSW ef=40 đạt 3.024,1; int8/rescoring cho điểm đáng thử dưới ghi, được kiểm tiếp bằng race.
2. **Núm search:** B1 ef=32 chỉ recall=0,9058; ef=64 đạt 0,9507, đổi QPS lấy biên chất lượng thay vì sát 0,90. Chưa bảo đảm biên ấy đủ trên máy khác.
3. **Đồng thời:** A3 (`ramp.csv`), PG đã qua đầu gối ở 16 client, p99=13,73 ms; không thể dùng c=8 hứa hẹn c=16. Race kiểm đúng c=16 kèm insert/xoá, đo p99=11,34 ms cho Qdrant.
4. **Cô lập/xoá:** C (`branch.csv`) Qdrant nhánh 18 fill=1, recall=1, foreign=0 là bằng chứng filter riêng. Race thêm lag xoá=0,125 s và 0 ghost nhưng không kiểm branch; production cần ghép quyền C5 và lineage xoá mọi hàng theo customer.
5. **Rủi ro:** B2 dao động QPS 14,07%; cửa sổ 30-35 s race có p99=57,84 ms dù p99 toàn lượt 11,34 (race JSON, timeline_p99). Đạt SLO tổng chưa chứng minh mọi cửa sổ đạt; cần chạy lại trên máy giảng viên và đo open loop trước production.

<div style="break-before: page;"></div>

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất và bằng chứng.** Thử nghiệm kết hợp: PostgreSQL giữ giao dịch, nhãn, lineage/audit; Qdrant tìm kiếm sau API kiểm quyền. Int8/ef=64 đạt **5.853,2 QPS, p99=11,34 ms, recall=0,9533** (race JSON ở D); sweep c=8 đạt **6.533,0 QPS, recall=0,9507** (`results/sweep.csv`). Nhánh 1% có **fill=1, recall=1, p99=1,545/1,491 ms** (`results/branch.csv`, branch=18/qdrant). PaySim exact có **catch@1%=0,8915**, HNSW m=16/ef=40 **0,8891-0,8911** (`results/fraud.csv`); **chưa đo catch Qdrant**, chưa đủ bằng chứng duyệt production.

**Cô lập.** PG dùng role thường, FORCE RLS, branch transaction-local; Qdrant chỉ cho backend truy cập, filter từ danh tính tin cậy. C4 đã tái hiện pool session, view owner, DEFINER và BYPASSRLS (`results/leak-20261207-172624.json`); CI theo C4-C5. Còn rủi ro claim sai, endpoint thiếu filter, ETL đặc quyền và đồng bộ nhầm tenant. Cần kiểm cross-branch dưới tải; race không đo điều đó.

**Dữ liệu và xoá.** Theo `docs/LEGAL_NOTES.md`, NĐ 356/2025 Điều 4 khoản 1 điểm k và khoản 2 đặt yêu cầu cho thông tin giao dịch nhạy cảm. Vector nối customer_id không mặc định vô danh: đánh giá khả năng giúp xác định theo Luật 91/2025 Điều 2 khoản 1; mã hoá vẫn có thể là dữ liệu cá nhân (Điều 12 khoản 1). Quy trình xác minh yêu cầu→lineage→xoá mọi hàng PG/Qdrant/cache; tombstone chống tái nạp khi restore. Quyền/biện pháp xoá: Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 1, 3, 5; NĐ 356 Điều 5 khoản 4: phản hồi 2 ngày làm việc, thực hiện thông thường 20 ngày. **Lag 0,125 s, 0 ghost** (race JSON) chỉ chứng minh không trả hàng đã xoá trong phép đo; chưa chứng minh toàn quy trình hay xoá an toàn trên đĩa/backup. VACUUM/optimizer thu hồi không gian, không chứng minh chống phục hồi. Ngoại lệ Điều 14 khoản 2/Điều 19 cần pháp chế xác nhận từng trường hợp; lab không xác định thời hạn giữ. Nếu có căn cứ giữ, đề xuất cách ly hồ sơ, hạn chế quyền và loại khỏi tra cứu thường; không coi quyền giữ hồ sơ là quyền tiếp tục dùng vector.

**Vận hành.** Theo TT 09/2020 được tóm tắt trong LEGAL_NOTES, Điều 5 khoản 4 điểm c gắn cấp độ 3 với dịch vụ 24/7 không chấp nhận ngừng ngoài kế hoạch; khoản 5 điểm b/khoản 7 có thể yêu cầu cao hơn. Lab chưa đủ thông tin xác định cấp độ thực tế. Đề xuất chuẩn bị kiểm soát từ cấp độ 3, trình phân loại chính thức; đánh giá vector theo Điều 4, bảo vệ hạn chế tiếp cận và mã hoá theo thiết kế/Điều 8. Với cấp độ này: backup trong 24 giờ, đưa bản sao nơi khác chậm nhất ngày làm việc kế tiếp, thử restore hằng năm (Điều 22); log tập trung 3 tháng online/1 năm backup (Điều 26); chủ sở hữu tài khoản dịch vụ, quyền tối thiểu (Điều 28, 30). Qdrant cần backup, mã hoá, audit/quản trị riêng; prod tách dev/test (Điều 20); thay đổi có phê duyệt/kiểm thử (Điều 37, 41, 42). Chưa triển khai các kiểm soát production này trong lab.

**Rollback và giới hạn.** Giữ collection/index cũ, canary bằng nhãn xác nhận; catch giảm thì chuyển định tuyến về bản cũ, replay thay đổi/tombstone sau snapshot. Không dùng build ghi đè làm rollback production: lab đo Qdrant upload **5,1 s**, build **7,1 s** (`results/state.json`), chưa đo RTO phục hồi/chuyển đổi. Điều 41 yêu cầu phương án khôi phục được chuẩn bị và kiểm thử. PaySim mô phỏng, Cohere là Wikipedia, 100K nằm trong RAM; generator chung máy, closed loop có coordinated omission. Cần dữ liệu/scale đại diện, open loop và fault tests trước phê duyệt.

**Phạm vi pháp lý:** điều khoản theo `docs/LEGAL_NOTES.md`, tham chiếu [cổng văn bản Chính phủ](https://chinhphu.vn/?pageid=27160&docid=214590&classid=1&typegroupid=3). NĐ 13/2023 đã hết hiệu lực, không dùng làm căn cứ hiện hành. Repo chưa kiểm sửa đổi TT 09 sau 2020; lần hoàn thiện này chưa xác minh lại nguyên văn/hiệu lực hiện hành. Phải đối chiếu bản chính thức trước áp dụng; memo không thay quyết định phân loại hay tư vấn pháp lý.

## Ghi chú dùng AI

Tôi là học viên nộp bài và chịu trách nhiệm về dữ liệu, lựa chọn cấu hình và bảo vệ kết luận. **Claude Code và Codex hỗ trợ:** theo nhật ký plan, Claude hỗ trợ lập kế hoạch/môi trường, chạy phép đo và churn/race theo cấu hình đã chọn, tổng hợp, giải thích; Codex đối chiếu CSV/JSON, tính tỉ số, hỗ trợ soạn bản nháp lập luận/memo, biên tập và chạy labkit. AI không phải bằng chứng độc lập. Số trong bản nháp đã được đối chiếu với dòng/nhóm tham số được dẫn; tôi đã đọc lại lập luận, tự đối chiếu điều khoản gốc và kiểm chứng trước nộp. Labkit kiểm hình thức, không thay kiểm chứng nội dung hay điểm giảng viên.
