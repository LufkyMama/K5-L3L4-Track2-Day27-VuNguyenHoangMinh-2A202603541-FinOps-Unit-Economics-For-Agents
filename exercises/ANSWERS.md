# Bài làm Ngày 27 · FinOps

Họ tên: Vũ Nguyễn Hoàng Minh

Mã sinh viên: 2A202603541

Codex hỗ trợ triển khai bảy bài, chạy bộ test và viết phần giải thích dựa trên kết quả chạy offline.

## Bài 1 · Unit economics

1. Haiku có giá $0.0005/call so với $0.0100/call của Sonnet, tức bằng 1/20. Tính trên ticket agent giải quyết được, Haiku tốn $0.6486/ticket so với $0.1652/ticket, cao gấp 3,93 lần. Chuyển người xử lý chiếm $45.00 trong tổng $45.40 của Haiku (99,1%).
2. Gọi \(h\) là chi phí chuyển người xử lý mỗi ticket. Với 100 ticket mỗi cấu hình, hai tỷ lệ bằng nhau khi \((3.20 + 8h)/92 = (0.40 + 30h)/70\), suy ra \(h \approx \$0.08509\). Dưới mức này Haiku có chi phí trên ticket giải quyết được thấp hơn. Trên mức này Sonnet có lợi hơn.
3. Đo theo request hoặc token có thể cho thấy một cấu hình rẻ dù cần nhiều lần gọi và chuyển nhiều ticket cho người xử lý. Chi phí trên mỗi ticket agent giải quyết được tính cả chi phí của những ticket thất bại và đo trực tiếp theo kết quả đầu ra.

## Bài 2 · Visibility & attribution

1. Trong mẫu log prod, acme đứng đầu phần đã quy được theo tenant với $0.1320 (40,8%), sau đó là lawfirm với $0.1160 (35,8%). Còn $0.0270 (8,3%) chưa quy được tenant. Khoản này vượt chênh lệch $0.0160 giữa hai tenant đầu bảng, nên thứ hạng có thể thay đổi sau khi đối soát.
2. Trước khi gọi model, gateway điền **user_id** từ danh tính đã xác thực, **feature** từ cấu hình endpoint và **model** từ quyết định routing. Luồng nội bộ hợp lệ dùng danh tính dịch vụ và feature đã đăng ký. Chỉ từ chối sau khi đã cố lấy đủ metadata từ các nguồn tin cậy. Theo dõi tỷ lệ spend thiếu tag để kiểm tra hiệu quả của luật.
3. Bắt đầu bằng showback để các tenant đối soát số liệu trong khi xử lý khoản chưa phân bổ. Rủi ro là các nhóm ít động lực giảm chi phí vì báo cáo chưa tác động trực tiếp đến ngân sách của họ.

## Bài 3 · Routing & cascade theo Pareto

1. Gate resolution 90% chọn ngưỡng **0.6**. Agent xử lý đúng 90,5% ticket với $0.00199/ticket giải quyết được, giảm **75,64%** so với $0.00819 của Sonnet chạy trực tiếp. 17,4% ticket cần gọi thêm Sonnet.
2. Với **human_cost_usd = 1.5**, ngưỡng cascade tốt nhất tăng lên **1.0**. Số ticket phải chuyển người giảm từ 95 ở ngưỡng 0.6 xuống 17. Khi đưa cả baseline vào quyết định, Sonnet trực tiếp rẻ hơn ($0.03413 so với $0.03454/ticket) ở cùng resolution 98,3%, vì bỏ được lần gọi Haiku trên mọi ticket.
3. Khi chi phí chuyển người bằng 0, ngưỡng **1.0** là điểm duy nhất trong lượt quét đắt hơn Sonnet trực tiếp ($0.00860 so với $0.00819/ticket). Mọi ticket đều trả tiền lần gọi Haiku rồi thêm Sonnet, trong khi kết quả giải quyết giữ nguyên. Ở mức $1.50/escalation, mọi ngưỡng đã thử đều đắt hơn Sonnet trực tiếp.
4. Trước khi triển khai, dùng tập holdout gồm ticket thực, kiểm tra hiệu chỉnh confidence và resolution theo mức độ khó, nhóm khách hàng và loại yêu cầu. Chạy canary để đo cả chi phí chuyển người, p95 latency và p95 TTFT, rồi đối chiếu với gate trước khi tăng lưu lượng.

## Bài 4 · Prompt caching

1. Với Sonnet, TTL 5 phút hòa vốn ở **20,83%** hit, TTL 1 giờ ở **51,28%**. Chọn TTL 1 giờ khi lượng hit tăng nhờ giữ prefix lâu hơn đủ bù phụ phí ghi. Ví dụ, nếu TTL 5 phút đạt 80% hit, TTL 1 giờ cần vượt **87,69%** để có chi phí thấp hơn tại cùng khối lượng token.
2. Cache so khớp prefix từ đầu prompt. Order ID thay đổi khiến breakpoint tạo một khóa riêng cho mỗi đơn. Trong mô phỏng, đưa phần ổn định lên đầu cho 9/10 hit, còn order ID lên đầu chỉ cho 2/10 hit từ mã lặp. Mỗi miss vẫn tính phụ phí ghi.
3. Với 80% hit, output tốn $0.005 trên tổng $0.01004/request, khoảng **49,8%**. Có thể giảm token output bằng cách yêu cầu câu trả lời ngắn hơn hoặc giới hạn độ dài, rồi chạy lại eval để kiểm tra chất lượng.
4. Tuỳ chọn llama.cpp chưa chạy. Số đo trên là của mô phỏng prefix offline.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng **0.85**, có 7 false hit trên 8 cache hit, tức **87,5%**. Ví dụ, khi mã đơn khác nhau, khách có thể nhận nhầm trạng thái giao hàng hoặc thông tin của đơn khác. Entity guard đưa kết quả xuống 0 false hit và giữ lại một hit đúng ở ngưỡng này.
2. Ở **0.95**, cả 16 cặp đều miss, kể cả các paraphrase đúng. False-hit rate hiển thị bằng 0 theo quy ước khi không có hit. Cache cũng không tiết kiệm được lần gọi nào trên mẫu này.
3. Guard chỉ so tập từ có chữ số. Nó có thể bỏ sót phủ định, ngày viết bằng chữ hoặc tên người, và có thể cho qua khi cùng các mã nhưng vai trò của chúng bị đảo, chẳng hạn đổi đơn nguồn và đơn đích.
4. Embedding thật có thể giúp nếu điểm paraphrase tăng nhiều hơn điểm near-miss. Nếu cả hai nhóm cùng tăng hoặc vẫn chồng lấn, nâng similarity đơn lẻ vẫn khó phân biệt. Phần Gemini tuỳ chọn chưa được đo.

## Bài 6 · Log sampling

1. Giữ **8.538/50.000 log**, giảm **5,86 lần**. Có 567/5.000 trace (11,34%) thuộc nhóm giữ toàn bộ vì có WARN/ERROR, chậm hoặc tốn kém. Log INFO và DEBUG được lấy mẫu từ các trace còn lại, làm tỷ lệ giữ cao hơn mức tương ứng với giảm 10–100 lần. Kết quả giữ đủ **98/98 ERROR**. Với 1 triệu log/ngày và 4 KB/log, chi phí ước tính giảm từ **$2.10 xuống $0.36/ngày**.
2. Cùng bucket giúp giữ các bước của một trace nhất quán theo mức log. Trace trong nhóm 1% có cả INFO và DEBUG, thuận tiện dựng lại diễn biến. Lấy mẫu từng dòng độc lập dễ làm mất ngữ cảnh giữa các bước.
3. Head sampling quyết định khi request bắt đầu, trước khi biết tổng số vòng gọi, chi phí và độ trễ. Một request ban đầu có vẻ bình thường có thể bị bỏ sớm dù kết thúc chậm hơn 10 giây hoặc vượt $1.
4. Giữ một mẫu INFO đại diện cho lưu lượng bình thường. Khi điều tra, tăng DEBUG có thời hạn cho nhóm feature hoặc tuyến liên quan, đặt trần event/ngày và theo dõi lượng log giữ lại để điều chỉnh tỷ lệ dưới ngân sách.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất ở **$0.00049/ticket giải quyết được**, giảm 94%. Eval chỉ **0.818**, thấp hơn sàn **0.90** và giảm **0.102** so với baseline 0.920, vượt mức giảm cho phép 0.02. Cascade **0.6** là ứng viên duy nhất PASS, ở **$0.00199/ticket**, thấp hơn khoảng 76% so với baseline fixture.
2. Thử giữ một replica warm trong khung giờ vẫn có lưu lượng, khởi động trước giờ dự đoán có request và scale-to-zero trong phần thời gian còn lại. Sau đó replay lưu lượng có các đợt cold start để kiểm tra cả p95 TTFT ≤ 800 ms và p95 latency ≤ 4.000 ms, đồng thời đo lại chi phí để xác nhận vẫn tiết kiệm.
3. Gate kiểm chứng số tiền tiết kiệm thực tế. Với order ID đặt lên đầu, eval và latency vẫn đạt nhưng chi phí tăng từ $0.00819 lên **$0.00910/ticket** (+11%), nên gate trả **no_savings**.
4. Chạy gate trong CI bằng kết quả replay trước khi đổi cấu hình router. Dùng số đo canary để chạy lại gate trước khi mở rộng triển khai. Ngoại lệ cần chủ dịch vụ và người chịu trách nhiệm SLO phê duyệt, kèm lý do, thời hạn và điều kiện rollback.
