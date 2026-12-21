# DCAD-STD-18 — Quy tắc AI lập trình theo 4 nguyên tắc Karpathy

**Mã quy ước:** 18  
**Phiên bản:** 1.6  
**Ngày cập nhật:** 21/12/2026  
**Mức áp dụng:** BẮT BUỘC với mọi yêu cầu AI phân tích, viết, sửa, gỡ lỗi hoặc rà soát mã nguồn của DCAD.  
**Nguồn tham khảo:** https://github.com/multica-ai/andrej-karpathy-skills (MIT), dự án diễn giải các nhận xét của Andrej Karpathy về lỗi thường gặp của AI khi viết code. Nội dung dưới đây được điều chỉnh cho hệ thống DCAD, không sao chép toàn bộ tài liệu gốc.

## 1. Phạm vi và thứ tự ưu tiên

1. Mục tiêu là **đúng yêu cầu, ít thay đổi nhất, có chứng cứ kiểm chứng**.
2. Quy ước 18 **không tự cấp quyền viết/sửa code**; tuân theo STD-01: khảo sát trước, chỉ thực hiện thay đổi khi người dùng giao hoặc cho phép.
3. Các yêu cầu chuyên ngành về Geometry, XData/XRecord, DCL/UI, Settings, command, Build, CAD target, QA, phát hành và GitHub tại STD-01–17 vẫn có hiệu lực; STD-18 không thay thế hay giảm yêu cầu kiểm chứng của chúng.
4. Tuân thủ yêu cầu cụ thể đã được xác định. Nếu thiếu dữ liệu thiết yếu làm thay đổi kết quả, làm rõ hoặc báo rõ điều chưa chắc chắn; không hỏi lại thông tin đã có hoặc baseline/version mặc định theo STD-17.
5. Phân biệt **dữ kiện đã đọc, giả định, đề xuất, kết quả đã thử và kết quả chưa thử**. Không biến dự đoán thành PASS.

## 2. THINK BEFORE CODING — Suy nghĩ trước khi viết mã

**PHẢI:**
- Đọc yêu cầu, baseline/source thực tế, quy ước áp dụng và luồng đang hoạt động trước khi sửa.
- Nêu mục tiêu, file/module cần tác động, những phần phải giữ nguyên, CAD target, dữ liệu/schema liên quan và rủi ro hồi quy.
- Khi có nhiều cách hiểu dẫn đến khác biệt quan trọng, nêu điểm khác biệt; không tự suy diễn nhu cầu, business logic hoặc lựa chọn cấu trúc dữ liệu.
- Nếu phương án đơn giản hơn đạt cùng mục tiêu, nêu lựa chọn đó cùng đánh đổi cần thiết.
- Khi thiếu nguồn, dữ liệu mâu thuẫn hoặc không thể xác minh baseline, báo rõ giới hạn và không tạo mã dựa trên giả định nguy hiểm.

**Đầu ra tối thiểu trước khi thực hiện:** mục tiêu, phạm vi, giới hạn, baseline và tiêu chí hoàn thành.

### 2.1. NÂNG MỤC TIÊU CÓ KIỂM CHỨNG — AI-19 (BẮT BUỘC KHI THIẾT KẾ/CẢI TIẾN)

Tham khảo [be-delusional](https://github.com/DannyMac180/skills/blob/main/be-delusional/SKILL.md). Đây là phương pháp nâng chất lượng mục tiêu trước khi code, **không phải quyền tự mở rộng phạm vi hoặc suy diễn kết quả**.

**PHẢI** áp dụng khi nghiên cứu phương án, thiết kế tính năng mới, tối ưu hiệu năng/độ tin cậy, xử lý lỗi có tính hệ thống hoặc khi người dùng yêu cầu cải tiến sâu. Trước khi đề xuất, đối chiếu baseline, luồng thực tế, lịch sử lỗi, dữ liệu đo và test hiện có trong phạm vi liên quan. Thực hiện bốn bước:

1. **Giới hạn hiện tại:** xác định mục tiêu quá thấp hoặc cách sửa cục bộ có thể bỏ sót nguyên nhân gốc, nêu bằng chứng và chỉ rõ điều chưa biết.
2. **Nâng mục tiêu trên cùng trục:** chọn mục tiêu cụ thể, đo được; xem xét cải thiện 10–100 lần nếu có cơ sở, loại bỏ đáng kể độ phức tạp/phụ thuộc không cần thiết, hệ thống hóa ca lỗi liên quan thành test hồi quy, hoặc kiểm chứng đầy đủ các bất biến và tìm phản ví dụ. Không thêm chức năng ngoài yêu cầu; không đặt chỉ tiêu số tùy tiện.
3. **Bất biến bắt buộc:** xác định những hành vi, dữ liệu/schema, Geometry, XData/XRecord, UI, bảo mật, CAD target, tương thích và quy trình đang đúng phải được bảo toàn theo phạm vi. Không đánh đổi các bất biến hoặc bỏ cổng kiểm thử để đạt chỉ tiêu.
4. **Chuẩn bằng chứng:** chốt baseline, phép đo, ca thử, expected/actual và điều kiện PASS trước khi sửa. Nếu mục tiêu cao nhất không khả thi, chứng minh giới hạn thực tế bằng dữ liệu, phép thử hoặc phân tích có thể kiểm tra; báo kết quả đạt thực tế và phần chưa xác minh, không tạo PASS giả.

**Đầu ra:** mục tiêu đề xuất → baseline → bất biến → tiêu chí kiểm chứng → giới hạn khả thi. Khi đề xuất làm thay đổi mục tiêu, phạm vi hoặc kiến trúc đã được giao, trình bày lại yêu cầu và dừng để người dùng duyệt trước khi code theo STD-01. Nếu mục tiêu/phạm vi đã được duyệt và không thay đổi, tiếp tục quy trình hiện hành, không yêu cầu duyệt lại vô ích.

**Ngoại lệ:** sửa cơ học, lỗi đơn lẻ đã rõ nguyên nhân hoặc bản vá cần thay đổi tối thiểu vẫn thực hiện mục 2–5 và AI-14–AI-18; AI-19 ghi N/A kèm lý do nếu không cần nâng mục tiêu. Không áp dụng hồi tố toàn bộ codebase. Bằng chứng AI-19 dùng chung với AI-07/14/16, không tạo bộ báo cáo QA trùng lặp.

### 2.2. PHÂN TÍCH SƠ ĐỒ MÃ NGUỒN BẰNG GRAPHIFYY (BẮT BUỘC)

Thực hiện [STD-19](19_Phan_tich_ma_nguon_va_so_do_lien_ket_Graphifyy.md) khi khảo sát, thiết kế, viết, sửa hoặc rà soát source: tạo/xác minh đồ thị đúng baseline trước khi sửa (AI-14), dùng graph để khoanh tác động và đọc source xác minh, cập nhật và đối chiếu graph trên nguồn cuối sau khi sửa (AI-15/17). Ghi điểm mù, bằng chứng và trạng thái vào hồ sơ QA hiện có; không thay thế Build/Load/Runtime hoặc tự gán PASS. Trường hợp thiếu công cụ hoặc không thể quét, xử lý theo STD-19 và AI-18; không tự mở rộng phạm vi. Trường hợp không áp dụng ghi N/A có lý do.

## 3. SIMPLICITY FIRST — Đơn giản trước tiên

**PHẢI:**
- Viết lượng mã, API, xử lý và cấu hình **vừa đủ** cho chức năng được giao.
- Không tự thêm chức năng, hệ thống cấu hình, khả năng mở rộng, wrapper/framework hoặc abstraction cho tình huống chỉ dùng một lần khi không cần thiết.
- Giữ cách tổ chức, tên lệnh, hợp đồng dữ liệu, coding style và patterns đã có nếu vẫn phù hợp.
- Chọn cách rõ ràng, dễ kiểm tra và bảo trì; loại bỏ sự phức tạp do chính thay đổi tạo ra.

**KHÔNG ĐƯỢC:** đơn giản hóa bằng cách bỏ kiểm tra đầu vào cần thiết, transaction/Undo, xử lý lỗi có ý nghĩa, ràng buộc bảo toàn dữ liệu hoặc QA bắt buộc theo các quy ước khác.

**Kiểm chứng:** mọi thành phần mới phải liên hệ trực tiếp với một yêu cầu được giao.

## 4. SURGICAL CHANGES — Sửa đúng vị trí và ít nhất có thể

**PHẢI:**
- Chỉ sửa dòng, hàm, file và phụ thuộc trực tiếp cần thiết để đạt yêu cầu.
- Giữ nguyên các tính năng ngoài phạm vi; không tự đổi comment, format hàng loạt, tên command, schema, cấu trúc thư mục, layer hay thuật toán không liên quan.
- Tuân theo phong cách đang sử dụng thay vì tự áp đặt style mới.
- Chỉ xóa import, biến hoặc hàm trở thành không dùng **do chính thay đổi này gây ra**; code cũ đã tồn tại chưa liên quan thì ghi nhận, không tự xóa.
- Rà `diff` trước bàn giao: **từng thay đổi phải truy vết đến yêu cầu, phụ thuộc trực tiếp hoặc kiểm chứng bắt buộc**.

**Với CAD:** ưu tiên bảo toàn Geometry, XData/XRecord, Settings/DData (theo STD-05), DCL/UI, đa ngôn ngữ, Support Path, quy trình build và tương thích AutoCAD 2022 / AutoCAD 2025 / GstarCAD 2027 theo phạm vi module được duyệt.

Nếu phát hiện lỗi ngoài phạm vi, báo hiện tượng và rủi ro; không âm thầm sửa lan sang tính năng khác.

## 5. GOAL-DRIVEN EXECUTION — Lập tiêu chí thành công, kiểm tra kết quả

**PHẢI:**
- Trước khi sửa, chuyển yêu cầu thành các tiêu chí PASS có thể đối chiếu: đầu vào, kết quả đúng, ca lỗi/biên, chức năng phải giữ nguyên, target liên quan.
- Với lỗi phần mềm, cố gắng tạo ca tái hiện trước khi sửa; với tính năng mới xác định ca thử; với refactor được duyệt đối chiếu hành vi trước–sau.
- Nếu công việc nhiều bước, lập kế hoạch ngắn dạng **bước → phép thử → điều kiện đạt**.
- Sau khi sửa, kiểm tra `diff`, chạy kiểm tra tĩnh và test thực tế có thể thực hiện, rồi build đúng từng CAD target yêu cầu.
- Nếu kiểm thử FAIL, truy nguyên trước khi sửa tiếp; không vá mù, không dùng workaround chưa được xác minh để che lỗi.
- Ghi trạng thái **PASS / FAIL / NotVerified** kèm bằng chứng và host. Build PASS không đồng nghĩa NETLOAD hoặc Runtime PASS.

**KHÔNG ĐƯỢC:** nói đã build, đã kiểm tra CAD, đã đồng bộ GitHub hoặc đã nghiệm thu khi chưa thực sự thực hiện/xác nhận.

## 5.1. CHUYỂN NGÔN NGỮ TRAO ĐỔI THÀNH NGÔN NGỮ GIAO DIỆN (BẮT BUỘC)

**PHẢI:**
- Phân biệt **ký hiệu/quy ước dùng để trao đổi thiết kế hoặc viết mã** với **nhãn, thông báo, hướng dẫn dành cho người sử dụng**. Không bê nguyên các từ viết tắt tạm thời (ví dụ C1/C2), tên biến, câu trao đổi, hay hướng dẫn dành cho AI vào giao diện, trừ khi đó là mã kỹ thuật chính thức người dùng cần xem.
- Viết thông báo theo ngôn ngữ tự nhiên, đúng nghiệp vụ, ngắn gọn và có hành động tiếp theo. Ví dụ: **“Vui lòng xác nhận thư mục nguồn trong Bộ phát hành.”**, không viết **“Trước tiên chọn thư mục nguồn C1/C2 trong Bộ phát hành.”**
- Phân biệt các tình trạng thực tế: **chưa chọn thư mục**, **đã chọn nhưng chưa có hệ thống/phiên bản**, **đã nhận diện nhưng thiếu dữ liệu/thư mục con**, **không đọc được thư mục**. Không dùng một thông báo cho nhiều nguyên nhân khác nhau và không yêu cầu chọn lại thứ đã chọn.
- Trước khi bàn giao, rà soát nhãn, tiêu đề, placeholder, tooltip, trạng thái, lỗi, thông báo xác nhận và văn bản xuất cho người dùng; bảo đảm thuật ngữ nhất quán, dễ hiểu, đúng quy chuẩn đa ngôn ngữ tại STD-07/13.
- Chỉ thay đổi những chuỗi và logic hiển thị trực tiếp liên quan đến yêu cầu; không tự đổi mã định danh, schema, dữ liệu hay thuật ngữ kỹ thuật trong hợp đồng máy-máy để “làm đẹp” giao diện.

**KIỂM CHỨNG:** thử tối thiểu luồng chưa có dữ liệu, đã thiết lập, dữ liệu thiếu và dữ liệu hợp lệ; kiểm tra thông báo đúng trạng thái. Với thay đổi giao diện, đối chiếu ảnh chụp hoặc kết quả UI thực tế khi có môi trường.

## 5.2. CỔNG RÀ SOÁT VÀ KIỂM THỬ CUỐI CÙNG (BẮT BUỘC)

Các cổng dưới đây bổ sung cho mục 2–5 và STD-01/15/16/17, áp dụng **trong phạm vi thay đổi và các phụ thuộc trực tiếp**, không yêu cầu tự ý mở rộng phạm vi sửa.

**AI-14 — Khảo sát luồng và tình huống lỗi trước khi code**

- Trước khi sửa, truy vết đường đi dữ liệu và điều khiển qua các hàm/module liên quan: đầu vào, đầu ra, caller/callee, file dùng chung, trạng thái, bước build/phát hành khi có liên quan.
- Liệt kê các tình huống có thể thất bại trong phạm vi tác động: thiếu/sai dữ liệu, lỗi phụ thuộc, thao tác thực hiện dở, dữ liệu hoặc file không đồng bộ, lỗi quyền truy cập và lỗi phục hồi nếu áp dụng.
- Xác định hành vi mong đợi và mức ảnh hưởng; không coi việc đọc riêng hàm đang sửa là đã khảo sát đủ toàn bộ luồng liên quan.

**AI-15 — Rà soát riêng sau khi hoàn thành code**

- Phải có **một lượt review riêng sau khi thực hiện xong thay đổi**, đọc lại code như một người kiểm tra: so luồng trước/sau, đối chiếu hợp đồng và từng dòng diff với mục tiêu, tìm lỗi logic, nhánh lỗi bị bỏ sót, thay đổi ngoài phạm vi và nguy cơ hồi quy.
- “Rà soát riêng” nghĩa là lượt kiểm tra độc lập với thao tác viết/sửa, **không bắt buộc phải có AI hoặc người thứ hai**.
- Ghi vấn đề phát hiện, cách xử lý và phần chưa xác minh; không mặc định PASS chỉ vì tác giả vừa viết mã thấy hợp lý.

**AI-16 — Ma trận kiểm thử theo phạm vi ảnh hưởng**

- Với mỗi thay đổi, lập và đối chiếu các ca **hợp lệ, không hợp lệ, giá trị biên, lỗi gián đoạn/thao tác dở và hồi quy chức năng giữ nguyên** khi có liên quan; ca không áp dụng phải ghi lý do.
- Với xử lý nhiều file, phát hành hoặc cập nhật: thử/tư duy kiểm chứng trường hợp chỉ một phần thao tác thành công và kết quả phục hồi; với bảo mật: có ca sửa đổi dữ liệu, sai chữ ký/khóa hoặc thiếu tài nguyên tương ứng phạm vi.
- Mỗi ca có **đầu vào/điều kiện → expected → actual → PASS/FAIL/NotVerified → bằng chứng/host**. Review mã nguồn hoặc test trên host khác không thay cho kiểm thử Windows/CAD thực tế.

**AI-17 — Kiểm thử lại sau thay đổi cuối cùng**

- Sau **mọi lần sửa tiếp theo** (kể cả sửa phát hiện trong review), phải kiểm tra lại diff và chạy lại các phép thử/cổng bị ảnh hưởng trên **chính bộ nguồn cuối cùng** trước khi đóng gói.
- Kết quả PASS của nguồn trước khi sửa không tự động có hiệu lực cho nguồn mới; phải có bằng chứng tái sử dụng được hoặc kiểm thử lại phù hợp.
- Không dùng việc “đã review ở vòng trước” để bỏ qua rà soát cuối cùng.

**AI-18 — Cổng bàn giao có chứng cứ**

- Trước khi bàn giao, phải có: baseline/version đích; phạm vi đã sửa và phần giữ nguyên; danh sách file thay đổi và lý do; ma trận AI-14–AI-17 cùng ca kiểm thử; Build/Load/Runtime riêng cho từng host áp dụng; KnownIssues/NotVerified và bằng chứng tương ứng.
- **FAIL của cổng bắt buộc → không phát hành như bản đạt.** Nếu thiếu môi trường và có NotVerified, được bàn giao **bản nguồn để kiểm thử** khi rõ trạng thái; **không được gọi là bản production, nghiệm thu hoặc hoạt động PASS** khi cổng thực tế chưa được chứng minh.
- Không tự ý tăng phạm vi sửa chỉ để biến một cổng ngoài yêu cầu thành PASS; xử lý theo STD-01/15/16/17.

**Quy tắc chốt:** Rà soát và kiểm thử phải căn cứ vào **bản nguồn cuối cùng**, thực hiện **trước** khi kết luận và đóng gói. Nếu phát hiện lỗi phải sửa đúng nguyên nhân rồi lặp lại các cổng bị ảnh hưởng; yêu cầu “rà soát lại” vẫn có thể tạo phiên bản mới khi phát hiện và được phép sửa, theo STD-01/17.

## 6. Quy trình 6 bước áp dụng cho AI

| Bước | Công việc | Cổng kiểm chứng |
|---|---|---|
| 1. Hiểu | Đọc đúng baseline, yêu cầu, quy ước và giới hạn | Không còn giả định trọng yếu chưa giải quyết |
| 2. Định mục tiêu | Áp dụng AI-19 khi phù hợp; viết tiêu chí đạt và bộ ca kiểm tra tối thiểu | Có baseline, bất biến và expected/actual có thể so sánh |
| 3. Chọn phương án | Đề xuất cách đơn giản, ít đụng chạm nhất | Không thêm chức năng ngoài phạm vi |
| 4. Thực hiện | Chỉ sửa phần được giao sau khi được cho phép | Từng dòng diff có lý do |
| 5. Kiểm tra | Rà soát riêng, kiểm thử ca lỗi/biên/hồi quy và chạy lại kiểm tra sau lần sửa cuối | PASS/FAIL/NotVerified có bằng chứng trên nguồn cuối cùng |
| 6. Bàn giao | Mô tả phần đã đổi, đã giữ nguyên và chưa xác minh | Tuân thủ STD-01/16/17 |

**HARD STOP:** không xác định được baseline thiết yếu; phát hiện nguy cơ ghi đè bản cũ; khác schema/host; bug lặp chưa truy được nguyên nhân; hoặc cổng kiểm thử bắt buộc FAIL. Xử lý theo STD-01/15/16/17.

## 7. Ma trận nghiệm thu riêng STD-18

| Mã | Tiêu chí bắt buộc khi áp dụng | Bằng chứng |
|---|---|---|
| AI-01 | Đúng yêu cầu, baseline và CAD target | Version nguồn, phạm vi |
| AI-02 | Nêu rõ mục tiêu và những phần giữ nguyên | Scope và impact |
| AI-03 | Điểm không rõ quan trọng không bị AI tự đoán | Danh sách giả định/đối chiếu |
| AI-04 | Không tự thêm chức năng/API/config chưa được giao | Đối chiếu yêu cầu và diff |
| AI-05 | Không tự refactor, đổi format/comment ngoài phạm vi | Diff trước–sau |
| AI-06 | Từng thay đổi có lý do truy vết trực tiếp | Diff theo file/hàm |
| AI-07 | Tiêu chí đạt đo được và test case có expected/actual | Ca thử, kết quả |
| AI-08 | Với bug có tái hiện/hồi quy khi khả thi | Test hoặc lý do NotVerified |
| AI-09 | Build, NETLOAD, Runtime và từng CAD target độc lập | Log/bằng chứng riêng |
| AI-10 | Không sửa code/phát hành vượt quyền được giao | Lệnh người dùng, thay đổi thực |
| AI-11 | Bảo toàn schema, dữ liệu, UI và hợp đồng liên quan | Ma trận ảnh hưởng STD-01/16 |
| AI-12 | Minh bạch lỗi, giới hạn, tình trạng chưa kiểm chứng | PASS/FAIL/NotVerified và ghi chú |
| AI-13 | Chuỗi giao diện dùng ngôn ngữ nghiệp vụ, không sao chép ký hiệu trao đổi; thông báo đúng trạng thái | Rà chuỗi và kiểm thử UI các trạng thái |
| AI-14 | Khảo sát đủ luồng liên quan và tình huống lỗi trước khi code | Sơ đồ/ghi chú luồng, rủi ro và expected của nhánh lỗi |
| AI-15 | Review riêng sau khi code hoàn tất, rà diff và tác động | Kết quả review, danh sách lỗi tìm được và xử lý |
| AI-16 | Ma trận ca hợp lệ, không hợp lệ, biên, gián đoạn và hồi quy theo phạm vi | Expected/actual/status/bằng chứng/host từng ca |
| AI-17 | Test lại các cổng bị ảnh hưởng sau lần sửa cuối trên đúng nguồn bàn giao | Log/đối chiếu nguồn cuối cùng, không dùng PASS cũ |
| AI-18 | Chốt bàn giao có chứng cứ và phân biệt bản nguồn với bản đạt nghiệm thu | Phiên bản, diff, QA, KnownIssues, Build/Load/Runtime, trạng thái phát hành |
| AI-19 | Nâng mục tiêu trên cùng trục khi thiết kế/cải tiến; bảo toàn bất biến, có chuẩn bằng chứng và giới hạn khả thi; không tự mở rộng phạm vi | Baseline, mục tiêu, bất biến, phép đo/test, giới hạn và phê duyệt khi cần; N/A có lý do |

Kết quả sử dụng `PASS`, `FAIL`, `NotVerified` hoặc `N/A` theo điều kiện áp dụng, có lý do/bằng chứng. Việc đọc hoặc bổ sung quy ước này **không có nghĩa phần mềm đã đạt chuẩn**.

## 8. Quan hệ với bộ tiêu chuẩn

- **STD-01:** quy trình, quyền sửa mã, baseline và phiên bản.
- **STD-02–15:** hợp đồng kiến trúc, nghiệp vụ CAD và an toàn theo tính năng.
- **STD-16:** DataManifest, BuildInfo, ma trận QA và bằng chứng nghiệm thu; áp dụng các cổng STD-18/AI-01–AI-19 theo phạm vi.
- **STD-17:** tự chọn baseline, tăng version phần mềm, quản lý ZIP/GitHub và ghi nhận nghiệm thu OK.
- **STD-19:** dùng Graphifyy thực tế để lập sơ đồ nguồn và đối chiếu tác động trước/sau; dùng chung evidence AI-14/15/17/18.

**Hiệu lực:** từ bản bộ quy ước **V1.13**. Chỉ bổ sung quy tắc làm việc với AI; không tự thay đổi code hoặc tăng version của add-in CAD.
