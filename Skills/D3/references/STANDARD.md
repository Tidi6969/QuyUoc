# DCAD-STD-03 — Cấu trúc thư mục và đóng gói phần mềm

**Phiên bản:** 1.13  
**Cập nhật:** 03/11/2026  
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
- `bin/<AssemblyNameHost>.dll` là đầu ra Release mới theo host; `<AssemblyNameHost>` phải kết thúc bằng hậu tố CAD tương ứng (`C22`, `C25`, `G27`), không dùng tên DLL chung không có hậu tố; không giữ DLL cũ để báo build thành công. Không để thư mục con `Debug`, `Release`, `x64`, `net48`, `net8` trong `bin`.
- Với **AutoCAD**, `Reference` dùng ba DLL `accoremgd.dll`, `acdbmgd.dll`, `acmgd.dll` đúng đời CAD; đặt `Private=False`; không đưa ba DLL này vào `bin`/gói runtime.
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
└── Dprogram/          # DLL portable đặt trực tiếp trong thư mục này; chỉ publish khi các target đã duyệt PASS
```

- Một ZIP duy nhất cho mỗi lần bàn giao. Các nhánh độc lập cùng version, không trộn framework/reference/source giữa các host. Baseline mặc định là bản gần nhất và version đích mặc định tăng đúng 1 theo STD-01/17; đồng bộ version ZIP/thư mục/project/BuildInfo/changelog, không ghi đè bản cũ.
- Không đóng thư mục Tests/Test, file tạm và dữ liệu QA rác vào gói bàn giao; vẫn giữ đủ source, reference và dữ liệu runtime cần thiết.
- `Dprogram` ở root ZIP là **đích xuất DLL portable dạng phẳng** (`Dprogram/<AssemblyNameHost>.dll`), **không** tự thêm thư mục `AutoCAD2022/`, `AutoCAD2025/` hoặc `GstarCAD2027/` bên trong nếu không có chuẩn module riêng đã duyệt. Không tự coi đây là `DProgram` runtime của Support File Search Path.
- Quy chuẩn `.md` nằm trong **ZIP tiêu chuẩn DCAD**, không chèn vào ZIP phần mềm.


## Quy ước tên DLL và kết cấu theo mẫu CAD (BẮT BUỘC)

Mỗi module đặt **một tên gốc ổn định** cho `Module`, ZIP và thư mục project. Tên đầu ra DLL phải có **hậu tố target**, khớp tuyệt đối trong project, build script, log, DataManifest/BuildInfo và tài liệu NETLOAD. Mẫu cho module `DProject`:

| Target đã duyệt | Tên nhánh | AssemblyName / output trong `bin` | DLL portable sau build PASS |
|---|---|---|---|
| AutoCAD 2022 | `DProject-AutoCAD2022-V2` | `DProjectC22.dll` | `Dprogram/DProjectC22.dll` |
| AutoCAD 2025 (chỉ sau duyệt) | `DProject-AutoCAD2025-Vn` | `DProjectC25.dll` | `Dprogram/DProjectC25.dll` |
| GstarCAD 2027 (chỉ sau duyệt) | `DProject-GstarCAD2027-Vn` | `DProjectG27.dll` | `Dprogram/DProjectG27.dll` |

- **Không nhầm tên lệnh CAD** (`DPROJECT`) với tên DLL; tên lệnh không thay đổi khi DLL có hậu tố host.
- Cấu trúc một nhánh bắt buộc đủ `bin`, `log`, `Runtime`, `icon`, `Buildtime`, `Userdata`, `src`, `Build_Release.cmd`, `.sln`, `.csproj`. Thư mục rỗng có thể được giữ bằng entry ZIP directory; không đặt DLL giả hoặc DLL build cũ để giữ thư mục.
- Không đóng gói thư mục Reference; SDK được resolve tại máy build. Reference QA/Build/NETLOAD phải phản ánh NotVerified/FAIL đúng thực tế.
- Khi chỉ được duyệt AutoCAD 2022: **chỉ tạo một nhánh 2022**. Root `Build_All.cmd` và `Dprogram` chỉ xử lý `DProjectC22.dll`; không tạo nhánh hoặc DLL 2025/G27 trước khi được duyệt.

## Cổng QA cấu trúc và tên DLL trước khi phát hành

1. Đọc `.csproj` để lấy `AssemblyName` thật và đường dẫn `OutputPath`; không suy diễn chỉ từ tên ZIP/tên lệnh.
2. Đối chiếu chính xác (kể cả tên target/suffix) với `Build_Release.cmd`, `Build_All.cmd`, `BuildInfo`, lệnh NETLOAD, staging và `Dprogram`.
3. **Dừng đóng gói** nếu còn chuỗi chỉ DLL cũ, nếu `Dprogram` thêm thư mục target trái phép, hoặc một tên DLL xuất hiện tại nhiều vị trí khác nghĩa.
4. Mở lại ZIP vừa xuất, kiểm cây thư mục và nội dung các file CMD, không chỉ kiểm cây source trước khi nén.
5. Kiểm chứng trên Windows cho Build và NETLOAD; nếu chưa chạy thật, ghi **NotVerified**, tuyệt đối không quảng bá PASS.

## Điều kiện nghiệm thu cấu trúc / phạm vi CAD

- Kiểm tra cây file trong ZIP thực tế: chỉ có nhánh host đã duyệt, tên nhánh và version đúng; không lẫn Reference hoặc DLL của host khác.
- Kiểm tra đồng thời cây thư mục, tên project, `.sln/.csproj`, target build, SDK/Reference, DLL, log và manifest. Không chấp nhận tình trạng xóa cây host ngoài phạm vi nhưng còn giữ cấu hình hoặc đầu ra phục vụ host đó.
- Kiểm tra đầu ra DLL, cấu trúc thư mục phẳng và tài liệu runtime bằng kiểm tra nội dung ZIP; kết quả lưu trong biên bản DCAD-STD-16.


## Cập nhật 14/12/2026 — Reference tập trung (bắt buộc, ưu tiên áp dụng)

- Root duy nhất mặc định cho SDK managed và native: `D:\000\Dependencies\Reference\`.
- Các thư mục con theo đúng tên: `Autocad 2022`, `Autocad 2024`, `Autocad 2025`, `Autocad 2026`, `Autocad 2027`, `GstarCAD 2027`, `ZWCAD 2023 SP2`, `ZWCAD 2024`, `ZWCAD 2025`. `APP` chứa `File tải về`, `Báo cáo`, `Log`, không dùng làm nguồn tham chiếu CAD.
- Không tạo hoặc đóng gói thư mục Reference trong project/ZIP, kể cả thư mục rỗng; không commit bản sao SDK lên GitHub. Project và script build tự tìm đệ quy trong thư mục đúng host, đúng phiên bản, kiểm tra đủ bộ thư viện trước compiler, ghi đường dẫn đã resolve. Không trộn SDK hoặc fallback sang host khác; thiếu hoặc xung đột thì HARD STOP. DLL CAD managed đặt Private=False.
- Danh sách thư mục SDK không tự mở rộng phạm vi target đã duyệt của dự án. Không thay đổi quy tắc runtime, dữ liệu hoặc bảo mật Key. Giữ các dependency riêng thực sự cần thiết không thuộc SDK CAD.
- Quy định này thay thế mọi yêu cầu cũ về đóng gói hoặc giữ thư mục Reference rỗng và đường dẫn D:\000\Reference. QA chưa chạy thực tế phải ghi NotVerified.
