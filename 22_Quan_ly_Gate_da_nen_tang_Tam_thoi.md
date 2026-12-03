# DCAD-STD-22 — Đồng bộ toàn hệ thống TidiDcad và Gate đa nền tảng (Tạm thời)

**Phiên bản:** 1.3
**Baseline triển khai lần điều chỉnh này:** TidiDcad-System V97; giữ tiến độ hợp lệ của V94–V97.
**Phiên bản tiếp theo:** V98 nếu không có phiên bản đã lưu cao hơn, theo STD-17.
**Trạng thái:** Kế hoạch V1.2 được điều chỉnh phạm vi quản lý nền tảng theo yêu cầu ngày 03/12/2026. Không phải kết quả nghiệm thu.
**Phạm vi:** 5 tab, các phụ thuộc trực tiếp và 12 vấn đề LK01–LK12 trong rà soát V94. STD-18 và STD-19 hiện hành áp dụng từng bước. STD-22 không tự thay thế hợp đồng STD-20 đã nghiệm thu.

## 1. Chuẩn hóa dữ liệu và liên kết

| Dữ liệu gốc | Nơi quản lý | Nơi sử dụng |
|---|---|---|
| ToolId, Feature | Tab 1 | Tab 2, 3, 4, 5, Gate |
| CustomerId, MachineId | Tab 2 | Tab 5 và xuất ZIP |
| PlatformId | Tab 3 | Tab 2, 4, 5 |
| Danh tính ký, Gate chính thức | Tab 3 | Integration, Gate, Tab 2, 4, 5 |
| Add-in chính thức | Tab 4 | Tab 2, 5 |
| License | Tab 5 | Tab 2, Gate |
| Lịch sử phát hành | Tab 2, 5 | Quản lý/tra cứu |

Một nơi chịu trách nhiệm thay đổi mỗi dữ liệu; các nơi khác tham chiếu bằng ID ổn định. Không tạo database mới khi database hiện hành đủ. Đổi tên KH/máy/ghi chú/tên hiển thị nền tảng không đổi ID, khóa hoặc lịch sử. Lưu danh sách Feature thực tế tại thời điểm ký theo từng phiên bản Add-in, không dùng danh mục hiện hành thay thế metadata đã ký. Phân biệt quyền cấp mới (Feature đang hoạt động) và kiểm tra tính toàn vẹn của bản ký cũ. Không tự đổi chính sách xóa hoàn toàn Feature; báo nguy cơ tái sử dụng ID (LK08, LK09).

## 2. Hoàn thiện nền tảng và Gate dùng chung (LK01–06, LK10–12)

### 2.1. Hồ sơ nền tảng

Nền tảng là phạm vi danh tính ký Gate/Add-in và kho phát hành; không phải trình quản lý SDK CAD. Đăng ký thủ công mã/tên hiển thị, phiên bản, kiến trúc x64 và định dạng Add-in. Mã nền tảng, phiên bản, kiến trúc và định dạng là danh tính ổn định; sửa tên hiển thị không đổi ID, khóa, kho hoặc lịch sử. Kiểm tra trùng và dữ liệu không hợp lệ. Không yêu cầu SDK hay file nhận diện khi đăng ký/sửa hồ sơ; giữ dữ liệu SDK lịch sử nếu có, không sử dụng làm điều kiện ký. Danh mục động; 27 hồ sơ ban đầu giữ nguyên, không ZWCAD 2027. Nhập tay không xác nhận tương thích hoặc quyền ký. Hợp đồng nhận diện Host thực tế, hồ sơ ký bởi root, khóa riêng từng nền tảng và kiểm thử Gate/Client là các cổng độc lập trước ký/phát hành. SDK chỉ dùng tại quá trình build Add-in, không dùng để build/ký Gate hoặc xuất Integration. Không dùng tên thư mục, launcher hoặc PlatformId tự khai làm bằng chứng Host.

### 2.2. Gate chung và chuỗi tin cậy

Một nguồn Gate độc lập, một DLL `DcadLicenseGate.dll` chung cho nền tảng tương thích, không liên kết CAD API, không hardcode danh sách CAD. Một quyền quản trị chung (giữ quyền hiện tại), một danh tính mật mã gốc độc lập với khóa Gate 2022, danh tính Gate/Add-in riêng từng nền tảng. Root public trust trong Gate/Client, hồ sơ được root ký ràng buộc PlatformId, nhận diện host, public keys Gate/Add-in, hợp đồng; release được khóa Gate riêng ký ràng buộc DLL hash và hồ sơ. Kiểm tra host thực tế và chuỗi trust; không tin metadata tự khai. Giữ thuật toán RSA-PSS/SHA-256, Authenticode, Licensecc, MachinePolicy 3 và API nếu tương thích. Cần đặc tả/kiểm thử format .release, canonical encoding, thu hồi/rollback offline, migration trust và tương thích Add-in cũ; không tự bỏ kiểm tra hoặc giả định tương thích. Cùng DLL, hồ sơ/chữ ký riêng. Thêm nền tảng tương thích không cần build lại Gate.

### 2.3. Đồng bộ đường dẫn

Lấy kho Gate, Unsigned, Signed, SignedHistory, Runtime theo hồ sơ nền tảng, không fallback sang 2022. Cấu trúc Platforms/<PlatformId>/... là minh họa logic; giữ đường dẫn V94 hiện hành khi khả thi, migration phải backup, xác minh, không ghi đè khóa hoặc bản chính thức 2022. Không tự đổi schema hay cấu trúc ngoài yêu cầu. Build Gate độc lập offline, không cần SDK CAD để build Gate.

## 3. Hoàn thiện Tab 1, 3, 4 — phát triển và ký công cụ

### 3.1. Tab 1 — Quản lý công cụ (đã thống nhất 02/12/2026)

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


### 3.2. Tab 3: đặc tả 6 nhóm, 25 nút

Danh sách chọn nền tảng và danh sách chọn công cụ là hai điều khiển lựa chọn, không tính là nút thao tác. Tất cả 25 nút phải có xử lý nghiệp vụ thật, kiểm tra điều kiện, kết quả và lỗi rõ ràng. Không tạo nút giả hoặc chỉ thông báo thành công. Bỏ nút “Ngừng sử dụng” khỏi nhóm 01 theo quyết định chủ dự án; không tự xóa dữ liệu hoặc lịch sử cũ.

#### 01 — Quản lý nền tảng (3 nút)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 01.1 | Thêm nền tảng | Nhập mã/tên nền tảng, phiên bản, kiến trúc và định dạng Add-in; kiểm tra trùng và hợp lệ; không yêu cầu SDK. |
| 01.2 | Thông tin nền tảng | Hiển thị định danh, định dạng, kiến trúc, phiên bản, thông tin khóa và trạng thái Gate/Client thực tế; phân biệt đã đăng ký và được phép ký. |
| 01.3 | Sửa thông tin nền tảng | Sửa tên hiển thị, giữ nguyên danh tính và khóa; nếu đổi phiên bản, đăng ký hồ sơ riêng. Không chọn/cập nhật SDK. |

Danh sách nền tảng áp dụng động, không giới hạn cứng 27 target. Phạm vi ban đầu theo CSV hiện có: AutoCAD 2018–2027, GstarCAD 2020–2027, ZWCAD 2018–2026. Không coi danh mục hoặc PREFLIGHT_OK là bằng chứng tương thích. Không đưa ZWCAD 2027 vào danh sách ban đầu.

#### 02 — Quản lý mã nguồn Gate (4 nút, dùng chung)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 02.1 | Mở mã nguồn Gate | Mở thư mục nguồn Gate độc lập để sửa và build. |
| 02.2 | Xuất mã nguồn Gate | Xuất ZIP nguồn đầy đủ, Build CMD, cấu hình/trust công khai và hướng dẫn build offline; không chứa private key hoặc mật khẩu. |
| 02.3 | Build Gate | Build một DLL Gate chung từ nguồn, tạo ứng viên và bằng chứng build; không tự ký hay ghi đè Gate chính thức. |
| 02.4 | Tiếp nhận Gate mới | Chọn DLL build bên ngoài, kiểm tra kiến trúc, phiên bản, API, policy và điều kiện QA; đưa vào kho chờ ký, không tự công bố. |

Phiên bản Gate độc lập với phiên bản TidiDcad. Bộ nguồn Gate phải tự build được khi có Dependencies cần thiết; không yêu cầu build lại TidiDcad hoặc có đủ SDK của mọi CAD chỉ để build Gate. Cùng basename `DcadLicenseGate.dll`, không suffix CAD.

#### 03 — Quản lý tài khoản và khóa (9 nút)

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

#### 04 — Ký duyệt Gate (4 nút, nền tảng đang chọn)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 04.1 | Ký Gate | Xác thực quyền quản trị và danh tính Gate của nền tảng đang chọn; lấy DLL chung đã đủ điều kiện, ký ràng buộc hồ sơ nền tảng, kiểm tra chữ ký rồi công bố giao dịch vào kho chính thức; giữ bản cũ trong lịch sử. |
| 04.2 | Kiểm tra Gate | Xác minh DLL, hash, chữ ký, hồ sơ nền tảng, danh tính và hợp đồng; không cần mật khẩu/private key. Khác với kiểm tra khóa Gate ở nhóm 03. |
| 04.3 | Mở thư mục Gate | Mở đúng kho Gate chính thức của nền tảng đã chọn, không mở root chung. |
| 04.4 | Lịch sử Gate | Hiển thị phiên bản, ngày phát hành, hash, trạng thái; khôi phục có xác minh nếu chính sách còn cho phép, không ghi đè nhầm nền tảng. |

AutoCAD 2022 cũng xuất hiện trong danh sách, quản lý như các nền tảng khác. Migration phải xác minh cặp DLL/chữ ký và khóa cũ, giữ bản gốc/snapshot an toàn, không tạo lại danh tính, không âm thầm làm mất Gate đang sử dụng.

#### 05 — Xuất bộ tích hợp (1 nút)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 05.1 | Xuất bộ tích hợp | Chọn công cụ/Feature từ danh mục Tab 1 và nền tảng hiện hành; lấy đúng trust và hợp đồng, ký và xác minh ZIP tích hợp bằng danh tính Gate tương ứng. |

Xuất Integration theo đường dẫn cố định tương đối từ TidiDcad `Platforms/<PlatformId>/Integration/<ToolId>/`, theo quy tắc V97; xác nhận nếu thay thế, chỉ công bố sau xác minh, tự mở thư mục khi thành công. Không cung cấp đường dẫn SDK do TidiDcad quản lý; trường ReferenceRoot cũ nếu còn để tương thích phải rỗng. Giữ 6 file: `ToolInfo.json`, `GateReleaseTrust.h`, `DcadLicenseGate.h`, `DcadGateClient.h`, `DcadGateClient.cpp`, `Integration.txt`. Không chứa private key, không yêu cầu sửa tay từng file, không xuất hồ sơ sai nền tảng. Hợp đồng mới phải được xác minh trước khi phát hành. Chuyển nút này khỏi Tab 1.

#### 06 — Sao lưu và khôi phục (4 nút, toàn hệ thống)

| ID | Nút | Chức năng/tác dụng |
|---|---|---|
| 06.1 | Sao lưu Gate | Tạo một file chứa dữ liệu xác thực quản trị gốc, toàn bộ danh tính Gate, public trust và hồ sơ nền tảng; private key được mã hóa. |
| 06.2 | Khôi phục Gate | Xác thực gói, khôi phục đúng khóa/fingerprint và hồ sơ, kiểm tra xung đột; không sinh lại khóa hoặc ghi đè danh tính khác. |
| 06.3 | Sao lưu khóa Add-in | Tạo một file chứa toàn bộ danh tính Add-in của các nền tảng, bảo vệ private key bằng mã hóa. |
| 06.4 | Khôi phục khóa Add-in | Xác thực và khôi phục đúng danh tính Add-in. |

Hai gói sao lưu độc lập; không gộp khóa Licensecc hoặc dữ liệu khách hàng. Không lưu mật khẩu dạng đọc được. Phải xử lý lỗi và khôi phục giao dịch an toàn. Gói sao lưu không mặc nhiên có khả năng khôi phục mật khẩu đã quên.

**Tổng:** 3 + 4 + 9 + 4 + 1 + 4 = 25 nút. Hai danh sách lựa chọn: nền tảng và công cụ.



### 3.3. Tab 4 — Ký duyệt công cụ

Chọn nền tảng từ Tab 3, công cụ từ Tab 1. Quản lý khóa tập trung tại Tab 3, không nhân đôi. 8 nút chính: Mở kho chưa ký, Mở kho đã ký, Chọn tất cả hợp lệ, Bỏ chọn tất cả, Ký hàng loạt, Kiểm tra đã ký, Phiên bản, Làm mới. Giữ menu nghiệp vụ ngừng/khôi phục phát hành và xóa nguồn chưa ký; không tự bỏ chức năng. Kiểm tra định dạng, kiến trúc, bằng chứng tương thích, ToolId/Feature và trust đúng nền tảng trước khi ký. Hộp thoại trùng theo lô: thay thế tất cả/lưu lịch sử, bỏ qua tất cả, chọn từng công cụ, hủy. Xác thực tài khoản đúng nền tảng, không nhập lại cho mỗi file trong cùng lô được duyệt. Kiểm tra từng thành phẩm sau ký, công bố giao dịch an toàn, log riêng từng lô và công cụ. Phiên bản: kiểm tra chữ ký, đặt làm hiện hành nếu hợp lệ, mở thư mục, xem chi tiết; giữ lịch sử và snapshot Feature đã ký, số V chỉ khi có metadata đáng tin. Không ghi đè bản tốt khi lỗi.

**Luồng:** đăng ký Tool/Feature → chọn nền tảng → xuất Integration đúng sáu file → build/QA Add-in đúng SDK → ký và xác minh → công bố kho chính thức. Không dùng khóa hoặc kho nền tảng khác.

## 4. Hoàn thiện Tab 2, 5 — khách hàng và phát hành (LK06–09)

### 4.1. Tab 2 — Quản lý khách hàng (đã thống nhất 02/12/2026)

#### 4.1.1. Chức năng và phạm vi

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

#### 4.1.2. Luồng thao tác bình thường

- Thêm KH → hộp thoại riêng (Tên khách hàng bắt buộc, Ghi chú/Liên hệ tùy chọn, mã tự cấp khi lưu, Lưu/Hủy). Bấm Lưu kiểm tra tên, trùng lặp, điều kiện lưu; ghi dữ liệu và tạo thư mục nhất quán; đóng hộp thoại, tự chọn đúng khách hàng mới để thêm máy. Hủy/ESC không ghi dữ liệu hoặc tiêu thụ ID. Lỗi lưu phải báo rõ nguyên nhân và giữ nội dung nhập.
- Sửa KH → chọn khách hàng → Sửa → hộp thoại nạp dữ liệu đúng ID → Lưu/Hủy. Không dùng biến trạng thái thêm/sửa có thể đổi ngoài ý muốn khi click bảng; không để thao tác chọn dòng ghi hoặc mất dữ liệu.
- Chọn khách hàng chỉ hiển thị hồ sơ và danh sách máy tương ứng; chọn máy chỉ cập nhật thông tin/lịch sử liên quan. Tách thao tác chọn khỏi cấp phép, kiểm tra License hoặc chạy verifier tốn thời gian; chỉ đồng bộ sang Tab 5 khi người dùng chủ động chuẩn bị cấp phép.
- Tìm kiếm/lọc không làm mất lựa chọn còn hợp lệ, nội dung đang nhập hoặc dựng lại bảng không cần thiết. Làm mới giữ bộ lọc và ID được chọn nếu còn hợp lệ. Không treo UI khi truy vấn dài.
- Thêm/sửa máy phải gắn đúng CustomerId/MachineId; hủy không ghi dữ liệu. Trạng thái nút theo lựa chọn hợp lệ, không cho thao tác vào hồ sơ khác.
- Bảo đảm tính nhất quán database/thư mục bằng cơ chế transaction kết hợp xử lý bù/phục hồi phù hợp; lỗi giữa chừng không tạo hồ sơ dở dang. Không thay schema hoặc đường dẫn ngoài phạm vi nếu chưa có chứng cứ và phương án migration.

#### 4.1.3. Đồng bộ nền tảng

Đọc danh mục và hồ sơ nền tảng chung từ Tab 3. Nguồn Runtime và kho Gate/Add-in phải đúng nền tảng; không mặc định AutoCAD 2022, không hardcode chỉ .arx hoặc fallback sang kho khác. Lịch sử ZIP ghi nền tảng, đọc được dữ liệu cũ; giữ ID/License và lịch sử. Không tự ý đổi phạm vi Licensecc. Tab 2 vẫn giữ Xuất dữ liệu DCAD; tránh hai implementation khác nhau với Tab 5 bằng dịch vụ đóng gói dùng chung phù hợp.

#### 4.1.4. QA thao tác thực tế

Kiểm thử UI Windows bằng thao tác người dùng (click, bàn phím, focus, ESC, chuyển tab), không chỉ gửi WM_COMMAND/SetWindowTextW. Thêm liên tiếp 10 KH; thêm/hủy; trùng tên; sửa/hủy; chọn liên tục KH/máy; tìm kiếm/làm mới; lưu thất bại và phục hồi; thêm máy ngay sau tạo KH; chuyển Tab 2/5 không mất dữ liệu đang soạn; xuất ZIP đúng nền tảng. Đối chiếu dữ liệu trước/sau, kiểm tra không đổi ID, không tạo hồ sơ thừa, không mất lịch sử, không nhầm khách hàng. Thực hiện đầy đủ STD-18; không tuyên bố PASS khi chưa có kết quả runtime.



### 4.2. Tab 5 — Quản lý phát hành

Giữ cơ chế Licensecc, MachinePolicy 3, quyền Feature và thời hạn; không ràng buộc License mới theo nền tảng. Một máy có thể dùng cùng quyền trên các CAD tương thích, nhưng mỗi bộ phát hành phải đúng Gate/Add-in/Runtime đã xác minh của nền tảng. PlatformId là ngữ cảnh phát hành và lịch sử ZIP, không tự thay đổi nội dung License đã ký hay chính sách cấp phép. Cấp lại theo máy đúng, bảo vệ bản nháp khi chuyển tab. Đọc cùng danh mục Tool/Feature, KH/máy, nền tảng, kho chính thức. Giữ chức năng xuất ZIP tại Tab 2; dùng chung logic đóng gói, không hai implementation mâu thuẫn. Kiểm tra chữ ký, quyền, mã máy, thời hạn, hợp đồng, hash và phụ thuộc; không xuất khi thiếu hoặc không khớp. Lưu máy, License hash, nền tảng, hash Gate/Add-in/Runtime, lịch sử ZIP; đọc được lịch sử cũ, không gán bừa nền tảng chưa biết.

## 5. QA liên kết toàn hệ thống

| Ca | Expected |
|---|---|
| Thêm/đổi tên KH, máy; hủy/gián đoạn | Tab 5 đúng ID; không mất lịch sử, License; không hồ sơ dở |
| Đăng ký lại máy | Cấp phép đúng nhận diện mới |
| Thêm Tool/Feature | Tab 3/4/5 cập nhật; không phá chữ ký bản cũ |
| Thêm/đổi nền tảng | Đăng ký không SDK; đồng bộ danh tính, khóa, kho; từ chối thiếu/sai, trùng; xác minh Host độc lập |
| Ký sai nền tảng, sai vai trò, DLL/metadata sửa | Từ chối |
| Đổi mật khẩu, backup/restore | Giữ fingerprint; khôi phục giao dịch, không ghi đè nhầm |
| Cập nhật Gate | Một DLL chung, bảo toàn bản cũ, Add-in tương thích |
| Ký Add-in mới/đặt bản cũ hiện hành | Lịch sử, chữ ký, Feature snapshot đúng |
| Xuất ZIP sai nền tảng/thiếu runtime | Từ chối, không xuất dở |
| Gián đoạn công bố | Không mất bản chính thức |
| UI | Đủ 25 nút Tab 3 và mọi nút liên quan ở các tab; click/focus/ESC thực tế; không nút giả |
| 27 nền tảng và target mới | Đăng ký không SDK; Build Gate độc lập; Build Add-in/Load/Runtime riêng; target tương thích mới không sửa code Gate |

Lập expected/actual/status/evidence/host cho từng ca; cả đúng, sai, biên, gián đoạn và hồi quy. Phân biệt PASS/FAIL/NotVerified/N/A. Không lấy test portable thay cho Windows/CAD. Rà LK01–LK12 riêng, không đánh dấu hoàn thành nếu chỉ có danh mục hoặc UI.

## 6. Rà soát STD-18 và bàn giao

Mỗi bước 1–6 áp dụng AI-01–AI-19: đọc baseline thực tế (V97 lần điều chỉnh này), yêu cầu, luồng, xác định mục tiêu/bất biến/phạm vi/ca thử; không sửa ngoài yêu cầu; viết code tối thiểu; review riêng diff; QA; nếu lỗi truy nguyên, sửa, chạy lại các cổng bị ảnh hưởng trên nguồn cuối cho đến khi đạt. AI-19 nâng mục tiêu trên cùng trục, không mở rộng phạm vi. Không quay về V89/V91/V92. Bảo toàn Licensecc, MachinePolicy 3, ToolId/Feature, KH/máy/License, danh tính AutoCAD 2022, bảo mật, cấu trúc, Setup, Build CMD và chức năng ngoài phạm vi. Báo lỗi ngoài phạm vi, không tự sửa. Cổng AI-18 bắt buộc: baseline, version, danh sách file/diff, expected/actual, log, KnownIssues, Build/Load/Runtime từng target. Không phát hành như bản đạt khi FAIL; nếu thiếu môi trường chỉ được giao nguồn kiểm thử có trạng thái rõ. Bắt buộc gửi ZIP mới đúng tên `TidiDcad-System-V<version>.zip`, không hậu tố tự đặt, không dùng Setup cũ giả thành phẩm. Đối chiếu đủ mục tiêu 5 tab, Gate chung, dữ liệu và QA trước bàn giao. Không sửa các quy ước chính thức khác trong lần thay thế tài liệu này.

**Trạng thái:** yêu cầu đã được giao triển khai; kết quả thực tế phải ghi bằng QA của phiên bản mới, không suy ra từ tài liệu.
