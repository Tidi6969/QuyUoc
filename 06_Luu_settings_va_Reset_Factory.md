# DCAD-STD-06 — Lưu settings và Reset Factory

**Phiên bản:** 1.14  
**Cập nhật:** 20/12/2026  
**Mức áp dụng:** Theo tính năng


## Lưu cấu hình DUser an toàn

1. Vị trí ưu tiên, tìm dự phòng dữ liệu và đích ghi settings theo [STD-05, mục 4](05_Support_File_Search_Path_va_doc_du_lieu_V1.11.md#4-nguồn-và-quy-trình-phân-giải-direct-only). Chỉ dùng resolver chung; không tự đặt quy tắc tìm/ghi khác.
2. Đọc settings, ghi settings và log sử dụng kết quả phân giải theo STD-05 trong lượt lệnh. Nếu DUser không cho phép ghi log, hiển thị lỗi trên giao diện/Command Line, không chuyển đích. Không kiểm tra lại Support Path mỗi lần nhấn Lưu trong form.
3. Validate schema, encoding, số, phạm vi và khóa trước khi ghi.
4. Ghi file tạm **cùng thư mục và cùng ổ đĩa**; flush, đóng file và kiểm tra lại khi dữ liệu quan trọng.
5. Thay thế bằng phương thức an toàn có **backup**; nếu lỗi phải giữ bản cũ. Không xóa đích trước rồi chép file mới.
6. Chỉ cập nhật trạng thái “đã lưu” của giao diện/bộ nhớ sau khi ghi thành công. Khi nhiều CAD cùng dùng file, cần khóa hoặc kiểm tra version/hash tránh ghi đè thay đổi.

## Last Used

- Lưu Last Used của **đúng module và đúng variant** sau thao tác thành công; không lưu khi Cancel/Fail.
- Khi nạp lại, validate dữ liệu trước khi dùng. Thứ tự ưu tiên phù hợp nghiệp vụ: dữ liệu entity/XData/geometry được chọn → Last Used cùng variant → default đã công bố → lỗi có giải thích.
- Không chia sẻ Last Used giữa các loại chi tiết có thông số cùng tên nhưng ý nghĩa khác nhau.

## Phân biệt thiếu, hỏng và khôi phục

- **Thiếu settings riêng của module:** khởi tạo hoặc đọc nguồn dự phòng theo STD-05; không sử dụng default để che lỗi cấu hình hệ thống.
- **Thiếu dữ liệu hệ thống bắt buộc:** cảnh báo yêu cầu thiết lập lại và dừng chức năng DCAD phụ thuộc môi trường; không trích xuất/khôi phục tự động để che lỗi.
- **File hỏng/không truy cập được:** báo tên file/dòng/khóa/lý do theo STD-05 mục 4.2; nếu settings tùy chọn thì sử dụng mặc định hợp lệ trong bộ nhớ, tiếp tục lệnh độc lập. Giữ file lỗi và khóa lưu vào đích đó; chỉ sửa/khôi phục có xác nhận và backup. Không âm thầm ghi đè bằng default.
- Dữ liệu chung và quyền đọc/ghi theo STD-05 mục 4.1; không tự tạo/sửa dữ liệu chung để che lỗi.

## Reset Factory

- Là **lệnh/hành động riêng có xác nhận**, không được thực hiện ngầm khi tìm hoặc đọc file.
- Sử dụng thư mục đích được phân giải theo DCAD-DATA-DIR-001 cho lượt thao tác Reset Factory; không tự tạo `DUser`/`DData` dưới một Support Path bất kỳ và không đổi nơi restore khi đích đã chọn bị lỗi.
- Chỉ dùng đúng bộ factory canonical của **dự án hiện tại** được khai báo trong DataManifest, có version/schema và kiểm tra tính toàn vẹn.
- Sao lưu file tùy chỉnh trước restore; ghi thay thế an toàn; thông báo những tệp sẽ bị thay đổi.
- Không tự tạo factory giả, không lấy bộ mặc định của dự án khác hoặc dùng Factory để chữa lỗi build.

## Hợp đồng settings portable riêng của module

Các yêu cầu DUser ở trên áp dụng cho settings được khai báo lưu tại DUser; không chuyển settings có hợp đồng vị trí riêng về DUser. DNesting V49 lưu `DNest_settings.json`, `DNest_cad-command.json`, `DNest_window.json` cạnh đúng `DProgram\Dnest\Dnest.exe` đã chọn. CAD phân giải DProgram DIRECT trước, sau đó dùng relative path cố định; Desktop độc lập dùng thư mục EXE của chính nó. Nguồn chọn ngôn ngữ CAD theo STD-05/07 hiện hành. Ghi an toàn/backup và báo lỗi vẫn áp dụng; không tự đổi sang DUser, TEMP hoặc AppData để cứu lỗi lưu. Các vị trí log/job riêng chỉ dùng khi đã được hợp đồng module khai báo; không dùng làm settings fallback. Chi tiết entry cuối và relative path ở STD-05.
