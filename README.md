# QuyUoc — Bộ tiêu chuẩn DCAD V1.34 (trực tuyến)

Cập nhật trực tuyến 21/12/2026 — [STD-05 V1.21](05_Support_File_Search_Path_va_doc_du_lieu_V1.11.md): theo xác nhận của chủ dự án, DData, DProgram, DHelp bắt buộc cùng tầng/cùng thư mục cha (tên cha tùy ý); đọc dữ liệu ưu tiên DData, khi thiếu tìm DProgram/DHelp theo thứ tự đăng ký Support File Search Path; mọi dữ liệu được phép ghi đều lưu tại DData, giữ nguyên nguồn dự phòng. Dcad.lic chỉ đọc tại DData, không fallback. Đồng bộ duy nhất các nội dung liên quan; không đổi schema, thuật toán, cơ chế bảo mật, mã nguồn hay ZIP lịch sử. Các cập nhật trước đây là lịch sử, nếu khác áp dụng V1.21.

Cập nhật trực tuyến 21/12/2026 — [STD-05 V1.20](05_Support_File_Search_Path_va_doc_du_lieu_V1.11.md): hệ thống chỉ còn `DData`, `DProgram`, `DHelp`; loại bỏ DUser/DIcon khỏi runtime. DData chứa mọi dữ liệu DCAD bao gồm settings, share_data.db, Theme.db, icon rời, log, Dcad.lic; DProgram chứa mã thực thi, DHelp chứa tài liệu trợ giúp. Đồng bộ các quy ước liên quan và QA DIR51–DIR54; giữ nguyên bảo mật, schema và quy tắc DIRECT. Chỉ sửa tài liệu trực tuyến; ZIP lịch sử giữ nguyên; phần mềm, migration và Gate/Client chưa được triển khai/kiểm thử.

Các mục cập nhật theo ngày bên dưới là lịch sử; nếu khác với STD-05 V1.21, áp dụng bản hiện hành.

Cập nhật trực tuyến 20/12/2026 — [STD-05 V1.19](05_Support_File_Search_Path_va_doc_du_lieu_V1.11.md): bổ sung DCAD-DATA-READ-001 / mục 4.2, đọc từng trường theo chức năng, fallback mặc định trong bộ nhớ cho dữ liệu tùy chọn sai/thiếu, cảnh báo không chặn, không ghi đè nguồn. Chỉ dừng chức năng thiếu dữ liệu bắt buộc không có thay thế an toàn. STD-06 V1.14, STD-07 V1.14, STD-15 V1.12 và STD-16 V1.25 đồng bộ hợp đồng và QA DIR45–DIR50; giữ nguyên DIRECT, đích ghi và bảo mật. Áp dụng cho các module khi triển khai; ZIP lịch sử V1.17 không đổi, không tự sửa các add-in khác.

Cập nhật trực tuyến 19/12/2026 — [STD-12 V1.7](12_Ghi_doc_XData_va_XRecord.md): bổ sung MASTER tối thiểu với hai AppName `my_tag` (định danh/công nghệ) và `r_tag` (dữ liệu bổ sung để khôi phục); sơ đồ phụ thuộc, phân loại trường, hợp đồng đích TSCR0 R_TAG V1, ví dụ M10×50 và hướng Drestore TOP/SIDE theo thuật toán/thư viện hiện hành. Giữ schema MY_TAG trước đây và reader DPunch V381/legacy theo hợp đồng; chưa chuyển writer/reader hay kiểm thử CAD. Chỉ sửa tài liệu trực tuyến, ZIP tổng V1.17 và mã ứng dụng giữ nguyên.

Cập nhật trực tuyến 18/12/2026 — [STD-05 V1.18](05_Support_File_Search_Path_va_doc_du_lieu_V1.11.md): thống nhất thư mục theo chức năng, ưu tiên theo loại dữ liệu, tìm dự phòng giới hạn DIRECT DCAD, file chung `share_data.db` và `Theme.db`. STD-06/07/16 chỉ đồng bộ viện dẫn và ca kiểm chứng tương ứng, không tạo quy ước mới. Quy tắc bảo mật/SQLite runtime giữ nguyên. Các bản lưu lịch sử và ZIP V1.17 không đổi; không sửa/build add-in.

Cập nhật trực tuyến 03/12/2026 — [STD-19 V1.1](19_Phan_tich_ma_nguon_va_so_do_lien_ket_Graphifyy.md): xác minh fork [Tidi6969/graphify](https://github.com/Tidi6969/graphify), nhánh DCAD-v0.9.125 và commit/tree trùng upstream; GR01 PASS phạm vi cây nguồn. Quy định lấy nguồn từ kho DCAD và chuẩn bị wheelhouse/cài offline; GR02–GR08 vẫn NotVerified. [STD-18 V1.5](18_Karpathy_Guidelines_cho_AI_lap_trinh.md) chỉ cập nhật tham chiếu STD-19 để luôn trỏ bản hiện hành, không đổi quy trình AI/QA. Không sửa/build phần mềm; ZIP tổng V1.17 giữ nguyên.

Cập nhật trực tuyến 03/12/2026 — [STD-19 V1.0](19_Phan_tich_ma_nguon_va_so_do_lien_ket_Graphifyy.md): tái sử dụng số 19 cho phân tích mã nguồn bằng Graphifyy; không khôi phục quy ước bản quyền cũ. [STD-18 V1.4](18_Karpathy_Guidelines_cho_AI_lap_trinh.md) bổ sung mục 2.2 bắt buộc thực hiện trước/sau sửa code. Pin upstream v0.9.125; fork DCAD và QA công cụ NotVerified. Không sửa/build phần mềm; ZIP tổng V1.17 giữ nguyên.

Cập nhật trực tuyến 01/12/2026 — [STD-18 V1.3](18_Karpathy_Guidelines_cho_AI_lap_trinh.md): bổ sung mục 2.1 / AI-19 nâng mục tiêu có kiểm chứng theo be-delusional, bảo toàn bất biến, xác định chuẩn bằng chứng và giới hạn khả thi trước khi code; áp dụng thiết kế/cải tiến, không ép nâng mục tiêu với bản vá nhỏ. Giữ bốn nguyên tắc Karpathy, quyền sửa, phạm vi và các cổng QA hiện hành; [STD-16 V1.23](16_DataManifest_BuildInfo_va_QA.md) chỉ đồng bộ tham chiếu AI-01–AI-19, giữ nguyên QA kỹ thuật. Không sửa/build phần mềm, ZIP tổng V1.17 giữ nguyên.

Cập nhật trực tuyến 28/11/2026 — [STD-20 V1.4](20_Quy_uoc_ban_giao_key_Addin.md): cập nhật baseline V74 được chủ dự án xác nhận OK, bổ sung hạng mục 10 vào Plan chính thức (Handover V1/Lab V3, đối chiếu nguồn V70 → V74, cổng nghiệm thu độc lập và tích hợp dự kiến). STD-20.1 vẫn tạm thời; chưa triển khai bảo vệ native hoặc tích hợp V74, giữ hợp đồng kỹ thuật, mã nguồn và ZIP quy ước đã phát hành.

Cập nhật trực tuyến 28/11/2026 — [STD-20.1 V1.2 (Tạm thời)](20.1_Ma_hoa_chong_dich_nguoc_Tam_thoi.md): ghi nhận demo DcadBinaryProtector Lab V3 được chủ dự án xác nhận (Native = VM = AES-GCM + VM = 253), cập nhật baseline TidiDcad V74 và phạm vi hai tab ký Gate/Add-in. Chưa bảo vệ PE/ARX/DLL thực tế, chưa tích hợp hoặc nghiệm thu production. STD-20, Plan chính thức, mã nguồn và ZIP quy ước đã phát hành giữ nguyên.

Cập nhật trực tuyến 28/11/2026 — [STD-20.1 V1.1 (Tạm thời)](20.1_Ma_hoa_chong_dich_nguoc_Tam_thoi.md): mở rộng bảo vệ Gate DLL cùng Add-in ARX, bổ sung khảo sát nguồn V70 (payload V61), hai luồng ký Gate GUI/Build, ma trận tác động SEC06, Gate Client, Inspector, QA và phát hành. Chưa code hoặc nghiệm thu; STD-20, Plan chính thức, ZIP V1.17 giữ nguyên.

Cập nhật trực tuyến 28/11/2026 — [STD-20.1 V1.0 (Tạm thời)](20.1_Ma_hoa_chong_dich_nguoc_Tam_thoi.md): bổ sung quy trình nghiên cứu mã hóa chống dịch ngược (Binary Encryption + Code Virtualization), tích hợp dự kiến vào công đoạn ký và bảo vệ Add-in của TidiDcad. Chỉ nghiên cứu/phát triển theo từng cổng nghiệm thu, chưa áp dụng production. STD-20, Plan hiện hành, các quy ước khác, mã nguồn và ZIP tổng V1.17 giữ nguyên.

Cập nhật trực tuyến 26/11/2026 — [STD-16 V1.22](16_DataManifest_BuildInfo_va_QA.md): loại bỏ quy trình/checklist trùng STD-18 V1.2 (AI-01–AI-18); giữ 15 tiêu chí QA kỹ thuật có ID cũ, phương pháp kiểm chứng, phân loại lỗi, hồ sơ và cổng nghiệm thu. Dùng chung bằng chứng, không lập báo cáo trùng; giữ nguyên các bộ test chuyên ngành, DataManifest/BuildInfo và STD-18. STD-19 vẫn đã rút. ZIP tổng V1.17 giữ nguyên, không sửa/build phần mềm.

Cập nhật trực tuyến 26/11/2026 — [STD-16 V1.21](16_DataManifest_BuildInfo_va_QA.md): hợp nhất QA bắt buộc khi AI sửa code (QA01–QA26), kiểm tra trước/sau, diff toàn bộ, kiểm thử thực tế, hồi quy, vòng lặp sửa lỗi và báo cáo bằng chứng; tách SOURCE_QA_RESULT, Build, Standard và Runtime. Giữ các yêu cầu DataManifest/BuildInfo, ma trận và bộ test chuyên ngành; STD-18 giữ nguyên, STD-19 vẫn đã rút. Chỉ cập nhật tài liệu trực tuyến, ZIP tổng V1.17 giữ nguyên, không sửa/build phần mềm.

Bổ sung Plan phát triển TidiDcad trực tiếp trong mục 1 của [STD-20 V1.3](20_Quy_uoc_ban_giao_key_Addin.md): baseline V55, bảy hạng mục bảo mật, yêu cầu/tiến độ từng bước và quy tắc cập nhật. Không tạo file Plan riêng, không thay hợp đồng kỹ thuật V1.2, không sửa mã nguồn; ZIP tổng V1.17 giữ nguyên.

Cập nhật trực tuyến 26/11/2026 — [STD-20 V1.2](20_Quy_uoc_ban_giao_key_Addin.md)

- Chữ ký RSA-PSS của bộ bàn giao, xác thực một lần khi tiếp nhận; thay thế cơ chế phê duyệt máy build V1.1. Giữ sáu file, Gate và Licensecc. Ngày 26/11/2026 chủ dự án xác nhận TidiDcad V55 chạy OK ngay lần đầu (`UserReportedWorking=YES`); log build và kiểm thử ký/xác minh Windows, nghiệm thu tích hợp Add-in/CAD riêng vẫn `NotVerified` theo chứng cứ độc lập. [Tiến độ DCAD](https://github.com/Tidi6969/DCAD/blob/main/README.md). ZIP tổng V1.17 giữ nguyên.

- **Cập nhật trực tuyến 26/11/2026 — [STD-20 v1.1](20_Quy_uoc_ban_giao_key_Addin.md):** phê duyệt KeyId độc lập một lần, preflight dùng chung, cô lập log/artifact; không đổi Gate/License và cấu trúc sáu file. ZIP tổng V1.17 giữ nguyên; Windows/CAD chưa được nghiệm thu chỉ vì cập nhật tài liệu.

- **Cập nhật trực tuyến 25/11/2026 — STD-20 v1.0:** [Quy ước bàn giao Key và tích hợp bản quyền Add-in DCAD](20_Quy_uoc_ban_giao_key_Addin.md). Bộ ZIP tích hợp đúng sáu file; hướng dẫn cấu hình project, Build_All, Build_Release, README và nghiệm thu theo STD-18. Phạm vi đã khảo sát: native C++ x64, AutoCAD 2022. STD-19 vẫn đã rút. Xem [mục lục V1.21](00_MUC_LUC.md). ZIP tổng đã lưu V1.17 không đổi; không sửa mã hoặc xác nhận nghiệm thu Add-in.

- **Cập nhật trực tuyến 20/11/2026 — Bảng dữ liệu có cấu trúc:** STD-05 v1.17 bổ sung `DCAD-SQLITE-GRID-001` (đọc/ghi SQLite theo đúng bản ghi/cột, khóa ổn định, prepared statement, transaction); STD-13 v1.8 bổ sung `DCAD-GRID-001` dùng chung cho mọi module và mọi nguồn bảng, không tạo ô EDIT dạng TAB giả bảng; STD-16 v1.20 bổ sung GRID01–GRID10 và SQL09–SQL15. Vẫn áp dụng `DProgram\\sqlite3.dll` dùng chung theo STD-03/05. Chỉ sửa tài liệu trực tuyến, ZIP V1.17 chưa được cập nhật.


Tài liệu trực tuyến cập nhật 19/11/2026 (Reference và tên output không suffix CAD); ZIP phát hành gần nhất vẫn là bản lưu V1.17. Xem [mục lục và phụ lục 13A](00_MUC_LUC.md).

- Support Path: tên thư mục cuối phải khớp DData/DProgram/DHelp; ba thư mục cùng tầng, cùng cha; không ép vị trí hoặc thứ tự đăng ký. Setup kiểm cấu trúc đầy đủ, module chỉ kiểm phụ thuộc thực tế; đường dẫn con ứng dụng khai báo riêng (STD-05/06).
- Phiên bản phần mềm: không chỉ định baseline thì lấy bản gần nhất đã lưu; không chỉ định version đích thì max đã lưu + 1. Giữ các ZIP/changelog cũ, thêm bản mới, đồng bộ README module và DCAD; tách mới nhất/đã nghiệm thu (STD-01/17).
- [ZIP bộ quy ước V1.17](Releases/V1.17/QuyUoc-V1.17.zip). Tên file Markdown hiện có được giữ để bảo toàn URL; phiên bản hiệu lực nằm trong nội dung.
- Lần cập nhật này chỉ sửa tài liệu, không sửa hoặc build lại phần mềm CAD. Bản tài liệu trước có thể xem trong lịch sử Git; các ZIP tài liệu đã lưu được giữ nguyên.
- **STD-12 v1.6:** chuẩn MASTER XData dựa trên Dtscr1 V84 cho Drestore; giữ DPunch V381 trong nhánh reader legacy. [Chi tiết quy ước 12](12_Ghi_doc_XData_va_XRecord.md).
- **STD-19:** [Phân tích mã nguồn và sơ đồ liên kết bằng Graphifyy V1.1](19_Phan_tich_ma_nguon_va_so_do_lien_ket_Graphifyy.md). Quy ước bản quyền số 19 cũ đã rút ngày 17/11/2026, chỉ còn trong lịch sử Git.
- **DCAD-UI-CONTRACT-001 (13A):** Chuẩn đồng bộ Form/Control ID, JSON schema 2 và adapter C#/C++ khi tích hợp DCAD UI Studio. [Quy ước 13A](13A_DCAD_UI_Contract_CSharp_CPP.md).
- **STD-18:** AI suy nghĩ trước khi code, ưu tiên đơn giản, sửa tối thiểu và kiểm chứng theo mục tiêu. [Chi tiết quy ước 18](18_Karpathy_Guidelines_cho_AI_lap_trinh.md).
- Bản V1.14 chỉ bổ sung/sửa tài liệu; giữ nguyên ZIP V1.13 và lịch sử trước đó. Không sửa hoặc build lại phần mềm CAD.
- **STD-05/09/11:** DAT `(UP)` hiển thị `UP`, Hole Normal vẽ `UP_O`, Wire W/T vẽ `UP_W`; giữ nội dung DAT và mã có `_` như `PH_P`. Không tự đổi màu layer cũ.
- V1.15 chỉ cập nhật quy ước và tài liệu, không build hay thay đổi ứng dụng CAD; các bản V1.14 trở về trước vẫn được giữ lại.

- **V1.16 — Reference native dùng chung:** Build ARX/GRX tìm sâu theo cấu trúc SDK tại `D:\000\Reference\<CAD>`, kiểm tra file và xung đột SHA trước compiler; ZIP source không cần chép SDK nặng. Chi tiết STD-03/04/17; STD-05 runtime giữ nguyên.

- **V1.17 — Chọn ngôn ngữ DCAD (lịch sử, đã thay bằng share_data.db tại DData):** theo STD-07 chỉ đọc dòng 1 của `DUser/Shared_data.Set` và lấy số trong `[]`. Đồng bộ STD-05/06/16, không dùng file cấu hình cũ hoặc giả định English. Chỉ cập nhật tài liệu, không build CAD.

- **Cập nhật 19/11/2026 — tên thành phẩm:** STD-03 v1.16 / STD-04 v1.16 / STD-16 v1.17 yêu cầu output `<ProjectName>.dll`, `.arx` hoặc `.grx` **không thêm `C22`/`C25`/`G27`**. Thư mục `Dprogram/AutoCAD2022`, `Dprogram/AutoCAD2025`, `Dprogram/GstarCAD2027` phân biệt binary trong ZIP; khi cài chọn đúng host đưa vào `DProgram` phẳng. Root Reference dùng ba thư mục `D:\000\Reference\Autocad 2022`, `D:\000\Reference\Autocad 2025`, `D:\000\Reference\GstarCAD 2027`. Chỉ cập nhật tài liệu online, không sửa code module; ZIP V1.17 không đổi.

- **Cập nhật trực tuyến 19/11/2026 — SQLite Runtime dùng chung:** STD-03 v1.17, STD-05 v1.15, STD-16 v1.18 quy định duy nhất `DProgram\sqlite3.dll` Windows x64, cài một lần cho các add-in có dùng SQLite; không cần cài SQLite lên ổ C/System32, không bắt `WinSQLite3.dll` lúc ARX LOAD. Các module nạp động bằng đường dẫn `DProgram` DIRECT, thiếu DLL chỉ dừng chức năng DB, không làm hỏng ARX; kiểm thử SQL01–SQL08. **Chỉ cập nhật tài liệu online; ZIP V1.17 chưa đổi.**

- **Cập nhật trực tuyến 19/11/2026 — Portable EXE trong DProgram:** STD-03 v1.18 / STD-05 v1.16 / STD-16 v1.19 cho phép giữ nguyên thư mục ứng dụng portable chính thức dưới `DProgram`, nạp EXE bằng `RelativePath` hoặc tìm tên EXE chính xác trong **thư mục con trực tiếp** khi được khai báo; không tìm sâu, không quét ổ và báo lỗi nếu có nhiều kết quả. SQLite runtime `DProgram\sqlite3.dll` không đổi. Bổ sung PORT01–PORT06; chỉ cập nhật tài liệu online, ZIP V1.17 giữ nguyên.
