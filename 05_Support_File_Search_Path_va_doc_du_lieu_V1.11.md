# DCAD-STD-05 — Support File Search Path và phân giải dữ liệu

**Phiên bản:** 1.21  
**Cập nhật:** 21/12/2026  
**Mức áp dụng:** Bắt buộc theo tài nguyên mà module sử dụng; Setup/QA kiểm theo phạm vi chức năng được triển khai  
**Hợp đồng:** `DCAD-DATA-DIR-001` — DIRECT-only, ưu tiên theo loại dữ liệu và phạm vi DataManifest

## 1. Phạm vi áp dụng và nguyên tắc

DCAD chỉ có ba thư mục logic `DData`, `DProgram`, `DHelp`, **bắt buộc cùng tầng và cùng thư mục cha**. Tên/vị trí thư mục cha tùy ý, không bắt buộc tên DCAD. Ba thư mục được đăng ký trực tiếp trong Support File Search Path; không ép ba entry liền kề, theo thứ tự cố định hoặc ở cuối danh sách. `DUser` và `DIcon` không còn thuộc hệ thống runtime: không nhận diện, tìm, ghi, tạo hoặc fallback. Hai cấp kiểm tra:

1. **Module CAD:** chỉ xác định và kiểm tra những thư mục, tệp hoặc chương trình ngoài DWG mà module **thực sự sử dụng**, căn cứ `DataManifest` của module và chức năng đang thực hiện. Tài nguyên **bắt buộc** của module phải đạt kiểm tra trước khi sử dụng; thiếu tài nguyên không liên quan **không được gây `FATAL` hoặc ngăn lệnh chạy**.
2. **Setup/QA cấp hệ thống:** kiểm tra đủ ba thư mục DIRECT cùng cha và cùng tầng, khả năng truy cập, xung đột và tài nguyên bắt buộc theo DataManifest của chức năng triển khai. Không bắt buộc tên cha, thứ tự/vị trí các entry hoặc đăng ký thư mục cha. Module chỉ kiểm tài nguyên thực sự sử dụng theo điểm 1; không biến toàn bộ tài nguyên hệ thống thành phụ thuộc của từng lệnh.

`DIRECT-only` áp dụng như nhau ở cả hai cấp: chỉ đường dẫn **đăng ký trực tiếp**, có **tên thư mục cuối khớp tên logic** trong Support File Search Path của CAD/profile hiện hành mới hợp lệ. Sau chuẩn hóa dấu gạch cuối và so sánh Windows không phân biệt hoa/thường: `D:\A\DData` hoặc `E:\B\abc\DData` có tên cuối hợp lệ; mỗi bộ ba DCAD phải dùng chung thư mục cha, không trộn giữa hai vị trí; `D:\A\DData\abc` không hợp lệ vì tên cuối là `abc`. `DHelp` và `Dhelp` được nhận như cùng tên logic. Không suy ra thư mục con từ root/entry cha (`PARENT`), không suy ra thư mục anh em, không tìm đệ quy/quét ổ đĩa, không tự tạo thư mục logic, không tìm ngoài các DIRECT DCAD hợp lệ. Tìm dự phòng chỉ áp dụng cho dữ liệu được phép theo mục 4; không áp dụng cho đích ghi, bảo mật hoặc thư viện thực thi.

Thao tác **chọn nguồn trong Setup** được phép liệt kê các thư mục con trực tiếp của thư mục do người dùng chọn, chỉ để hiển thị/lựa chọn; việc này **không** biến nguồn thành một entry DIRECT hay cho phép runtime phân giải PARENT.

Tệp nhúng assembly và XData/XRecord trong DWG không phải tài nguyên cần phân giải qua Support Path. `Find`, `Read`, `Save` và `Restore` không được tự động kiểm tra thêm thư mục ngoài phạm vi thao tác.

## 2. Danh mục thư mục và cấu hình chuẩn của hệ thống

| Thư mục | Mục đích | Khi module phải kiểm tra |
|---|---|---|
| `DData` | Toàn bộ dữ liệu DCAD: danh mục kỹ thuật, DB, settings, Last Used, log runtime, icon/ảnh ngoài DLL, thông số giao diện, giấy phép và dữ liệu quản trị theo quyền | Khi cần đọc/ghi hoặc cấp phép thuộc loại này |
| `DProgram` | Add-in, ứng dụng phụ trợ, DLL thực thi và metadata runtime | Khi dùng tài nguyên DProgram hoặc đọc dữ liệu dự phòng theo mục 4 |
| `DHelp` | Tài liệu trợ giúp | Khi truy cập trợ giúp hoặc đọc dữ liệu dự phòng theo mục 4 |
| Thư mục nguồn (ví dụ `DCAD`) | Chỉ định nơi xem/lựa chọn các thư mục cần dùng | **Không phải entry bắt buộc; không tự thêm vào Support Path và không dùng làm PARENT/fallback** |

**Chuyển đổi hệ thống:** Setup/migration có xác nhận được phép kiểm kê, sao lưu, sao chép dữ liệu và icon từ thư mục cũ vào DData, giữ ACL, kiểm tra hash/schema và xử lý xung đột trước khi thay path; không ghi đè/xóa nguồn ngầm. Đây là thao tác chuyển đổi riêng, không phải resolver runtime. Chỉ bỏ entry cũ sau khi xác nhận; không xóa file người dùng chỉ vì cập nhật quy ước. Giấy phép chỉ chuyển nguyên trạng theo STD-20, đồng bộ Gate/Client trước triển khai.

**Cấu hình do Setup/QA kiểm tra:** ba thư mục cùng cha, cùng tầng và được đăng ký trực tiếp. Người dùng tự sắp xếp thứ tự/vị trí trong Support Path; không bắt buộc liền kề, ở cuối danh sách hoặc thêm entry cha. Ví dụ hợp lệ:

```text
... (các đường dẫn mặc định của CAD)
D:\DCAD\DData
... (đường dẫn khác do người dùng đăng ký)
D:\DCAD\DHelp
D:\DCAD\DProgram
```

`D:\DCAD` trong ví dụ chỉ là **thư mục cha**, không được thêm để thay đường dẫn DIRECT của thư mục logic. Một mục nguồn tồn tại sẵn từ cấu hình cũ được hiển thị như entry hiện có, để người dùng xem và loại bỏ có xác nhận; không xóa âm thầm các entry không liên quan. Các đường dẫn mặc định CAD khác được bảo toàn nếu người dùng không chủ động thay đổi.

**Ưu tiên tìm kiếm:** Support Path có thứ tự và CAD có thể tìm tài nguyên theo thứ tự ấy. Vì vậy Dsetup cho phép di chuyển lên/xuống và xóa khỏi **phương án xem trước**. Trước khi ghi, cảnh báo khi thứ tự thay đổi hoặc khi xóa mục cũ; sao lưu, cập nhật riêng Support Path và đọc lại xác nhận. Không tự động sắp xếp lại chỉ để đạt một thứ tự ví dụ.

**Phạm vi module:** chỉ kiểm tra tài nguyên thực sự dùng theo DataManifest; các đường dẫn DCAD được sử dụng phải thuộc cùng bộ thư mục cha. Không ép module kiểm tra file không liên quan hoặc đặt entry ở vị trí cụ thể. Kiểm cấu trúc đầy đủ ở Setup/QA cấp hệ thống.

**Hiệu lực:** V1.21 thay các mô tả trước đây cho phép thư mục khác cha hoặc giới hạn nguồn dữ liệu dự phòng chỉ ở DProgram. Áp dụng cấu trúc ba thư mục cùng cha, quy tắc đọc/ghi tại mục 4; giữ DIRECT-only và phạm vi phụ thuộc module.

## 3. Hợp đồng DataManifest của module

1. Mỗi module phải khai báo mọi **tài nguyên ngoài DWG thực sự sử dụng** trong `DataManifest`: tối thiểu `FileName/ResourceName`, `LogicalFolder`, `OwnerModule`, `Required`, `AccessMode`, `DefaultBehavior`; những trường nguồn/đích, version, schema/encoding áp dụng cho từng dạng tệp. `Required=true` là yêu cầu bắt buộc cho **chức năng dùng tài nguyên đó**, không suy rộng sang mọi module DCAD.
2. Trước khi thực hiện chức năng, tạo tập phụ thuộc từ các mục `Required=true` và các phụ thuộc runtime bắt buộc được khai báo cho chức năng. **Chỉ phân giải thư mục chứa tài nguyên bắt buộc hoặc tài nguyên tùy chọn mà chức năng thực sự đang truy cập**. Tài nguyên tùy chọn (`Required=false`) chỉ được kiểm tra khi tính năng thực sự truy cập; thiếu tài nguyên tùy chọn không gây `FATAL` nếu `DefaultBehavior` có phương án được công bố.
3. Không suy ra phụ thuộc vào toàn bộ tài nguyên của ba thư mục từ việc module mang tên DCAD hoặc do Setup/QA đang kiểm nhiều module. Ví dụ khi tìm được dữ liệu tại thư mục ưu tiên, không kiểm tra thư mục dự phòng; module dùng SQLite vẫn phải có runtime DProgram theo mục 8.
4. Thiếu/không chính xác DataManifest là **lỗi tuân thủ/QA** cần hoàn thiện, không phải lý do để tự động bắt toàn bộ module kiểm tra ba đường dẫn. Không chế tạo mục file hoặc đường dẫn thay thế để bỏ qua manifest.
5. Dữ liệu chung `share_data.db`, `Theme.db` áp dụng theo bảng và hợp đồng mục 4.1; chỉ khai báo/đọc tài nguyên thực sự cần theo tính năng. Không đọc `Shared_data.Set` làm nguồn thay thế cho DB.
6. Lỗi ghi log thuộc DData phải được thông báo trong CAD, không chuyển sang TEMP/AppData làm đích dự phòng. Log/job có hợp đồng vị trí riêng áp dụng mục 7. Nếu log chỉ là tài nguyên phụ trợ không bắt buộc cho nghiệp vụ thì lỗi log không được tạo `FATAL` giả; nếu DataManifest xác định log là điều kiện bắt buộc của chức năng thì thực hiện xử lý lỗi đúng mức đó.

### 3.1. Danh mục tấm (PlateCatalog) từ DData [THEO TÍNH NĂNG]

- Khi module khai báo danh mục tấm DAT (ví dụ Dtscr2 dùng `tscr_plates.dat`), ưu tiên đọc file từ `DData` DIRECT theo DataManifest và quy tắc mục 4. Không lấy danh mục layer hiện có thay DAT, không ghi ngược file chỉ vì chọn tấm, không thay thế/ghi đè `Ti.dat` dùng chung; giữ thứ tự, mã hóa và nội dung DAT, xử lý EOF DOS `0x1A` nếu có.
- Tách `RawPlateCode` (nguyên chuỗi nguồn), `PlateCode` (mã đã chuẩn hóa dùng trong UI và bản vẽ), `LayerName` (layer đích theo STD-09). Với PlateCatalog có cú pháp ngoặc ngoài: `(UP)` → `UP`, `(UB)` → `UB`, `(PH_P)` → `PH_P`. Chỉ bỏ một cặp ngoặc `(` `)` bao trọn tên sau khi trim; không cắt `_P` thuộc tên gốc, không áp quy tắc bỏ ngoặc cho XData, tên file hoặc tất cả loại layer khác.
- Hộp thoại chỉ hiển thị `UP`, `UB`, `PH`…; mã kỹ thuật không dịch. Bản ghi mã trống, ngoặc thiếu đối xứng hoặc hai bản ghi trùng nhau sau chuẩn hóa phải được báo lỗi dữ liệu, không tự bịa tên tấm khác.
- QA: `(UP)` hiển thị `UP`, `(PH_P)` hiển thị `PH_P`; số lượng/thứ tự không đổi, DAT giữ nguyên byte, thiếu tài nguyên bắt buộc báo theo STD-05, khi vẽ dùng `PlateCode` đã chuẩn hóa theo STD-09.

## 4. Nguồn và quy trình phân giải DIRECT-only

1. Lấy danh sách **Support File Search Path của CAD/profile hiện hành**. AutoCAD 2022/2025 có thể dùng `ACADPREFIX` lấy trong CAD; GstarCAD 2027 dùng adapter host đã kiểm chứng. Không lấy biến môi trường Windows `ACAD`, thư mục DLL, current directory hay `%APPDATA%` làm đường dẫn dự phòng.
2. Chuẩn hóa entry: đường dẫn tuyệt đối, dấu nháy/khoảng trắng bọc, dấu phân cách và gạch cuối; so sánh Windows không phân biệt hoa/thường. Giữ `SupportPathIndex` từ 1 theo thứ tự gốc; gộp entry trùng/alias hoặc junction đã chứng minh cùng thư mục vật lý. Các thư mục DCAD được sử dụng phải cùng cha, cùng tầng; không trộn dữ liệu từ các bộ khác cha.
3. **Đọc dữ liệu thông thường:** luôn tìm đúng tên file tại `DData` DIRECT trước, bất kể vị trí DData trong Support Path. Nếu không tìm thấy file tại DData, tìm tiếp tại `DProgram` và `DHelp` DIRECT cùng cha theo **thứ tự đăng ký hiện hành trong Support File Search Path**, không áp thứ tự cố định giữa hai thư mục; dùng file đầu tiên tìm thấy. Không cần quyền fallback riêng cho từng file dữ liệu thông thường trong DataManifest. Chỉ tìm trong ba thư mục DCAD, không dùng thư mục chứa add-in hoặc entry CAD khác làm nguồn suy đoán. Tài nguyên đường dẫn con cố định/portable theo mục 7, không tự dò thư mục con. Tài liệu trợ giúp và chương trình thực thi vẫn theo vị trí/hợp đồng đã khai báo; Dcad.lic là ngoại lệ bắt buộc tại DData theo điểm 5.
4. **Chỉ tìm tiếp khi thiếu:** không có entry/thư mục/file ứng viên thì tiếp tục với dữ liệu được phép tìm dự phòng. Nếu ứng viên đã tồn tại nhưng không truy cập được, sai loại (thư mục thay file), sai schema, hỏng hoặc dẫn ra ngoài phạm vi DCAD đã đăng ký thì báo lỗi, không bỏ qua để dùng bản khác. Không dùng `findfile` tổng quát hoặc nguồn ngoài các DIRECT được phép. Không đọc/ghi thông qua reparse point của file hoặc thư mục logic dẫn ra ngoài phạm vi; kiểm đường dẫn thực tế khi cần.
5. **Đích ghi, chương trình thực thi và bảo mật:** không tìm dự phòng. DData dùng làm đích ghi phải là một DIRECT khác biệt duy nhất, hợp lệ và truy cập được; DProgram dùng nạp runtime phải duy nhất theo hợp đồng. Trùng khác đích, thiếu hoặc không truy cập được thì cảnh báo và dừng chức năng phụ thuộc, không tự chuyển nơi ghi/nạp. `Dcad.lic` bắt buộc chỉ đọc từ `DData\Dcad.lic`, kể cả nếu có bản hợp lệ ở DProgram/DHelp. Gate, DLL và EXE theo đúng hợp đồng riêng (STD-20 và mục 7–8); không nới lỏng kiểm tra bảo mật. Không tự tạo thư mục logic. Khi thao tác cần DData/DProgram để ghi, cấp phép hoặc truy vấn SQLite, thiếu thư mục bắt buộc phải dừng thao tác đó dù tìm được bản DB tại nơi khác. Nếu truy vấn chỉ phục vụ dữ liệu tùy chọn, chức năng chính vẫn có thể tiếp tục bằng mặc định mục 4.2.
6. **Ghi dữ liệu:** mọi dữ liệu DCAD được phép chỉnh sửa (settings, Last Used, log, DB module, dữ liệu dùng chung) luôn ghi tại DData DIRECT duy nhất, kể cả khi bản đọc được lấy từ DProgram hoặc DHelp. Khi lưu, tạo/cập nhật đúng file tại DData theo schema và quyền ghi; giữ nguyên file nguồn dự phòng, không ghi đè bản DData do phiên khác vừa tạo mà chưa xử lý xung đột. Chỉ khởi tạo tự động/default khi manifest cho phép; không tự tạo dữ liệu chung bắt buộc để che lỗi. DB nguồn, catalog, Theme.db chỉ đọc khi vận hành; công cụ quản trị được sửa đúng tài nguyên đã cấp quyền. Không cho settings ghi đè catalog chỉ vì chung thư mục. Ghi an toàn và xử lý xung đột theo STD-06, SQLite theo mục 8.
7. Phân giải khi bắt đầu lượt lệnh/chức năng liên quan và dùng nhất quán trong lượt thao tác; kiểm tra file/đích trước truy cập, không giám sát lại Support Path liên tục. Lượt lệnh mới lấy lại cấu hình hiện hành. Chỉ kiểm tra phụ thuộc thực sự sử dụng trong module, giữ điều kiện cùng cha đối với các thư mục DCAD đã phân giải; không ép vị trí/thứ tự entry như điều kiện FATAL.

### 4.1. Tài nguyên dữ liệu chung DCAD

| File | Thư mục ưu tiên / đích chuẩn | Quyền và mục đích |
|---|---|---|
| `share_data.db` | DData | Dữ liệu chung có thể thay đổi; add-in sử dụng chỉ đọc, công cụ quản trị được phép ghi tại DData |
| `Theme.db` | DData | Danh mục thông số giao diện, chỉ đọc khi vận hành |
| `<Tên module>_set.db` | DData | Cài đặt riêng dạng SQLite nếu module dùng DB; đọc/ghi theo mục 4. Không ép module chưa chuyển đổi đổi schema/format ngoài yêu cầu |
| `Dcad.lic` | DData | Đọc theo hợp đồng bảo mật riêng, không fallback |
| `sqlite3.dll` | DProgram | Runtime SQLite theo mục 8, không fallback |

- `share_data.db`: bảng `Config` gồm `Key TEXT NOT NULL PRIMARY KEY`, `Value TEXT NOT NULL`, `Description TEXT NOT NULL`. Reader xác thực khóa/giá trị cần đọc; cột mô tả không được dùng làm điều kiện ngăn đọc khóa hợp lệ, dù schema chuẩn của writer vẫn giữ nguyên. Đọc theo khóa tường minh; `Language` chứa mã số nguyên thập phân không âm để chọn block `Lang_X` đã nhúng theo STD-07; `Theme` chứa ID nguyên dương của giao diện trong `Theme.db`. Không suy từ mô tả, không đọc `Shared_data.Set` hoặc nguồn cũ khi thiếu/sai. Chỉ đọc khóa tương ứng khi tính năng thực sự dùng; Language/Theme và thuộc tính trình bày là dữ liệu tùy chọn, xử lý theo mục 4.2.
- `Theme.db`: thông số giao diện dùng chung; tra `themes.id` theo `Config.Theme`, lấy `theme_colors(theme_id, role, rgb)` (RGB nguyên 0xRRGGBB). ID không hợp lệ/không tồn tại thì dùng giao diện mặc định đã nhúng; role thiếu/sai thì dùng giá trị mặc định của role đó, không ảnh hưởng role hợp lệ; không lấy `app_state` làm giao diện hiện hành. Khi đọc Language và Theme trong cùng lượt dùng chung đường dẫn `share_data.db` đã chọn; không ghi DB dùng chung từ add-in chỉ đọc.
- Không đóng gói/cài lại riêng bản DB chung trên mỗi add-in hoặc ghi đè DB hệ thống đang dùng. Không tự sửa/migrate module cũ hoặc dữ liệu người dùng chỉ vì cập nhật tài liệu. Schema riêng khác chỉ chuyển khi có yêu cầu được duyệt.

### 4.2. Hợp đồng đọc dữ liệu chịu lỗi theo tính năng — DCAD-DATA-READ-001

**Mục tiêu:** dữ liệu không thiết yếu bị thiếu/sai không làm lệnh hoặc module ngừng chạy. Đây là phân loại theo công dụng, không theo tên file hay DB.

1. DataManifest ghi rõ chức năng/khóa hoặc trường sử dụng, kiểu/miền hợp lệ, `Required`, `DefaultBehavior` và giá trị mặc định hoặc nguồn mặc định đã xác nhận. Một DB có thể chứa cả trường bắt buộc và tùy chọn. Không đọc/validate khóa, bảng hay tài nguyên không liên quan chỉ để cho phép lệnh chạy.
2. Thứ tự: phân giải theo mục 4 chỉ trong DCAD → đọc khóa/trường cần dùng → validate riêng giá trị → sử dụng dữ liệu hợp lệ → nếu thiếu/rỗng/sai kiểu/sai miền/không truy cập được, dùng fallback nội bộ đã công bố nếu an toàn; nếu không có fallback an toàn và thực sự cần thì dừng **chức năng phụ thuộc**. Nếu file hiện hữu nhưng hỏng/sai schema, không nhảy sang bản file khác; chỉ dùng mặc định nội bộ cho dữ liệu tùy chọn hoặc báo lỗi dữ liệu bắt buộc. Không mở rộng thư mục hay thay hợp đồng runtime.
3. Giá trị trình bày:
   - `Config.Language`: mặc định `Lang_1` (tiếng Việt); key bản dịch thiếu dùng Lang_0 rồi key theo STD-07. Một mã hợp lệ không bị đổi.
   - `Config.Theme`: thiếu/sai/ID không tồn tại hoặc Theme.db không đọc được → dùng theme mặc định có sẵn trong module. Role thiếu/sai → dùng mặc định của role, giữ các role hợp lệ.
   - Màu đối tượng/loại nét trình bày: mặc định module công bố (ví dụ ACI 256 ByLayer, Center nếu được dùng và CAD hỗ trợ; không đổi quy tắc nét biểu thị ý nghĩa kỹ thuật). Không bắt lỗi một khóa màu làm hỏng khóa khác.
   - Icon/ảnh xem trước: bỏ ảnh lỗi hoặc dùng ảnh mặc định, không chặn mẫu hợp lệ chỉ vì thiếu ảnh; không sửa/xóa ảnh nguồn ngầm.
   - Settings/Last Used không đọc được: dùng mặc định nhà sản xuất/nội bộ hợp lệ trong bộ nhớ, không ghi đè dữ liệu hỏng; khóa thao tác lưu đích lỗi cho đến khi xử lý có xác nhận. Thiếu file riêng và được phép khởi tạo vẫn theo STD-06.
4. Dữ liệu quyết định kích thước, ren, vật liệu, dung sai, hình học, thứ tự kỹ thuật, XData/XRecord bắt buộc hoặc giao dịch: không suy đoán hay gán mặc định tùy tiện. Chỉ dùng default/công thức kỹ thuật đã được duyệt theo hợp đồng nghiệp vụ. Thiếu dữ liệu thiết yếu phải dừng trước khi tạo kết quả sai; rollback nếu đã bắt đầu transaction. Với dữ liệu mẫu lỗi chỉ dừng phần sử dụng mẫu lỗi, không khóa các lệnh độc lập.
5. Cảnh báo recoverable ghi trên Command Line hoặc trạng thái không chặn: module, file/key/role, nguyên nhân và giá trị/chính sách thay thế; tránh lặp thông báo cùng nguyên nhân trong một lượt. Không hiện hộp thoại chặn chỉ vì dữ liệu trình bày sai. Khi đọc lại ở lượt lệnh sau, ưu tiên giá trị nguồn mới hợp lệ. Không báo thành công cho thao tác ghi bị khóa/thất bại.
6. Fallback là giá trị chạy trong bộ nhớ, không phải tìm file ngoài DCAD, sửa DB chung, tạo DB giả, Reset Factory ngầm, ghi đích khác, nạp runtime thay thế hoặc bỏ kiểm tra bảo mật. Các điều kiện bắt buộc về đích ghi, DLL/EXE, giấy phép, XData và giao dịch vẫn giữ nguyên. Thiếu SQLite chỉ vô hiệu các thao tác thực sự cần DB; tính năng dùng cấu hình tùy chọn qua SQLite được chạy bằng mặc định nếu đủ các phụ thuộc còn lại.

## 5. Cảnh báo và xử lý lỗi

Khi **tài nguyên bắt buộc trong phạm vi chức năng** thiếu, sai, xung đột hoặc không truy cập được, thông báo:

```text
[DCAD] YÊU CẦU THIẾT LẬP LẠI
Module/Chức năng: <module/chức năng>
Thành phần bắt buộc: <thư mục hoặc tệp>
Nguyên nhân: <thiếu DIRECT | không tồn tại | không truy cập được |
             xung đột DIRECT | thiếu tệp | dữ liệu không hợp lệ>
Hướng dẫn: Kiểm tra tệp và thư mục tương ứng;
           mở OPTIONS > Files > Support File Search Path;
           đăng ký trực tiếp đúng thư mục cần sử dụng.
```

- Dừng **chức năng phụ thuộc**, không đánh dấu toàn bộ module hoặc hệ thống là không dùng được do một thư mục không liên quan.
- Setup/QA cấp hệ thống cảnh báo khi thiếu một trong ba thư mục DIRECT, khác cha/khác tầng hoặc xung đột; kiểm tài nguyên bắt buộc theo chức năng đã chọn. Không cảnh báo vì tên cha, vị trí/thứ tự hoặc entry không liền kề. Entry root cũ không thay DIRECT; chỉ chỉnh/xóa entry có xác nhận, không tự xóa path CAD khác.
- `DATA_FOLDER_AMBIGUOUS` áp dụng khi hợp đồng yêu cầu DData duy nhất mà có từ hai DIRECT khác biệt trong lượt kiểm tra, không đếm PARENT. Chẩn đoán nội bộ phân biệt `NOT_CONFIGURED`, `UNAVAILABLE`, `CONFLICT`, `INVALID_DATA` nhưng giao diện cung cấp hướng dẫn thiết lập lại dễ hiểu.
- Nếu DData không ghi log được, phát cảnh báo trực tiếp tại CAD; không ghi ở đích khác và không yêu cầu file log mới có thể thông báo lỗi.
- Khi đã chọn DData, settings và log runtime được khai báo lưu tại DData của cùng module dùng thống nhất resolver; ghi file an toàn, validate, flush, sao lưu khi cần. File settings có thể khởi tạo lần đầu trong DData hợp lệ nếu DataManifest cho phép; không tạo thư mục logic.

## 6. Kiểm thử bắt buộc theo phạm vi

**Phân lớp:** `SYS` = chạy trong Setup/QA **cấp hệ thống**; `MOD` = chạy khi module/chức năng có phụ thuộc tương ứng (không biến tài nguyên không liên quan thành điều kiện FAIL). Giữ mã ID DIR01–DIR28 để đối chiếu biên bản QA cũ, **điều chỉnh kỳ vọng các ca SYS** theo quy tắc mới. DIR29–DIR33 kiểm cấu trúc cùng cha, thứ tự đăng ký tự do, loại trừ root và phạm vi module; DIR34–DIR38 kiểm tên thư mục cuối và đường dẫn con ứng dụng. DIR39–DIR44 kiểm DData ưu tiên, DProgram/DHelp theo thứ tự đăng ký và ghi về DData; DIR45–DIR50 kiểm hợp đồng dữ liệu chịu lỗi V1.19; DIR51–DIR54 kiểm việc bỏ thư mục cũ và phân quyền theo file V1.20. Các ca xung đột/thiếu DData DIR04, DIR06, DIR07, DIR21 áp dụng khi DData là đích/điều kiện bắt buộc theo hợp đồng.

| ID | Phạm vi | Điều kiện kiểm thử | Kết quả bắt buộc |
|---|---|---|---|
| DIR01 | SYS | Ba DIRECT cùng cha, cùng tầng và đủ tài nguyên bắt buộc đã khai báo | Setup/QA đạt |
| DIR02 | SYS | Thiếu một trong ba thư mục DIRECT | Cấu hình hệ thống không đạt, cảnh báo thiết lập lại |
| DIR03 | SYS/MOD | Có thư mục thật dưới nguồn nhưng chỉ đăng ký nguồn; module cần thư mục đó | Không chấp nhận PARENT; module lỗi nếu tài nguyên bắt buộc |
| DIR04 | SYS/MOD | Có hai DData DIRECT khác đích, lượt kiểm tra cần DData | Báo xung đột; chỉ báo `DATA_FOLDER_AMBIGUOUS` trong trường hợp này |
| DIR05 | SYS/MOD | Hai entry DData là cùng một đích sau chuẩn hóa | Gộp, không báo xung đột giả |
| DIR06 | SYS/MOD | DData đã đăng ký nhưng thư mục bị xóa, có phụ thuộc DData | Cảnh báo thiết lập lại; không tự tạo |
| DIR07 | SYS/MOD | DData không truy cập được, có phụ thuộc DData | Cảnh báo thiết lập lại; không chuyển đích |
| DIR08 | SYS/MOD | DData lỗi ghi log | Hiển thị trong CAD, không ghi TEMP/AppData; chỉ FATAL nếu log bắt buộc |
| DIR09 | SYS/MOD | `share_data.db` thiếu tại mọi DIRECT được phép, `Config.Language` sai hoặc không có block Lang_X | Cảnh báo không chặn; dùng Lang_1; không ghi DB |
| DIR10 | SYS | Một hay nhiều entry khác xen giữa ba DIRECT hợp lệ | Cấu hình hợp lệ; không bắt buộc liền kề |
| DIR11 | SYS | Ba DIRECT nằm đầu/giữa/cuối theo vị trí người dùng chọn | Cấu hình hợp lệ; không bắt buộc đặt cuối |
| DIR12 | SYS/MOD | DData và DProgram/DHelp thuộc các thư mục cha hoặc ổ đĩa khác nhau | Cấu hình không đạt; không trộn nguồn dữ liệu giữa các bộ DCAD |
| DIR13 | MOD | Settings module chưa có, DData hợp lệ, manifest cho phép tạo | Chỉ tạo tệp settings trong DData, không tạo thư mục |
| DIR14 | SYS/MOD | Host không cung cấp nguồn Support Path cho thư mục cần dùng | Cảnh báo thiết lập lại; không dùng fallback |
| DIR15 | MOD | Form thao tác nhiều bước | Giữ kết quả phân giải trong lượt, không kiểm tra mỗi thao tác UI |
| DIR16 | MOD | Support Path được thay đổi rồi chạy lệnh mới | Lượt mới nhận cấu hình mới |
| DIR17 | SYS/MOD | Chỉ có file tại thư mục nguồn/cha không phải DIRECT, không có file ở các DIRECT hợp lệ | Không đọc qua nguồn; báo thiếu nếu bắt buộc |
| DIR18 | MOD | Ghi/đọc DData lỗi sau khi chọn đúng DData | Không fallback; cảnh báo và xử lý chức năng phụ thuộc |
| DIR19 | SYS/MOD | Tệp bắt buộc thiếu sau khi kết thúc tìm kiếm được phép | Dừng chức năng phụ thuộc, không âm thầm tiếp tục |
| DIR20 | SYS | CAD có path mặc định trước/giữa/sau ba DIRECT | Setup/QA đạt; giữ nguyên path mặc định nếu người dùng không chỉnh |
| DIR21 | SYS/MOD | Hai DData DIRECT khác đích, một thư mục không truy cập được, cần DData | Báo xung đột/không khả dụng; không bỏ một DIRECT để chọn cái còn lại |
| DIR22 | MOD | Chỉ sử dụng dữ liệu ngôn ngữ, `share_data.db` hợp lệ ở DData và không cần các tài nguyên khác | Không kiểm các thư mục/tài nguyên ngoài phụ thuộc (SQLite runtime bắt buộc để thực hiện truy vấn; thiếu runtime với cấu hình tùy chọn thì dùng mặc định theo mục 4.2) |
| DIR23 | MOD | Module dùng ngôn ngữ DCAD; các entry không liền kề hoặc không ở cuối | Không FATAL do vị trí/thứ tự entry |
| DIR24 | MOD | Module không dùng tài nguyên DData và không cần tìm dự phòng tại DData | Không phân giải DData; không cảnh báo/FATAL liên quan DData |
| DIR25 | MOD | Module dùng DProgram cho EXE bắt buộc, không dùng DData/DHelp | Chỉ kiểm tra DProgram và các phụ thuộc thực tế đã khai báo |
| DIR26 | MOD | Tệp `Required=false` không tồn tại | Không FATAL nếu DefaultBehavior đã công bố; không fallback đường dẫn trái phép |
| DIR27 | MOD | Thiếu tài nguyên không dùng trong chức năng/module | Module không FAIL/FATAL vì tài nguyên đó; kiểm cấu trúc hệ thống tách riêng |
| DIR28 | SYS/MOD | Tài nguyên bắt buộc của module thiếu hoặc sai schema | Module cảnh báo thiết lập lại và dừng đúng chức năng; Setup/QA ghi lỗi phù hợp |
| DIR29 | SYS | Ba DIRECT cùng cha, cùng tầng nhưng entry rải rác và thứ tự bất kỳ | Setup/QA đạt; không ép thứ tự đăng ký |
| DIR30 | SYS | Ba DIRECT cùng cha có tên cha không phải DCAD, không đăng ký entry cha | Setup/QA đạt; không thêm nguồn tự động |
| DIR31 | SYS | Dsetup chọn lại nguồn mới và phát hiện entry nguồn cũ | Cho xem/xóa có xác nhận; không tự xóa path CAD khác |
| DIR32 | SYS | Người dùng Lên/Xuống/Xóa trong phương án | Cho phép chỉnh, cảnh báo ảnh hưởng ưu tiên và sao lưu trước khi ghi |
| DIR33 | MOD | Chức năng chỉ dùng DData, không cần file tại hai thư mục còn lại | Không kiểm file không dùng; không thay điều kiện Setup/QA cấp hệ thống |
| DIR34 | SYS/MOD | Entry kết thúc bằng `DData\abc`, file có trong đó | Không nhận là DData; không dùng file để lách tên thư mục cuối |
| DIR35 | SYS/MOD | Bộ thư mục cùng cha `E:\abc`, entry `E:\abc\DData` | Nhận DData DIRECT; tên cha tùy ý |
| DIR36 | MOD | DProgram DIRECT thuộc bộ DCAD, EXE nằm đúng `Dnest\Dnest.exe` theo manifest | Cho phép đường dẫn con cố định; không cần đăng ký Dnest |
| DIR37 | SYS/MOD | Chỉ đăng ký `DProgram\Dnest`, hoặc chỉ đăng ký root chứa DProgram | Không nhận thay DProgram DIRECT; không dò lên/xuống để chữa |
| DIR38 | SYS/MOD | Entry có gạch cuối hoặc khác hoa/thường, tên cuối sau chuẩn hóa là DHelp | Nhận cùng thư mục logic; không dùng so khớp chuỗi suffix tùy ý |
| DIR39 | SYS/MOD | DB cùng tên có ở cả ba thư mục, DData đăng ký sau | Dùng DData; không ghi file khác |
| DIR40 | SYS/MOD | Thiếu DB ở DData, có ở DHelp và DProgram; thử đảo thứ tự đăng ký | Chọn đúng file ở entry đăng ký trước trong hai thư mục; không đọc ngoài bộ DCAD |
| DIR41 | SYS/MOD | File ưu tiên hỏng/không truy cập được, nơi khác hợp lệ | Báo đúng lỗi; không chuyển sang bản khác |
| DIR42 | MOD | Settings riêng chỉ có ở DHelp (hoặc DProgram); DData hợp lệ | Đọc nguồn, khi lưu ghi tại DData, giữ nguyên bản nguồn; xử lý xung đột nếu DData vừa được tạo |
| DIR43 | MOD | DData không ghi được; DB nguồn chỉ đọc; DLL/LIC chỉ có ngoài vị trí hợp đồng | Không ghi ngoài DData, không nạp DLL/LIC dự phòng; dừng đúng chức năng |
| DIR44 | MOD | share_data.db/Theme.db hợp lệ hoặc sai khóa/ID/role | Đọc đúng khóa hợp lệ, dùng mặc định cho phần lỗi, không dùng SET hoặc app_state; không ghi dữ liệu chung |
| DIR45 | MOD | Theme=0, âm, rỗng, tràn hoặc ID không tồn tại | Dùng theme nội bộ, cảnh báo; lệnh vẫn chạy |
| DIR46 | MOD | Một role màu UI hoặc khóa màu/nét sai; các trường còn lại đúng | Chỉ thay trường sai, giữ phần hợp lệ; không ghi nguồn |
| DIR47 | MOD | DB trình bày thiếu/hỏng/khóa hoặc runtime SQLite không khả dụng; lệnh có thể chạy không cần DB | Cảnh báo và dùng mặc định; không nạp DLL khác, không dừng lệnh độc lập |
| DIR48 | MOD | Settings hoặc ảnh lỗi, dữ liệu hình học hợp lệ | Dùng defaults trong bộ nhớ/bỏ ảnh lỗi; giữ nguồn, không tự ghi đè dữ liệu hỏng |
| DIR49 | MOD | Dữ liệu hình học bắt buộc sai/thiếu, không có công thức/default được duyệt | Dừng chức năng trước khi sinh hình sai, rollback; chức năng độc lập vẫn chạy |
| DIR50 | MOD | Đổi khóa sang hợp lệ trước lượt lệnh tiếp theo | Dùng giá trị nguồn mới; cảnh báo lỗi hết, không lưu mặc định vào nguồn |
| DIR51 | SYS/MOD | Chỉ có dữ liệu hoặc giấy phép trong DUser/DIcon cũ, kể cả entry còn trong Support Path | Không nhận, không tìm, không ghi, không tự tạo; xử lý thiếu theo hợp đồng và không bỏ kiểm tra bảo mật |
| DIR52 | MOD | DData chứa settings và catalog chỉ đọc, cùng tên file có ở DProgram/DHelp | Ghi đúng settings tại DData; không sửa catalog hoặc bản dự phòng |
| DIR53 | SYS/MOD | Dcad.lic chỉ có ở DProgram hoặc DHelp; hoặc DData bị xung đột | DENY; không fallback, giữ đầy đủ xác minh Gate |
| DIR54 | SYS | Chuyển dữ liệu từ thư mục cũ sang DData | Sao lưu, giữ quyền truy cập, kiểm schema/hash và xung đột tên; không ghi đè/xóa dữ liệu cũ ngầm; sau xác nhận bỏ entry cũ, kiểm tra lại theo ba thư mục |

**Bất biến:** `tên thư mục cuối khớp logic` · `DIRECT-only` · `ba thư mục cùng cha, cùng tầng; không ép thứ tự đăng ký` · `DataManifest xác định phạm vi SYS/MOD` · `không FATAL vì tài nguyên không dùng` · `đường dẫn con chỉ theo hợp đồng khai báo` · `dự phòng dữ liệu chỉ theo mục 4, không tìm đệ quy hoặc dự phòng đích ghi/thực thi` · `không giám sát liên tục trong hộp thoại`.

## 7. Đường dẫn con ứng dụng và dữ liệu portable riêng

- Phân biệt **entry đăng ký** và **đường dẫn tài nguyên bên trong**. Entry luôn kết thúc bằng tên logic; tài nguyên có thể nằm trong đường dẫn con cố định nếu DataManifest khai báo `LogicalFolder`, `RelativePath`, owner, Required, AccessMode và chính sách lưu. RelativePath không được tuyệt đối hoặc chứa `..` thoát khỏi thư mục logic.
- Ví dụ DNesting: đăng ký `D:\DCAD\DProgram`, rồi tìm đúng `Dnest\Dnest.exe`; không đăng ký `DProgram\Dnest` thay DProgram và không dò từ root. Đây là hợp đồng riêng DNesting, không cho phép mọi module quét các thư mục con tùy ý.
- DNesting V49 từng lưu `DNest_settings.json`, `DNest_cad-command.json`, `DNest_window.json` cạnh EXE. Khi chuyển sang chuẩn mới, các settings DCAD này lưu trong DData theo manifest, kể cả khi gọi portable từ CAD. Bản portable chạy độc lập (không sử dụng dữ liệu DCAD) có thể giữ dữ liệu nội bộ của chính ứng dụng trong cây DProgram; không dùng làm nguồn/đích thay thế dữ liệu DCAD.
- Settings/log/job của DCAD nằm trong DData, có thể khai báo RelativePath cố định bên trong DData; không mở rộng ngoại lệ từ mã legacy. File cấu thành bộ portable độc lập trong DProgram không phải dữ liệu DCAD. Mã cũ khác chuẩn ghi không tuân thủ và chỉ sửa khi có yêu cầu sửa phần mềm.

### 7.1. Tìm EXE của ứng dụng portable trong DProgram khi cần

**Phạm vi:** chỉ áp dụng khi module/chức năng **có yêu cầu mở ứng dụng portable bằng EXE**. Giữ cơ chế DIRECT-only đối với đường dẫn đăng ký: **chỉ** nhận `DProgram` từ Support File Search Path; thư mục con là nơi chứa tài nguyên, **không** phải một entry DIRECT mới.

1. **Đầu vào xác định:** DataManifest khai báo tên file EXE **chính xác** (ví dụ `SQLiteStudio.exe`), `LogicalFolder=DProgram`, `Type=RuntimeProgram`, `AccessMode=Execute`, `Required` theo chức năng, và có thể khai báo `RelativePath` nếu biết tên thư mục. Chỉ cho phép tự phát hiện khi khai báo `PortableExeDiscovery=DirectChild`. Không dò mọi `*.exe` rồi tự chọn theo tên thư mục hoặc vị trí.
2. **Thứ tự tìm:** (a) dùng `RelativePath` cố định đã khai báo, nếu file tồn tại/hợp lệ; (b) khi bật `PortableExeDiscovery=DirectChild` và chưa có đường dẫn hợp lệ, kiểm tra đúng `DProgram\<TenExe>`; (c) nếu chưa thấy, **chỉ liệt kê các thư mục con trực tiếp** của `DProgram` và kiểm tra `DProgram\<TenThuMucCon>\<TenExe>`. Nếu không bật discovery, thiếu đường dẫn khai báo phải báo thiếu, không tự quét. Không tìm sâu hai cấp trở lên, không tìm thư mục cha, ổ đĩa, `PATH`, `AppData` hoặc `System32`.
3. **Chống chọn sai:** Chấp nhận chính xác **một** ứng viên hợp lệ tại cấp tìm tương ứng. Nhiều thư mục con cùng chứa EXE đúng tên → báo trùng/không rõ nguồn, dừng chức năng, yêu cầu khai báo `RelativePath` cụ thể; không tự chọn file đầu tiên. Kiểm tra EXE đúng ứng dụng/nguồn phát hành đã khai báo (khi có version, publisher hoặc checksum), khả năng truy cập và đường dẫn đích sau khi giải quyết junction/reparse point không thoát khỏi phạm vi `DProgram`.
4. **Giữ trọn portable:** Khởi chạy bằng đường dẫn EXE tuyệt đối đã xác định, đặt working directory theo **thư mục chứa EXE** nếu ứng dụng yêu cầu, giữ các DLL/tài nguyên riêng cạnh EXE; không tự di chuyển/chỉ chép EXE. Không dùng kết quả dò EXE làm đường dẫn lưu settings của module CAD: settings/DB vẫn theo DataManifest và STD-06.
5. **Lỗi theo tính năng:** EXE thiếu, trùng, sai ứng dụng hoặc không chạy được → báo rõ tên EXE/thư mục và dừng **chức năng gọi portable**. Không gây `FATAL` khi module không sử dụng ứng dụng đó.
6. **Phân biệt SQLite runtime:** `sqlite3.dll` dùng chung vẫn phải nạp từ **`DProgram\sqlite3.dll`** đúng mục 8. Không tìm `sqlite3.dll` trong các thư mục con chứa EXE hoặc coi `sqlite3.exe` là yêu cầu chạy các add-in SQLite.

**Ví dụ:** `D:\DCAD\DProgram\SQLiteStudio\SQLiteStudio.exe` hợp lệ khi `DProgram` là entry DIRECT và module khai báo đúng `SQLiteStudio.exe`. `D:\DCAD\DProgram\ToolSuite\SQLiteStudio\SQLiteStudio.exe` không nằm trong phạm vi tự tìm một cấp; chỉ dùng nếu `RelativePath=ToolSuite\SQLiteStudio\SQLiteStudio.exe` được khai báo rõ và được kiểm tra không thoát phạm vi.

## 8. SQLite Runtime dùng chung từ DProgram [THEO TÍNH NĂNG]

**Hợp đồng:** `DCAD-SQLITE-RUNTIME-001`. Chỉ áp dụng cho module/chức năng **thực sự sử dụng SQLite**; không mở rộng thành phụ thuộc bắt buộc của toàn hệ thống.

1. **Vị trí chuẩn duy nhất:** `<DProgram DIRECT>\sqlite3.dll`, Windows x64. Lấy đúng thư mục `DProgram` từ Support File Search Path CAD/profile đang dùng theo mục 4, không cố định tên ổ, không suy từ thư mục ARX, root DCAD hoặc thư mục cha. Không tìm DLL tại `System32`, `PATH`, current directory, `AppData`, các thư mục logic khác; **không fallback** khi `DProgram` thiếu/hỏng/xung đột. Không tự copy DLL vào thư mục hệ thống.
2. **Nạp động có kiểm soát:** Module native sử dụng đường dẫn tuyệt đối đã phân giải để gọi `LoadLibraryExW` (hoặc API tương đương của host) và `GetProcAddress` đối với các hàm `sqlite3_*` cần dùng; kiểm tra module nạp được, đúng kiến trúc/phiên bản đã công bố và đầy đủ entry-point trước khi truy cập DB. Nếu Windows đã nạp module cùng tên, phải kiểm tra đường dẫn DLL thực tế, không mặc nhiên coi là đúng runtime DCAD.
3. **Không tạo phụ thuộc nạp ARX ngoài ý muốn:** Với cơ chế runtime dùng chung này, project **không liên kết trực tiếp** `WinSQLite3.lib` hoặc `sqlite3.lib` theo cách làm Windows buộc nạp `WinSQLite3.dll`/`sqlite3.dll` ngay khi `ARX LOAD`; không dựa vào `winsqlite3.h` và DLL hệ thống làm SQLite runtime. ARX phải có thể đăng ký/nạp lệnh khi chưa có SQLite nếu phần không dùng DB vẫn hoạt động; chỉ khi chạy chức năng cần DB mới kiểm tra và nạp SQLite.
4. **Lỗi và thông báo:** Khi thiếu DLL, sai kiến trúc/phiên bản, sai đường dẫn hoặc thiếu symbol, hiển thị rõ `DProgram\sqlite3.dll` và lý do, **dừng đúng thao tác cần SQLite bắt buộc; chức năng chỉ dùng dữ liệu tùy chọn áp dụng mục 4.2**; không gây crash, không hiển thị lỗi ARX mơ hồ và không làm hỏng dữ liệu. Nếu module không có chức năng nào hoạt động độc lập với SQLite, phải công bố rõ giới hạn của module, nhưng vẫn không lách kiểm tra bằng tìm DLL ở vị trí khác.
5. **Đọc/ghi DB:** `sqlite3.dll` chỉ là bộ máy xử lý; `*.db` vẫn đọc/ghi tại vị trí theo `DataManifest`, phân giải độc lập theo STD-05. Khi sửa dữ liệu dùng prepared statement/binding, transaction, kiểm tra kết quả, commit/rollback và xử lý khóa/bận; không tự ghi đè hoặc ghi DB tại thư mục dự phòng; khởi tạo settings DData theo mục 4. File DB/ảnh/style và schema riêng không tự thay đổi chỉ vì thay SQLite runtime.
6. **Đóng gói và phiên bản:** Theo STD-03, dùng một DLL chính thức x64 được cấp trong bộ triển khai DCAD, ghi phiên bản/nguồn/SHA-256 và mức tương thích đã kiểm thử; không tự tải/cài ở lần chạy module. Thay DLL dùng chung cần kiểm thử các add-in phụ thuộc và không thay khi host CAD đang mở.
7. **DataManifest:** Module có dùng SQLite khai báo `sqlite3.dll` là `RuntimeProgram`, `LogicalFolder=DProgram`, `RelativePath=sqlite3.dll`, owner runtime dùng chung, phiên bản/kiến trúc yêu cầu, `Required` và `DefaultBehavior` **theo chức năng**; các DB `*.db` liệt kê riêng theo folder và quyền `ReadWrite` hoặc `ReadOnly` thực tế. Setup chỉ kiểm runtime này khi triển khai module/chức năng có phụ thuộc SQLite.

### 8.1. Ca kiểm thử SQLite bắt buộc cho module áp dụng

| Mã | Điều kiện | Kết quả cần đạt |
|---|---|---|
| SQL01 | Chỉ đăng ký `DProgram` DIRECT, `sqlite3.dll` x64 hợp lệ | Nạp đúng DLL từ DProgram, đọc/ghi DB thử nghiệm được |
| SQL02 | Không có `sqlite3.dll` hoặc thiếu DProgram DIRECT | ARX vẫn nạp/đăng ký lệnh độc lập; chức năng DB cảnh báo đúng và dừng an toàn |
| SQL03 | Có DLL ở System32/PATH/thư mục ARX nhưng không có tại DProgram | Không dùng các bản DLL ngoài DProgram, không fallback |
| SQL04 | `DProgram` đăng ký sai (root/entry con), xung đột hai DIRECT hoặc không truy cập được | Cảnh báo theo STD-05, không tìm đường khác |
| SQL05 | DLL sai kiến trúc, phiên bản không đạt hoặc thiếu API | Báo chính xác thành phần lỗi; chức năng DB không chạy, ARX không crash |
| SQL06 | Ghi SQLite có Unicode, lỗi quyền ghi, DB khóa/bận hoặc transaction lỗi | Đọc/ghi đúng khi hợp lệ; lỗi rollback, không mất bản ghi đang có |
| SQL07 | Hai add-in cùng dùng SQLite; cập nhật runtime khi CAD đang mở | Cùng dùng runtime được quản lý; không thay DLL đang sử dụng; kiểm tương thích trước cập nhật |
| SQL08 | Kiểm tra phụ thuộc file ARX và thử nạp trên đúng CAD host | Không nhập trực tiếp `WinSQLite3.dll`/`sqlite3.dll` trong import table; ARX LOAD và thao tác DB có kết quả riêng PASS/FAIL/NotVerified |


## 8.2. Bản ghi SQLite và ánh xạ hàng/cột an toàn [BẮT BUỘC KHI CÓ BẢNG DỮ LIỆU]

**Hợp đồng:** `DCAD-SQLITE-GRID-001`. Đây là **nguyên tắc dùng chung cho mọi module DCAD đọc/sửa bảng SQLite**, không quy định tên bảng hay schema nghiệp vụ của một công cụ cụ thể. Nếu dùng bảng dữ liệu thuộc nguồn khác (CSV, DBMS khác, bảng cấu hình), các nguyên tắc ánh xạ và tính toàn vẹn ở STD-13 vẫn áp dụng.

1. **Một ô — một trường:** mỗi ô sửa được trong UI phải ánh xạ đúng **một cột dữ liệu đã khai báo** của **một bản ghi có khóa ổn định**. Truy vấn dùng tên cột tường minh và thứ tự ánh xạ công bố; không dùng `SELECT *` phụ thuộc thứ tự vật lý hoặc lấy tọa độ hiển thị làm khóa lưu.
2. **Không giả bảng bằng chuỗi:** KHÔNG ghép nhiều trường thành một dòng TAB/CSV/chuỗi dấu phân cách trong ô `EDIT` nhiều dòng để người dùng sửa; KHÔNG tách lại theo vị trí ký tự khi lưu. SQLite lưu kiểu số, chữ, NULL và BLOB theo kiểu phù hợp; UI có thể hiển thị giá trị đã định dạng, nhưng phải lưu đúng cột nguồn.
3. **Khóa và thứ tự độc lập:** khóa chính/khóa duy nhất xác định bản ghi; số dòng, vị trí kéo, sắp xếp, bộ lọc, scroll và STT lắp ghép không tự thay thế khóa bản ghi. Thứ tự nghiệp vụ phải có trường riêng khi cần.
4. **Sửa có kiểm tra:** trước khi nhận thay đổi một ô, kiểm tra theo kiểu và ràng buộc của cột (số hữu hạn/giới hạn, mã/khóa duy nhất, nhóm hợp lệ, Unicode, độ dài, quan hệ). Không để dữ liệu một ô lan sang ô bên cạnh khi dán văn bản có TAB/xuống dòng. Lỗi phải xác định được hàng và cột; dữ liệu cũ không bị ghi đè.
5. **Ghi theo định danh và phạm vi:** dùng prepared statement + binding; `UPDATE`/`INSERT`/`DELETE` dựa trên khóa đã xác nhận, chỉ tác động bản ghi thuộc chức năng đang sửa. Không mặc định `DELETE` toàn bảng rồi `INSERT` lại chỉ để ghi thay đổi một ô. Xóa bản ghi phải có thao tác/đồng ý rõ; thay mã khóa có liên kết phải theo chính sách migration/khóa ngoại, không xem là sửa tên thông thường.
6. **Giao dịch và đồng thời:** kiểm tra bản gốc hoặc revision trong giao dịch ghi đã khóa hợp lệ; người khác sửa sau khi cửa sổ mở phải gây cảnh báo xung đột, không ghi đè im lặng. Trước commit phải kiểm tra constraint, kiểm `sqlite3_step`/số hàng ảnh hưởng; khi lỗi rollback và giữ dữ liệu cũ, có bản sao lưu nhất quán.
7. **Nguồn khác dữ liệu riêng:** DB danh mục nguồn không bị sửa bởi thao tác cài đặt cá nhân; tệp DB, schema và quan hệ khác nhau của từng module vẫn do DataManifest công bố. Không suy diễn từ tên bảng của module A để tự thay schema module B.
8. **Kiểm nghiệm:** kiểm thử ánh xạ đủ mọi cột, thêm/sửa/xóa một bản ghi không đổi bản ghi cạnh bên, sắp xếp/lọc rồi sửa vẫn trúng khóa gốc, Unicode và dấu TAB, mã trùng, giới hạn số, ghi lỗi, stale revision, rollback, không cập nhật DB nguồn từ form settings. UI thực tế theo STD-13; QA theo STD-16.

**Không thay thế hợp đồng runtime mục 8:** ứng dụng SQLite vẫn phải nạp **duy nhất `DProgram\\sqlite3.dll`** qua đường dẫn DIRECT tuyệt đối, không fallback `winsqlite3.dll`. Các quy tắc hàng/cột này không cho phép module tự thêm DLL SQLite, đổi dữ liệu hoặc chuyển thư mục đã chuẩn hóa.
