# DCAD-STD-03 — Cấu trúc thư mục và đóng gói phần mềm

**Phiên bản:** 1.18  
**Cập nhật:** 19/11/2026  
**Mức áp dụng:** Bắt buộc

## Một cây project cho một CAD mục tiêu

```text
<ProjectName>-AutoCAD2022-Vxxx/
├── bin/                 # DLL thành phẩm
├── log/                 # Nhật ký nhánh
├── Runtime/             # Dữ liệu triển khai nguồn
├── icon/                # Tài nguyên ảnh/icon nguồn
├── Buildtime/           # lang.dat và tài nguyên nhúng
├── Userdata/            # BuildInfo, DataManifest, hướng dẫn
├── src/                 # Các module source (khi cần)
├── Build_Release.cmd
├── <ProjectName>.sln
└── <ProjectName>.csproj
```

- Sáu thư mục `bin`, `log`, `Runtime`, `icon`, `Buildtime`, `Userdata` tuân theo cấu trúc phẳng đã chốt. Không đặt source trong các thư mục này.
- `bin/<ProjectName>.dll` (managed), `bin/<ProjectName>.arx` (native AutoCAD) hoặc `bin/<ProjectName>.grx` (native GstarCAD) là thành phẩm mới trong nhánh host riêng; **không thêm hậu tố** `C22`, `C25`, `G27` hoặc mã host tương tự vào tên gốc. Không giữ output cũ để báo build PASS; không tạo thư mục con `Debug`, `Release`, `x64`, `net48`, `net8` trong `bin`.
- Với **AutoCAD**, managed dùng `accoremgd.dll`, `acdbmgd.dll`, `acmgd.dll` đúng đời CAD, `Private=False`; nguồn tra cứu mặc định là Reference chung **đúng host** tại máy build (xem cuối tài liệu), có thể chứa nhiều tầng thư mục. Không đóng gói các DLL CAD tham chiếu vào `bin`/runtime.
- Với **GstarCAD 2027**, sử dụng SDK và Reference của đúng GstarCAD 2027; không copy bộ tham chiếu Autodesk sang.
- **Phạm vi CAD được hỗ trợ:** AutoCAD 2022, AutoCAD 2025 và GstarCAD 2027. Chỉ tạo và đóng gói các cây project thuộc target đã được duyệt trong danh sách này. Không tạo, phục hồi hoặc giữ lại cây source, SDK/Reference, `.sln/.csproj`, DLL, cấu hình build, script, log hay manifest dành riêng cho target ngoài phạm vi giao của dự án.
- `Runtime` chỉ là nguồn đóng gói dữ liệu; dữ liệu chạy thực tế ở `DData`, `DUser`, `DProgram`, `DHelp`, `Dicon` theo DataManifest. `lang.dat` được nhúng DLL từ `Buildtime`. Các thư mục vận hành DCAD phải được đăng ký trực tiếp theo DCAD-STD-05; không sử dụng đường dẫn root để suy ra thư mục con.

## Cấu hình môi trường dữ liệu CAD

**Setup/QA và module CAD** kiểm các tài nguyên thật sự sử dụng trong phạm vi cấu hình/chức năng theo `DataManifest`; không yêu cầu đủ năm thư mục nếu không dùng. Entry DIRECT phải có tên thư mục cuối là `DData`, `DUser`, `DProgram`, `Dicon` hoặc `Dhelp` (không phân biệt hoa/thường trên Windows); không yêu cầu thứ tự/vị trí, liền kề, cùng root hay entry root `DCAD`. `DUser\abc` không phải entry DUser; chỉ đăng ký root cũng không hợp lệ thay DUser. Đường dẫn con ứng dụng phải khai báo riêng, ví dụ từ DProgram DIRECT đến `Dnest\Dnest.exe`; không tìm đệ quy hoặc chấp nhận entry con thay entry logic. Áp dụng STD-05 hiện hành. Đây là đường dẫn runtime, khác cây `Runtime`, `icon`, `Buildtime` của source.

## ZIP phần mềm đa phiên bản

```text
<ProjectName>-Vxxx.zip
├── Build_All.cmd
├── <ProjectName>-AutoCAD2022-Vxxx/
├── <ProjectName>-AutoCAD2025-Vxxx/
├── <ProjectName>-GstarCAD2027-Vxxx/
├── log/               # Tạo khi chạy build
└── Dprogram/          # Thành phẩm portable phân nhánh theo host; chỉ publish khi tất cả target được duyệt PASS
```

- Một ZIP duy nhất cho mỗi lần bàn giao. Các nhánh độc lập cùng version, không trộn framework/reference/source giữa các host. Baseline mặc định là bản gần nhất và version đích mặc định tăng đúng 1 theo STD-01/17; đồng bộ version ZIP/thư mục/project/BuildInfo/changelog, không ghi đè bản cũ.
- Không đóng thư mục Tests/Test, file tạm và dữ liệu QA rác vào gói bàn giao; vẫn giữ đủ source, tham chiếu hợp lệ và dữ liệu runtime cần thiết. Với SDK native dùng chung, tham chiếu được cung cấp tại máy build theo STD-04 thay vì chép vào ZIP.
- `Dprogram` trong ZIP **phân thư mục theo host**: `Dprogram/AutoCAD2022/`, `Dprogram/AutoCAD2025/`, `Dprogram/GstarCAD2027/` (chỉ host được duyệt), tên file thành phẩm **giữ nguyên basename module** bên trong từng thư mục. Không gộp các binary khác host vào root để tránh ghi đè. Khi cài đặt, chỉ chép file thuộc host đang dùng vào `DProgram` runtime dạng phẳng; thư mục host trong ZIP không phải Support File Search Path của CAD.
- Quy chuẩn `.md` nằm trong **ZIP tiêu chuẩn DCAD**, không chèn vào ZIP phần mềm.


## Quy ước tên file thành phẩm theo mẫu CAD (BẮT BUỘC)

Mỗi module giữ **một tên gốc ổn định** cho Module, ZIP và project. Output có dạng `<ProjectName>.dll` (managed), `<ProjectName>.arx` (native AutoCAD) hoặc `<ProjectName>.grx` (native GstarCAD); nếu có phần mở rộng khác do module đã duyệt thì giữ extension đó. **Không thêm** `C22`, `C25`, `G27`, mã CAD khác hoặc version vào basename. `AssemblyName` trong `.csproj` hoặc `TargetName` trong project native phải khớp tên gốc và đồng bộ build script, BuildInfo, DataManifest, lệnh nạp add-in.

| Target được duyệt | Thư mục project | Managed output trong `bin` | Thành phẩm portable |
|---|---|---|---|
| AutoCAD 2022 | `DProject-AutoCAD2022-Vn` | `DProject.dll` | `Dprogram/AutoCAD2022/DProject.dll` |
| AutoCAD 2025 | `DProject-AutoCAD2025-Vn` | `DProject.dll` | `Dprogram/AutoCAD2025/DProject.dll` |
| GstarCAD 2027 | `DProject-GstarCAD2027-Vn` | `DProject.dll` | `Dprogram/GstarCAD2027/DProject.dll` |

- Với native, file tương ứng là `DProject.arx` (AutoCAD 2022/2025) và `DProject.grx` (GstarCAD 2027), trong đúng thư mục host như bảng. Không tự đổi module managed thành native hoặc ngược lại.
- **Ba file cùng tên có thể là ba binary khác nhau**. Không được ghi đè, thay thế chéo, hoặc nạp sai host; tên command CAD (ví dụ `DPROJECT`) độc lập với tên file.
- Một nhánh bắt buộc đủ `bin`, `log`, `Runtime`, `icon`, `Buildtime`, `Userdata`, `src`, `Build_Release.cmd`, `.sln`, `.csproj` (hoặc cấu hình project native tương ứng). Thư mục rỗng có thể được giữ bằng entry ZIP directory, không đặt binary giả/cũ.
- Không đóng gói thư mục Reference; SDK được resolve tại máy build. Reference QA/Build/NETLOAD phải phản ánh NotVerified/FAIL đúng thực tế.
- Khi chỉ duyệt AutoCAD 2022, chỉ tạo nhánh 2022 và `Dprogram/AutoCAD2022/<ProjectName>.<ext>`; không tạo nhánh, thư viện hoặc binary của host khác.

## Cổng QA cấu trúc và tên thành phẩm trước khi phát hành

1. Đọc `.csproj` hoặc project native để lấy `AssemblyName`/`TargetName`, phần mở rộng và `OutputPath` thực; không suy diễn chỉ từ ZIP hay command.
2. Đối chiếu chính xác basename **không hậu tố CAD**, phần mở rộng và thư mục host với `Build_Release.cmd`, `Build_All.cmd`, `BuildInfo`, lệnh NETLOAD/APPLOAD, staging và `Dprogram`.
3. **Dừng đóng gói** nếu còn output/đường dẫn dùng tên có hậu tố host, nếu hai bản CAD bị ghi đè trong cùng thư mục portable, hoặc nếu thư mục host sai. Cùng basename ở **hai thư mục host khác nhau** là đúng quy ước.
4. Mở lại ZIP vừa xuất, kiểm cây thư mục và nội dung các file CMD, không chỉ kiểm cây source trước khi nén.
5. Kiểm chứng trên Windows cho Build và NETLOAD; nếu chưa chạy thật, ghi **NotVerified**, tuyệt đối không quảng bá PASS.

## Điều kiện nghiệm thu cấu trúc / phạm vi CAD

- Kiểm tra cây file trong ZIP thực tế: chỉ có nhánh host đã duyệt, tên nhánh và version đúng; không lẫn Reference hoặc DLL của host khác.
- Kiểm tra đồng thời cây thư mục, tên project, `.sln/.csproj`, target build, SDK/Reference, DLL, log và manifest. Không chấp nhận tình trạng xóa cây host ngoài phạm vi nhưng còn giữ cấu hình hoặc đầu ra phục vụ host đó.
- Kiểm tra output trong `bin` của từng host, cấu trúc `Dprogram/<Host>/` của ZIP, tên thành phẩm và tài liệu triển khai runtime; kết quả lưu trong biên bản DCAD-STD-16.

## Bổ sung 12/11/2026 — SDK native dùng chung ở giai đoạn build

- **Áp dụng riêng cho ARX/GRX native khi người dùng đã cung cấp thư mục SDK dùng chung.** Giữ nguyên bộ SDK/cây `inc`, `lib-x64`, `arx/inc`... của nhà phát hành trong thư mục máy build; ZIP source không cần chứa bản sao SDK lớn. Không giữ thư mục Reference trong ZIP, kể cả thư mục rỗng.
- Root Reference mặc định trên máy build cho **managed và native**: `D:\000\Dependencies\Reference\Autocad 2022`, `D:\000\Dependencies\Reference\Autocad 2025`, `D:\000\Dependencies\Reference\GstarCAD 2027`. Chỉ override bằng cấu hình tường minh có log. Tìm sâu trong phạm vi host để xác định DLL managed hoặc gốc SDK native; không fallback sang thư viện của CAD khác.
- Build phải kiểm tra **một bộ SDK hoàn chỉnh và đúng host** trước khi compiler chạy; không ghép `.h`/`.lib` từ nhiều bộ, không fallback sang SDK host khác. ZIP không nhúng SDK là **source/chờ build** nếu chưa có bằng chứng build; không gọi thành phẩm đã biên dịch.
- `Reference` của **C# managed** giữ hợp đồng thư viện host chính xác và không sao chép DLL CAD tham chiếu vào `bin` hay triển khai runtime. SDK native máy build khác năm thư mục dữ liệu/Support Path CAD tại STD-05.

## Cập nhật 19/11/2026 — Bỏ hậu tố CAD khi build

- Phân biệt host bằng thư mục project và portable, không bằng basename DLL/ARX/GRX; giữ output đúng module và không ghi đè giữa các host.
- `Dprogram/<Host>/` là cấu trúc **đóng gói**; **file add-in CAD (`.arx`/`.grx`/`.dll`)** được cài vào `DProgram` runtime dạng phẳng khi chọn đúng host. **Ứng dụng portable độc lập có EXE và các tài nguyên đi kèm được phép giữ nguyên cây thư mục con của chính ứng dụng bên trong `DProgram`**, theo quy tắc tìm EXE tại STD-05 mục 7.1. Không buộc chép riêng EXE ra thư mục phẳng và không dùng thư mục con portable như một entry Support File Search Path. Chỉ sửa tài liệu, không tự nhận đã đổi tên/built binary hiện hữu.

## Bổ sung 19/11/2026 — SQLite Runtime dùng chung cho các add-in DCAD

- Khi module sử dụng SQLite, **runtime chuẩn của DCAD là một tệp `sqlite3.dll` Windows x64 dùng chung**, triển khai trực tiếp tại thư mục logic `DProgram` đã đăng ký theo STD-05. Không cài SQLite vào `System32`, không bắt buộc ổ `C:`, không cần cài đặt SQLite/SQL Server hoặc chạy dịch vụ cơ sở dữ liệu trên máy dùng CAD.
- **Chỉ một bản runtime dùng chung** cho các add-in cùng môi trường CAD. Gói từng module khai báo phụ thuộc trong `DataManifest`, **không tự đóng gói/cài lại mỗi module một bản DLL trùng nhau**; bộ triển khai chung của DCAD đảm trách cấp phát runtime một lần. Không thay các tệp `.db` bằng DLL: dữ liệu vẫn là tệp riêng tại thư mục đã khai báo (`DData`/`DUser`, v.v.).
- `sqlite3.dll` là **thư viện chạy**; `sqlite3.h` và tệp dành cho biên dịch, nếu cần, là **đầu vào build**, không phải file cài đặt runtime. Bản dùng chung phải có nguồn chính thức, phiên bản/kiến trúc x64 và SHA-256 được ghi nhận; giữ phiên bản đã kiểm thử thay vì tự nâng cấp mỗi khi build một add-in.
- Cài đặt/cập nhật DLL dùng chung chỉ theo thao tác triển khai có chủ đích: kiểm tra bản hiện có, không ghi đè khi AutoCAD/GstarCAD đang sử dụng, không tự tải hoặc thay bản DLL trong khi chạy CAD, kiểm chứng các module phụ thuộc trước khi thay phiên bản. Nếu DLL đã có và đúng phiên bản/chữ ký kiểm tra thì giữ nguyên.
- **Không coi mọi module phải phụ thuộc SQLite.** Module không dùng SQLite không phải kiểm `DProgram\sqlite3.dll`. Module dùng SQLite phải thực hiện cơ chế nạp và xử lý thiếu runtime tại STD-05; kiểm chứng theo STD-16.

## Bổ sung 19/11/2026 — Triển khai ứng dụng portable chính thức trong DProgram

- Khi một chức năng DCAD cần gọi ứng dụng portable độc lập, cho phép lưu **cả bộ portable chính thức trong thư mục con của `DProgram`** để giữ EXE, DLL riêng và dữ liệu đi kèm cạnh nhau, ví dụ `DProgram\SQLiteStudio\SQLiteStudio.exe`. Đây là **ứng dụng portable có EXE**, không đồng nghĩa thư viện SQLite chạy nền `DProgram\sqlite3.dll`.
- Chỉ cần đăng ký **`DProgram` DIRECT** trong CAD. Không đăng ký từng thư mục con portable vào Support Path, không chuyển EXE/DLL đi nơi khác, không yêu cầu ổ đĩa cố định hoặc cài vào `Program Files`/`System32`.
- Nếu tên thư mục portable thay đổi theo bộ phát hành, module được phép tra một cấp thư mục con theo **tên EXE chính xác**, chỉ khi DataManifest khai báo tính năng đó. Thứ tự, giới hạn, xử lý trùng và không quét đệ quy được quy định tại STD-05 mục 7.1; kiểm thử tại STD-16.


## Cập nhật 14/12/2026 — Reference tập trung (bắt buộc, ưu tiên áp dụng)

- Root duy nhất mặc định cho SDK managed và native: `D:\000\Dependencies\Reference\`.
- Các thư mục con theo đúng tên: `Autocad 2022`, `Autocad 2024`, `Autocad 2025`, `Autocad 2026`, `Autocad 2027`, `GstarCAD 2027`, `ZWCAD 2023 SP2`, `ZWCAD 2024`, `ZWCAD 2025`. `APP` chứa `File tải về`, `Báo cáo`, `Log`, không dùng làm nguồn tham chiếu CAD.
- Không tạo hoặc đóng gói thư mục Reference trong project/ZIP, kể cả thư mục rỗng; không commit bản sao SDK lên GitHub. Project và script build tự tìm đệ quy trong thư mục đúng host, đúng phiên bản, kiểm tra đủ bộ thư viện trước compiler, ghi đường dẫn đã resolve. Không trộn SDK hoặc fallback sang host khác; thiếu hoặc xung đột thì HARD STOP. DLL CAD managed đặt Private=False.
- Danh sách thư mục SDK không tự mở rộng phạm vi target đã duyệt của dự án. Không thay đổi quy tắc runtime, dữ liệu hoặc bảo mật Key. Giữ các dependency riêng thực sự cần thiết không thuộc SDK CAD.
- Quy định này thay thế mọi yêu cầu cũ về đóng gói hoặc giữ thư mục Reference rỗng và đường dẫn D:\000\Reference. QA chưa chạy thực tế phải ghi NotVerified.
