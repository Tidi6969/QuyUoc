# DCAD-STD-07 — Đa ngôn ngữ và Unicode

**Phiên bản:** 1.15  
**Cập nhật:** 21/12/2026  
**Mức áp dụng:** Bắt buộc khi có giao diện hoặc text

## Nguồn và cách chọn ngôn ngữ

- `Buildtime/lang.dat` là dữ liệu đa ngôn ngữ **nhúng vào DLL**; runtime không tìm `lang.dat` cạnh DLL hoặc ngoài đĩa.
- Nguồn chọn ngôn ngữ `DData\share_data.db`, schema và cơ chế tìm file dùng chung theo [STD-05 mục 4.1](05_Support_File_Search_Path_va_doc_du_lieu_V1.11.md#41-tài-nguyên-dữ-liệu-chung-dcad). Không viết resolver riêng trong `Lang.cs`.
- Đọc mã `Config.Language` từ DB đã phân giải; mã phải là số nguyên thập phân không âm, phù hợp block `Lang_X` nhúng. Ví dụ 1 chọn Lang_1; 0 chọn Lang_0; 6 chỉ hợp lệ nếu có Lang_6. Nếu thiếu/sai/tràn số hoặc không tồn tại block tương ứng, cảnh báo không chặn và chọn Lang_1 (tiếng Việt) đã nhúng theo STD-05 mục 4.2. Module không quản trị chỉ đọc; thay đổi ngôn ngữ được nạp khi bắt đầu lượt command tiếp theo.
- Khi bắt đầu command, dùng `Lang.BeginCommand()` và `Lang.Reload()` trong các project triển khai hạ tầng `Lang` này.
- UI gọi `Lang.T("KeyName")`; không viết các nhánh `if/switch` ngôn ngữ rải rác trong business logic, form và drawing.

## Bộ ngôn ngữ

| Block | Ngôn ngữ |
|---|---|
| `Lang_0(English_en-US)` | Tiếng Anh (dự phòng khi thiếu key bản dịch) |
| `Lang_1(Vietnamese_vi-VN)` | Tiếng Việt |
| `Lang_2(SimplifiedChinese_zh-CN)` | Tiếng Trung giản thể |
| `Lang_3(Japanese_ja-JP)` | Tiếng Nhật |
| `Lang_4(Korean_ko-KR)` | Tiếng Hàn |
| `Lang_5(Thai_th-TH)` | Tiếng Thái |

- Cho phép thêm `Lang_6`, `Lang_7`... Parser nhận động mọi `Lang_X`; các block có cùng danh sách key, không để value rỗng.
- Header hợp lệ theo mẫu `^Lang_(\d+)\(([^_()]+)_([^_()]+)\)$`; mỗi block kết thúc theo format `lang.dat` đã chốt.
- Fallback chọn ngôn ngữ: **mã hợp lệ → Lang_1 khi không đọc được hoặc không hợp lệ**; không đọc SET, không ghi lại DB. Fallback bản dịch: **block được chọn → Lang_0 → key** nếu thiếu key/value. Thiếu/sai nguồn cấu hình không chặn lệnh. Nếu resource nhúng bắt buộc bị hỏng, báo lỗi build/resource đúng phạm vi; không đọc file ngoài DCAD để che lỗi.
- Technical key XData, HoleType, mã layer, code loại đối tượng **không dịch** theo ngôn ngữ UI.

## Kiểm chứng nguồn chọn ngôn ngữ

| ID | Điều kiện thử | Kết quả bắt buộc |
|---|---|---|
| LANG01 | Config.Language = `1` | Chọn Lang_1 |
| LANG02 | Config.Language = `0` | Chọn Lang_0 theo cấu hình, không phải fallback |
| LANG03 | Config.Language = `6`, có/không có Lang_6 nhúng | Có block → chọn; thiếu block → cảnh báo, Lang_1 |
| LANG04 | Giá trị rỗng, âm, không phải số hoặc tràn số | Cảnh báo; chọn Lang_1 |
| LANG05 | Thiếu khóa Language hoặc schema không hợp lệ | Cảnh báo; Lang_1; không đọc SET |
| LANG06 | Nguồn thiếu/sai/không khả dụng theo STD-05 | Cảnh báo đúng nguyên nhân; Lang_1, tiếp tục nếu đủ phụ thuộc khác |
| LANG07 | Mã hợp lệ nhưng thiếu key bản dịch trong Lang_X | Chỉ fallback key đó sang Lang_0 rồi key |
| LANG08 | Đổi Config.Language trước lượt command mới | Lượt mới đọc giá trị mới; không ghi DB |

Kiểm tra tĩnh parser/manifest **không thay thế** thử NETLOAD và giao diện trên từng CAD thuộc phạm vi module.

## Unicode và font

- Đảm bảo Unicode hiển thị đúng trong WinForms, CAD DBText/MText, DIM và preview; kiểm thử cả TTF/SHX trên từng host mục tiêu.
- Không ép một font cố định nếu dự án chưa chốt, không thay font của các đối tượng có sẵn ngoài phạm vi.
- File dữ liệu cũ theo ANSI/UTF-8 phải theo encoding riêng của format; không tự chuyển mã khi chưa có kế hoạch migration.
