# DCAD-STD-22 — Quản lý Gate đa nền tảng (Tạm thời)

**Mã quy ước:** 22  
**Phiên bản:** 1.1  
**Ngày ghi nhận:** 02/12/2026  
**Trạng thái:** Đặc tả tạm thời đã thống nhất trong trao đổi về Tab 1, Tab 2 và Tab 3 của TidiDcad; chưa triển khai mã nguồn theo đặc tả này, chưa nghiệm thu.  
**Quy ước liên quan:** STD-03, 04, 16, 17, 18, 20. STD-22 tạm thời không tự thay thế hợp đồng kỹ thuật đã duyệt của STD-20.

## 1. Phạm vi và kiến trúc

- Giữ 5 tab hiện hành và thứ tự: (1) Quản lý công cụ, (2) Quản lý khách hàng, (3) Quản lý Gate, (4) Ký duyệt công cụ, (5) Quản lý phát hành.
- Tab 3 đổi tên từ “Quản lý tài khoản và khóa phát hành” thành “Quản lý Gate”. Chuyển chức năng “Xuất bộ tích hợp” từ Tab 1 sang Tab 3, không duy trì hai vị trí xuất. Tab 1 vẫn quản lý ToolId, công cụ và Feature.
- Một bộ mã nguồn Gate độc lập, một DLL `DcadLicenseGate.dll` dùng chung cho các nền tảng tương thích; không liên kết CAD API trong Gate. Không nhân bản mã nguồn theo từng hãng hoặc năm CAD, không nhúng cứng danh sách nền tảng.
- Một nguồn danh mục/hồ sơ nền tảng thống nhất cho toàn ứng dụng. Một danh sách chọn nền tảng tại Tab 3 điều khiển mọi thao tác thuộc phạm vi nền tảng; Tab 4 và 5 đọc cùng danh mục.
- Một danh tính quản trị gốc chung; mỗi nền tảng có một danh tính ký Gate và một danh tính ký Add-in độc lập. Quyền truy cập quản trị và khóa mật mã gốc cần được phân biệt; giữ quyền quản trị hiện hành khi migration, không cho khóa Gate 2022 trở thành khóa có quyền ký thay mọi nền tảng.
- Bảo toàn Licensecc, dữ liệu khách hàng/máy/License, ToolId/Feature, cấu trúc bàn giao, chức năng ngoài phạm vi, Gate và danh tính AutoCAD 2022 hiện hành. Baseline đề xuất cho lần triển khai mới: V89; không dùng các đoạn triển khai V90/V91 chưa hoàn chỉnh làm nền mặc định.

## 2. Tab 3: đặc tả 6 nhóm, 25 nút

Danh sách chọn nền tảng và danh sách chọn công cụ là hai điều khiển lựa chọn, không tính là nút thao tác. Tất cả 25 nút phải có xử lý nghiệp vụ thật, kiểm tra điều kiện, kết quả và lỗi rõ ràng. Không tạo nút giả hoặc chỉ thông báo thành công. Bỏ nút “Ngừng sử dụng” khỏi nhóm 01 theo quyết định chủ dự án; không tự xóa dữ liệu hoặc lịch sử cũ.

### 01 — Quản lý nền tảng (3 nút)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 01.1 | Thêm nền tảng | Bắt buộc chọn thư mục SDK và file nhận diện phiên bản. Phân tích, đối chiếu, tự xác định tên CAD, phiên bản, kiến trúc, API và hồ sơ nhận diện; kiểm tra trùng/mâu thuẫn trước khi đăng ký. |
| 01.2 | Thông tin nền tảng | Hiển thị dữ liệu nhận diện, đường dẫn SDK, kiến trúc, phiên bản, thông tin khóa và trạng thái Gate của nền tảng đang chọn. |
| 01.3 | Cập nhật thư viện | Phân tích lại SDK và dữ liệu nhận diện khi cập nhật; chỉ cập nhật hồ sơ đúng nền tảng đã xác nhận, giữ nguyên danh tính khóa, không tự chuyển sang phiên bản khác. |

Danh sách nền tảng áp dụng động, không giới hạn cứng 27 target. Phạm vi ban đầu theo CSV hiện có: AutoCAD 2018–2027, GstarCAD 2020–2027, ZWCAD 2018–2026. Không coi danh mục hoặc PREFLIGHT_OK là bằng chứng tương thích. Không đưa ZWCAD 2027 vào danh sách ban đầu.

### 02 — Quản lý mã nguồn Gate (4 nút, dùng chung)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 02.1 | Mở mã nguồn Gate | Mở thư mục nguồn Gate độc lập để sửa và build. |
| 02.2 | Xuất mã nguồn Gate | Xuất ZIP nguồn đầy đủ, Build CMD, cấu hình/trust công khai và hướng dẫn build offline; không chứa private key hoặc mật khẩu. |
| 02.3 | Build Gate | Build một DLL Gate chung từ nguồn, tạo ứng viên và bằng chứng build; không tự ký hay ghi đè Gate chính thức. |
| 02.4 | Tiếp nhận Gate mới | Chọn DLL build bên ngoài, kiểm tra kiến trúc, phiên bản, API, policy và điều kiện QA; đưa vào kho chờ ký, không tự công bố. |

Phiên bản Gate độc lập với phiên bản TidiDcad. Bộ nguồn Gate phải tự build được khi có Dependencies cần thiết; không yêu cầu build lại TidiDcad hoặc có đủ SDK của mọi CAD chỉ để build Gate. Cùng basename `DcadLicenseGate.dll`, không suffix CAD.

### 03 — Quản lý tài khoản và khóa (9 nút)

| ID | Danh tính | Nút | Chức năng/tác dụng |
|---|---|---|---|
| 03.1 | Quản trị gốc — toàn hệ thống | Thiết lập | Thiết lập danh tính quản trị gốc để xác nhận nền tảng và phạm vi khóa ký được tin cậy. |
| 03.2 | Quản trị gốc | Kiểm tra | Xác thực tài khoản, mật khẩu và tính hợp lệ của khóa. |
| 03.3 | Quản trị gốc | Đổi mật khẩu | Đổi mật khẩu bảo vệ khóa, giữ nguyên danh tính. |
| 03.4 | Gate — nền tảng đang chọn | Thiết lập | Tạo danh tính ký Gate nếu chưa tồn tại; không tạo lại khóa cũ. |
| 03.5 | Gate | Kiểm tra | Xác thực tài khoản, mật khẩu và cặp khóa tương ứng. |
| 03.6 | Gate | Đổi mật khẩu | Đổi mật khẩu, giữ nguyên key/fingerprint. |
| 03.7 | Add-in — nền tảng đang chọn | Thiết lập | Tạo danh tính ký Add-in nếu chưa tồn tại. |
| 03.8 | Add-in | Kiểm tra | Xác thực tài khoản, mật khẩu và danh tính ký Add-in tương ứng. |
| 03.9 | Add-in | Đổi mật khẩu | Đổi mật khẩu, giữ nguyên key/fingerprint. |

Không dùng chung private key giữa các nền tảng hoặc vai trò. Không sinh khóa từ tên CAD, năm, SDK hoặc mật khẩu. Không ghi mật khẩu plaintext, không đưa private key vào Integration, source pack hay ZIP khách hàng.

### 04 — Ký duyệt Gate (4 nút, nền tảng đang chọn)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 04.1 | Ký Gate | Xác thực quyền quản trị và danh tính Gate của nền tảng đang chọn; lấy DLL chung đã đủ điều kiện, ký ràng buộc hồ sơ nền tảng, kiểm tra chữ ký rồi công bố giao dịch vào kho chính thức; giữ bản cũ trong lịch sử. |
| 04.2 | Kiểm tra Gate | Xác minh DLL, hash, chữ ký, hồ sơ nền tảng, danh tính và hợp đồng; không cần mật khẩu/private key. Khác với kiểm tra khóa Gate ở nhóm 03. |
| 04.3 | Mở thư mục Gate | Mở đúng kho Gate chính thức của nền tảng đã chọn, không mở root chung. |
| 04.4 | Lịch sử Gate | Hiển thị phiên bản, ngày phát hành, hash, trạng thái; khôi phục có xác minh nếu chính sách còn cho phép, không ghi đè nhầm nền tảng. |

AutoCAD 2022 cũng xuất hiện trong danh sách, quản lý như các nền tảng khác. Migration phải xác minh cặp DLL/chữ ký và khóa cũ, giữ bản gốc/snapshot an toàn, không tạo lại danh tính, không âm thầm làm mất Gate đang sử dụng.

### 05 — Xuất bộ tích hợp (1 nút)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 05.1 | Xuất bộ tích hợp | Chọn công cụ/Feature từ danh mục Tab 1 và nền tảng hiện hành; lấy đúng trust và hợp đồng, ký và xác minh ZIP tích hợp bằng danh tính Gate tương ứng. |

Giữ 6 file: `ToolInfo.json`, `GateReleaseTrust.h`, `DcadLicenseGate.h`, `DcadGateClient.h`, `DcadGateClient.cpp`, `Integration.txt`. Không chứa private key, không yêu cầu sửa tay từng file, không xuất hồ sơ sai nền tảng. Hợp đồng mới phải được xác minh trước khi phát hành. Chuyển nút này khỏi Tab 1.

### 06 — Sao lưu và khôi phục (4 nút, toàn hệ thống)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 06.1 | Sao lưu Gate | Tạo một file chứa dữ liệu xác thực quản trị gốc, toàn bộ danh tính Gate, public trust và hồ sơ nền tảng; private key được mã hóa. |
| 06.2 | Khôi phục Gate | Xác thực gói, khôi phục đúng khóa/fingerprint và hồ sơ, kiểm tra xung đột; không sinh lại khóa hoặc ghi đè danh tính khác. |
| 06.3 | Sao lưu khóa Add-in | Tạo một file chứa toàn bộ danh tính Add-in của các nền tảng, bảo vệ private key bằng mã hóa. |
| 06.4 | Khôi phục khóa Add-in | Xác thực và khôi phục đúng danh tính Add-in. |

Hai gói sao lưu độc lập; không gộp khóa Licensecc hoặc dữ liệu khách hàng. Không lưu mật khẩu dạng đọc được. Phải xử lý lỗi và khôi phục giao dịch an toàn. Gói sao lưu không mặc nhiên có khả năng khôi phục mật khẩu đã quên.

**Tổng:** 3 + 4 + 9 + 4 + 1 + 4 = 25 nút. Hai danh sách lựa chọn: nền tảng và công cụ.

## 3. Đăng ký nền tảng động và cơ chế tin cậy

Hai đầu vào bắt buộc: thư mục SDK/Reference và file nhận diện phiên bản đáng tin cậy. Hệ thống tự đọc tên sản phẩm, phiên bản, kiến trúc, thông tin SDK, dấu hiệu runtime; các kết quả nhận diện kỹ thuật chỉ đọc, không cho nhập tên/năm thay dữ liệu thiếu. Tên thư mục hoặc launcher không phải căn cứ bảo mật. Có thể phân tích PE/COFF, import library, version metadata, module runtime và thông tin nhà sản xuất. Nếu dữ liệu thiếu, mâu thuẫn, trùng hoặc không đủ để phân biệt phiên bản, từ chối đăng ký/ký, yêu cầu dữ liệu chính thức bổ sung. CSV chỉ là nguồn vị trí thư viện, không chứng minh danh tính hoặc tương thích.

Thiết kế đề xuất cần kiểm chứng: Gate và Client chứa public trust quản trị gốc; hồ sơ nền tảng được quản trị gốc ký, ràng buộc PlatformId, điều kiện nhận diện host, public key Gate/Add-in, phiên bản hợp đồng. Khóa Gate của nền tảng ký dữ liệu phát hành chứa hash DLL và hồ sơ đã xác nhận. Gate/Client kiểm tra đúng chuỗi tin cậy và host thực tế; không tin PlatformId tự khai hoặc tên EXE đơn thuần. Giữ RSA-PSS/SHA-256 và Authenticode hiện hành trong phạm vi thích hợp; không tự thiết kế thuật toán mật mã. Cơ chế format .release, thu hồi, chống rollback offline, nhận diện runtime, đổi trust gốc và tương thích Add-in cũ chưa chốt kỹ thuật/kiểm thử. Không tuyên bố hỗ trợ mọi CAD tương lai vô điều kiện.

## 4. Luồng sử dụng

**Thêm nền tảng:** chọn SDK + file nhận diện → phân tích/đối chiếu → đăng ký → thiết lập danh tính Gate/Add-in và xác nhận trust quản trị → dùng DLL chung → ký, kiểm tra Gate → xuất Integration → build/kiểm thử Add-in → ký tại Tab 4 → phát hành tại Tab 5 khi đủ điều kiện. Các bước quản trị, kiểm thử và duyệt được thực hiện trước khi mở phát hành; không tự động coi đăng ký là nghiệm thu.

**Nâng cấp Gate:** mở/xuất nguồn → sửa và tăng phiên bản Gate → Build một DLL → tiếp nhận ứng viên → QA tương thích → ký cho nền tảng cần nâng cấp → lưu bản cũ vào lịch sử → công bố. Không đổi khóa hoặc build lại ứng dụng quản lý nếu hợp đồng vẫn tương thích. Nếu thay đổi ABI, policy, trust hoặc cấu trúc dữ liệu thì đánh giá phạm vi migration và tích hợp lại trước.

**Phân công các tab:** Tab 1 giữ công cụ/Feature; Tab 2 giữ khách hàng/máy/quyền; Tab 3 quản lý Gate/nền tảng/khóa và xuất bộ tích hợp; Tab 4 ký thành phẩm Add-in; Tab 5 cấp License và xuất ZIP đúng máy/nền tảng. Không có cơ chế fallback dùng khóa hoặc Gate của nền tảng khác.

## 5. Tiêu chí triển khai và nghiệm thu (STD-18)

- AI-01–AI-19 áp dụng, đặc biệt AI-14 khảo sát luồng thực tế, AI-15 review riêng, AI-16 ma trận ca đúng/sai/biên/gián đoạn/hồi quy, AI-17 test lại nguồn cuối, AI-18 cổng bàn giao, AI-19 mục tiêu có kiểm chứng.
- Kiểm thử bộ nhận diện SDK trước khi sửa toàn bộ hệ thống; thử đủ 27 target ban đầu với nguồn nhận diện thật, SDK sai phiên bản, thiếu dữ liệu, trùng dữ liệu, launcher khác nhau; thêm một target tương thích ngoài danh sách mà không sửa code/build lại Gate.
- Kiểm thử cả 25 nút có xử lý thực tế, đúng lựa chọn nền tảng, lỗi/cancel rõ ràng; Tab 4/5 đồng bộ danh mục; không còn nút xuất Integration tại Tab 1.
- Kiểm thử danh tính sai nền tảng/sai vai trò, metadata/chữ ký bị sửa, DLL sai hash, restore nhầm, gián đoạn công bố, backup/restore đúng fingerprint, migration Gate 2022 không mất dữ liệu/khóa/lịch sử.
- Build Gate độc lập, không cần CAD API; kiểm chứng cùng DLL cho nhiều nền tảng; kiểm thử Build/Load/Runtime riêng từng host, không đánh đồng kiểm tra nguồn với Windows/CAD PASS.
- Giữ cấu trúc V89 và chức năng ngoài phạm vi; rà diff từng file, không tự ý chặn Setup/Build đang hoạt động hoặc bỏ hồ sơ cũ. Đặt tên đúng STD-03/04/17. Các xung đột STD-03/04/16/20 về phạm vi đa nền tảng/hợp đồng phải xử lý rõ trước khi phát hành; không dùng STD-22 tạm thời để tự tuyên bố nghiệm thu.

**Ghi nhận:** tài liệu này lưu thiết kế đã thống nhất ngày 02/12/2026. Chưa phải xác nhận 25 nút đã chạy, chưa có Gate DLL chung được nghiệm thu, chưa sửa mã nguồn hoặc cập nhật các quy ước chính thức khác trong lần ghi nhận này.

## 6. Tab 1 — Quản lý công cụ (đã thống nhất 02/12/2026)

Giữ nguyên chức năng và dữ liệu hiện hành, không thiết kế lại Tab 1 ngoài phạm vi chuyển chức năng sang Tab 3. Không tạo ToolId/Feature riêng theo nền tảng. Các tab đọc chung danh mục công cụ.

| Điều khiển | Chức năng giữ nguyên |
|---|---|
| Đăng ký | Đăng ký công cụ và cấp ToolId theo cơ chế hiện hành. |
| Đang quản lý / Đã xóa | Xem danh sách đang hoạt động và lịch sử xóa. |
| Quản lý tính năng | Quản lý Feature thuộc công cụ được chọn. |
| Sửa ghi chú | Cập nhật ghi chú, không đổi danh tính công cụ. |
| Xóa đăng ký | Xử lý xóa theo cơ chế hiện hành và bảo lưu lịch sử. |
| Xem chi tiết | Xem hồ sơ/lịch sử tương ứng. |
| Đăng ký tính năng | Cấp Feature ID theo ToolId và cơ chế hiện hành. |
| Xóa tính năng | Xóa mềm, giữ lịch sử. |
| Đang sử dụng / Đã xóa (Feature) | Chuyển danh sách tính năng. |
| Xóa hoàn toàn | Giữ chức năng hiện hành theo quyết định chủ dự án, không nới lỏng xác nhận/cảnh báo. |

Chuyển “Nền tảng và phiên bản” và “Xuất bộ tích hợp” sang Tab 3; không còn hai vị trí quản lý/xuất trùng. Giữ database, ID, Feature và lịch sử. Rủi ro còn tồn tại: tái sử dụng Feature ID sau xóa hoàn toàn có thể trùng quyền License offline đã phát hành; phải đánh giá và báo cáo trước nghiệm thu, không tự ý bỏ nút hoặc thay chính sách cấp mã.

## 7. Tab 2 — Quản lý khách hàng (đã thống nhất 02/12/2026)

### 7.1. Chức năng và phạm vi

Giữ 13 chức năng chính của Tab 2, điều chỉnh luồng thêm/sửa cho tự nhiên; không thêm nghiệp vụ cấp phép mới. Thay thao tác “Lưu hồ sơ” tại màn hình chính bằng “Sửa KH” mở hộp thoại có Lưu/Hủy; “Lưu tên máy” thành “Sửa tên máy” có xác nhận. Giữ cấu trúc dữ liệu, ID, mã nhận diện máy, file .dreq, Licensecc, lịch sử, quyền và dữ liệu khách hàng.

| Nút chính | Chức năng |
|---|---|
| Thêm KH | Mở hộp thoại độc lập, nhập tên và ghi chú/liên hệ; cấp ID khi lưu thành công. |
| Sửa KH | Chọn đúng khách hàng, mở hộp thoại sửa; cố định ID trong suốt phiên sửa. |
| Ngừng sử dụng KH | Chặn cấp phép/xuất mới theo chính sách hiện hành; giữ lịch sử và cơ chế khôi phục. |
| Thêm máy (.dreq) | Đăng ký máy cho đúng khách hàng đã chọn, chưa cấp License. |
| Sửa tên máy | Sửa tên hiển thị của máy, không đổi mã nhận diện. |
| Ngừng sử dụng máy | Chặn cấp phép/xuất mới cho máy, giữ lịch sử. |
| Đăng ký lại máy | Cập nhật nhận diện theo quy trình hiện hành, giữ ID và lịch sử; cần cấp License mới khi nhận diện thay đổi. |
| Làm mới | Nạp dữ liệu, giữ bộ lọc và lựa chọn hợp lệ. |
| Chuẩn bị cấp phép | Chuyển sang Tab 5, chọn đúng khách hàng/máy khi người dùng yêu cầu; bảo vệ dữ liệu đang soạn. |
| Xuất dữ liệu DCAD | Chọn nền tảng và máy; dùng đúng Gate, Add-in, Runtime và License theo quyền; giữ nguyên tắc mỗi máy một ZIP. |
| Lịch sử ZIP | Xem lịch sử xuất, nền tảng, hash, trạng thái và đường dẫn. |
| Lịch sử sửa đổi | Xem lịch sử hồ sơ khách hàng/máy. |
| Quản lý / Lịch sử | Menu quản lý bổ sung, không lặp hai mục lịch sử đã có nút riêng. |

Menu còn 6 mục: Nguồn Runtime chuẩn; Xóa khách hàng chưa phát hành; Xóa máy chưa phát hành; Hiển thị tất cả; Đang sử dụng; Ngừng sử dụng. Giữ điều kiện xóa và dấu vết hiện hành. Ngừng sử dụng không đồng nghĩa thu hồi ngay License offline đã cấp.

### 7.2. Luồng thao tác bình thường

- Thêm KH → hộp thoại riêng (Tên khách hàng bắt buộc, Ghi chú/Liên hệ tùy chọn, mã tự cấp khi lưu, Lưu/Hủy). Bấm Lưu kiểm tra tên, trùng lặp, điều kiện lưu; ghi dữ liệu và tạo thư mục nhất quán; đóng hộp thoại, tự chọn đúng khách hàng mới để thêm máy. Hủy/ESC không ghi dữ liệu hoặc tiêu thụ ID. Lỗi lưu phải báo rõ nguyên nhân và giữ nội dung nhập.
- Sửa KH → chọn khách hàng → Sửa → hộp thoại nạp dữ liệu đúng ID → Lưu/Hủy. Không dùng biến trạng thái thêm/sửa có thể đổi ngoài ý muốn khi click bảng; không để thao tác chọn dòng ghi hoặc mất dữ liệu.
- Chọn khách hàng chỉ hiển thị hồ sơ và danh sách máy tương ứng; chọn máy chỉ cập nhật thông tin/lịch sử liên quan. Tách thao tác chọn khỏi cấp phép, kiểm tra License hoặc chạy verifier tốn thời gian; chỉ đồng bộ sang Tab 5 khi người dùng chủ động chuẩn bị cấp phép.
- Tìm kiếm/lọc không làm mất lựa chọn còn hợp lệ, nội dung đang nhập hoặc dựng lại bảng không cần thiết. Làm mới giữ bộ lọc và ID được chọn nếu còn hợp lệ. Không treo UI khi truy vấn dài.
- Thêm/sửa máy phải gắn đúng CustomerId/MachineId; hủy không ghi dữ liệu. Trạng thái nút theo lựa chọn hợp lệ, không cho thao tác vào hồ sơ khác.
- Bảo đảm tính nhất quán database/thư mục bằng cơ chế transaction kết hợp xử lý bù/phục hồi phù hợp; lỗi giữa chừng không tạo hồ sơ dở dang. Không thay schema hoặc đường dẫn ngoài phạm vi nếu chưa có chứng cứ và phương án migration.

### 7.3. Đồng bộ nền tảng

Đọc danh mục và hồ sơ nền tảng chung từ Tab 3. Nguồn Runtime và kho Gate/Add-in phải đúng nền tảng; không mặc định AutoCAD 2022, không hardcode chỉ .arx hoặc fallback sang kho khác. Lịch sử ZIP ghi nền tảng, đọc được dữ liệu cũ; giữ ID/License và lịch sử. Không tự ý đổi phạm vi Licensecc. Tab 2 vẫn giữ Xuất dữ liệu DCAD; tránh hai implementation khác nhau với Tab 5 bằng dịch vụ đóng gói dùng chung phù hợp.

### 7.4. QA thao tác thực tế

Kiểm thử UI Windows bằng thao tác người dùng (click, bàn phím, focus, ESC, chuyển tab), không chỉ gửi WM_COMMAND/SetWindowTextW. Thêm liên tiếp 10 KH; thêm/hủy; trùng tên; sửa/hủy; chọn liên tục KH/máy; tìm kiếm/làm mới; lưu thất bại và phục hồi; thêm máy ngay sau tạo KH; chuyển Tab 2/5 không mất dữ liệu đang soạn; xuất ZIP đúng nền tảng. Đối chiếu dữ liệu trước/sau, kiểm tra không đổi ID, không tạo hồ sơ thừa, không mất lịch sử, không nhầm khách hàng. Thực hiện đầy đủ STD-18; không tuyên bố PASS khi chưa có kết quả runtime.

**Ghi nhận V1.1:** bổ sung quyết định giữ Tab 1 và chỉnh luồng Tab 2; giữ nguyên đặc tả Tab 3 (25 nút). Đây là yêu cầu triển khai, không phải kết quả sửa code hoặc nghiệm thu. Tab 4 và Tab 5 chưa chốt trong lần cập nhật này.
